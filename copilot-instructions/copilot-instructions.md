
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