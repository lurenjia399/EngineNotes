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
			// 
			ReplicationSystem->SetReplicationView(
				ClientConnection->GetConnectionHandle().GetParentConnectionId(),
				 ReplicationView);
			ReplicationView.Views.Reset();
			AllConnections.Reset();
		}
	}
}
```