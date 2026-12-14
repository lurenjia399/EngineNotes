
# TickFlush
```cpp
void UNetDriver::TickFlush(float DeltaSeconds)
{
	// 是服务器的NetDriver && 有客户端连接 && 没有关闭复制Actor功能
	if (IsServer() && ClientConnections.Num() > 0 && !bSkipServerReplicateActors)
	{
		// 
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