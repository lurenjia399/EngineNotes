# 服务器收集RPC
```cpp
UNetDriver::ProcessRemoteFunction(
	class AActor* Actor, // 调用远端方法的Actor
	UFunction* Function, // 调用的远端方法
	void* Parameters,// 调用方法传的参数
	FOutParmRec* OutParms,
	FFrame* Stack,
	class UObject* SubObject)// 如果是Actor的SubObject的方法，这个才会有值
{
	// 只看Iris，其他的全省略了
#if UE_WITH_IRIS
	if (ReplicationSystem)
	{
		if (bIsServerMulticast)
		{
			if (ReplicationSystem->SendRPC(Actor, SubObject, Function, Parameters))
			{
				return;
			}
		}
		else
		{
			if (UNetConnection* Connection = Actor->GetNetConnection())
			{
				if (ReplicationSystem->SendRPC(Connection->GetConnectionHandle().GetParentConnectionId(), Actor, SubObject, Function, Parameters))
				{
					return;
				}
			}
		}

		// If we are using Iris replication, we should never fall back on normal replication path
		return;
	}
#endif // UE_WITH_IRIS
}
```