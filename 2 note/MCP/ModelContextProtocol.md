# WriteClientConfiguration
```cpp
bool UE::ModelContextProtocol::WriteClientConfiguration(
	EModelContextProtocolClient Client, // AI客户端的类型
	uint32 Port, 
	const FString& UrlPath, 
	const FString& BaseDirectory)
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