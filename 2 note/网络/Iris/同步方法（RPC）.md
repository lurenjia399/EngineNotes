# 服务器收集RPC
```cpp
UNetDriver::ProcessRemoteFunction(
	class AActor* Actor, // 调用远端方法的Actor
	UFunction* Function, // 调用的远端方法
	void* Parameters,// 调用方法传的参数
	FOutParmRec* OutParms,
	FFrame* Stack,
	class UObject* SubObject)
{

}
```