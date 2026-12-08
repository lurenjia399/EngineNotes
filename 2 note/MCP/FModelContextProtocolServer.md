# ProcessPostRequest
```cpp
bool FModelContextProtocolServer::ProcessPostRequest(
	const FHttpServerRequest& Request, // 收到的http请求
	const FHttpResultCallback& OnComplete)// 向客户端返回的回调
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
}
```