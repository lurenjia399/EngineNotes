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
		// 更新这一帧的脏对象和累计脏对象
		Impl->UpdateDirtyObjectList();
		// 更新这一帧脏对象和频繁更新对象的位置信息，包括Location，CullDistance
		Impl->UpdateWorldLocations();
		// 更新对象的过滤状态，就是对象是否要同步到哪些连接上
		Impl->UpdateFiltering();
		/*
		1 构建Poll列表。考虑脏对象，对象相关性，对象休眠，Subobject，把通过的放在Poll列表中。
		2 找到需要执行PreUpdate的对象，执行对象的CallPreReplication方法
		3 然后遍历Poll列表的对象，执行PollAndCopy方法
		*/
		Impl->CallPreSendUpdate(DeltaSeconds);
		
	}
}
```