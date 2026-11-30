```cpp
	/** Global Sequencer														*/
	FTickTaskSequencer&							TickTaskSequencer;
	/** Primary list of enabled tick functions **/
	TSet<FTickFunction*>						AllEnabledTickFunctions;
	/** Primary list of enabled tick functions **/
	FCoolingDownTickFunctionList				AllCoolingDownTickFunctions;
	/** Primary list of disabled tick functions **/
	TSet<FTickFunction*>						AllDisabledTickFunctions;
	// 需要调度的TickFunction，可以通过`SetComponentTickIntervalAndCooldown`方法添加到数组中，表示当前帧立刻修改TickFunction的TickInterval
	TArrayWithThreadsafeAdd<FTickScheduleDetails> TickFunctionsToReschedule;
	/** List of tick functions added during a tick phase; these items are also duplicated in AllLiveTickFunctions for future frames **/
	TSet<FTickFunction*>						NewlySpawnedTickFunctions;
	// 每帧Tick的上下文，包括tick类型，tick的线程，tick的world等等
	FTickContext								Context;
	/** true during the tick phase, when true, tick function adds also go to the newly spawned list. **/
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

	// tickFunction冷却时间到了，可以参与tick的数量
	int32 CooldownTicksEnabled = 0;
	{
		// Make sure all scheduled Tick Functions that are ready are put into the cooling down state
		ScheduleTickFunctionCooldowns();

		// Determine which cooled down ticks will be enabled this frame
		float CumulativeCooldown = 0.f;
		FTickFunction* TickFunction = AllCoolingDownTickFunctions.Head;
		while (TickFunction)
		{
			if (CumulativeCooldown + TickFunction->InternalData->RelativeTickCooldown >= Context.DeltaSeconds)
			{
				TickFunction->InternalData->RelativeTickCooldown -= (Context.DeltaSeconds - CumulativeCooldown);
				break;
			}
			CumulativeCooldown += TickFunction->InternalData->RelativeTickCooldown;

			TickFunction->TickState = FTickFunction::ETickState::Enabled;
			TickFunction = TickFunction->InternalData->Next;
			++CooldownTicksEnabled;
		}
	}

	return AllEnabledTickFunctions.Num() + CooldownTicksEnabled;
}
```

# ScheduleTickFunctionCooldowns
```cpp
void ScheduleTickFunctionCooldowns()
{
	// 存在需要调度的TickFunction
	if (TickFunctionsToReschedule.Num() > 0)
	{
		// 排序，按冷却时间递增排列
		TickFunctionsToReschedule.Sort([](const FTickScheduleDetails& A, const FTickScheduleDetails& B)
		{
			return A.Cooldown < B.Cooldown;
		});

		int32 RescheduleIndex = 0;
		float CumulativeCooldown = 0.f;
		FTickFunction* PrevComparisonTickFunction = nullptr;
		FTickFunction* ComparisonTickFunction = AllCoolingDownTickFunctions.Head;
		
		/*
		1 冷却队列和调度队列都有值才会进入While循环
		2 
		*/
		while (ComparisonTickFunction 
			&& RescheduleIndex < TickFunctionsToReschedule.Num())
		{
			const float CooldownTime = 
				TickFunctionsToReschedule[RescheduleIndex].Cooldown;
			if ((CumulativeCooldown 
				+ ComparisonTickFunction->InternalData->RelativeTickCooldown) 
				  > CooldownTime)
			{
				FTickFunction* TickFunction = TickFunctionsToReschedule[RescheduleIndex].TickFunction;
				check(TickFunction->InternalData->bWasInterval);
				if (TickFunction->TickState != FTickFunction::ETickState::Disabled)
				{
					TickFunction->TickState = FTickFunction::ETickState::CoolingDown;
					TickFunction->InternalData->RelativeTickCooldown = CooldownTime - CumulativeCooldown;

					if (PrevComparisonTickFunction)
					{
						PrevComparisonTickFunction->InternalData->Next = TickFunction;
					}
					else
					{
						check(ComparisonTickFunction == AllCoolingDownTickFunctions.Head);
						AllCoolingDownTickFunctions.Head = TickFunction;
					}
					TickFunction->InternalData->Next = ComparisonTickFunction;
					PrevComparisonTickFunction = TickFunction;
					ComparisonTickFunction->InternalData->RelativeTickCooldown -= TickFunction->InternalData->RelativeTickCooldown;
					CumulativeCooldown += TickFunction->InternalData->RelativeTickCooldown;
				}
				++RescheduleIndex;
			}
			else
			{
				CumulativeCooldown += ComparisonTickFunction->InternalData->RelativeTickCooldown;
				PrevComparisonTickFunction = ComparisonTickFunction;
				ComparisonTickFunction = ComparisonTickFunction->InternalData->Next;
			}
		}
		
		/*
		1 遍历调度队列里面的TickFunction。
		2 计算RelativeTickCooldown，每个TickFunction的相对冷却时间，TickFunction是按时间递增排序的，自己的相对冷却时间就是减去前所有TickFunction的冷却时间之和。
		3 设置AllCoolingDownTickFunctions冷却队列的头指针，从头指针出发沿着InternalData->Next指针，就能遍历到冷却队列的所有内容。冷却队列只是一个头指针，名称叫队列而已。
		4 清除调度队列，处理完调度队列的内容，这一帧就清除掉。
		*/
		
		for ( ; RescheduleIndex < TickFunctionsToReschedule.Num(); 
			++RescheduleIndex)
		{
			FTickFunction* TickFunction = TickFunctionsToReschedule[RescheduleIndex].TickFunction;
			checkSlow(TickFunction);
			if (TickFunction->TickState != FTickFunction::ETickState::Disabled)
			{
				const float CooldownTime = TickFunctionsToReschedule[RescheduleIndex].Cooldown;

				TickFunction->TickState = FTickFunction::ETickState::CoolingDown;
				TickFunction->InternalData->RelativeTickCooldown = CooldownTime - CumulativeCooldown;

				TickFunction->InternalData->Next = nullptr;
				if (PrevComparisonTickFunction)
				{
					PrevComparisonTickFunction->InternalData->Next = TickFunction;
				}
				else
				{
					check(ComparisonTickFunction == AllCoolingDownTickFunctions.Head);
					AllCoolingDownTickFunctions.Head = TickFunction;
				}
				PrevComparisonTickFunction = TickFunction;

				CumulativeCooldown += TickFunction->InternalData->RelativeTickCooldown;
			}
		}
		TickFunctionsToReschedule.Reset();
	}
}
```