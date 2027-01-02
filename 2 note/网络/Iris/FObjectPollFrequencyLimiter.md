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

```cpp
void FObjectPollFrequencyLimiter::Update(
	const FNetBitArrayView& RelevantObjects, // 当前帧相关的NetObject
	const FNetBitArrayView& DirtyObjects, // 当前帧标记为脏的NetObject
	FNetBitArrayView& OutObjectsToPoll)
{
	++FrameIndex;
	// 比较两个128位全零的寄数器。相等就为1，不相等就为0。所以AllBitsSet是一个128位全1的寄数器。
	const VectorRegisterInt AllBitsSet = 
		_mm_cmpeq_epi32(_mm_setzero_si128(), _mm_setzero_si128());
	// 创建一个128位全0的寄数器
	const VectorRegisterInt Zero = _mm_setzero_si128();
	// 创建一个128位全1的寄数器
	const VectorRegisterInt One = _mm_set1_epi8(char(1));
	
	/*
	1 每遍历一次，就处理32个对象
	*/
	for (uint32 ObjectIndex = 0, ObjectEndIndex = MaxInternalHandle;
			ObjectIndex <= ObjectEndIndex;
			ObjectIndex += WordBitCount,
			CountersData += WordBitCount, 
			FramesBetweenUpdatesData += WordBitCount, 
			++RelevantObjectsData, 
			++DirtyObjectsData, 
			++ObjectsToPollData)
	{
		// 如果32个对象都是不相关的，就continue跳过
		const WordType ObjectsInScopeWord = *RelevantObjectsData;
		if (!ObjectsInScopeWord)
		{
			continue;
		}
		
		/*
		1 Values0是创建出16个对象的数据，就是[0,16)对象的实际同步间隔
		2 Values1是创建出16个对象的数据，就是[16,32)号对象的实际同步间隔
		*/
		VectorRegisterInt Values0 = _mm_loadu_si128(
			reinterpret_cast<const __m128i*>(CountersData + 0U));
		VectorRegisterInt Values1 = _mm_loadu_si128(
			reinterpret_cast<const __m128i*>(CountersData + 16U));
		/*
		1 FramesBetweenUpdates0是创建出16个对象的数据，就是[0,16)对象的同步间隔
		2 FramesBetweenUpdates1是创建出16个对象的数据，就是[16,32)号对象的同步间隔
		*/
		const VectorRegisterInt FramesBetweenUpdates0 = _mm_loadu_si128(reinterpret_cast<const __m128i*>(FramesBetweenUpdatesData + 0U));
		const VectorRegisterInt FramesBetweenUpdates1 = _mm_loadu_si128(reinterpret_cast<const __m128i*>(FramesBetweenUpdatesData + 16U));
		/*
		1 Values0总共是128位，每8位减1，表示16个对象的实际同步间隔减一。
		2 Values0总共是128位，每8位和255比较，相等的为255，不相等的为0。因为0减1等于255，所以255就意味着这次要进行Poll了。
		3 MaskToUpdate0中等于255的选FramesBetweenUpdates0，不等于255的选Values0。意思就是当前需要Poll的对象更新同步间隔，不需要Poll的对象更新实际同步间隔。
		*/
		Values0 = _mm_sub_epi8(Values0, One);
		const VectorRegisterInt MaskToUpdate0 = 
			_mm_cmpeq_epi8(Values0, AllBitsSet);
		Values0 = VectorIntSelect(MaskToUpdate0, FramesBetweenUpdates0, Values0);
		// Values1就是处理[16,32)号对象，和Values0处理方式一样
		Values1 = _mm_sub_epi8(Values1, One);
		const VectorRegisterInt MaskToUpdate1 = _mm_cmpeq_epi8(Values1, AllBitsSet);
		Values1 = VectorIntSelect(MaskToUpdate1, FramesBetweenUpdates1, Values1);
		// MaskToUpdate0总共是128位，按照每8位来执行movemask，把每8位的符号位提取出来。意思就是128位转换成16位，每一位表示每个对象是否需要Poll。但是ObjectsToPoll0是32位的，其中有16位是0。
		const uint32 ObjectsToPoll0 = _mm_movemask_epi8(MaskToUpdate0);
		const uint32 ObjectsToPoll1 = _mm_movemask_epi8(MaskToUpdate1);
		// 更新[0,16)对象的实际同步间隔
		_mm_storeu_si128(
			reinterpret_cast<__m128i*>(CountersData + 0U), Values0);
		// 更新[16,32)对象的实际同步间隔
		_mm_storeu_si128(reinterpret_cast<__m128i*>(
			CountersData + 16U), Values1);
		// 合并[0,16)，[16,32)对象
		const WordType ObjectsToPoll = (ObjectsToPoll1 << 16U) | ObjectsToPoll0;
	}
}
```

```cpp
void FObjectPollFrequencyLimiter::SetPollFramePeriod(
	FInternalNetRefIndex InternalIndex, // NetObject的索引
	uint8 PollFramePeriod) // 同步的间隔，就是对象间隔多少Frame可以下一次Poll
{
	// 更新最大的索引
	MaxInternalHandle = FPlatformMath::Max(MaxInternalHandle, InternalIndex);

	// 缓存对象的同步间隔
	FramesBetweenUpdates[InternalIndex] = PollFramePeriod;
	// 
	const uint8 FrameOffset = --FrameIndexOffsets[PollFramePeriod];
	FrameCounters[InternalIndex] = static_cast<uint8>(uint32(~(FrameIndex + FrameOffset)) % uint32(PollFramePeriod + 1U));
}
```