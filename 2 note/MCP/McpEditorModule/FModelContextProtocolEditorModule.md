# StartupModule
```cpp
void FModelContextProtocolEditorModule::StartupModule()
{
	// 如果mcp模块执行了OnRefreshTools代理，就执行ToolsetRegistryAdapterManager.RegisterTools方法，里面会把ToolsetRegister中注册的工具都添加到mcp模块中
	if (IModelContextProtocolModule* Module = IModelContextProtocolModule::Get())
	{
		OnRefreshToolsHandle = Module->OnRefreshTools().AddLambda([this]()
		{
			ToolsetRegistryAdapterManager.RegisterTools();
		});
	}
	// 如果执行了OnToolsetRegistered代理，就执行ToolsetRegistryAdapterManager.RegisterTools方法，里面会把ToolsetRegister中注册的工具都添加到mcp模块中
	if (UToolsetRegistrySubsystem* ToolsetRegistrySubsystem = GEditor 
		? GEditor->GetEditorSubsystem<UToolsetRegistrySubsystem>() : nullptr)
	{
		OnToolsetRegisteredHandle = ToolsetRegistrySubsystem
			->ToolsetRegistry.OnToolsetRegistered().AddLambda([this]()
		{
			ToolsetRegistryAdapterManager.RegisterTools();
		});
	}
	
	// ToolsetRegistryAdapterManager.RegisterTools方法，里面会把ToolsetRegister中注册的工具都添加到mcp模块中
	ToolsetRegistryAdapterManager.RegisterTools();
	
	// 如果mcp设置了自动开启mcp服务器，这里就执行StartServer方法
	if (UE::ModelContextProtocol::ShouldAutoStartServer())
	{
		if (IModelContextProtocolModule* Module = 
			IModelContextProtocolModule::Get())
		{
			Module->StartServer(UE::ModelContextProtocol::GetServerPortNumber(),
				 UE::ModelContextProtocol::GetServerUrlPath());
		}
	}
}
```
1 FModelContextProtocolEditorModule这个模块的初始化方法。初始化分成两个部分，一个是注册工具，一个是开启mcp服务器。
2 在第一部分中，会把Toolsets模块中注册的工具，把工具中的方法都生成FToolsetRegistryToolAdapter对象。 FToolsetRegistryToolAdapter对象会被添加到mcp模块的Tools数组中，也会被mcpEditor模块持有的FToolsetRegistryToolAdapterManager来管理。
3 在第二部分中，会直接调用mcp模块的StartServer，开启mcp服务器。