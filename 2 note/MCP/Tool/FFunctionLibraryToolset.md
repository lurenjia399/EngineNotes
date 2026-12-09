```cpp
class FFunctionLibraryToolset : public FToolset
{
	// 弱引用具体工具Object，就是一版我们添加的UToolsetDefinition这个对象
	TWeakObjectPtr<UClass> ToolsetClass;
	// 工具Object的名称
	FString ToolsetName;
	// key是工具Object中方法的名称，value是执行结构，会把工具Object和工具Object中的UFunction组装
	TMap<FString, TSharedPtr<FObjectFunctionToolCall>> Tools;
}
```
1 这些成员变量都是在构造函数中赋值
2 在ToolsetsModule模块初始化的时候会收集所有可用的工具，在收集的过程中创建的FFunctionLibraryToolset

# GenerateSchema
```cpp
TSharedPtr<FJsonObject> FFunctionLibraryToolset::GenerateSchema() const
{
	// 创建Schema，就是一个JsonObject对象
	TSharedPtr<FJsonObject> Schema = MakeShared<FJsonObject>();
	// 向JsonObject中添加字段。三个字段分别是工具集名称、版本、说明
	Schema->SetStringField(FString(TEXT("name")), GetToolsetName());
	Schema->SetStringField(FString(TEXT("version")), GetToolsetVersion());
	Schema->SetStringField(FString(TEXT("description")), GetToolsetDescription());
	
	// tools字段，表示工具中包含的各种工具方法
	Schema->SetArrayField(FString(TEXT("tools")), ToolsArray);
}
```
1 生成工具Object的Schema，就是Json文件，类似于
```json
{
  "name": "Toolsets.HTTeachCloneToolset",
  "version": "1.0",
  "description": "教学副本配置工具",
  "tools": [
    {
      "name": "Toolsets.HTTeachCloneToolset.GetTeachCloneConfig",
      "description": "读取角色教学配置",
      "inputSchema": {
        "type": "object",
        "properties": {
          "CharacterId": {
            "type": "string"
          }
        }
      }
    }
  ]
}
```
2 Json文件的作用就是，让AI客户端和大模型理解工具具体是干什么的。mcp服务器会通过Schema注册工具暴露给AI客户端，让AI客户端知道工具能够使用。
