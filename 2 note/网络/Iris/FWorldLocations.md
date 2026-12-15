```cpp
class FWorldLocations
{
	FNetBitArray ValidInfoIndexes;
	
	FNetBitArray ObjectsWithDirtyInfo;
	FNetBitArray ObjectsRequiringFrequentWorldLocationUpdate;

	TArray<int32> StorageIndexes;

	FNetBitArray ReservedStorageSlot;

	TNetChunkedArray<FObjectInfo, StorageElementsPerChunk> StoredObjectInfo;

	const UE::Net::Private::FNetRefHandleManager* NetRefHandleManager = nullptr;
}
```