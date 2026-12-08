# ProcessPostRequest
```cpp
bool FModelContextProtocolServer::ProcessPostRequest(
	const FHttpServerRequest& Request, // 收到的http请求
	const FHttpResultCallback& OnComplete)// 处理完执行的回调
{
	// 判断http请求有效的方法。仅接受本机的http请求之类的
	if (!UE::ModelContextProtocol::Private::ValidateOriginHeader(
		Request, OnComplete))
	{
		return true;
	}
	// 把http请求体转成字符串，然后把字符串序列化成FJsonObject对象
	TSharedPtr<FJsonObject> RequestBodyObject = UE::ModelContextProtocol::Private::
		GetJsonObjectFromRequestBody(Request.Body);
	if (!RequestBodyObject.IsValid())
	{
		return true;
	}
	// 从创建的JsonObject对象中，取出jsonrpc字段，判断jsonrpc版本是否符合要求
	FString RequestJsonRpcVersion;
	if (!RequestBodyObject->TryGetStringField(TEXT("jsonrpc"), 
		RequestJsonRpcVersion) || RequestJsonRpcVersion 
			!= UE::ModelContextProtocol::JsonRpcVersion)
	{
		return true;
	}
	// 从创建的JsonObject对象中，取出id字段
	TSharedPtr<FJsonValue> RequestId = RequestBodyObject->TryGetField(TEXT("id"));
	// 从创建的JsonObject对象中，取出method字段
	FString Method;
	if (!RequestBodyObject->TryGetStringField(TEXT("method"), Method))
	{
		return true;
	}
	// 从创建的JsonObject对象中，取出params字段
	const TSharedPtr<FJsonObject>* ParamsObject = nullptr;
	RequestBodyObject->TryGetObjectField(TEXT("params"), ParamsObject);
	// 把http请求，请求id，请求Method，请求Params，都当作参数执行ProcessJsonRpcCall方法
	return ProcessJsonRpcCall(Request, RequestId, Method, 
		ParamsObject ? *ParamsObject : nullptr, OnComplete);
}
```
1 收到http的post消息后会执行ProcessPostRequest方法，初步解析http请求
2 把解析出的id，method，params等信息传递到ProcessJsonRpcCall方法中执行

# ProcessJsonRpcCall
```cpp
bool FModelContextProtocolServer::ProcessJsonRpcCall(
	const FHttpServerRequest& Request, // 收到的http请求报文
	const TSharedPtr<FJsonValue>& RequestId, // 从请求报文中解析出的id
	const FString& Method, // 从请求报文中解析出的Method
	const TSharedPtr<FJsonObject>& Params, // 从请求报文中解析出的Params
	const FHttpResultCallback& OnComplete) // 处理完执行的回调
{
	if (Method == UE::ModelContextProtocol::Private::Methods::Ping)
	{
		return ProcessPingJsonRpcCall(Request, RequestId, OnComplete);
	}
	if (Method == UE::ModelContextProtocol::Private::Methods::Initialize)
	{
		return ProcessInitializeJsonRpcCall(Request,RequestId,Params,OnComplete);
	}
	if (Method == UE::ModelContextProtocol::Private::Methods
		::NotificationsInitialized)
	{
		return ProcessInitializedNotificationJsonRpcCall(Request, 
			RequestId, Params, SessionRef, OnComplete);
	}
	if (Method == UE::ModelContextProtocol::Private::Methods
		::NotificationsCancelled)
	{
		return ProcessNotificationCancelledJsonRpcCall(Request, 
			RequestId, Params, SessionRef, OnComplete);
	}
	if (Method == UE::ModelContextProtocol::Private::Methods::ToolsList)
	{
		return ProcessListToolsJsonRpcCall(Request, 
			RequestId, Params, SessionRef, OnComplete);
	}
	if (Method == UE::ModelContextProtocol::Private::Methods::ToolsCall)
	{
		return ProcessToolCallJsonRpcCall(Request, 
			RequestId, Params, SessionRef, OnComplete);
	}
	if (Method == UE::ModelContextProtocol::Private::Methods::ResourcesList)
	{
		return ProcessListResourcesJsonRpcCall(Request, 
			RequestId, Params, SessionRef, OnComplete);
	}
	return ProcessReadResourceJsonRpcCall(Request, 
		RequestId, Params, SessionRef, OnComplete);
}
```

| Method                   | 方法                                        | 作用                                                            |
| ------------------------ | ----------------------------------------- | ------------------------------------------------------------- |
| Ping                     | ProcessPingJsonRpcCall                    |                                                               |
| Initialize               | ProcessInitializeJsonRpcCall              | AI客户端发送Initialize，mcp服务器收到后创建会话，协商版本                          |
| NotificationsInitialized | ProcessInitializedNotificationJsonRpcCall | AI客户端收到Initialize后，把NotificationsInitialized发回mcp服务器，表示接收协商结果 |
| NotificationsCancelled   | ProcessNotificationCancelledJsonRpcCall   | AI客户端发送NotificationsCancelled，mcp服务器收到后会取消一个正在执行的调用           |
| ToolsList                | ProcessListToolsJsonRpcCall               |                                                               |
| ToolsCall                | ProcessToolCallJsonRpcCall                |                                                               |
| ResourcesList            | ProcessListResourcesJsonRpcCall           |                                                               |
| ResourcesRead            | ProcessReadResourceJsonRpcCall            |                                                               |
