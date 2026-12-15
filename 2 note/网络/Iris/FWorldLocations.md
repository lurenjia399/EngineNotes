```cpp
class FWorldLocations
{
	// 位数组。表示哪些NetObject支持缓存世界位置
	FNetBitArray ValidInfoIndexes;
	// 位数组。表示哪些NetObject的位置信息改变了，Location或者CullDistance改变都算
	FNetBitArray ObjectsWithDirtyInfo;
	// 位数组。表示哪些NetObject需要频繁更新位置，在更新位置的时候脏对象和频繁对象都需要更新
	FNetBitArray ObjectsRequiringFrequentWorldLocationUpdate;
	FNetBitArray ReservedStorageSlot;
	
	// 数组下标是NetObject在Iris中的索引。数组元素是StoredObjectInfo数组的下标。
	TArray<int32> StorageIndexes;
	// 数组元素NetObject对象的位置信息，包括Location，CullDistance
	TNetChunkedArray<FObjectInfo, StorageElementsPerChunk> StoredObjectInfo;

	const UE::Net::Private::FNetRefHandleManager* NetRefHandleManager = nullptr;
}
```
1 这个结构就是用来缓存NetObject对象的位置信息，包括Location和CullDistance。