
# TickFlush
```cpp
void UNetDriver::TickFlush(float DeltaSeconds)
{
	// 是服务器的NetDriver && 有客户端连接 && 没有关闭复制Actor功能
	if (IsServer() && ClientConnections.Num() > 0 && !bSkipServerReplicateActors)
	{
		/*
		1 MapChangedGroupIds是一个Map，key是Actor，value是GroupID。在服务器上ActorA的GroupID是1，意思就是ActorA在房间1中。MapChangedGroupIds的添加由
AActor::SetGroupId方法来触发，也就是设置Actor在哪个房间中。
		2 RefreshChannelRelevantTime方法有两个作用，第一个是改变ActorA的相关性时间，第二个是关掉和Actor组不同的ActorChannel
		3 第一个相关性时间改变为GetElapsedTime() - RelevantTimeout，能立刻触发相关性判断，判断为不相关，不相关就不会同步给其他玩家，其他玩家就看不到了。也就是与当前房间1相连的所有客户端都看不到ActorA了。
		4 第二个如果ActorA是playercontroller，就关掉playercontroller所在的clientConnection上组不同的ActorChannel，意思就是ActorA的客户端看不到房间1里的Actor了。意思就是在房间1中所有与ActorA组不同的Actor，都会删掉ActorChannel。
		*/
		for (auto It = MapChangedGroupIds.CreateIterator(); It; ++It)
		{
			if (It.Key().IsValid())
			{
				RefreshChannelRelevantTime(It.Key().Get(), 
					GetElapsedTime() - RelevantTimeout);
			}
		}
		MapChangedGroupIds.Empty();
		
		// 如果使用了Iris系统就执行Iris系统的复制流程，如果没有就走传统的复制流程
#if UE_WITH_IRIS	
		if (ReplicationSystem)
		{
			// 更新服务器上ClientConnection的ViewTarget，并存入ReplicationSystem中
			UpdateIrisReplicationViews();
			// 把移动确认或者位置修正发送回主客户端，在移动同步中，客户端会把移动包发送到服务器，服务器会进行验证，这里就是把验证结果发回客户端
			SendClientMoveAdjustments();
			
			// 执行网络复制。UpdateIrisReplicationViews和SendClientMoveAdjustments方法在传统网络复制流程中，都会在ServerReplicateActors方法里执行，开启了Iris后就提出来了。
			ReplicationSystem->NetUpdate(DeltaSeconds);
		}
		else
#endif
		{
			ServerReplicateActors(DeltaSeconds);
		}
	}
	
	// 在客户端并且由服务器的连接，执行NetUpdate
#if UE_WITH_IRIS
	else if (!IsServer() && ServerConnection != nullptr)
	{
		if (ReplicationSystem)
		{
			UpdateIrisReplicationViews();
			ReplicationSystem->NetUpdate(DeltaSeconds);
		}
	}
#endif
	
	ProcessQueuedBunchesCurrentFrameMilliseconds = 0.0f;
	if( ServerConnection )
	{
		// Queue client voice packets in the server's voice channel
		ProcessLocalClientPackets();
		ServerConnection->Tick(DeltaSeconds);
	}
	else
	{
		// Queue up any voice packets the server has locally
		ProcessLocalServerPackets();
	}
	
	for (UNetConnection* Connection : ClientConnections)
	{
		Connection->Tick(DeltaSeconds);
	}
	if (ConnectionlessHandler.IsValid())
	{
		ConnectionlessHandler->Tick(DeltaSeconds);

		FlushHandler();
	}

	if (CVarNetDebugDraw.GetValueOnAnyThread() > 0)
	{
		DrawNetDriverDebug();
	}

	if (!IsUsingIrisReplication())
	{
		UpdateUnmappedObjects();

		CleanupStaleDormantReplicators();
	}

	UpdateNetworkStats();

	// Send the current values of metrics to all of the metrics listeners.
	GetMetrics()->ProcessListeners();

	// Update the lag state
	UpdateNetworkLagState();
}
```