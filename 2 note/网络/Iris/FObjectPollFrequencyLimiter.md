```cpp
class FObjectPollFrequencyLimiter
{
	uint32 MaxInternalHandle = 0;
	uint32 FrameIndex = 0;
	uint8 FrameIndexOffsets[256] = {};
	
	/*
	1 这两个数组就相当于两个数据池，每一个NetObject都有一个uint8与之对应。
	2 FramesBetweenUpdates中的每一个元素表示对象的同步间隔，也就是每次Poll之后还需要跳过多少Frame才能再次Poll。
	3 FrameCounters中每个元素表示对象的实际同步间隔，也就是还需要多少帧对象就能Poll了。
	*/
	TArray<uint8> FramesBetweenUpdates;
	TArray<uint8> FrameCounters;
};

```