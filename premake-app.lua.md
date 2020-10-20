# Functions
Some functions are for the App object so check out the page on App object for those.

## premakeWorkspace
### Syntax:
```lua
local globalApp = require("premake/app")
globalApp.premakeWorkspace(WorkspaceName, Platforms, Configurations, StartProject, Verbose)
```
### Parameters:
```WorkspaceName``` = ```string``` - The name of the workspace.<br>
```Platforms``` = ```table of string``` - The platforms the workspace will have (Default: ```utils.get_platforms()``` from module ```premake/utils```.<br>
```Configurations``` = ```table of string``` - The configurations the workspace will have (Default: ```{ "Debug", "Release" }```.<br>
```StartProject``` = ```App``` - The startup app for the workspace.<br>
```Verbose``` = ```boolean``` - Should the function be verbose.