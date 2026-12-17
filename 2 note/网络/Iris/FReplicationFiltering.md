```cpp
class FReplicationFiltering
{
	// 表示连接是否有效。每个Bit对应一个连接，BitIndex表示连接索引，0表示无效，1表示有效
	FNetBitArray ValidConnections;

	/*
	1 key是Object的索引。可以看作是有一个巨大的池子，把所有支持网络同步的对象都添加到池子中，每个对象的位置就是这个索引。这个池子就是CurrentFrameScopableInternalIndices。
	2 value是Slot索引。有了Slot索引就能从PerObjectInfoStorage取出对应的Slot。
	*/
	TArray<PerObjectInfoIndexType> ObjectIndexToPerObjectInfoIndex;
	// 每一个对象需要多少个uint32来表示所有连接的过滤信息。对象在不同连接中的状态可能不一致，所以需要表示所有连接。如果是100个连接，那么这个值就是100/32 = 4。
	uint32 PerObjectInfoStorageCountForConnections = 0;
	// 每个对象的完整过滤信息在PerObjectInfoStorage中实际占用多少个uint32。就是一个槽位需要多少个uint32。如果是100个连接，那么这个值也是4。
	uint32 PerObjectInfoStorageCountPerItem = 0;
	/**
	 * 1. 连接过滤状态存储池，由多个 Slot 组成。
	 *    每个 Slot 存储一份 FPerObjectInfo，记录对应对象或组在所有连接上的过滤状态。
	 *    每个 Slot 占用 PerObjectInfoStorageCountPerItem 个 uint32。
	 *    每个 Bit 对应一个连接的过滤状态，1 表示不过滤，0 表示需要过滤。
	 * 2. Slot 可以对应一个 NetObject（例如 Actor）。
	 *    记录该对象是否允许复制给指定连接。
	 * 3. Slot 可以对应一个 Group（例如房间）。
	 *    ExclusionGroup：1 表示允许通过该组过滤，0 表示排除组内对象。
	 *    InclusionGroup：1 表示允许组内对象绕过动态过滤，0 表示不提供豁免。
	 * 4. Slot 可以对应一个 SubObject。
	 *    记录该子对象组对指定连接是否允许复制。
	 */
	TArray<uint32> PerObjectInfoStorage;
	// 使用记录。每个Bit对应一个Slot，1就是Slot被使用，0就是没被使用。
	TArray<uint32> UsedPerObjectInfoStorage;
	// 哪些对象有单独的过滤状态。每个Bit对应一个对象，1表示此对象有过滤状态，0表示没有。
	FNetBitArray ObjectsWithPerObjectInfo;
	
	
	// 所有的组信息，由多个组组成，每个组都会存储Slot索引。
	TArray<FPerGroupInfo> GroupInfos;
	// 排除过滤组。每一个Bit对应一个组，0表示需要组需要排除，1表示组不需要排除的
	FNetBitArray ExclusionFilterGroups;
	// 包含过滤组。每一个Bit对应一个组，0表示组不包含的，1表示组包含的
	FNetBitArray InclusionFilterGroups;
	
	
	// 所有支持网络同步的对象，能够划分成多少个Word。就是数量/32，每一个word是32位。
	uint32 WordCountForObjectBitArrays = 0;
	
	// 对象的连接过滤状态改变了。每个Bit对应一个对象，1表示改变，0表示没变。
	FNetBitArray ObjectsWithDirtyConnectionFilter;
	// 对象的OwnConnectin改变了。每个Bit对应一个对象，1表示改变，0表示没变。
	FNetBitArray ObjectsWithDirtyOwner;
	
	FNetBitArray DynamicFilterEnabledObjects;
	// 哪些对象需要动态过滤。每个Bit对应一个对象，1表示需要，0表示不需要。
	FNetBitArray ObjectsRequiringDynamicFilterUpdate;
	
	// 表示对象只同步给OwnConnection。每个Bit对应一个对象，1表示只同步自己，0表示全同步。类似于bOnlyRelevantToOwner 这个变量的作用。
	FNetBitArray ObjectsWithOwnerFilter;
	// 记录每个对象属于哪个连接。key是对象索引，value是连接索引
	TArray<uint16> ObjectIndexToOwningConnection;
};
```