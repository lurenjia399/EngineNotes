# FToolsetsModule
```cpp
IMPLEMENT_MODULE(FToolsetsModule, Toolsets)
```
1 注册模块
2 编辑器启动，读取插件的.uplugin配置。
3 然后就会加载Toolsets模块，在FModuleManager::LoadModuleWithFailureReason方法中加载模块，加载的模块得先用IMPLEMENT_MODULE声明。
4 紧接着调用StartupModule方法，在编辑器加载好后执行RegisterAllToolsets方法。

# RegisterAllToolsets
```cpp
void FToolsetsModule::RegisterAllToolsets()
{
	
}
```