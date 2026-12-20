# IsSupportedProperty
```cpp
bool FPropertyReplicationStateDescriptorBuilder::IsSupportedProperty(
	FMemberProperty& OutMemberProperty, 
	const FProperty* Property, 
	const FIsSupportedPropertyParams& Parameters)
{
	const FPropertyNetSerializerInfo* NetSerializerInfo = 
		FPropertyNetSerializerInfoRegistry
			::FindSerializerInfo(Property);
	
	if (!NetSerializerInfo)
	{
		return false;
	}
	OutMemberProperty.Property = Property;
	OutMemberProperty.SerializerInfo = NetSerializerInfo;
	OutMemberProperty.ChangeMaskBits = 1u;
	OutMemberProperty.ExternalSizeAndAlignment = { 0, 0 };
}
```
1 在CreateDescriptorsForClass方法中，就是为UClass创建Descriptor的时候，会收集同步属性，对每个同步属性执行IsSupportedProperty方法
2 IsSupportedProperty方法中就是会找到属性对应的FPropertyNetSerializerInfo
3 FPropertyNetSerializerInfo这个描述就指向了NetSerializer，也就是说每个属性都可以有一个对应的NetSerializer。
# FNetRoleNetSerializer
```cpp

```
