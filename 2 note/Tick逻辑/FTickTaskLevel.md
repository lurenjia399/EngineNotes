```cpp
	/** Global Sequencer														*/
	FTickTaskSequencer&							TickTaskSequencer;
	/** Primary list of enabled tick functions **/
	TSet<FTickFunction*>						AllEnabledTickFunctions;
	/** Primary list of enabled tick functions **/
	FCoolingDownTickFunctionList				AllCoolingDownTickFunctions;
	/** Primary list of disabled tick functions **/
	TSet<FTickFunction*>						AllDisabledTickFunctions;
	/** Utility array to avoid memory reallocations when collecting functions to reschedule **/
	TArrayWithThreadsafeAdd<FTickScheduleDetails>				TickFunctionsToReschedule;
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