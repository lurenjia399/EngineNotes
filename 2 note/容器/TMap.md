```cpp
class TMapBase
{
	typedef TSet<ElementType, KeyFuncs, SetAllocator> ElementSetType;
	// TMap中只有这一个成员变量，是TSet类型
	ElementSetType Pairs;
};

class TSet
{
	using ElementArrayType = TSparseArray<SetElementType, typename Allocator::SparseArrayAllocator>;
	ElementArrayType Elements;//TSet中的元素，是稀疏数组

	using HashType = typename Allocator::HashAllocator::template ForElementType<FSetElementId>;
	mutable HashType Hash;//TSet中Hash存储区，内存连续
	
	mutable int32	 HashSize;// 数量吧
};

class TSparseArray//稀疏数组和数组的区别就是元素可以不连续
{
	typedef TArray<FElementOrFreeListLink,typename Allocator::ElementAllocator> DataType;
	DataType Data;//稀疏数组中的数据，TArray

	typedef TBitArray<typename Allocator::BitArrayAllocator> AllocationBitArrayType;
	AllocationBitArrayType AllocationFlags;// TArray中是否有元素，

	int32 FirstFreeIndex;// 空闲的元素索引

	int32 NumFreeIndices;// 空闲的元素数量
};
```
1 tmap内部只有一个成员变量tset，tset的实现是通过hash表的形式现实的，有一个hash存储区和数据存储区，两者内存都是连续的，hash存储区存储hash值对应的数据存储区索引，而数据存储区是稀疏数组。
2 稀疏数组是内存连续的，但是不是每个元素都是有值的，这也是和tarray的区别。稀疏数组中的数据也是tarray存放的，还需要有一个数组来标记元素是否有值。

# TArray
为性能表现最优化TArray的使用，TInlineAllocator和TFixedAllocator作用
https://www.unrealengine.com/zh-CN/blog/optimizing-tarray-usage-for-performance

# tmap扩容崩溃
1 定义了一个FGCObject对象A，玩法Actor中用TMap存储了多个对象A。在玩法的过程中会从TMap中remove对象A，在对象A析构的时候触发断言。断言的堆栈在UGCObjectReferencer::RemoveObject这个方法的check(NumRemoved == 1);地方。
原因：是TMap扩容了，旧元素在地址 A 构造时，`FGCObject` 把 A 登记进 GC 表。扩容后，元素的字节到了地址 B，GC 表里的登记仍然是 A。等元素在 B 析构时，它用 B 去注销，于是触发了断言。
解决：去掉继承FGCObject，直接用UPROPERTY标记纳入到GC流程中。或者是TMap中存储智能指针UniquePtr，USharedPtr，这样扩容移动的是智能指针的地址，没动FGCObject对象的地址，在析构时，就不会触发断言。