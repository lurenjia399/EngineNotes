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
2 里面就是会监听一些回调，回调都会重新把ToolsetRegister里手动注册的工具，通过模块的AddTool方法，塞入到模块中。
3 mcp服务器如果收到toll/list的消息，就可以遍历模块中的Tools，返回给AI客户端。