```cpp
class FNetRefHandleManager
{
	/*
	// 当前帧支持的对象和上一帧支持的对象，对比差异就能知道哪些对象是新增需要同步的，哪些是不需要同步了。这里是全局的也就是没有经过任何过滤的。
	struct FScopeFrameData
	{
		// 当前帧全局的具有网络同步资格的对象。每个Bit对应一个对象，BitIndex就是对象的索引，1是同步，0是不同步。
		FNetBitArray CurrentFrameScopableInternalIndices;
		// 上一帧全局具有网络同步资格的对象。每个Bit对应一个对象，1是同步，0是不同步。
		FNetBitArray PrevFrameScopableInternalIndices;
	};
	*/
	FScopeFrameData ScopeFrameData;
	// 全局同步对象的数据池。key是对象索引，value是对象数据
	TNetChunkedArray<FReplicatedObjectData> ReplicatedObjectData;
	
	// 全局的支持网络同步的SubObject。每个Bit对应一个SubObject，1是同步，0是不同步。
	FNetBitArray SubObjectInternalIndices;
}
```