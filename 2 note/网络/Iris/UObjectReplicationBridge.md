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
	
}
```
