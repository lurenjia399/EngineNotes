# NetUpdate
```cpp
void UReplicationSystem::NetUpdate(float DeltaSeconds)
{
	FReplicationSystemInternal& InternalSys = Impl->ReplicationSystemInternal;
	// 增加系统的运行时长
	ElapsedTime += DeltaSeconds;
	// 改变这次网络复制的阶段
	Impl->CurrentSendPass = EReplicationSystemSendPass::TickFlush;
	// 收集所有有效的连接。ReplicatingConnections是ArrayView
	const FNetBitArrayView& ReplicatingConnections = MakeNetBitArrayView(
		Impl->ReplicationSystemInternal.GetConnections().GetValidConnections());
	// 
	if (bAllowObjectReplication)
	{
		
	}
}
```