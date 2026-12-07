# StartServer
```cpp
void FModelContextProtocolModule::StartServer(uint32 Port, const FString& UrlPath)
{
	// 如果当前mcp服务器正在tick中，就不能立刻开始StartServer，需要延后
	if (Server && Server->IsTicking())
	{
		bPendingServerStart = true;
		bPendingServerStop = false;
		PendingServerPort = Port;
		PendingServerUrlPath = UrlPath;
		QueuePendingServerOperation();
		return;
	}
	
	// 创建出FModelContextProtocolServer，充当mcp服务器，然后执行其StartServer方法
	if (!Server)
	{
		Server = MakeUnique<FModelContextProtocolServer>();
		OnRefreshToolsDelegateHandle = OnRefreshToolsDelegate
			.AddRaw(Server.Get(), 
				&FModelContextProtocolServer::ScheduleToolsListChangedBroadcast);
	}
	Server->StartServer(Port, UrlPath);
}
```