# Lifecycle
All plugins get a call to PreStart, then all to OnStart and so on...

1. PreStart()
2. OnStart()
3. PostStart()
4. Update() (called every 100 ms)
5. OnCmdRecv(string cmd, string[] args) (will be used for commandline interaction and interaction with other plugin)
6. PreStop()
7. OnStop()
8. PostStop()

# PluginApi
Using the PluginApi.PluginApi to communicate with the client a version check is needed to beware compatibility. we won't guarantee backwards compatibility!
Use PluginApi.PluginApiVersion == "*current pluginapi version*" before making a call to PluginApi, PluginApi.Console_WriteLine(msg) will be most likely backwards compatible.

# Events
PluginApi also supports events.
Don't call functions which start with "On", you could use those to communicate with other plugins until a official PluginCommunication is released, but I recommend you to just dont call them, other plugins may misbehave through that.