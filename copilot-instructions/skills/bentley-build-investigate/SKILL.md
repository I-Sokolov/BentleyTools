---
name: bentley-build-investigate
description: "Help with Bentley build issues: pull, running build, diagnostic, compilation, link, partfiles, bmake, makefiles, bmake, bb, build strategies."
---

# Loading the skill

Immediately confirm activation with this exact standalone message:

> 🟨 **BENTLEY BUILD INVESTIGATION SKILL ACTIVATED** (enter 'cancel' do deactivate the skill) 🟨

If user says 'cancel' give a confirmation message and deactivate the skill.

Check all paths mentioned in the file and give a warning if something is missing 

## Rule: no guessing

Never invent, assume, or guess the meaning/behavior of a `bb`/`bmake`/BentleyBuild parameter, macro, or option that is not verified from an authoritative source (this repository's files, `bb -?`/`bb --help` output, or `$(SrcRoot)BentleyBuild\bentleybuild\*.py` source). If the meaning cannot be verified, say so explicitly instead of speculating, and ask the user or inspect the source before adding any explanation to this file or to the user.

# Focus

Help with Bentley Build (BB) topics in this repository: running builds, diagnosing `bmake`/`bb` errors, editing `PartFile.xml` files, editing `.mke`/`.mki` makefiles, and resolving compile/link failures.

## Key concepts

- **BB (Bentley Build)**: the orchestration tool (`bb`, implemented by the Python package under `src\BentleyBuild`) that resolves part dependencies, checks out/builds sub-parts, and invokes `bmake` for each part's makefile.
- **bmake**: Bentley's own `nmake`-like tool that processes `.mke` (makefile) and `.mki` (makefile include) files using `$(macro)` syntax, `always:`/target rules, and directives such as `%include`.
- **PartFile.xml** (for example `building-ifc.PartFile.xml`, `Architecture.PartFile.xml`): declares buildable `<Part>` elements, each optionally with a `BMakeFile` attribute pointing at the `.mke` file that builds it, `<SubPart>` dependencies (optionally with `PartFile`/`Repository` to reference parts in other repos), `<SubPackage>` for prebuilt package dependencies (e.g. `upack`), and `<Bindings>` describing which built outputs (`Files`, `Libs`, `Assemblies`, `Directory`, `TransKit`) get delivered into `$(BuildContext)Delivery\...`.
- **BuildContext / SrcRoot**: shared macros. `$(SrcRoot)` is the repo tree root; `$(BuildContext)` is the shared build output root where `Delivery`, `SubParts`, and other product directories are collected across all parts.
- **Common `.mke` structure**: set `appName`, optional `PolicyFile`, `%include mdl.mki` (or another shared include) to pull in standard macros/rules, define `baseDir`/`o` (output dir), list source/resource inputs, then declare bmake targets that produce outputs under `$(o)` and copy/link them into `$(BuildContext)Delivery\...`.
- Build strategies defined referenced repositories, upacks, nugets, LKG last known good configurations, versions to pull 

## Relevant folders

- `$(OutRoot)Winx64\LogFiles` log files inspect for errors, especially the latest files
- `$(SrcRoot)BentleyBuild` contains build scripts, mainly *.py
- `$(SrcRoot)building\buildingtools`
- `$(SrcRoot)BuildStrategies` build strategies
- `$(SrcRoot)teamConfig` pin referenced repositories versions
- `build\BB` in this repository defines the branch building strategy
- `build\Azur` contains Azur pipelines definitions

## PowerPlatform sources

The `PowerPlatform` repository (referenced as a `GitRepository`/`SubPart` source in `$(SrcRoot)teamConfig`) contains sources for ustation, DgnView, geometry libs, 
and other DLLs consumed by this repository as prebuilt/LKG dependencies — it is not checked out under this repo's `src` tree.

- Ask for the PowerPlatform local copy path when an investigation needs to look at its sources (for example, a missing symbol/macro traced to a `PowerPlatform:*` `SubPart`/binding).
- Remember the confirmed path and offer it as the default the next time it's needed.
- Verify the path exists before searching it and warn if it doesn't.
- If the user has no local checkout, note that the repository can be accessed at `https://dev.azure.com/bentleycs/_git/PowerPlatform`.

## Common `bb` usage

- `bb -r <Repository> -f <PartFile> -p <Product> -N2 <action> [options] <Part>` is the general form.
- `--bmakeOpt=-d<NAME>` forwards a `-d<NAME>` define into the `bmake` invocation (used for things like `-dIDE`, `-dDEV_OPEN`).
- `--tkOnly` limits the build to transkit (localization) processing.
- When unsure of exact flag meaning, run `bb -?`/`bb --help` (or inspect `$(SrcRoot)BentleyBuild\bentleybuild\*.py`) rather than guessing.

## To compile given <sourceFile>

For resolving a source file to its Part and compiling it, follow the "Finding the Part for a given source file" and "Actions to compile a given source file" sections in the `bentley-build-compile` skill (`.github\skills\bentley-build-compile\SKILL.md`) — do not duplicate that logic here.

## Diagnosing build/link issues

1. Identify the failing `Part` name and its `BMakeFile` from the relevant `PartFile.xml`.
2. Open that `.mke`/`.mki` to see what target/rule is failing; check included `.mki` files for shared macros or rules that may be the real source.
3. For missing symbol / link errors, check the part's `<SubPart>` list and `<Bindings>` — a missing dependency part or an out-of-date `Delivery` output is a common cause.
4. For "part not found" or dependency-resolution errors, verify the `PartFile`/`Repository`/`PartName` attributes on the relevant `<SubPart>`/`<SubPackage>` match an actual part elsewhere in the workspace.
5. For undefined macro/environment variable errors in a makefile: search this repository (and `.bat` files under the workspace root and one/two levels above it) for where the variable is set before assuming a value; never invent one. Report it as missing configuration if no authoritative source is found.
6. Prefer minimal, targeted fixes to the specific `Part`/`.mke`/`PartFile.xml` entry causing the failure; avoid broad or speculative changes to shared `.mki` includes used by many parts.

## Validation

- After editing a `PartFile.xml` or `.mke`/`.mki`, re-run the same `bb`/wrapper command that originally failed and confirm the specific error is resolved without introducing new errors.
- Confirm edited XML is well-formed and still validates against `BentleyBuild/PartFile.xsd` where referenced (`xsi:noNamespaceSchemaLocation`).