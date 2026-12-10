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
		// 遍历所有的工具方法，每个工具方法生成一个FToolsetRegistryToolAdapter，记录到mcp模块和AdapterManager中
		TSharedRef<FToolsetRegistryToolAdapter> Adapter =
			MakeShared<FToolsetRegistryToolAdapter>(
				ToolName, ToolDescription, InputSchema);
		if (Module->AddTool(Adapter))
		{
			RegisteredAdapters.Add(Adapter);
			RegisteredCount++;
		}
	}
	return RegisteredCount;
}
```
1 参数是工具的Schema，Schema就是描述工具的json文件，描述工具的名称，版本，其中包含的工具方法，工具方法的名称，工具方法所需的参数等等。
2 遍历工具所有包含的所有工具方法，每个工具方法生成一个Adapter，把这个Adapter存入mcp模块和AdapterManager中。