---
name: bentley-build-compile
description: compile a file with bentley build
---

# Loading the skill

Immediately confirm activation with this exact standalone message:

> 🟨 **BENTLEY BUILD COMPILE SKILL ACTIVATED** (enter 'cancel' to deactivate the skill) 🟨

If user says 'cancel' give a confirmation message and deactivate the skill.

Check all paths mentioned below (`$(SrcRoot)`, the makefile/PartFile candidates found, and `$(OutRoot)Winx64\LogFiles`) and give a warning if something is missing.

## Rule: no guessing

Never invent, assume, or guess the meaning/behavior of a `bb`/`bmake`/BentleyBuild parameter, macro, or option that is not verified from an authoritative source (this repository's files, `bb -?`/`bb --help` output, or `$(SrcRoot)BentleyBuild\bentleybuild\*.py` source). If the meaning cannot be verified, say so explicitly instead of speculating, and ask the user or inspect the source before adding any explanation to this file or to the user.

## Relevant folders

- `$(SrcRoot)` — repo tree root; search here for `.mke`/`.mki`, `*.csproj`/`*.vcxproj`, and `*.PartFile.xml` files.
- `$(OutRoot)Winx64\LogFiles` — inspect after a build to confirm success/failure, especially the latest files.
- `build\BB` in this repository defines the branch building strategy and how `bb` is invoked/initialized in this workspace.

## Environment prerequisite

`bb` must be run from a shell where BentleyBuild has been initialized for this workspace (see `build\BB`). If `bb` is not recognized or `$(SrcRoot)`/`$(OutRoot)` are undefined, do not guess values — report this as missing environment setup and ask the user how the build environment is normally activated here.

## Finding the Part for a given source file

*This is the canonical reference for resolving a source file to its BentleyBuild `Part`; other skills (e.g. `bentley-build-issue`) should link here instead of duplicating these steps.*

1. Find the `*.mke`/`*.mki` file that references/contains the source file.
2. If not found directly, search for the source file in a `*.csproj` or `*.vcxproj`, then find the `.mke` that builds that project file.
3. Going up the directory tree from that `.mke`, search `*.PartFile.xml` files for a `<Part>` element whose `BMakeFile` attribute matches the `.mke` file.
4. Take the `Name` of that `<Part>` and use it as the target for `bb re <Name>`.
5. If no `.mke`/`.csproj`/`.vcxproj` or matching `<Part>` can be found, stop and report this to the user as "Part not found" — do not guess a Part name.

## Actions to compile a given source file
1. Resolve the file to a Part name using "Finding the Part for a given source file" above.
2. Run `bb re <Name>`.
3. Validate: check the command's exit code and the newest file(s) under `$(OutRoot)Winx64\LogFiles` for errors; report success/failure explicitly to the user rather than assuming success.

## Actions to compile without a given file
Ask the user which files to compile. Suggest the 5 most recently modified tracked source files (e.g. via `git status`/`git diff --name-only` for uncommitted changes, or `git log` for recently committed ones) under the current repo as a default, and state which criterion/scope was used. Allow multiple selection.

## For multiple files
1. Resolve each file to a Part name (see above) and collect the results into a set, deduplicating Parts shared by multiple files.
2. Tell the user which distinct Parts will be built (so duplicates are visible before running).
3. For each Part in the set, run `bb re <Name>`.
4. Validate each build as in step 3 of "Actions to compile a given source file", and summarize which Parts succeeded/failed.