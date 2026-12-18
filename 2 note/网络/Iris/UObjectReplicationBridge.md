# StartReplicatingActor
```cpp
UE::Net::FNetRefHandle UEngineReplicationBridge::StartReplicatingActor(
	AActor* Actor, // 需要收集信息的Actor
	const FActorReplicationParams& ActorParams ) // 默认的参数
{
	FNetRefHandle ActorRefHandle = StartReplicatingRootObject(
		Actor, RootObjectParams, ActorFactoryId);
}
```

# StartReplicatingRootObject
```cpp
UE::Net::FNetRefHandle UObjectReplicationBridge::StartReplicatingRootObject(
	UObject* Instance, 
	const FRootObjectReplicationParams& Params, 
	UE::Net::FNetObjectFactoryId NetFactoryId)
{
	FNetRefHandle RefHandle = StartReplicatingNetObject(
		Instance, Traits, NetFactoryId);
}
```