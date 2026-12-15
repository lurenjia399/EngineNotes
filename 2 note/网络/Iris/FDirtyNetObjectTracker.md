
```cpp
class FDirtyNetObjectTracker
{
	FNetBitArray AccumulatedDirtyNetObjects;
	FNetBitArray ForceNetUpdateObjects;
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
		// 从NetRefHandleManager中将脏对象Handle转换成藏对象索引
		const FInternalNetRefIndex NetObjectIndex = NetRefHandleManager
			->GetInternalIndexFromNetHandle(NetHandle);
		// 
		if (NetObjectIndex != FNetRefHandleManager::InvalidInternalIndex)
		{
			DirtyNetObjects.SetBit(NetObjectIndex);
		}
	}
}
```


