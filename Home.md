# Welcome to the DCS: OpenSource NavDataPlugin Wiki!
## Introduction
This contains installation instructions, and documentation to create the backend of a powerful navigation system using raw data from DCS.

**Why does this exist?**
While all the functions to create this yourself are exposed in DCS Lua, they are chaotic and undocumented. This plugin streamlines the process, by doing the data collection for you, and collating it into one big table.

## Features
* Airport Data
* Beacon Data
* Supplemental Data replacement (to replace missing DCS Data or overwrite existing data)
* Helper functions for various useful tasks such as range sorting.

## Table of contents
* [NavDataPlugin](NavDataPlugin.md)
* [Navigraph Integration](Navigraph.md)

---
## Download and install guide

### .git submodule
1. Navigate to `Cockpit/Scripts/` in your terminal
2. Run `git submodule add https://github.com/DCS-OpenSource/NavDataPlugin.git`
3. commit the submodule file to your repo
### Manual Install
1. Download the latest release (the .zip, not source code)
2. unzip, and place the folder in `Cockpit/Scripts/`
3. verify the relative path to Nav.lua is `Cockpit/Scripts/NavDataPlugin/Nav.lua`

---

