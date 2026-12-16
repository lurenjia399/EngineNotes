```cpp
class FReplicationFiltering
{
	// 所有的连接总共需要多少个uint32。
	uint32 PerObjectInfoStorageCountForConnections = 0;
	uint32 PerObjectInfoStorageCountPerItem = 0;
	// 
	TArray<uint32> PerObjectInfoStorage;
};
```