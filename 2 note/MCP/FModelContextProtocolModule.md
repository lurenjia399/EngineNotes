# StartServer
```cpp
void FModelContextProtocolModule::StartServer(uint32 Port, const FString& UrlPath)
{
	// 如果当前mcp服务器正在tick中，就不能立刻开始StartServer，需要等Tick执行完延后执行。
	/*
	1 延后执行，就是通过AsyncTask(ENamedThreads::GameThread,...)方法，先创建Task塞入到游戏线程的工作队列里面
	2 等游戏线程执行RunTickGroup，就会从工作队列中取任务，然后重新执行StartServer
	*/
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
	/*
	1 StartServer方法会创建出FMCPHttpServer，FHttpListener，启动底层HTTP服务
	2 绑定路由，VERB_POST，VERB_GET，VERB_DELETE
	3 注册Tick
	*/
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