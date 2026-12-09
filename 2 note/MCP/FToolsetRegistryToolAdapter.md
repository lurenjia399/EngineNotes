```cpp
struct FToolsetRegistryToolAdapter : IModelContextProtocolTool
{
	// 工具中的方法名称
	FString ToolName;
	// 工具中的注释
	FString Description;
	// 工具中方法的Schema
	TSharedPtr<FJsonObject> InputSchema;
}
```