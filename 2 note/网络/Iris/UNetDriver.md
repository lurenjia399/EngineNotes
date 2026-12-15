# CreateReplicationSystem
```cpp
void UNetDriver::CreateReplicationSystem(bool bInitAsClient)
{
	const bool bBridgeClassExists = InitReplicationBridgeClass();
	UEngineReplicationBridge*ReplicationBridge=NewObject<UEngineReplicationBridge>(
		GetTransientPackage(), ReplicationBridgeClass);
	if (ReplicationBridge)
	{
		ReplicationBridge->SetNetDriver(this);
		SetReplicationSystem(
			UE::Net::FReplicationSystemFactory::CreateReplicationSystem(Params));
	}
}
```
1 在NetDriver的InitBase方法中，会创建Iris系统相关的对象，比如UEngineReplicationBridge和UReplicationSystem。

# UpdateIrisReplicationViews
```cpp
void UNetDriver::UpdateIrisReplicationViews() const
{
	// 在服务器
	if (IsServer())
	{
		// 遍历所有的客户端连接
		for (UNetConnection* ClientConnection : ClientConnections)
		{
			AllConnections.Add(ClientConnection);
			for (UNetConnection* Children : ClientConnection->Children)
			{
				AllConnections.Add(Children);
			}
			// 更新连接上的ViewTarget，并创建新的FReplicationView
			FillIrisReplicationViews(AllConnections, ReplicationView);
			// 把FReplicationView存放到ReplicationSystem系统中
			ReplicationSystem->SetReplicationView(
				ClientConnection->GetConnectionHandle().GetParentConnectionId(),
				 ReplicationView);
			// 清掉临时变量
			ReplicationView.Views.Reset();
			AllConnections.Reset();
		}
	}
	// 在客户端
	else
	{
		// 遍历所有的服务器连接
		AllConnections.Add(ServerConnection);
		for (UNetConnection* Children : ServerConnection->Children)
		{
			AllConnections.Add(Children);
		}
		// 这里不用更新连接上的ViewTarget，只用创建新FReplicationView
		FillIrisReplicationViews(AllConnections, ReplicationView);
		// 把FReplicationVeiw存放到ReplicationSystem系统中
		ReplicationSystem->SetReplicationView(
			ServerConnection->GetConnectionHandle().GetParentConnectionId(),
			ReplicationView);
	}
}
```
1 如果是服务器执行，需要更新ClientConnections数组中所有连接的的ViewTarget，因为Iris系统开启后不走传统的属性同步，就在这里更新。然后根据ViewTarget