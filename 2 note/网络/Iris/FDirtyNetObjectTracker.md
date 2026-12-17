
```cpp
class FDirtyNetObjectTracker
{
	// 当前帧和以前帧标记为脏的NetObject。每个Bit表示对象。1就是脏
	FNetBitArray AccumulatedDirtyNetObjects;
	// 需要强制Update的修啊ing。每个Bit表示对象
	FNetBitArray ForceNetUpdateObjects;
	// 一个位数组。当前帧被标记为脏的NetObject
	FNetBitArray DirtyNetObjects;

	const FNetRefHandleManager* NetRefHandleManager = nullptr;
	
	// 自己在全局Tracker中的Handle
	FGlobalDirtyNetObjectTracker::FPollHandle GlobalDirtyTrackerPollHandle;

	uint32 ReplicationSystemId;

	uint32 NetObjectIdCount = 0;
	
	bool bShouldResetPolledGlobalDirtyTracker = false;
};

```

# FGlobalDirtyNetObjectTracker
```cpp
static FPimpl* Instance;
FGlobalDirtyNetObjectTracker::FPimpl* FGlobalDirtyNetObjectTracker::Instance = 
	nullptr;
```
1 全局的GlobalDirtyNetObjectTracker，一个ue进程中可能有多个ReplicationSystem，这个全局Instance管理这所有的ReplicationSystem中的DirtyNetObjectTracker。
2 在每个FDirtyNetObjectTracker的Init方法中，会把自己注册到Instance中。

# ApplyGlobalDirtyObjectList
```cpp
void FDirtyNetObjectTracker::ApplyGlobalDirtyObjectList()
{
	// 从全局Tracker中获取到自己标记为脏的NetObject的Handle
	const TSet<FNetHandle>& GlobalDirtyNetObjects=FGlobalDirtyNetObjectTracker
		::GetDirtyNetObjects(GlobalDirtyTrackerPollHandle);
	// 遍历脏对象Handle
	for (FNetHandle NetHandle : GlobalDirtyNetObjects)
	{
		// 从NetRefHandleManager中将脏对象Handle转换成脏对象索引
		const FInternalNetRefIndex NetObjectIndex = NetRefHandleManager
			->GetInternalIndexFromNetHandle(NetHandle);
		// 在脏对象位数组中，把脏对象代表的位设为1
		if (NetObjectIndex != FNetRefHandleManager::InvalidInternalIndex)
		{
			DirtyNetObjects.SetBit(NetObjectIndex);
		}
	}
}
```
1 从全局Tracker中取出自己的脏对象数组
2 把脏对象Handle转成脏对象Index，设置脏对象位数组中位置为1


