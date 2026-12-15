```cpp
class FWorldLocations
{
	// 位数组。表示哪些NetObject支持缓存世界位置
	FNetBitArray ValidInfoIndexes;
	
	FNetBitArray ObjectsWithDirtyInfo;
	FNetBitArray ObjectsRequiringFrequentWorldLocationUpdate;
	FNetBitArray ReservedStorageSlot;
	
	// 数组下标是NetObject在Iris中的索引。数组元素是StoredObjectInfo数组的下标。
	TArray<int32> StorageIndexes;
	// 数组元素NetObject对象的位置信息，包括Location，CullDistance
	TNetChunkedArray<FObjectInfo, StorageElementsPerChunk> StoredObjectInfo;

	const UE::Net::Private::FNetRefHandleManager* NetRefHandleManager = nullptr;
}
```