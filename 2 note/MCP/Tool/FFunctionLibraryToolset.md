```cpp
class FFunctionLibraryToolset : public FToolset
{
	// 弱引用具体工具Object，就是一版我们添加的UToolsetDefinition这个对象
	TWeakObjectPtr<UClass> ToolsetClass;
	// 工具Object的名称
	FString ToolsetName;
	// key是工具Object中方法的名称，value是执行结构，会把工具Object和工具Object中的UFunction组装
	TMap<FString, TSharedPtr<FObjectFunctionToolCall>> Tools;
}
```
1 这些成员变量都是在构造函数中赋值
2 在ToolsetsModule模块初始化的时候会收集所有可用的工具，在收集的过程中创建的FFunctionLibraryToolset

# GenerateSchema
```cpp
TSharedPtr<FJsonObject> FFunctionLibraryToolset::GenerateSchema() const
{
	
}
```

