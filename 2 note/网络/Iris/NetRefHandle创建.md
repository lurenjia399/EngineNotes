# CreateObjectReferenceHandle
```cpp
FNetRefHandle FObjectReferenceCache::CreateObjectReferenceHandle(
	const UObject* Object)
{
	FNetObjectReference Ref;
	CreateObjectReferenceInternal(Object, Ref);
	return Ref.GetRefHandle();
}
```
# CreateObjectReferenceInternal
```cpp
bool FObjectReferenceCache::CreateObjectReferenceInternal(
	const UObject* Object, // 需要创建NetRefHandle的对象
	FNetObjectReference& OutReference) // 创建出的结果
{
	// 对象是否是名称稳定的
	const bool bIsFullNameStableForNetworking = 
		Object->IsFullNameStableForNetworking();
	// 不是名称稳定的就认为是动态的
	const bool bIsDynamic = !bIsFullNameStableForNetworking;
	// 名称稳定的就认为是静态的
	const bool bIsStatic = !bIsDynamic;
	/*
	1 在客户端
	2 动态的是不能主动生成新的FCachedNetObjectReference
	3 静态的可以根据Object的路径，生成新的FCachedNetObjectReference，其中NetRefHandle是无效的。
	4 客户端执行完这部分就会提前return，后续的内容都是服务器才执行
	*/
	if (!IsAuthority())
	{
		if (bIsDynamic)
		{
			return false;
		}
		else
		{
			FString ObjectPath = Object->GetPathName();
			constexpr bool bReading = false;
			RenamePathForPie(UE::Net::InvalidConnectionId, ObjectPath, bReading);
			OutReference = MakeNetObjectReference(
				FNetRefHandle::GetInvalid(), 
				StringTokenStore->GetOrCreateToken(ObjectPath));	
			return true;
		}
	}
	
	
	FNetRefHandle NetRefHandle = 
		NetRefHandleManager->AllocateNetRefHandle(bIsStatic);
}
```