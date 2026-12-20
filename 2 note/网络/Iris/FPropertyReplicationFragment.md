```cpp
class FPropertyReplicationFragment : public FReplicationFragment
{
	// 服务器缓存的属性数据，也就是类似于ShadowBuff的数据，用于和Owner当前的数据进行比较，如果改变了才会标记changeMask
	TUniquePtr<FPropertyReplicationState> SrcReplicationState;

	// 客户端缓存的属性数据，类似于ShadowBuff的数据，用于和当前数据比较，然后执行onRep方法。只有onRep的属性才会在这个里面。
	TUniquePtr<FPropertyReplicationState> PrevReplicationState;

	// 创建Fragment时候赋值的Descriptor，描述属性的布局，类型等各种信息
	TRefCountPtr<const FReplicationStateDescriptor> ReplicationStateDescriptor;

	// 当前的对象，在比较改变的时候，从Owner获取的数据值就是当前最新值
	UObject* Owner;
};

```