## Navigraph
You can use our extension to parse Navigraph/Jeppessen AIRAC data to create an extremely in depth.

!!! Warning
    The Caucasus map in DCS World does not seem to line up completely with real world data, although all other test maps have lined up fine.



### Configure the Navigraph extension:
```lua
-- Navigraph NavData .DLL
-- This allows the use of require statements. require uses . instead of / for folder sepparators.
-- Require only loads the lua once saving loading time.
package.path = package.path..";"..LockOn_Options.script_path.."?.lua"
package.path = package.path..";"..LockOn_Options.common_script_path.."?.lua"

Navigraph = require("NavDataPlugin.NavDataPluginNavigraphHelper")
```

## Function List

| Function                | Parameters           | Returns             | Description                                 |
|-------------------------|----------------------|---------------------|---------------------------------------------|
| [`setNavDataFilePath`](#setnavdatafilepathfilepath-string) | `filePath: string`   | `nil`                | Sets the path of the navigation folder.     |
| `getNavDataFilePath`    | _none_               | `filePath: string`  | Gets the current navigation folder path.    |
| `loadNavDataHeader`     | _none_               | `header: table`     | Returns the metatable of the NavData, or `nil`|
| `isNavDataAvailable`    | _none_               | `isAvailable: bool` | Returns a boolean value depending on NavData|


---

## Detailed Documentation

### `setNavDataFilePath(filepath: String)`

**Description**  
Allows the user to set the location of the NavData folder location.

!!! Note
    If the specified path does not exist, it will be created.

**Parameters**  
| Name      | Type     | Description                     |
|-----------|----------|---------------------------------|
| `filePath`| `string` | Path to the AIRAC folder location. |

**Returns**  
`nil` — This function does not return a value

**Example**  
```lua
-- This example creates a folder with the path Saved Games/DCS/Navigraph/
local lfs = require("lfs") -- DCS built in lua file system

-- lfs.writedir() returns a string with the path to the users Saved Games/DCS folder
Navigraph.setNavDataFilePath(lfs.writedir() .. "Navigraph")
```
