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
	
	// 创建出NetRefHandle
	FNetRefHandle NetRefHandle = 
		NetRefHandleManager->AllocateNetRefHandle(bIsStatic);
	// 创建出CachedObject
	FCachedNetObjectReference CachedObject;
	CachedObject.Object = MakeWeakObjectPtr(const_cast<UObject*>(Object));
	CachedObject.ObjectKey = Object;
	CachedObject.NetRefHandle = NetRefHandle;
	CachedObject.RelativePath = PathToken;
	CachedObject.OuterNetRefHandle = 
		CreateObjectReferenceHandle(Object->GetOuter());
	CachedObject.bIsPackage = bIsStatic && !Object->GetOuter();
	CachedObject.bNoLoad = !CanClientLoadObjectInternal(Object, bIsDynamic);
	CachedObject.bIgnoreWhenMissing = !CachedObject.bNoLoad;
	CachedObject.bIsPending = false;
	CachedObject.bIsBroken = false;
	
	// 添加查找缓存
	ReferenceHandleToCachedReference.Add(NetRefHandle, CachedObject);
	ObjectToNetReferenceHandle.Add(Object, NetRefHandle);
	
	// 创建出FCachedNetObjectReference
	OutReference = MakeNetObjectReference(CachedObject);
	return true;
	
}
```

1 在服务器上会创建新的NetRefhandle，FCachedNetObjectReference对象
2 在客户端上如果是名称稳定的创建出空的NetRefhandle和FCachedNetObjectReference对象。如果不是名称稳定的直接返回false，不允许创建。