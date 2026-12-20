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
struct FNetRoleNetSerializer
{
	static const uint32 Version = 0;
	static constexpr bool bUseDefaultDelta = false;

	typedef uint8 SourceType;
	typedef uint8 QuantizedType;
	typedef FNetRoleNetSerializerConfig ConfigType;

	static void Serialize(FNetSerializationContext&,
		const FNetSerializeArgs& Args);
	static void Deserialize(FNetSerializationContext&, 
		const FNetDeserializeArgs& Args);

	static void Quantize(FNetSerializationContext&, 
		const FNetQuantizeArgs& Args);
	static void Dequantize(FNetSerializationContext&, 
		const FNetDequantizeArgs& Args);

	static bool IsEqual(FNetSerializationContext&, 
		const FNetIsEqualArgs& Args);
	static bool Validate(FNetSerializationContext&, 
		const FNetValidateArgs& Args);

	static FNetRoleNetSerializerConfig CachedConfig;
};
```
1 量化Quantize，反量化Dequantize
```cpp
void FNetRoleNetSerializer::Quantize(FNetSerializationContext& Context, const FNetQuantizeArgs& Args)
{
	Private::FIntRangeNetSerializerBase<SourceType, ConfigType>
		::Quantize(Context, Args);
}
void FNetRoleNetSerializer::Dequantize(FNetSerializationContext& Context, const FNetDequantizeArgs& Args)
{
	Private::FIntRangeNetSerializerBase<SourceType, ConfigType>
		::Dequantize(Context, RoleSwappingArgs);
}
```
就是采用IntRange量化的方式。比如属性的范围是[100，107]，服务器上的值是103，量化的时候会写入103 - 100 = 3，客户端反量化的时候就用 3 + 100 = 103。量化的结果就是把103变成了3，但是没有改变存储的位数，也就是103是四字节32位，3也是四字节32位。
2 序列化Serialize，反序列化Deserialize
```cpp
void FNetRoleNetSerializer::Serialize(FNetSerializationContext& Context, const FNetSerializeArgs& Args)
{
	const ConfigType* Config = static_cast<const ConfigType*>
		(Args.NetSerializerConfig);
	
	// 拿到量化后的结果
	const SourceType Value = *reinterpret_cast<const SourceType*>(Args.Source);
	// 判断是否需要把AutonomousProxy改成SimulatedProxy，同步给非Owner的客户端时需要改成SimulatedProxy。
	if (Context.GetInternalContext()->bDowngradeAutonomousProxyRole 
		& (Value == Config->AutonomousProxyValue))
	{
		FNetSerializeArgs DowngradedRoleArgs = Args;
		DowngradedRoleArgs.Source = NetSerializerValuePointer(&
			Config->SimulatedProxyValue);
		Private::FIntRangeNetSerializerBase<SourceType, ConfigType>
			::Serialize(Context, DowngradedRoleArgs);
	}
	else
	{
		Private::FIntRangeNetSerializerBase<SourceType, ConfigType>
			::Serialize(Context, Args);
	}
}
```
也是采用InitRange序列化的方式。量化的结果把103变成了3。属性的范围是[100,107]，所有的属性用3个Bit位就能表示，所以把量化结果3只会序列化3个Bit位到数据流中，这样同步的数据就变少了。

