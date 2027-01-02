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
		Impl->UpdateObjectScopes();

		// Propagate dirty changes to all connections
		Impl->PropagateDirtyChanges();
	}
}
```

# 和传统同步方式的不同
1 以数据驱动。如果我们要同步100个对象到4个连接。按照传统的同步方式，首先遍历4个连接，然后每个连接遍历着100个对象，通过对象指针取出对象的连接属性，比如相关性，优先级，同步间隔，休眠等属性，判断这一帧是否需要同步，然后才会创建ActorChannel，序列化同步属性。按照Iris系统的方式，会首先处理这100个对象，把对象的属性都收集起来，比如同步间隔，100个对象的同步间隔都放在一个大数组中，在处理间隔大数组的时候就一次性处理完所有对象的。
2 SIMD寄存器并行处理。比如在同步间隔的大数组中，就可以通过SIMD寄存器并行处理，一次处理多个对象的同步间隔，详情可看[[FObjectPollFrequencyLimiter]]的实现。
3 位数组批量处理对象。在不同的位数组中，每一位表示对象的某个状态，通过对位数组的与或非操作，就能批量计算出对象状态。可看[[对象范围（ObjectScope）]]。
4 复制状态独立管理，跨 Connection 共享计算结果。每帧在经过各种过滤条件后，会获取需要Poll的对象集合，Poll就是属性比较找出对象需要同步下去的属性，然后量化，把量化结果交给不同的连接，每个连接在根据自己的同步条件对量化结果进行处理，处理完后序列化到数据里面，同步下去。