# C++ Build Tools Upgrade Assessment

## Baseline
- Solution: mimikatz.sln
- Projects: mimikatz, mimilib, mimidrv, mimilove, mimispool
- Baseline build: successful in Visual Studio
- Installed MSVC: 14.52.37025
- Installed Windows 10 SDK: 10.0.26100.0

## Findings
- The C++ project files use legacy ToolsVersion 4.0 and a cascading XP-toolset selection ending in v141_xp.
- The projects still contain DDK2003 and ARM64 v141 fallback properties.
- ARM64 projects pin WindowsTargetPlatformVersion 10.0.17763.0.
- mimidrv is a makefile/WDK project and needs its own toolset compatibility review.
- The solution is already buildable, so the upgrade should modernize project metadata before addressing compiler/linker diagnostics.
