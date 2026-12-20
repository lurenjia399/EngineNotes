```cpp
class FPropertyReplicationFragment : public FReplicationFragment
{
	// 缓存的属性数据，也就是类似于ShadowBuff的数据，用于和Owner当前的数据进行比较，如果改变了才会标记changeMask
	TUniquePtr<FPropertyReplicationState> SrcReplicationState;

	// Previous applied state, only carried around if needed
	TUniquePtr<FPropertyReplicationState> PrevReplicationState;

	TRefCountPtr<const FReplicationStateDescriptor> ReplicationStateDescriptor;

	// Owner
	UObject* Owner;
};

```