# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a fresh **Unreal Engine 5.8** project named "WP01". It is a blank-slate project with no C++ source code, no custom content, and no source directory yet.

## Project Structure

- `WP01.uproject` — Project descriptor (EngineAssociation: 5.8, plugin: ModelingToolsEditorMode)
- `Config/` — Engine configuration INI files
- `Content/` — Asset directory (currently empty)
- `Intermediate/`, `Saved/`, `DerivedDataCache/` — UE-generated directories

## How to Work With This Project

This project must be opened and edited inside the **Unreal Editor** — there is no C++ build system, package.json, or Makefile. Key workflows:

- **Open project**: Launch Unreal Editor 5.8 and open `WP01.uproject`
- **Generate C++ project files**: Right-click `.uproject` → "Generate Visual Studio project files" (requires UE5 source/build tools installed)
- **Build**: Via Visual Studio after generating project files, or via Unreal Editor's File → Package
- **Cooking/Packaging**: In Editor via File → Package Project

## Configuration Highlights

- Default map: `/Engine/Maps/Templates/OpenWorld`
- Target hardware: Desktop, Maximum graphics performance
- SM6 shader model, DX12/Vulkan/Metal targeting
- Ray tracing enabled, Substrate material system enabled, Dynamic GI (Lumen) enabled
- Enhanced Input system configured as default input component
- CommonUI plugin active (button click handling enabled)

## Notes

- No `.cursorrules`, no `README.md`, no source code present — this is a brand-new project
- When C++ code is added, it will live in a new `Source/` directory at the project root
