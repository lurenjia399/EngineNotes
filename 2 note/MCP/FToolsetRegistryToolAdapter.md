```cpp
struct FToolsetRegistryToolAdapter : IModelContextProtocolTool
{
	// 工具的名称，就是
	FString ToolName;
	FString Description;
	TSharedPtr<FJsonObject> InputSchema;
}
```