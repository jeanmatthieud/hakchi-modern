# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Hakchi2 CE — a Windows desktop application (WinForms, .NET Framework 4.8) for managing games and mods on Nintendo Classic Mini consoles (NES/SNES Classic). The application communicates with the consoles over USB.

## Build requirements

**This is a Windows-only application.** The main project (`hakchi_gui`) targets `net48` with WinForms and requires Windows to build and run.

Prerequisites:
- Visual Studio 2022 with MSBuild
- .NET SDK 3.0+ (for tooling)
- NSIS 3.10 (for the installer project only)
- NuGet CLI

## Submodules

Clone with submodules — several libraries under `Libraries/` and the USB driver are git submodules:

```
git clone --recurse-submodules <repo>
# or after a plain clone:
git submodule update --init --recursive
```

## Building

**Restore packages first:**
```
nuget restore hakchi_gui.sln
```

**Build the full solution (including installer) via MSBuild:**
```
msbuild "Installer/Installer.vcxproj" /p:SolutionDir="<workspace>\" /p:SolutionPath="<workspace>\hakchi_gui.sln" "/p:Platform=Any CPU"
```

**Build just the main app:**
```
msbuild hakchi_gui.sln /p:Configuration=Debug /p:Platform="Any CPU"
```

### Configurations

| Configuration | Purpose |
|---|---|
| `Debug` | Default development build |
| `Release` | Production build |
| `Dumper` | Stripped-down build for ROM dumping tools only |

## Pre-build and post-build steps

The `PreBuild` target in `hakchi_gui.csproj` runs shell scripts via `tools/busybox`:
- Creates `hakchi_gui/ApiKeys/` directory and empty `TheGamesDB.txt`
- Generates `commit.txt`, `tag.txt`, `git-commits-since-last-tag.txt` from git

The `PostBuild` target copies contents of `GeneratedData/` into the output directory using busybox tar.

Language resource DLLs (`hakchi.resources.dll`) are moved from flat output into `languages/<locale>/` subdirectory by a post-build MSBuild target.

## API keys

`hakchi_gui/ApiKeys/TheGamesDB.txt` must exist (pre-build creates it empty). For box art scraping to work, populate it with a valid TheGamesDB API key. The file is gitignored.

## Running tests

`Scrapers.Test` targets `netcoreapp3.0` and can run on Linux/macOS:
```
dotnet test Scrapers.Test/Scrapers.Test.csproj
```

## Releases

CI triggers on all pushes. Tagged pushes (`refs/tags/*`) additionally create a draft GitHub Release with:
- `hakchi2-ce-<version>-installer.exe`
- `hakchi2-ce-<version>-portable.zip`

The version string is extracted by running `hakchi.exe --versionFormat {0} --versionFile <path>`.
