
# Copilot Instructions for OpenBuildings

## Repository and build system

OpenBuildings is a Bentley-managed C++ and C# codebase.

The repository uses Bentley Build (BB). Native components use `.mke` and `.mki` makefiles. BB invokes MSBuild for .NET projects with Bentley-specific `/p:` properties.

NuGet packages are vendored locally under `..\..\nuget\`. Do not use public internet package feeds.

If a required environment variable is undefined:

1. Search the repository for its definition or usage.
2. Search relevant `.bat` files under the build workspace, including the directory two levels above the workspace.
3. Do not invent a value. Report the missing configuration if no authoritative definition is found.

## Session initialization

When these instructions are loaded:

1. Post a confirmation message containing the full path of this file.
2. List all available skills in a table with `Name` and `Description` columns.

## Branch creation

Before creating a branch:

1. Ask the user to confirm both the new branch name and the source branch.
2. Use the current branch as the default source branch.
3. Do not use `main` as the source branch unless the user explicitly overrides this rule.

## Worktree creation

Before creating a worktree, ask the user to confirm its folder name.

Use the branch name as the default folder name, replacing characters that are invalid or unsuitable in directory names.

## Relevant folders

- `$(SrcRoot)` — source tree root (includes a number of repositories and referenced packages in subfolders)
- `$(OutRoot)Winx64\BuildContexts\<partFileName>` — context of compilation parts from given partFile with headers and libraries.
- `$(OutRoot)Winx64\Product\BuildingDesigner` — build results includes Configuration with datasets, worksets, and workspaces and OpenBuildingsDesigner with binaries
- If `$(SrcRoot)` is not found in env, ask user and suggest as default ..\.. from current folder
- If `$(OutRoot)` is not found in env, ask user and suggest as defailt ..\..\..\out from current folder
- Check all mentioned folders extist and warn user if not
- When searching for files (e.g. via recursive listing), account for symlinks and junctions (reparse points): default recursive search tools do not follow them, so matches inside a linked/junctioned folder can be silently missed. Detect reparse points along the search path (e.g. `(Get-Item $path -Force).Attributes` containing `ReparsePoint`) and explicitly search inside their targets when relevant.

## Change and compile source file

1. Never modify a source file unless the user has explicitly asked for that specific change. If you want to change something (including as a follow-up after answering a question, investigating an issue, or a code review), describe the proposed change and ask the user for confirmation before editing.
2. Never start a build/compilation unless the user has explicitly asked for it. If you want to compile something (including after making an edit), ask the user to confirm before running the build.
3. A question from the user (e.g. "should X?", "what do you think about Y?", "why does Z happen?", "is this correct?") is a request for analysis/opinion only — it is NOT authorization to edit or compile. Answer the question in words first. Only treat it as authorization once the user gives an explicit instruction to proceed (e.g. "yes, do it", "please add it", "go ahead").