# 01-modernize-project-toolsets: Modernize Project Toolsets

Replace legacy cascading toolset and SDK metadata across all native C++ projects with the installed MSVC v145 toolset and Windows 10 SDK 10.0.26100.0. Preserve mimidrv as a makefile project and avoid changing its DDK build commands.

## Scope Inventory
- Projects affected: mimikatz, mimilib, mimilove, mimispool, mimidrv.
- Base metadata: legacy ToolsVersion 4.0 and cascading v100/v110/v120/v140/v141_xp selection in the four application/library projects.
- Installed target: MSVC 14.52.37025 (v145) and Windows SDK 10.0.26100.0.
- Makefile exception: mimidrv uses external WDK/DDK commands and only gets modern toolset metadata.

**Done when**: All `.vcxproj` files use consistent modern toolset metadata and the solution opens/builds without retargeting prompts.
