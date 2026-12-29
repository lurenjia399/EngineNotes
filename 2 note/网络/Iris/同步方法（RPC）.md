# 服务器收集RPC
```cpp
bool UReplicationSystem::SendRPC(
	uint32 ConnectionId, // 向哪个连接发送RPC
	const UObject* RootObject, // 执行RPC方法的Actor是哪个
	const UObject* SubObject, // 执行的RPC方法的是SubObject
	const UFunction* Function, // RPC方法
	const void* Parameters) // 执行方法传的参数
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
1 开启了Iris之后，在UNetDriver::ProcessRemoteFunction方法中会执行SendRPC方法，方法中就是会把RPC的一些信息收集到NetBlobManager里面，等Iris系统tick的时候统一处理。
2 下面看下SendUnicastRPC
```cpp
bool FNetBlobManager::SendUnicastRPC(
	uint32 ConnectionId, 
	const FSendRPCContext& Context, 
	const void* Parameters, 
	UE::Net::ENetObjectAttachmentSendPolicyFlags SendFlags)
{
	AttachmentSendQueue.Enqueue(
		ConnectionId, // 向哪个连接发送RPC
		OwnerInfo.RootObjectIndex, // 执行RPC方法的Actor的Iris索引
		OwnerInfo.SubObjectIndex, // 执行RPC方法的SubObject的Iris索引
		reinterpret_cast<const TRefCountPtr<FNetObjectAttachment>&>(RPC), 
		SendFlags);
	return true;
}
```
1 SendUnicastRPC就是会重新组织信息，把信息放到AttachmentSendQueue队列中。

# 服务器Tick处理Attachment
```cpp
void FNetBlobManager::ProcessNetObjectAttachmentSendQueue(EProcessMode ProcessMode)
{
	/*
	1 赋值AttachmentsToObjectsGoingOutOfScope和AttachmentsToObjectsInScope两个位数组
	2 AttachmentsToObjectsGoingOutOfScope。每个Bit位表示当前帧RPC的对象不能同步了。
	3 AttachmentsToObjectsInScope。每个Bit位表示RPC对象可同步
	*/
	AttachmentSendQueue.PrepareProcessQueue(Connections, NetRefHandleManager);
	/*
	1 
	*/
	AttachmentSendQueue.ProcessQueue(ProcessMode);
}
```