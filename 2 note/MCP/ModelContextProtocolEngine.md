# WriteClientConfiguration
```cpp
bool UE::ModelContextProtocol::WriteClientConfiguration(
	EModelContextProtocolClient Client, // AI客户端的类型。claude，codex，gemini之类的
	uint32 Port, // 端口号。默认时8000
	const FString& UrlPath, // url的路径
	const FString& BaseDirectory) // 配置文件存放的文件夹
{
	const Private::FClientConfigDescriptor Descriptor = 
		Private::GetClientConfigDescriptor(Client);
	if (Descriptor.RelativeFilePath.IsEmpty())
	{
		UE_LOG(LogModelContextProtocol, Warning, TEXT("Unknown MCP client type"));
		return false;
	}

	const FString ServerUrl = FString::Printf(
		TEXT("http://127.0.0.1:%u%s"), Port, *UrlPath);
	const FString RootDirectory = BaseDirectory.IsEmpty()
		? (FApp::IsEngineInstalled() ? FPaths::ProjectDir() : FPaths::RootDir())
		: BaseDirectory;
	const FString FilePath = FPaths::Combine(
		RootDirectory, Descriptor.RelativeFilePath);
	// codex的bIsToml为true，只有Codex配置文件的类型是.Toml
	if (Descriptor.bIsToml)
	{
		return Private::WriteTomlClientConfiguration(FilePath, ServerUrl);
	}
	else
	{
		return Private::WriteJsonClientConfiguration(
			FilePath, Descriptor, ServerUrl);
	}
}
```
1 根据不同的AI客户端，在项目路径下写入连接mcp的url。
2 比如拿Codex举例，使用 ModelContextProtocol.GenerateClientConfig Codex 命令，他就会在项目路径下生成.toml文件，文件内容是
[mcp_servers.unreal-mcp]
url = "http://127.0.0.1:8000/mcp"

# 