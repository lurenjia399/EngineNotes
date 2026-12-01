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
	
	if (bBlockTillComplete || bSingleThreadMode)
	{
		SCOPE_CYCLE_COUNTER(STAT_ReleaseTickGroup_Block);
		for (ETickingGroup Block = WaitForTickGroup; Block <= WorldTickGroup; Block = ETickingGroup(Block + 1))
		{
			CA_SUPPRESS(6385);
			if (TickCompletionEvents[Block].Num())
			{
				TRACE_CPUPROFILER_EVENT_SCOPE(TickCompletionEvents);

				if (GIdleTaskWorkMS >= 0.0)
				{
					bool bDoIdleWork = (GIdleTaskWorkMS > 0.0);
					bool bDoDeadlockCheck = ManualDispatchTicks[WorldTickGroup].Num() > 0;
					uint64 EndIdleWork = 0;
					int32 PreviousTasksRemaining = TickCompletionEvents[Block].Num();
					int32 IdleCount = 0;

					auto IdleWorkUpdate = [this, &bDoIdleWork, &bDoDeadlockCheck, &EndIdleWork, &PreviousTasksRemaining, &IdleCount, WorldTickGroup]
						(int32 TasksRemaining) -> FTaskGraphInterface::EProcessTasksOperation
					{
						if (bDoIdleWork)
						{
							// Compute cycles for ending idle work if necessary, this is called after the first pass of processing
							if (EndIdleWork == 0)
							{
								const double TaskWorkSeconds = (GIdleTaskWorkMS / 1000.0);
								EndIdleWork = FPlatformTime::Cycles64() + FMath::TruncToInt64(TaskWorkSeconds / FPlatformTime::GetSecondsPerCycle64());
							}
							else if (FPlatformTime::Cycles64() > EndIdleWork)
							{
								bDoIdleWork = false;
							}
						}

						if (bDoDeadlockCheck)
						{
							if (TasksRemaining == PreviousTasksRemaining)
							{
								// No tasks were completed during last attempt
								constexpr int32 IdleCountToBeDeadlocked = 10;
								if (++IdleCount > IdleCountToBeDeadlocked)
								{
									// Nothing is changing so this could be deadlocked, make sure our manual dispatches have happened
									this->VerifyManualDispatch(WorldTickGroup);

									bDoDeadlockCheck = false;
								}
							}
							else
							{
								PreviousTasksRemaining = TasksRemaining;
								IdleCount = 0;
							}
						}
						
						if (bDoIdleWork)
						{
							// Run a worker thread task, this could also run other game thread tasks if we add support for that
							return FTaskGraphInterface::EProcessTasksOperation::ProcessOneOtherTask;
						}
						else if (bDoDeadlockCheck)
						{
							// Still need to check for deadlock so process named thread tasks if there are any
							return FTaskGraphInterface::EProcessTasksOperation::ProcessNamedThreadTasks;
						}
						else
						{
							// We don't need to do the idle or deadlock checks so wait forever
							return FTaskGraphInterface::EProcessTasksOperation::WaitUntilComplete;
						}
					};

					FTaskGraphInterface::Get().ProcessUntilTasksComplete(TickCompletionEvents[Block], ENamedThreads::GameThread, IdleWorkUpdate);
				}
				else
				{
					// Old behavior of waiting for all of them
					FTaskGraphInterface::Get().WaitUntilTasksComplete(TickCompletionEvents[Block], ENamedThreads::GameThread);
				}

				if (bSingleThreadMode || Block == TG_NewlySpawned || CVarAllowAsyncTickCleanup.GetValueOnGameThread() == 0 || TickCompletionEvents[Block].Num() < 50)
				{
					ResetTickGroup(Block);
				}
				else
				{
					DECLARE_CYCLE_STAT(TEXT("FDelegateGraphTask.ResetTickGroup"), STAT_FDelegateGraphTask_ResetTickGroup, STATGROUP_TaskGraphTasks);
					CleanupTasks.Add(TGraphTask<FResetTickGroupTask>::CreateTask(nullptr, ENamedThreads::GameThread).ConstructAndDispatchWhenReady(*this, Block));
				}
			}
		}
		WaitForTickGroup = ETickingGroup(WorldTickGroup + (WorldTickGroup == TG_NewlySpawned ? 0 : 1)); // don't advance for newly spawned
	}
	else
	{
		// since this is used to soak up some async time for another task (physics), we should process whatever we have now
		FTaskGraphInterface::Get().ProcessThreadUntilIdle(ENamedThreads::GameThread);
		check(WorldTickGroup + 1 < TG_MAX && WorldTickGroup != TG_NewlySpawned); // you must block on the last tick group! And we must block on newly spawned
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
		TArray<FTickGraphTask*>& TickArray = TickTasks[WorldTickGroup][IndexInner]; //-V781
		if (IndexInner < WorldTickGroup)
		{
			check(TickArray.Num() == 0); // makes no sense to have and end TG before the start TG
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