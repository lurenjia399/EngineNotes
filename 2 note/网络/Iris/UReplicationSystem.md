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
		// 更新对象的过滤状态。哪些对象对哪些连接相关
		Impl->UpdateFiltering();
		/*
		1 筛选本帧需要 Poll 的对象
		2 执行 Actor 的 PreReplication
		3 比较属性
		4 拷贝属性
		5 标记脏数据
		*/
		Impl->CallPreSendUpdate(DeltaSeconds);
		// 把Poll过程中标记为脏的对象也加到AccumulatedDirtyNetObjects中
		Impl->UpdateDirtyListPostPoll();
		// 更新条件变化。哪些对象的复制条件发生了变化，需要重新检查
		Impl->UpdateConditionals();
		// 量化的操作，改变数据的组织方式
		Impl->QuantizeDirtyStateData();
		// 对RPC的处理。RPC是作为ObjectAttachment存在
		Impl->ProcessNetObjectAttachmentSendQueue(
			FNetBlobManager::EProcessMode::ProcessObjectsGoingOutOfScope);
	}
}
```