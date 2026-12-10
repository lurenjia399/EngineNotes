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
1 FModelContextProtocolEditorModule这个模块的初始化方法。
2 初始化里面就是会把Toolsets模块中注册的工具，都生成FToolsetRegistryToolAdapter对象，记录到模块中。模块持有FToolsetRegistryToolAdapterManager来管理所有的FToolsetRegistryToolAdapter对象。
3 mcp服务器如果收到toll/list的消息，就可以遍历模块中的Tools，返回给AI客户端。