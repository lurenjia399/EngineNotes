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
	// 在客户端
	if (!IsAuthority())
	{
		if (bIsDynamic)
		{
			return false;
		}
	}
}
```