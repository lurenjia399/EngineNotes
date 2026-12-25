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
	// 全局ObjectScope。每个Bit对应一个对象是否可以参与同步，就是Replicate是否设置为true。
	FNetBitArray GlobalScopableInternalIndices;
	// 可同步的对象池，池中存储的对象指针
	TNetChunkedArray<TObjectPtr<UObject>> ReplicatedInstances;
	// 全局同步对象的数据池。池中存储的是对象同步数据
	TNetChunkedArray<FReplicatedObjectData> ReplicatedObjectData;
	// 全局的支持网络同步的SubObject。每个Bit对应一个SubObject，1是同步，0是不同步。
	FNetBitArray SubObjectInternalIndices;
	// 需要Poll的对象。每个Bit对应一个对象，1是需要Poll，0是不需要Poll。
	FNetBitArray PolledObjectsInternalIndices;
	// 对象的相关性。每个Bit对应一个对象，1是对象需要同步给某个连接所以是相关的
	FNetBitArray RelevantObjectsInternalIndices;
	// 表示哪些对象需要执行PreUpdata。每个Bit对应一个对象，1是需要执行PreUpdate
	FNetBitArray ObjectsWithPreUpdate;
	
	
	
	// 对象的休眠行。每个Bit对象一个对象，1是休眠，0是不休眠
	FNetBitArray WantToBeDormantInternalIndices;
	// 想结束休眠的对象。每个Bit是一个对象，1是结束休眠需要立即Poll。通过NetFlushDormancy方法来设置为1
	FNetBitArray DormantObjectsPendingFlushNet;
}
```