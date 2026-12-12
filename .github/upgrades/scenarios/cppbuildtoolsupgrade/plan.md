# C++ Build Tools Upgrade Plan

## Overview

**Target**: Modernize all C++ projects in mimikatz.sln for the installed MSVC toolchain.
**Scope**: Solution-wide project metadata and C++ build compatibility.

## Tasks

### 01-modernize-project-toolsets

Replace legacy cascading toolset and SDK metadata across all native C++ projects with the installed MSVC v145 toolset and Windows 10 SDK 10.0.26100.0. Preserve mimidrv as a makefile project and avoid changing its DDK build commands.

**Done when**: All `.vcxproj` files use consistent modern toolset metadata and the solution opens/builds without retargeting prompts.

---

### 02-solution-build-validation

Build the full solution and resolve any compiler or linker issues introduced by the modern toolchain. Verify each supported project configuration that can be built in the current environment.

**Done when**: The complete solution builds successfully with no unresolved build errors, and all warnings in modified projects are addressed or explicitly isolated as pre-existing external DDK behavior.
