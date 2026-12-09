# FToolsetsModule
```cpp
IMPLEMENT_MODULE(FToolsetsModule, Toolsets)
```
1 注册模块
2 编辑器启动，读取UnrealEditor.modules文件中的dll映射，然后加载dll文件，插件的.uplugin配置。
3 然后就会加载FToolsetsModule，在FModuleManager::LoadModuleWithFailureReason方法中加载模块，加载的模块得先用IMPLEMENT_MODULE声明。
4 紧接着调用StartupModule方法，在编辑器加载好后执行RegisterAllToolsets方法。

# RegisterAllToolsets
```cpp
void FToolsetsModule::RegisterAllToolsets()
{
	// 注册UToolsetRegistrySubsystem
	auto ToolsetRegistrySubsystem = UToolsetRegistrySubsystem::Get();
	// 创建当前会话状态，并监听模块变化、代码重载、对象替换、蓝图编译及撤销操作
	FMCPBlueprintFunctionProvider::Startup();
	// 注册Niagara转换器，转换器负责Niagara类型的Schema
	InstancedValueConverter = MakeShared<FToolsetNiagaraInstancedValueConverter>();
	ToolsetRegistrySubsystem.GetValue()
		->ToolsetRegistry.RegisterConverter(InstancedValueConverter);
	TypeDefConverter = MakeShared<FToolsetNiagaraTypeDefinitionConverter>();
	ToolsetRegistrySubsystem.GetValue()
		->ToolsetRegistry.RegisterConverter(TypeDefConverter);
		
	// 注册支持的所有工具类，每新加一个工具，就需要在这边手动注册一下
	UToolsetRegistry::RegisterToolsetClass(UEditorAppToolset::StaticClass());
	UToolsetRegistry::RegisterToolsetClass(UObjectToolset::StaticClass());
	UToolsetRegistry::RegisterToolsetClass(UWidgetAnimationToolset::StaticClass());
	UToolsetRegistry::RegisterToolsetClass(UHTTeachCloneToolset::StaticClass());
}
```
1 注册工具的方法，通过UToolsetRegistry::RegisterToolsetClass方法来注册工具