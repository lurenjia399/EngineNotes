```cpp
class FReplicationFiltering
{
	// 每一位表示连接是否有效
	FNetBitArray ValidConnections;
	
	// key是Object的索引，
	/*
	1 key是Object的索引。可以看作是有一个巨大的池子，把所有支持网络同步的对象都添加到池子中，每个对象的位置就是这个索引。这个池子就是CurrentFrameScopableInternalIndices。
	2 value是过滤状态的索引。过滤状态池子就是PerObjectInfoStorage，
	*/
	TArray<PerObjectInfoIndexType> ObjectIndexToPerObjectInfoIndex;
	// 每一个对象需要多少个uint32来表示所有连接的过滤信息。对象在不同连接中的状态可能不一致，所以需要表示所有连接。如果是100个连接，那么这个值就是100/32 = 4。
	uint32 PerObjectInfoStorageCountForConnections = 0;
	// 每个对象的完整过滤信息在PerObjectInfoStorage中实际占用多少个uint32。就是一个槽位需要多少个uint32。如果是100个连接，那么这个值也是4。
	uint32 PerObjectInfoStorageCountPerItem = 0;
	/*
	1 过滤状态池，所有的过滤状态都会存在里面。由槽位组成，每一个槽位对应一个对象。每一个槽位里记录了完整的过滤信息。
	2 不同Actor的过滤状态。每一位表示某个Actor在某个连接上是否要过滤。
	3 不同Group的过滤状态。就是相当于房间对于不同连接的过滤状态。每一位表示某个房间在某个连接上是否要过滤。
	4 不同SubObject的过滤状态。每一位表示某个SubObject在某个连接上是否要过滤。
	*/
	TArray<uint32> PerObjectInfoStorage;
	// 过滤状态池中，哪些过滤状态被使用
	TArray<uint32> UsedPerObjectInfoStorage;
	// 哪些对象有过滤状态。每一位对应一个对象，1表示此对象有过滤状态
	FNetBitArray ObjectsWithPerObjectInfo;
	
	
	// 组信息。每个元素中会记录使用的过滤状态索引，拿到这个索引就能从PerObjectInfoStorage中取出过滤状态
	TArray<FPerGroupInfo> GroupInfos;
	// 排除过滤组。数组索引就是GroupInfos的索引。0表示需要排除的，1表示不需要排除的
	FNetBitArray ExclusionFilterGroups;
	// 包含过滤组。数组索引就是GroupInfos的索引。0表示不包含的，1表示包含的
	FNetBitArray InclusionFilterGroups;
	
	
	// 所有支持网络同步的对象，能够划分成多少个Word。就是数量/32，每一个word是32位。
	uint32 WordCountForObjectBitArrays = 0;
	
	FNetBitArray ObjectsWithDirtyConnectionFilter;
	FNetBitArray ObjectsWithDirtyOwner;
};
```