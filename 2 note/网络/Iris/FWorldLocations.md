```cpp
class FWorldLocations
{
	// 位数组。表示哪些NetObject支持缓存世界位置
	FNetBitArray ValidInfoIndexes;
	
	FNetBitArray ObjectsWithDirtyInfo;
	FNetBitArray ObjectsRequiringFrequentWorldLocationUpdate;

	TArray<int32> StorageIndexes;

	FNetBitArray ReservedStorageSlot;

	TNetChunkedArray<FObjectInfo, StorageElementsPerChunk> StoredObjectInfo;

	const UE::Net::Private::FNetRefHandleManager* NetRefHandleManager = nullptr;
}
```