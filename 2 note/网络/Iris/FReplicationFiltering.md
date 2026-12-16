```cpp
class FReplicationFiltering
{
	// 总共需要多少个uint32来表示所有连接的过滤状态。每一位就是一个连接的过滤状态
	uint32 PerObjectInfoStorageCountForConnections = 0;
	// 每一个Item需要多少个uint32来表示
	uint32 PerObjectInfoStorageCountPerItem = 0;
	// ObjectInfo的状态池。其中数组的每一位就是每一个Object的状态
	TArray<uint32> PerObjectInfoStorage;
};
```