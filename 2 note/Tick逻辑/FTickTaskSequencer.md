```cpp

```

# QueueOrBatchTickTask
```cpp
FTickBatchInfo* QueueOrBatchTickTask(
	TArray<FTickFunction*, TInlineAllocator<2>>& Prerequisites,// TickFunction的前置
	FTickFunction* TickFunction, // 当前要处理的TickFunction
	const FTickContext& TickContext) // Tick上下文
{
	// 判断是否可以合批。bAllowBatchedTicksForFrame默认是关的，项目开启了。
	/*
	1 判断是否可以合批。
	2 bAllowBatchedTicksForFrame默认是关的，项目开启了。
	3 bAllowTickBatching这个是TickFunction中的成员变量，true可以合批。
	4 bRunOnAnyThread这个是TickFunction中的成员变量，false可以合批。
	5 bHighPriority这个是TickFunction中的成员变量，false可以合批。
	6 StartGroup==EndGroup，开始组和结束组必须相等，才可以合批。
	*/
	if (bAllowBatchedTicksForFrame && TickFunction->bAllowTickBatching)
	{
		FTickGroupCondition Condition = FTickGroupCondition(TickFunction);
		if (CanBatchCondition(Condition))
		{
			/*
			1 走进来说明就是可以合批。
			2 先遍历当前已经存在合批好的组。
			3 如果能把要处理的TickFunctin放进组里，就返回组BatchInfo，否则是nullptr。
			*/
			FTickBatchInfo* BatchInfo = nullptr;
			for (int32 BatchIndex = 0; BatchIndex < TickBatchesNum; BatchIndex++)
			{
				if (Condition == TickBatches[BatchIndex].Key)
				{
					FTickBatchInfo* PossibleBatch = 
						TickBatches[BatchIndex].Value.Get();
					bool bPrerequisitesMatch = true;
					for (FTickFunction* Prereq : Prerequisites)
					{
						if (Prereq
						->GetTaskPointer(FTickFunction::ETickTaskState::HasTask) 
						!= PossibleBatch->TickTask 
						&& !PossibleBatch->TickPrerequisites.Contains(Prereq))
						{
							bPrerequisitesMatch = false;
							break;
						}
					}
					if (bPrerequisitesMatch)
					{
						BatchInfo = PossibleBatch;
						break;
					}
				}
			}
			// 如果没有合适的合批组。
			if (!BatchInfo)
			{
				// 在TickBatches中添加一个新的合批组，并增加TickBatchesNum计数。
				if (TickBatchesNum == TickBatches.Num())
				{
					TickBatches.Emplace(FTickGroupCondition(), 
						MakeUnique<FTickBatchInfo>());
				}
				TickBatches[TickBatchesNum].Key = Condition;
				BatchInfo = TickBatches[TickBatchesNum].Value.Get();
				TickBatchesNum++;
				
				// 创建合批执行的FBatchTickFunctionTask。创建完成执行ConstructAndHold，等待手动执行这个Task
				FTickContext UseContext = 
					SetupTickContext(TickFunction, TickContext);
				if (Prerequisites.Num() > 0)
				{
					BatchInfo->TickPrerequisites = Prerequisites;
					FGraphEventArray PrerequisiteEvents;
					for (FTickFunction* Prereq : Prerequisites)
					{
						PrerequisiteEvents.Add(Prereq->GetCompletionHandle());
					}
					BatchInfo->TickTask = 
					TGraphTask<FBatchTickFunctionTask>::CreateTask(
					&PrerequisiteEvents, ENamedThreads::GameThread)
					.ConstructAndHold(BatchInfo, &UseContext);
				}
				else
				{
					BatchInfo->TickTask = 
					TGraphTask<FBatchTickFunctionTask>::CreateTask(
					nullptr, ENamedThreads::GameThread)
					.ConstructAndHold(BatchInfo, &UseContext);
				}
				AddTickTaskCompletion(Condition.StartGroup, Condition.EndGroup, BatchInfo->TickTask, Condition.bHighPriority);
			}
			// 把新建的FBatchTickFunctionTask，设置到TickFunction里面
			BatchInfo->TickFunctions.Add(TickFunction);
			TickFunction->SetTaskPointer(
				FTickFunction::ETickTaskState::HasTask, BatchInfo->TickTask);

			return BatchInfo;
		}
	}
	/*
	1 走到这里说明不允许合批。
	2 创建给每个TickFunction创建FTickFunctionTask
	*/
	if (Prerequisites.Num() > 0)
	{
		FGraphEventArray PrerequisiteEvents;
		for (FTickFunction* Prereq : Prerequisites)
		{
			PrerequisiteEvents.Add(Prereq->GetCompletionHandle());
		}

		QueueTickTask(&PrerequisiteEvents, TickFunction, TickContext);
	}
	else
	{
		QueueTickTask(nullptr, TickFunction, TickContext);
	}

	return nullptr;
}
```

1 给每个TickFunction创建Task的方法，如果能合批就创建FBatchTickFunctionTask，如果不能合批就创建FTickFunctionTask。
2 可以合批的条件很多。
	bAllowBatchedTicksForFrame默认是关的，项目开启了，true可以合批。
	bAllowTickBatching这个是TickFunction中的成员变量，true可以合批。
	bRunOnAnyThread这个是TickFunction中的成员变量，false可以合批。
	bHighPriority这个是TickFunction中的成员变量，false可以合批。
	StartGroupEndGroup，开始组和结束组必须相等，才可以合批。
# ReleaseTickGroup
```cpp
void ReleaseTickGroup(
	ETickingGroup WorldTickGroup, //当前要执行的TickGroup
	bool bBlockTillComplete, // 是否阻塞等待，直到完成
	TArray<FTickFunction*>& TicksToManualDispatch)
{
	// 
	/*
	1 判断是要在游戏线程立刻执行DispatchTickGroup还是创建FDipatchTickGroupTask，由工作线程执行DispatchTickGroup方法。
	2 DispatchTickGroup方法就是找到对应TickGroup的Task，然后TryLaunch
	3 WaitUntilTaskCompletes这个方法就会让游戏线程一直取任务，取不到任务就阻塞等待FDipatchTickGroupTask完成
	*/
	if (bSingleThreadMode || CVarAllowAsyncTickDispatch.GetValueOnGameThread()==0)
	{
		DispatchTickGroup(ENamedThreads::GameThread, WorldTickGroup);
	}
	else
	{
		FTaskGraphInterface::Get().WaitUntilTaskCompletes(
			TGraphTask<FDipatchTickGroupTask>::CreateTask(nullptr, 
				ENamedThreads::GameThread).ConstructAndDispatchWhenReady(
					*this, WorldTickGroup));
	}
	
	// 手动派发，就是在游戏线程执行Trylaunch方法
	for (FTickFunction* TickToManualDispatch : TicksToManualDispatch)
	{
		ensure(TickToManualDispatch->DispatchManually());
	}
	TicksToManualDispatch.Reset();

	// 如果是阻塞等待完成或者是单线程
	if (bBlockTillComplete || bSingleThreadMode)
	{
		// 遍历TickGroup
		for (ETickingGroup Block = WaitForTickGroup; Block <= WorldTickGroup; 
			Block = ETickingGroup(Block + 1))
		{
			if (TickCompletionEvents[Block].Num())
			{
				// 根据不同的枚举执行不同的操作，这里默认情况下和WaitUntilTasksComplete一致。
				if (GIdleTaskWorkMS >= 0.0)
				{
					FTaskGraphInterface::Get().ProcessUntilTasksComplete(
						TickCompletionEvents[Block], 
							ENamedThreads::GameThread, IdleWorkUpdate);

				}
				// 等待Task执行完。游戏线程会一直取任务，取不到就阻塞等待TickCompletionEvents[Block]执行完，TickCompletionEvents[Block]这个里存放的就是以Block作为EndTickGroup的Task
				else
				{
					FTaskGraphInterface::Get().WaitUntilTasksComplete(
						TickCompletionEvents[Block], ENamedThreads::GameThread);
				}
				/*
				0 走到这里说明以Block作为EndTickGroup的Task已经执行完了
				1 判断是在游戏线程立刻执行ResetTickGroup还是创建FResetTickGroupTask在工作线程执行ResetTickGroup。
				2 ResetTickGroup的作用就是清掉TickCompletionEvents[Block]
				*/
				if (bSingleThreadMode || Block == TG_NewlySpawned 
					|| CVarAllowAsyncTickCleanup.GetValueOnGameThread() == 0 
					|| TickCompletionEvents[Block].Num() < 50)
				{
					ResetTickGroup(Block);
				}
				else
				{
					CleanupTasks.Add(
						TGraphTask<FResetTickGroupTask>::CreateTask(
							nullptr, ENamedThreads::GameThread)
								.ConstructAndDispatchWhenReady(*this, Block));
				}
			}
		}
		// 当前的TickGroup全部执行完了，推进到下一个TickGroup
		WaitForTickGroup = ETickingGroup(WorldTickGroup + 
			(WorldTickGroup == TG_NewlySpawned ? 0 : 1));
	}
	/*
	1 如果是不需要阻塞等待的
	2 调用ProcessThreadUntilIdle方法，游戏线程从工作队列中取任务执行，取到了就执行，取不到就返回不取了
	*/
	else
	{
		FTaskGraphInterface::Get()
			.ProcessThreadUntilIdle(ENamedThreads::GameThread);
	}
}
```

# DispatchTickGroup
```cpp
void DispatchTickGroup(
	ENamedThreads::Type CurrentThread, // 执行DispatchTickGroup方法的线程
	ETickingGroup WorldTickGroup)// 当前派发的TickGroup
{
	/*
	1 遍历以WorldTickGroup为StartTickGroup的Task数组，对每个数组中的Task都执行Unlock方法，然后清空数组。比如某一个TickFunction的StartTickGroup是TG_PrePhysics，EndGroup是TG_DuringPhysics。
	2 Unlock方法就是Trylaunch，会把Task塞进游戏线程的工作队列中，等游戏线程取任务执行
	*/
	for (int32 IndexInner = 0; IndexInner < TG_MAX; IndexInner++)
	{
		TArray<FTickGraphTask*>& TickArray =
			 HiPriTickTasks[WorldTickGroup][IndexInner];
		if (IndexInner < WorldTickGroup)
		{
		}
		else
		{
			for (int32 Index = 0; Index < TickArray.Num(); Index++)
			{
				TickArray[Index]->Unlock(CurrentThread);
			}
		}
		TickArray.Reset();
	}
	
	// 相同的步骤，这只是低优先级的Task队列
	for (int32 IndexInner = 0; IndexInner < TG_MAX; IndexInner++)
	{
		TArray<FTickGraphTask*>& TickArray = TickTasks[WorldTickGroup][IndexInner];
		if (IndexInner < WorldTickGroup)
		{
			check(TickArray.Num() == 0);
		}
		else
		{
			for (int32 Index = 0; Index < TickArray.Num(); Index++)
			{
				TickArray[Index]->Unlock(CurrentThread);
			}
		}
		TickArray.Reset();
	}
}
```
1 找到StartTickGroup为WorldTickGroup参数的Task数组，然后执行TryLaunch，根据Task类型的不同，会派发到游戏线程的工作队列或者是工作线程的工作队列中。