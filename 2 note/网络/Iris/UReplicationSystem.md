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
	// 在服务器下bAllowObjectReplication这个变量为true
	if (bAllowObjectReplication)
	{
		// 开始网络复制的操作，这里做些限制复制期间不支持的操作
		Impl->StartPreSendUpdate();
		// 更新脏对象和累计脏对象的位数组
		Impl->UpdateDirtyObjectList();
		// 更新脏对象和频繁更新对象的位置信息，包括Location，CullDistance
		Impl->UpdateWorldLocations();
	}
}
```