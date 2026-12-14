
# TickFlush
```cpp
void UNetDriver::TickFlush(float DeltaSeconds)
{
	// 是服务器的NetDriver && 有客户端连接 && 没有关闭复制Actor功能
	if (IsServer() && ClientConnections.Num() > 0 && !bSkipServerReplicateActors)
	{
		/*
		1 MapChangedGroupIds是一个Map，key是Actor，value是GroupID。在服务器上ActorA的GroupID是1，可能意思就是ActorA在房间1中。MapChangedGroupIds的添加由
AActor::SetGroupId方法来触发，也就是想把Actor从房间1切换到房间2。
		2 RefreshChannelRelevantTime方法有两个作用，第一个是改变Actor的相关性时间，第二个是关掉和Actor组不同的ActorChannel
		3 第一个相关性时间改变为GetElapsedTime() - RelevantTimeout，能立刻触发相关性判断，判断为不相关，不相关就不会同步给其他玩家，其他玩家就看不到了。也就是房间1的玩家看不到Actor了。
		4 第二个关掉组不同的ActorChannel，如果切换房间的是playercontroller，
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
		
		if (ReplicationSystem)
		{
			UpdateIrisReplicationViews();
			SendClientMoveAdjustments();
			ReplicationSystem->NetUpdate(DeltaSeconds);
		}
		else
		{
			ServerReplicateActors(DeltaSeconds);
		}
	}
	else if (!IsServer() && ServerConnection != nullptr)
	{
		if (ReplicationSystem)
		{
			UpdateIrisReplicationViews();
			ReplicationSystem->NetUpdate(DeltaSeconds);
		}
	}
	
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