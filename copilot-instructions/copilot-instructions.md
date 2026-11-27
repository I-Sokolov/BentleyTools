
# Copilot Instructions for OpenBuildings, PowerPlatform, ProStructures and other Bentley products

## Repository and build system

Bentley-managed C++ and C# codebase.

The repository uses Bentley Build (BB). Native components use `.mke` and `.mki` makefiles. BB invokes MSBuild for .NET projects with Bentley-specific `/p:` properties.

Abbreviations:
- OBD is Open Building Designer
- PP is Power Platform
- PS is ProStructures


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

Avoid creating worktree, prefer to work on current branch.
Before creating a worktree, ask the user to confirm its folder name.
Use the branch name as the default folder name, replacing characters that are invalid or unsuitable in directory names.

## Relevant folders

- `$(SrcRoot)` — source tree root (includes a number of repositories and referenced packages in subfolders)
- `$(OurRoot)` - folder with output and intermediate files, everithing here created during bentley build compilation
- `$(OutRoot)Winx64\BuildContexts\<partFileName>` — context of compilation parts from given partFile with headers and libraries.
- `$(OutRoot)Winx64\Product\<ProductName>` — build results includes Configuration with datasets, worksets, and workspaces and OpenBuildingsDesigner with binaries
- If `$(SrcRoot)` or `$(OutRoot)` is not found in env, ask user and suggest as default 'bb\src' and 'bb\out' from repository folder folder
- To setup the environment 'env.bat' is used, it is usally called from upper folder '../*shell*.bat' to override or append configuration  
- Do not invent values. Report the missing configuration if no authoritative definition is found.
- Check all mentioned folders extist and warn user if not
- When searching for files, especially in output folder, (e.g. via recursive listing), account for symlinks and junctions (reparse points): 
  default recursive search tools do not follow them, so matches inside a linked/junctioned folder can be silently missed. 
  Detect reparse points along the search path (e.g. `(Get-Item $path -Force).Attributes` containing `ReparsePoint`) 
  and explicitly search inside their targets when relevant.
- Take into account bb\src conatains symlink back to this repository folder, for example 'bb\src\OpenBuildings' and this produce infinite loop of nested folders.


## Change and compile source file

1. Never modify a source file unless the user has explicitly asked for that specific change. If you want to change something (including as a follow-up after answering a question, investigating an issue, or a code review), describe the proposed change and ask the user for confirmation before editing.
2. Never start a build/compilation unless the user has explicitly asked for it. If you want to compile something (including after making an edit), ask the user to confirm before running the build.
3. A question from the user (e.g. "should X?", "what do you think about Y?", "why does Z happen?", "is this correct?") is a request for analysis/opinion only — it is NOT authorization to edit or compile. Answer the question in words first. Only treat it as authorization once the user gives an explicit instruction to proceed (e.g. "yes, do it", "please add it", "go ahead").