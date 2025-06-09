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


## Function References

## Overview

This page documents every exported function from **MyLibrary**, grouped by category.

---

## Function List

| Function                | Parameters           | Returns           | Description                                 |
|-------------------------|----------------------|-------------------|---------------------------------------------|
| `setNavDataFilePath`    | `filePath: string`   | `void`            | Sets the path of the navigation folder.     |
| `getNavDataFilePath`    | _none_               | `filePath: string`| Gets the current navigation folder path.    |
| `loadNavDataHeader`     | _none_               | `header: table`   | Returns the metatable of the NavData, or `nil`|
| `isNavDataAvailable`    | _none_               | `isAvailable: bool`| Returns a boolean value depending on NavData|


---

## Detailed Documentation

---

### `loadConfig(filePath: string) → Config`

**Description**  
Reads the file at `filePath`, parses its JSON contents, and returns a `Config` object. Throws an error if the file is missing or malformed.

**Parameters**  
| Name      | Type     | Description                     |
|-----------|----------|---------------------------------|
| `filePath`| `string` | Path to the JSON configuration. |

**Returns**  
`Config` — an object matching the library’s configuration schema.

**Example**  
```js
import { loadConfig } from 'MyLibrary';

try {
  const cfg = loadConfig('./settings.json');
  console.log('Loaded config:', cfg);
} catch (err) {
  console.error('Failed to load config:', err);
}
