```cpp
class FReplicationFiltering
{
	// 每一位表示连接是否有效
	FNetBitArray ValidConnections;
	
	// 每一个对象需要多少个uint32来表示所有连接的过滤信息。对象在不同连接中的状态可能不一致，所以需要表示所有连接。
	uint32 PerObjectInfoStorageCountForConnections = 0;
	// 每个对象的完整过滤信息在PerObjectInfoStorage中实际占用多少个uint32。一般来说和PerObjectInfoStorageCountForConnections相等就行，但ue实现多3个，不知道为啥。
	uint32 PerObjectInfoStorageCountPerItem = 0;
	// 过滤状态池。所有对象的过滤状态就会存在这里。其中一位代表某个对象在某个连接上的过滤状态
	TArray<uint32> PerObjectInfoStorage;
	

	
	TArray<FPerGroupInfo> GroupInfos;

	FNetBitArray ExclusionFilterGroups;

	FNetBitArray InclusionFilterGroups;
};
```