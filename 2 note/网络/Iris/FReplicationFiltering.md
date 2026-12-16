```cpp
class FReplicationFiltering
{
	// 总共需要多少个uint32来表示所有连接。每一位就是一个连接。
	uint32 PerObjectInfoStorageCountForConnections = 0;
	// 每一个对象需要多少个uint32来表示所有连接。每个连接中的对象都可能不一样，所以需要表示所有连接。
	uint32 PerObjectInfoStorageCountPerItem = 0;
	// 过滤状态池。所有对象的过滤状态就会存在这里。其中一位代表某个对象在某个连接上的过滤状态
	TArray<uint32> PerObjectInfoStorage;
};
```