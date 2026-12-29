# 服务器收集RPC
```cpp
bool UReplicationSystem::SendRPC(
	uint32 ConnectionId, 
	const UObject* RootObject, 
	const UObject* SubObject, 
	const UFunction* Function, 
	const void* Parameters)
{
	FNetBlobManager::FSendRPCContext RPCContext = { 
		.RootObject = RootObject, 
		.SubObject = SubObject, 
		.Function = Function };
	FNetBlobManager& NetBlobManager = 
		Impl->ReplicationSystemInternal.GetNetBlobManager();
	
	return NetBlobManager.SendUnicastRPC(ConnectionId, RPCContext, Parameters);
}
```
1 