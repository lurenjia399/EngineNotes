```cpp
class FNetRefHandleManager
{
	/*
	// 当前帧支持的对象和上一帧支持的对象，对比差异就能知道哪些对象是新增需要同步的，哪些是不需要同步了。这里是全局的也就是没有经过任何过滤的。
	struct FScopeFrameData
	{
		// 当前帧全局的支持网络同步的对象。1是支持，0是不支持
		FNetBitArray CurrentFrameScopableInternalIndices;
		// 上一帧全局支持网络同步的对象。1是支持，0是不支持。
		FNetBitArray PrevFrameScopableInternalIndices;
	};
	*/
	FScopeFrameData ScopeFrameData;
}
```