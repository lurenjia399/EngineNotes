```cpp
class FObjectPollFrequencyLimiter
{
	uint32 MaxInternalHandle = 0;
	uint32 FrameIndex = 0;
	uint8 FrameIndexOffsets[256] = {};
	
	/*
	1 这两个数组就相当于两个数据池，每一个NetObject都有一个uint8与之对应
	*/
	TArray<uint8> FramesBetweenUpdates;
	TArray<uint8> FrameCounters;
};

```