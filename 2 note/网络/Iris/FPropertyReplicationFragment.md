```cpp
class FPropertyReplicationFragment : public FReplicationFragment
{
	TUniquePtr<FPropertyReplicationState> SrcReplicationState;

	// Previous applied state, only carried around if needed
	TUniquePtr<FPropertyReplicationState> PrevReplicationState;

	TRefCountPtr<const FReplicationStateDescriptor> ReplicationStateDescriptor;

	// Owner
	UObject* Owner;
};

```