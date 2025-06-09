# Introduction
You can use our extension to parse Navigraph/Jeppessen AIRAC data to create an extremely in depth navigation system.

> [!Warning]
> Each user of your mod must have a paid subscription to Navigraph. You ***Must*** not distribute the Navigraph data, nor commit it to your Repository.
> For more information, see https://developers.navigraph.com/docs/developer-terms-of-service

This API lets you parse Navigraph data to access airport information, navigation fixes, approaches, SIDs, STARs, and more. For a complete overview of available functions, see the [Function List](#function-list) below. 

If a user does not have a Navigraph subsription, revert to the default NavDataPlugin module included in this repo, which will allow all users to get the minimum functionality from your aircraft.

> [!Note]
> The Caucasus map in DCS World does not seem to line up completely with real world data, although all other test maps have lined up fine.

---

# Configure the Navigraph extension:
```lua
-- Navigraph NavData .DLL
-- This allows the use of require statements. require uses . instead of / for folder sepparators.
-- Require only loads the lua once saving loading time.
package.path = package.path..";"..LockOn_Options.script_path.."?.lua"
package.path = package.path..";"..LockOn_Options.common_script_path.."?.lua"

Navigraph = require("NavDataPlugin.NavDataPluginNavigraphHelper")
```

# Function List

| Function                                                   | Parameters             | Returns               | Description                                         |
|------------------------------------------------------------|------------------------|-----------------------|-----------------------------------------------------|
| [`setNavDataFilePath`](#setnavdatafilepathfilepath-string) | `filePath: string`     | `nil`                 | Sets the path of the navigation folder.             |
| [`getNavDataFilePath`](#getnavdatafilepath)                | _none_                 | `filePath: string`    | Gets the current navigation folder path.            |
| [`loadNavDataHeader`](#loadnavdataheader)                  | _none_                 | `header: table`       | Returns the metatable of the NavData, or `nil`.     |
| [`isNavDataAvailable`](#isnavdataavailable)                | _none_                 | `isAvailable: bool`   | Returns a boolean value depending on NavData.       |


---

# Function Details
---
## `setNavDataFilePath(filepath: String)`

**Description**  
Allows the user to set the location of the NavData folder location.

> [!Note]
> If the specified path does not exist, it will be created.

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
---
## `getNavDataFilePath()`

**Description**
Returns the path the module is using for the AIRAC data.

**Returns**
`filepath: String` — Filepath to NavData folder

**Example**
```lua
local path = Navigraph.getNavDataFilePath()

print_message_to_user("Path to Navigraph Data: " .. path)
```

---

## `loadNavDataHeader()`

**Description**
Initializes the Nav Data, and returns a table with the metadata of the Database.

**Returns**
| Field            | Description                                                                                                 | Example                |
|------------------|-------------------------------------------------------------------------------------------------------------|------------------------|
| `creator`        | Company name                                                                                                | Navigraph              |
| `cycle`          | Valid AIRAC cycle                                                                                           | 2410                   |
| `data_provider`  | Data provider                                                                                               | Jeppesen               |
| `dataset_version`| Dataset specification version (Format: 2.0.xx.xxxx)                                                         | 2.0.01.2024            |
| `dataset`        | Name of the dataset (Format: NG_xxx...)                                                                     | NG_airports            |
| `effective_fromto`| Date when the current AIRAC cycle starts/ends (Format: DDMMDDMMYY -- DD is day, MM is month, YY is year)   | 0310301024             |
| `parsed_at`      | Parsing/creation date of this AIRAC cycle (Format: YYYY-MM-DD -- HH:MM:SS in UTC)                           | 2024-03-10 -- 12:34:56 |
| `revision`       | Revision of this AIRAC cycle (Format: xxx)                                                                  | 001                    |

or `nil` if the NavData is unavailable.
> [!Note]
> If more than one NavData file is in the folder path, this function will automatically load the data with the highest cycle value.

**example**
```lua
    local header = Navigraph.loadNavDataHeader()

    if header then
        print_message_to_user("Navigraph Data Loaded, Cycle: " .. header.cycle)
    else
        print_message_to_user("Navigraph Data Not Found")
    end
```

---

## `isNavDataAvailable()`

**Description**
Returns a boolean value, true if the navigraph AIRAC has been successfully loaded, false if file not found. This can be used as a flag throughout your code to chose between the navigraph data, or data pulled from DCS using the NavDataPlugin without Navigraph.

**Returns**
`bool: isNavDataAvailable` — boolean value of NavData availability.

**Example**
```lua
if Navigraph.isNavDataAvailable() then
    -- load navigraph data
else
    -- load NavDataPlugin
end
```
---

