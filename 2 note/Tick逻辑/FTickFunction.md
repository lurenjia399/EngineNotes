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
		// 原理变量，表示此TickFunction是否已经在QueueTickFunction递归中访问了
		std::atomic<uint32> TickVisitedGFrameCounter;
		// 原子变量，表示此TickFunction是否已经创建出对应的Task了，也就是是否执行了
		std::atomic<uint32> TickQueuedGFrameCounter;
		// 创建出的Task指针
		void* TaskPointer;
		// 依赖链的Next指针
		FTickFunction* Next;
		// 在依赖链上的相对冷却时间
		float RelativeTickCooldown;
		float LastTickGameTimeSeconds;
		class FTickTaskLevel* TickTaskLevel;
	};
	
	
}
```