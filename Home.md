Welcome to the Premake5AppSystem wiki!

## premake5.lua
To make premake work you have to do this in the ```premake5.lua``` file
```lua
local globalApp = require("premake/app")
local WorkspaceName = "Workspace" -- Has to be a string
local Platforms = { "x64" } -- Has to be a table of strings default is utils.get_platforms() from premake/utils module
local Configurations = { "Debug", "Release" } -- Has to be a table of strings
local StartupApp = globalApp.local_app() -- Has to be this to load app from premakeApp.lua
local Verbose = false -- Should this system be verbose when doing stuff
globalApp.premakeWorkspace(WorkspaceName, Platforms, Configurations, StartupApp, Verbose)
```

## premakeApp.lua or Third_Party/[Lib_Name].lua
To create an app do this
```lua
-- Has to be here for nesting of projects to work properly
local currentPath, verbose = ...

local globalApp = require("premake/app")

-- "App" can be replaced with any name for the app
local app = globalApp.app("App", currentPath, verbose)

return app
```
To make the app include another app do this
```lua
-- "SubApp" needs to be the name of the app in Third_Party/ folder, but subApp can be any variable name you desire
local subApp = globalApp.third_party_app("SubApp", currentPath, verbose)

--Then to add subApp to the project app
globalApp.addDependency(app, subApp, verbose)
```
To make the app include a library do this
```lua
-- "SubLib" needs to be the name of the library in Third_Party/ folder, but subLib can be any variable name you desire
local subLib = globalApp.third_party_library("SubLib", currentPath, verbose)

--Then to add subLib to the project app
globalApp.addDependency(app, subApp, verbose)
```