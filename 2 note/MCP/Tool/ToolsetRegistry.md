

# RegisterToolsetClass
```cpp
void UToolsetRegistry::RegisterToolsetClass(
	TSubclassOf<UToolsetDefinition> InToolsetClass)
{
	// 创建FFunctionLibraryToolset
	TSharedPtr<FFunctionLibraryToolset> Toolset =
		MakeShared<FFunctionLibraryToolset>(InToolsetClass);
	// 把创建出的FFunctionLibraryToolset注册到ToolsetRegistrySubsystem里
	ToolsetRegistrySubsystem.GetValue()->ToolsetRegistry.RegisterToolset(Toolset)

}
```
1 FFunctionLibraryToolset的构造函数中会筛选工具类中的方法，能够执行的方法必须时静态的，被AICallable修饰的。
2 FFunctionLibraryToolset内部会存有Tolls的Map，key就是方法名称，value就是FObjectFunctionToolCall调用结构。
3 这个方法的作用就是把注册的UFunction上的元数据都收集到ToolsetRegistrySubsystem里面。