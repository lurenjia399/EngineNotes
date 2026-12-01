```cpp
	/** Global Sequencer														*/
	FTickTaskSequencer&							TickTaskSequencer;
	// 存储TickFunction的数组
	TSet<FTickFunction*>						AllEnabledTickFunctions;
	// 冷却队列，就是个头指针。有了头指针就可以沿着Next指针遍历到处在冷却中的TickFunctions
	FCoolingDownTickFunctionList				AllCoolingDownTickFunctions;
	/** Primary list of disabled tick functions **/
	TSet<FTickFunction*>						AllDisabledTickFunctions;
	// 需要调度的TickFunction，可以通过`SetComponentTickIntervalAndCooldown`方法添加到数组中，表示当前帧立刻修改TickFunction的TickInterval
	TArrayWithThreadsafeAdd<FTickScheduleDetails> TickFunctionsToReschedule;
	// 在Tick期间添加的TickFunction，除了会添加到AllEnabledTickFunctions数组中，也会添加到NewlySpawnedTickFunctions中
	TSet<FTickFunction*>						NewlySpawnedTickFunctions;
	// 每帧Tick的上下文，包括tick类型，tick的线程，tick的world等等
	FTickContext								Context;
	// 在StartFrame设为true，EndFrame设为false，表示在Tick执行期间。在Tick执行期间添加新的TickFunction，就会放在NewlySpawnedTickFunctions这个数组中
	bool										bTickNewlySpawned;
```


# StartFrame
```cpp
int32 StartFrame(const FTickContext& InContext)
{
	// 初始话上下文信息
	Context.TickGroup = ETickingGroup(0);
	Context.DeltaSeconds = InContext.DeltaSeconds;
	Context.TickType = InContext.TickType;
	Context.Thread = ENamedThreads::GameThread;
	Context.World = InContext.World;
	bTickNewlySpawned = true;

	int32 CooldownTicksEnabled = 0;
	{
		/*
		1 如果冷却队列为空，就把调度队列中的TickFunction按冷却递增顺序建立起冷却队列。
		2 如果冷却队列不为空，就把调度队列中的TickFunction插入到冷却队列中。
		*/
		ScheduleTickFunctionCooldowns();

		float CumulativeCooldown = 0.f;
		FTickFunction* TickFunction = AllCoolingDownTickFunctions.Head;
		// 遍历冷却队列
		while (TickFunction)
		{
			// 如果当前的冷却时间 >= 帧长，说明当前遍历到的TickFunction还在冷却中不能执行。不能执行就减少冷却时间，然后break退出循环
			if (CumulativeCooldown 
				+ TickFunction->InternalData->RelativeTickCooldown 
			  >= Context.DeltaSeconds)
			{
				TickFunction->InternalData->RelativeTickCooldown 
					-= (Context.DeltaSeconds - CumulativeCooldown);
				break;
			}
			// 没有break退出循环，说明当前遍历到的TickFunction冷却结束了
			
			// 增加积累此次遍历的冷却时间
			CumulativeCooldown += TickFunction->InternalData->RelativeTickCooldown;
			// 改变TickFunction的状态，从冷却状态变到开启状态
			TickFunction->TickState = FTickFunction::ETickState::Enabled;
			// 移动Next指针，继续遍历下一个冷却队列中的TickFunction
			TickFunction = TickFunction->InternalData->Next;
			// 记录结束冷却状态的TickFunction数量
			++CooldownTicksEnabled;
		}
	}
	// 返回这帧能够执行的TickFunction的数量
	return AllEnabledTickFunctions.Num() + CooldownTicksEnabled;
}
```
1 把调度队列中的内容根据冷却时间递增排序，把排序结果放到冷却队列中。调度队列的添加可以通过SetComponentTickIntervalAndCooldown方法
2 冷却队列只会记录一个Head头指针，通过记录TickFunction中的Next指针来串起冷却队列。
3 遍历冷却队列，更新其中的冷却时间，改变冷却结束的TickFunction状态。
4 返回冷却结束的TickFunction数量。
5 注意冷却队列的实现，TickFunction的相对冷却时间。

# QueueAllTicks
```cpp
void QueueAllTicks()
{
	// 遍历AllEnabledTickFunctions数组
	for (TSet<FTickFunction*>::TIterator It(AllEnabledTickFunctions); It; ++It)
	{
		FTickFunction* TickFunction = *It;
		
		// 通过原子变量TickVisitedGFrameCounter来记录当前帧是否处理过TickFunction
		if (!TTS.HasBeenVisited(TickFunction, CurrentFrameCounter))
		{
			/*
			1 每个前置TickFunction都递归执行QueueTickFunction。如果遇到了已经处理的TickFunction就返回，退出循环依赖。
			2 根据前置的TickGroup确定自己的TickGroup,要保证自己的TickGroup区间>=前置TickGroup的区间。
			3 给每个TickFunction创建Task，如果能合批就创建FBatchTickFunctionTask，如果不能合批就创建FTickFunctionTask。
			*/
			TickFunction->QueueTickFunction(TTS, Context);
		}
		// 如果TickFunction有Tick间隔，就把TickFunction放到调度队列中，等下一次Tick执行StartFrame的时候处理调度队列
		if (TickFunction->TickInterval > 0.f)
		{
			It.RemoveCurrent();
			RescheduleForInterval(TickFunction, TickFunction->TickInterval);
		}
	}
	// 
	/*
	1 遍历冷却队列，操作和上边一样。
	2 如果是FTickFunction::ETickState::Enabled状态说明冷却结束了，就创建Task。然后放回到调度队列中。直到遇到还在冷却中的TickFunction，退出遍历
	*/
	int32 EnabledCooldownTicks = 0;
	float CumulativeCooldown = 0.f;
	while (FTickFunction* TickFunction = AllCoolingDownTickFunctions.Head)
	{
		if (TickFunction->TickState == FTickFunction::ETickState::Enabled)
		{
			CumulativeCooldown += TickFunction->InternalData->RelativeTickCooldown;
			if (!TTS.HasBeenVisited(TickFunction, CurrentFrameCounter))
			{
				TickFunction->QueueTickFunction(TTS, Context);
			}
			RescheduleForInterval(TickFunction, TickFunction->TickInterval 
			- (Context.DeltaSeconds - CumulativeCooldown));
			AllCoolingDownTickFunctions.Head = TickFunction->InternalData->Next;
		}
		else
		{
			break;
		}
	}
}
```
1 遍历AllEnabledTickFunctions和冷却队列，找到这一帧可以执行的TickFunction，通过QueueTickFunction方法来递归执行创建每个TickFunction和前置TickFunction对应的Task。
2 创建完Task之后，如果TickFunction是有Tick间隔的，就放入到调度队列中。
3 防止循环依赖的操作就是，通过TickVisitedGFrameCounter原子变量，如果当前帧访问过了，就不再继续访问。