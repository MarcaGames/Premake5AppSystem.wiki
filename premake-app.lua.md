# Functions
## APP.DebugLog
### Syntax:
```lua
APP.DebugLog(message)
```
### Parameters:
`message` = `str` - The string to only print when the `--verbose` flag was given to the premake5 command

## APP.DebugLogGlobals
### Syntax:
```lua
APP.DebugLogGlobals()
```

## APP.SetWorkspaceName
### Syntax:
```lua
APP.SetWorkspaceName(workspaceName)
```
### Parameters:
`workspaceName` = `str` - The name of the workspace

## APP.AddPlatform
### Syntax:
```lua
APP.AddPlatform(platform)
```
### Parameters:
`platform` = `str` - The platform to add

## APP.ClearPlatforms
### Syntax:
```lua
APP.ClearPlatforms()
```

## APP.AddConfiguration
### Syntax:
```lua
APP.AddConfiguration(configuration)
```
### Parameters:
`configuration` = `str` - The configuration to add

## APP.ClearConfigurations
### Syntax:
```lua
APP.ClearConfigurations()
```

## APP.SetThirdPartyFolder
### Syntax:
```lua
APP.SetThirdPartyFolder(thirdPartyFolder)
```
### Parameters:
`thirdPartyFolder` = `string` - The folder that points to the third party stuff

## APP.SetDefaultIncludeFolder
### Syntax:
```lua
APP.SetDefualtIncludeFolder(includeFolder)
```
### Parameters:
`includeFolder` = `string` - The folder that points to the include stuff

## APP.SetDefaultSourceFolder
### Syntax:
```lua
APP.SetDefaultSourceFolder(sourceFolder)
```
### Parameters:
`sourceFolder` = `string` - The folder that points to the source stuff

## APP.SetDefaultDebugFolder
### Syntax:
```lua
APP.SetDefaultDebugFolder(debugFolder)
```
### Parameters:
`debugFolder` = `string` - The folder to start the application from

## APP.SetStartApp
### Syntax:
```lua
APP.SetStartApp(app)
```
### Parameters:
`app` = `app` - The app to set as startup app

## APP.GetThirdPartyApp
### Syntax:
```lua
local thirdPartyApp = APP.GetThirdPartyApp(app)
```
### Parameters:
`app` = `string` - The name of the app to load
### Return values:
`thirdPartyApp` = `app` - The third party app that was loaded

## APP.GetThirdPartyLibrary
### Syntax:
```lua
local thirdPartyLibrary = APP.GetThirdPartyLibrary(library)
```
### Parameters:
`library` = `string` - The name of the library to load
### Return values:
`thirdPartyLibrary` = `app` - The third party library that was loaded

## APP.GetApp
### Syntax:
```lua
local customPathedApp = APP.GetApp(app)
```
### Parameters:
`app` = `string` - The path to the app to load
### Return values:
`customPathedApp` = `app` - The app that was loaded

## APP.GetLibrary
### Syntax:
```lua
local customPathedLibrary = APP.GetLibrary(library)
```
### Parameters:
`library` = `string` - The path to the library to load
### Return values:
`customPathedLibrary` = `app` - The library that was loaded

## APP.GetLocalApp
### Syntax:
```lua
local app = APP.GetLocalApp()
```
### Return fvalues:
`app` = `app` - The app at "premakeApp.lua"

## APP.GetOrCreateApp
### Syntax:
```lua
local app = APP.GetOrCreateApp(name)
```
### Parameters:
`name` = `string` - The name of the app
### Return values:
`app` = `app` - The newly created app

## APP.PremakeApp
### Syntax:
```lua
APP.PremakeApp(app)
```
### Parameters:
`app` = `app` - The app to call premake functions on

## APP.PremakeWorkspace
### Syntax:
```lua
APP.PremakeWorkspace()
```