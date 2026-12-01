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
			4 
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

			if (!BatchInfo)
			{
				// Create a new batch, resizing array if needed
				check(TickBatchesNum <= TickBatches.Num());
				if (TickBatchesNum == TickBatches.Num())
				{
					TickBatches.Emplace(FTickGroupCondition(), MakeUnique<FTickBatchInfo>());
					check(TickBatches.IsValidIndex(TickBatchesNum));
				}
			
				TickBatches[TickBatchesNum].Key = Condition;
				BatchInfo = TickBatches[TickBatchesNum].Value.Get();
				TickBatchesNum++;

				check(BatchInfo->TickTask == nullptr);
				
				FTickContext UseContext = SetupTickContext(TickFunction, TickContext);
				if (Prerequisites.Num() > 0)
				{
					BatchInfo->TickPrerequisites = Prerequisites;
					FGraphEventArray PrerequisiteEvents;
					for (FTickFunction* Prereq : Prerequisites)
					{
						PrerequisiteEvents.Add(Prereq->GetCompletionHandle());
					}
					BatchInfo->TickTask = TGraphTask<FBatchTickFunctionTask>::CreateTask(&PrerequisiteEvents, ENamedThreads::GameThread).ConstructAndHold(BatchInfo, &UseContext);
				}
				else
				{
					BatchInfo->TickTask = TGraphTask<FBatchTickFunctionTask>::CreateTask(nullptr, ENamedThreads::GameThread).ConstructAndHold(BatchInfo, &UseContext);
				}
				

				AddTickTaskCompletion(Condition.StartGroup, Condition.EndGroup, BatchInfo->TickTask, Condition.bHighPriority);
			}

			// Add this tick function to batch, which could be the first one
			BatchInfo->TickFunctions.Add(TickFunction);
			TickFunction->SetTaskPointer(FTickFunction::ETickTaskState::HasTask, BatchInfo->TickTask);

			return BatchInfo;
		}
	}

	// No batching, create a single task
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