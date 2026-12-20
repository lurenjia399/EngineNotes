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

```cpp
struct FNetRoleNetSerializerInfo : public FPropertyNetSerializerInfo
{
	virtual const FFieldClass* GetPropertyTypeClass() const override { return FByteProperty::StaticClass(); }
	
	virtual bool IsSupported(const FProperty* Property) const override
	{ 
		const FByteProperty* ByteProperty = CastFieldChecked<FByteProperty>(Property);
		return PropertyNetSerializerInfo_ShouldUseNetRoleSerializer(ByteProperty);
	}

	virtual const FNetSerializer* GetNetSerializer(const FProperty* Property) const override { return &UE_NET_GET_SERIALIZER(FNetRoleNetSerializer); }

	virtual bool CanUseDefaultConfig(const FProperty* Property) const override { return false; }

	virtual FNetSerializerConfig* BuildNetSerializerConfig(void* NetSerializerConfigBuffer, const FProperty* Property) const override
	{ 
		FNetRoleNetSerializerConfig* Config = new (NetSerializerConfigBuffer) FNetRoleNetSerializerConfig();

		PartialInitNetRoleSerializerConfig(*Config, CastFieldChecked<FByteProperty>(Property)->Enum);

		return Config;
	}
};
UE_NET_IMPLEMENT_NETSERIALIZER_INFO(FNetRoleNetSerializerInfo);
```
