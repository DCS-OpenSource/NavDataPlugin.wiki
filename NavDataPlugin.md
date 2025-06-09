## Data included
Below is an example of one entry in the resulting table.

```lua
{
    "Nellis" = {
        name = "Nellis",
        position = { -- this is the coordinates of the icon on the F10 Map
            lon = -115.03300055101,
            lat = 36.235224110884,
            x = -398195.375,
            y = -17233.236816
        },
        runways = {
            1 = {
                runwayEnd1 = { -- this lets you draw runways on mfds
                    lon = -115.0461359287,
                    lat = 36.22726794535,
                    x = -399101.375,
                    y = -18395.236816
                },
                runwayEnd2 = { -- second point runway 1
                    lon = -115.024979770072,
                    lat = 36.246778519235,
                    x = -396898.375,
                    y = -396898.236816
                },
                runwayLength = 9455.97,
                name = 03L-21R
            },
            2 = {
                runwayEnd1 = { -- first point of runway 2
                    lon = -115.0461359287,
                    lat = 36.22726794535,
                    x = -399101.375,
                    y = -18395.236816
                },
                runwayEnd2 = { -- second point of runway 2
                    lon = -115.024979770072,
                    lat = 36.246778519235,
                    x = -396898.375,
                    y = -396898.236816
                },
                runwayLength = 9439.81,
                name = 03R-21L
            } 
        },
        radioid = { -- this is used in the backend to link radio data to airfield
            1 = airfield4_0
        },
        beacons = {
            -- Beacon data exists, but is WIP
            -- this will only have airfield beacons
            -- map beacons will be handled seperatly
        },
        radios = {
            radioId = "airfield4_0",
            uniform = 327,
            victor = 132.55
        },
        isCivilian = false,
        ICAO = KLSV
    }
}
```

---

## Data Supplementation 
The Data DCS provides is often less than perfect, especially around radios on certain maps. Nellis (NTTR) and Caucasus work as expected, but ED seemingly updated the TDK after those maps, so data such as radios is hidden/inaccessable sometimes.

To circumvent this, I added a way to add additional data to edit the dynamically aquired information.

### How to setup data supplementation
* Make a new folder in your `Cockpit/Scripts/` folder called `NavDataPluginExtra`
* Make sub folders for each map, the name should match the theatre name.
    * You can get the theatre name using:
        ```lua
        do_mission_file("mission") -- Load the mission file
        local theatre = mission.theatre -- map name string
        ```
    * For NTTR this would look like `Cockpit/Scripts/NavDataPluginExtra/Nevada/`
* Make a file in the new folder called `theatreName.lua` (in this example `Nevada.lua`)
* Paste the following into the file:
    ```lua
    -- This Lua file contains an array of data to supplement the existing data pulled from DCS
    local Airports = {
        ["Nellis"] = { -- This needs to match the airport name on the F10 Map
            name = "Nellis Air Force Base",
            ICAO = "KLSV",
        }, 
    }
    return Airports -- Don't forget to include this at the bottom
    ```
* You can edit every value, providing you match the format
    * Radio supplement example:
    ```lua
    ["Groom Lake"] = { -- Area 51
        name = "Homey Airport",
        radios = {
            uniform = 250.05,
            victor = 118.00,
        }
    }
    ```
* The data is automatically supplemented, if the file exists, so no extra function calls needed
* getting ICAO data for SIDs/STARs is on the wishlist, while technically implemented, I won't be providing details right now

---
