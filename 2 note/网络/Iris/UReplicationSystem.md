# NetUpdate
```cpp
void UReplicationSystem::NetUpdate(float DeltaSeconds)
{
	FReplicationSystemInternal& InternalSys = Impl->ReplicationSystemInternal;
	// 增加系统的运行时长
	ElapsedTime += DeltaSeconds;
	// 改变这次网络复制的阶段
	Impl->CurrentSendPass = EReplicationSystemSendPass::TickFlush;
	// 
	const FNetBitArrayView& ReplicatingConnections = MakeNetBitArrayView(
		Impl->ReplicationSystemInternal.GetConnections().GetValidConnections());
}
```