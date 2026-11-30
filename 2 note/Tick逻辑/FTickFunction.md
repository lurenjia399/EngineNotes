```cpp
struct FTickFunction
{
	struct FInternalData
	{
		FInternalData();
		bool bRegistered : 1;
		bool bWasInterval:1;
		ETickTaskState TaskState;
		TEnumAsByte<enum ETickingGroup> ActualStartTickGroup;
		TEnumAsByte<enum ETickingGroup> ActualEndTickGroup;
		std::atomic<uint32> TickVisitedGFrameCounter;
		std::atomic<uint32> TickQueuedGFrameCounter;
		void* TaskPointer;
		FTickFunction* Next;
		float RelativeTickCooldown;
		float LastTickGameTimeSeconds;
		class FTickTaskLevel* TickTaskLevel;
	};
	
	
}
```