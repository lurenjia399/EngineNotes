# PollAndCopy
```cpp
void UObjectReplicationBridge::PollAndCopy(const UE::Net::FNetBitArrayView ObjectsConsideredForPolling)
{
	FObjectPoller Poller(PollerInitParams);
	Poller.PollAndCopyObjects(ObjectsConsideredForPolling);
}

void FObjectPoller::PollAndCopyObjects(
	const FNetBitArrayView& ObjectsConsideredForPolling)
{
	ObjectsConsideredForPolling.ForAllSetBits([this](
		FInternalNetRefIndex Objectindex)
		{
			PushModelPollObject(Objectindex);
		});
}

void FObjectPoller::ForcePollObject(FInternalNetRefIndex ObjectIndex)
{
	// 拿到NetObject的同步数据
	FNetRefHandleManager::FReplicatedObjectData& ObjectData =
		LocalNetRefHandleManager.GetReplicatedObjectDataNoCheck(ObjectIndex);
	// 从同步数据中拿到InstanceProtocol，判断是否需要Poll
	if (EnumHasAnyFlags(ObjectData.InstanceProtocol->InstanceTraits,
		 EReplicationInstanceProtocolTraits::NeedsPoll))
	{
		// 已经标记为脏了
		const bool bWasAlreadyDirty = DirtyObjectsThisFrame.IsBitSet(ObjectIndex);
		/*
		1 遍历InstanceProtocol管理的所有Fragment，然后遍历每个Fragment里ReplicatedState中记录的属性，每个属性拿上一次的值和这次的值比较，把是否有属性改变的结果返回。FPropertyReplicationState::PollPropertyValue这个就是核心属性比较方法（Index是属性索引，SrcValue是当前值，DstValue上一次的值）。还会标记ChangeMask，就是通过位数组记录哪个属性改变了。
		2 拷贝。拷贝当前值，用于下次比较改变。
		*/
		const bool bPollFoundDirty = FReplicationInstanceOperations::
			PollAndCopyPropertyData(ObjectData.InstanceProtocol, PollOptions);
		// 已经标记为脏或者是属性改变了，就添加需要量化的标志
		if (bWasAlreadyDirty || bPollFoundDirty)
		{
			DirtyObjectsToQuantize.SetBit(ObjectIndex);
			DirtyObjectsThisFrame.SetBit(ObjectIndex);
		}
	}
}
```
1 对指定 NetObject 执行强制 PollAndCopy。遍历所有需要 Poll 的 Fragment，比较 UObject 当前属性值与 ReplicationState 缓存值，标记发生变化的属性并拷贝最新属性值。
