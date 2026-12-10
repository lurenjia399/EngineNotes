# RegisterTools
```cpp
void FToolsetRegistryToolAdapterManager::RegisterTools()
{
	ToolsetRegistry->ForEachToolset([this](
		const FString&, 
		const UE::ToolsetRegistry::FToolset& Toolset)
	{
		RegisterToolsFromSchema(Toolset.GetJsonSchema());
	});
}
```
1 遍历ToolsetRegistry中注册的所有工具。这些工具就是在Toolsets模块中，通过手动调用UToolsetRegistry::RegisterToolsetClass方法注册到ToolsetRegistry中的。这里手动注册的工具都是FFunctionLibraryToolset类型。

# RegisterToolsFromSchema
```cpp
int32 FToolsetRegistryToolAdapterManager::RegisterToolsFromSchema(
	const FString& ToolsetSchemaJson) // 每个工具的Schema
{
	// 从Schema中获取所有的工具方法
	const TArray<TSharedPtr<FJsonValue>>* ToolsField = nullptr;
	if (!ToolsetSchema->TryGetArrayField(TEXT("tools"), ToolsField) || !ToolsField)
	{
		return 0;
	}
	
	int32 RegisteredCount = 0;
	for (const TSharedPtr<FJsonValue>& ToolValue : *ToolsField)
	{
		const TSharedPtr<FJsonObject>& ToolJsonObject = ToolValue->AsObject();
		if (!ToolJsonObject.IsValid())
		{
			continue;
		}

		FString ToolName;
		ToolJsonObject->TryGetStringField(TEXT("name"), ToolName);
		if (ToolName.IsEmpty())
		{
			continue;
		}

		FString ToolDescription;
		ToolJsonObject->TryGetStringField(TEXT("description"), ToolDescription);

		TSharedPtr<FJsonObject> InputSchema;
		const TSharedPtr<FJsonObject>* InputSchemaField = nullptr;
		if (ToolJsonObject->TryGetObjectField(TEXT("inputSchema"), 
			InputSchemaField) && InputSchemaField)
		{
			InputSchema = *InputSchemaField;
		}

		TSharedRef<FToolsetRegistryToolAdapter> Adapter =
			MakeShared<FToolsetRegistryToolAdapter>(
				ToolName, ToolDescription, InputSchema);
		if (Module->AddTool(Adapter))
		{
			RegisteredAdapters.Add(Adapter);
			RegisteredCount++;
		}
	}
}
```