# WriteClientConfiguration
```cpp
bool UE::ModelContextProtocol::WriteClientConfiguration(
	EModelContextProtocolClient Client, // AI客户端的类型。claude，codex，gemini之类的
	uint32 Port, // 端口号。默认时8000
	const FString& UrlPath, // url的路径
	const FString& BaseDirectory) // 配置文件存放的文件夹
{
	const Private::FClientConfigDescriptor Descriptor = 
		Private::GetClientConfigDescriptor(Client);
	if (Descriptor.RelativeFilePath.IsEmpty())
	{
		UE_LOG(LogModelContextProtocol, Warning, TEXT("Unknown MCP client type"));
		return false;
	}

	const FString ServerUrl = FString::Printf(
		TEXT("http://127.0.0.1:%u%s"), Port, *UrlPath);
	const FString RootDirectory = BaseDirectory.IsEmpty()
		? (FApp::IsEngineInstalled() ? FPaths::ProjectDir() : FPaths::RootDir())
		: BaseDirectory;
	const FString FilePath = FPaths::Combine(
		RootDirectory, Descriptor.RelativeFilePath);
	// codex的bIsToml为true，只有Codex配置文件的类型是.Toml
	if (Descriptor.bIsToml)
	{
		return Private::WriteTomlClientConfiguration(FilePath, ServerUrl);
	}
	else
	{
		return Private::WriteJsonClientConfiguration(
			FilePath, Descriptor, ServerUrl);
	}
}
```
1 根据不同的AI客户端，在项目路径下写入连接mcp的url。
2 比如拿Codex举例，使用 ModelContextProtocol.GenerateClientConfig Codex 命令，他就会在项目路径下生成.toml文件，文件内容是
[mcp_servers.unreal-mcp]
url = "http://127.0.0.1:8000/mcp"

# CollectFunctionMetaData和ConvertToCachedEditorMetadata
```cpp
FModelContextProtocolFunctionMetaData CollectFunctionMetaData(
	const UFunction* Function, // 需要收集元数据的UFunction
	const FJsonSchemaPropertyFilter& PropertyFilter) // 过滤条件
{
	/*
	1 元数据收集结果
	struct FModelContextProtocolFunctionMetaData
	{
		// UFunction的注释，描述
		TOptional<FText> Description;
		// UFunction上属性的元数据
		TMap<FString, FModelContextProtocolPropertyMetaData> PropertyMetaData;
		FString WorldContext;
	};
	*/
	FModelContextProtocolFunctionMetaData Result;
	FJsonSchemaEditorMetadata EditorMetadata = 
		FJsonSchemaGeneratorEditor::UStructToJsonSchemaMetadata(
			Function, PropertyFilter, nullptr);
	for (const auto& [PropertyPath, PropertyMetadataJsonObject] : EditorMetadata.GetPropertyMemberPathToPropertyMetadataMap())
	{
		if (!PropertyMetadataJsonObject.IsValid())
		{
			continue;
		}

		FModelContextProtocolPropertyMetaData PropertyMetaData;

		FString DescriptionString;
		if (PropertyMetadataJsonObject->TryGetStringField(TEXT("description"), DescriptionString) && !DescriptionString.IsEmpty())
		{
			PropertyMetaData.Description = FText::FromString(DescriptionString);
		}

		if (PropertyMetadataJsonObject->HasField(TEXT("default")))
		{
			const TSharedPtr<FJsonValue>& DefaultValue = PropertyMetadataJsonObject->Values.FindChecked(TEXT("default"));
			if (DefaultValue.IsValid())
			{
				PropertyMetaData.DefaultValueJsonType = static_cast<uint8>(DefaultValue->Type);
				switch (DefaultValue->Type)
				{
				case EJson::String:
					PropertyMetaData.DefaultValue = DefaultValue->AsString();
					break;
				case EJson::Number:
					PropertyMetaData.DefaultValue = FString::SanitizeFloat(DefaultValue->AsNumber());
					break;
				case EJson::Boolean:
					PropertyMetaData.DefaultValue = DefaultValue->AsBool() ? TEXT("true") : TEXT("false");
					break;
				case EJson::Null:
					PropertyMetaData.DefaultValue = TEXT("None");
					break;
				case EJson::Object:
				case EJson::Array:
					{
						FString JsonString;
						TSharedRef<TJsonWriter<>> Writer = TJsonWriterFactory<>::Create(&JsonString);
						FJsonSerializer::Serialize(DefaultValue, TEXT(""), Writer);
						PropertyMetaData.DefaultValue = JsonString;
					}
					break;
				default:
					break;
				}
			}
		}
}
```