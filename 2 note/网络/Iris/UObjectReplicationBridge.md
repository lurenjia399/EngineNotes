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
