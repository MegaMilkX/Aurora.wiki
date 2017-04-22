### Example:
```CPP
Au::Lua state;
state.Init();
state.Bind(&MyClass::member, "member");
state.Bind(&MyClass::memberFunc, "memberFunc");
state.DoFile("script.lua");
state.Cleanup();
```