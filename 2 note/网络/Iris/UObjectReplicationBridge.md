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
```

# PreSendUpdate
```cpp
void UObjectReplicationBridge::PreSendUpdate()
{
	/*
	1 构建需要Poll的列表
	*/
	FNetBitArrayView InitialPollListView(MakeNetBitArrayView(InitialPollList));
	BuildPollList(InitialPollListView);
}
```