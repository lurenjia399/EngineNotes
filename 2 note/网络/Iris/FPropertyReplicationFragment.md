```cpp
class FPropertyReplicationFragment : public FReplicationFragment
{
	// 缓存的属性数据
	TUniquePtr<FPropertyReplicationState> SrcReplicationState;

	// Previous applied state, only carried around if needed
	TUniquePtr<FPropertyReplicationState> PrevReplicationState;

	TRefCountPtr<const FReplicationStateDescriptor> ReplicationStateDescriptor;

	// Owner
	UObject* Owner;
};

```