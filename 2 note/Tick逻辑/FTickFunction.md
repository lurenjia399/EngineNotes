```cpp
struct FTickFunction
{
	struct FInternalData
	{
		FInternalData();
		// 是否注册
		bool bRegistered : 1;
		// 是否在调度队列中
		bool bWasInterval:1;
		// 状态
		ETickTaskState TaskState;
		// 实际派发的TickGroup。因为受前置TickFunction的影响，所有可能和设置的不同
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