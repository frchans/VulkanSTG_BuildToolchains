# VulkanSTG Toolchain (`vstg`) Code Guide

> A from-zero guide to the Toolchain project: a toolchain library and `vstg` command-line program built on C++17 alone, responsible for content validation, packing, replay inspection, shader compilation and project generation.

VulkanSTG is a toolsuite for making danmaku shoot 'em up games (STG). It consists of three projects: the editor (Designer), the engine, and the build toolchain. This document is about the third one: the code under `VulkanSTG_Designer/toolchain`. It builds a reusable C++17 library called `vstg_toolchains` and a command-line program called `vstg`. It does not render and it does not run game logic; it handles the engineering work around content before it enters the game and after the game has finished.

This guide assumes you can write simple programs (variables, loops, functions) but have not used C++, CMake, JSON or command-line tools seriously; every concept is explained in a sentence or two the first time it appears. Chapters 1–5 build the big picture, get the toolchain running and cover the prerequisites; Chapter 6 explains the code file by file; Chapters 7–10 walk through end-to-end flows and add a study path, frequently asked questions and a glossary. If you only want to get it running, jump to Chapter 2; if you want to read the code, follow the order in section 3.8.

## Table of contents

- [1. What the toolchain is](#1-what-the-toolchain-is)
  - [1.1 The third of three projects](#11-the-third-of-three-projects)
  - [1.2 What it actually does: six areas](#12-what-it-actually-does-six-areas)
  - [1.3 Why the Designer embeds it](#13-why-the-designer-embeds-it)
  - [1.4 What it does not do (boundaries)](#14-what-it-does-not-do-boundaries)
  - [1.5 Version, license and dependencies](#15-version-license-and-dependencies)
  - [1.6 One capability, one file, one command: a cross-reference table](#16-one-capability-one-file-one-command-a-cross-reference-table)
- [2. Quick start: build, run, test](#2-quick-start-build-run-test)
  - [2.1 What you need](#21-what-you-need)
  - [2.2 Build, run, test (the shortest path)](#22-build-run-test-the-shortest-path)
  - [2.3 Build options](#23-build-options)
  - [2.4 Windows / Linux / macOS](#24-windows--linux--macos)
  - [2.5 Install it and consume it from another CMake project](#25-install-it-and-consume-it-from-another-cmake-project)
  - [2.6 Command-line overview](#26-command-line-overview)
  - [2.7 How each subcommand is used](#27-how-each-subcommand-is-used)
  - [2.8 Exit codes](#28-exit-codes)
  - [2.9 Test suite](#29-test-suite)
  - [2.10 Four reminders for your first run](#210-four-reminders-for-your-first-run)
- [3. Prerequisites for complete beginners (read as needed)](#3-prerequisites-for-complete-beginners-read-as-needed)
  - [3.1 C++17 and std::filesystem](#31-c17-and-stdfilesystem)
  - [3.2 How a command-line program is structured](#32-how-a-command-line-program-is-structured)
  - [3.3 JSON and "structural validation"](#33-json-and-structural-validation)
  - [3.4 Binary formats: little-endian, alignment, CRC-32](#34-binary-formats-little-endian-alignment-crc-32)
  - [3.5 Invoking external programs](#35-invoking-external-programs)
  - [3.6 CMake: targets, installation and package export](#36-cmake-targets-installation-and-package-export)
  - [3.7 What a "self-building generated project" means](#37-what-a-self-building-generated-project-means)
  - [3.8 Suggested reading order](#38-suggested-reading-order)
  - [3.9 A quick C++ syntax reference](#39-a-quick-c-syntax-reference)
- [4. Repository map](#4-repository-map)
  - [4.1 The directory tree](#41-the-directory-tree)
  - [4.2 Public headers (`include/vstg/toolchains/`)](#42-public-headers-includevstgtoolchains)
  - [4.3 Implementation files (`src/`)](#43-implementation-files-src)
  - [4.4 Tests and fixtures (`tests/`)](#44-tests-and-fixtures-tests)
  - [4.5 `cmake/` and `third_party/`](#45-cmake-and-third_party)
  - [4.6 How it relates to the Designer and the engine](#46-how-it-relates-to-the-designer-and-the-engine)
  - [4.7 What is inside the build directory](#47-what-is-inside-the-build-directory)
- [5. Architecture and data flow](#5-architecture-and-data-flow)
  - [5.1 Layering](#51-layering)
  - [5.2 The two build targets: library and CLI](#52-the-two-build-targets-library-and-cli)
  - [5.3 Subsystem overview](#53-subsystem-overview)
  - [5.4 The diagnostics and error model](#54-the-diagnostics-and-error-model)
  - [5.5 The four data formats at a glance](#55-the-four-data-formats-at-a-glance)
  - [5.6 The project-generation pipeline](#56-the-project-generation-pipeline)
  - [5.7 Dependency rules](#57-dependency-rules)
  - [5.8 The full data flow of one command (`vstg validate`)](#58-the-full-data-flow-of-one-command-vstg-validate)
  - [5.9 How one failure travels through the layers into an exit code](#59-how-one-failure-travels-through-the-layers-into-an-exit-code)
- [6. Code walkthrough](#6-code-walkthrough)
  - [6.1 `include/vstg/toolchains` public headers](#61-includevstgtoolchains-public-headers)
  - [6.2 `src/main.cpp` — the command-line program](#62-srcmaincpp--the-command-line-program)
  - [6.3 `src/content_validator.cpp` — the content validator](#63-srccontent_validatorcpp--the-content-validator)
  - [6.4 `diagnostics.cpp` and `error.cpp` — diagnostics and errors](#64-diagnosticscpp-and-errorcpp--diagnostics-and-errors)
  - [6.5 General utilities — crc32 / file_util / path_util / string_util / bytes / process](#65-general-utilities--crc32--file_util--path_util--string_util--bytes--process)
  - [6.6 `pack_file.cpp` — the `.vstgpack` archive](#66-pack_filecpp--the-vstgpack-archive)
  - [6.7 `replay_file.cpp` — the `.vstgreplay` replay file](#67-replay_filecpp--the-vstgreplay-replay-file)
  - [6.8 `shader_compiler.cpp` — GLSL to SPIR-V](#68-shader_compilercpp--glsl-to-spir-v)
  - [6.9 `project_generator.cpp`: turning a template into a buildable game project](#69-project_generatorcpp-turning-a-template-into-a-buildable-game-project)
  - [6.10 `detail/project_generator_*`: four builders and a shared contract](#610-detailproject_generator_-four-builders-and-a-shared-contract)
  - [6.11 `project_scaffold.cpp`: the earlier, simpler scaffold](#611-project_scaffoldcpp-the-earlier-simpler-scaffold)
  - [6.12 `tests` — Using tests to prove what the toolchain does](#612-tests--using-tests-to-prove-what-the-toolchain-does)
  - [6.13 `tests/fixtures` — five kinds of test fixtures](#613-testsfixtures--five-kinds-of-test-fixtures)
  - [6.14 The build system and the CMake package configuration](#614-the-build-system-and-the-cmake-package-configuration)
  - [6.15 Third-party libraries and repository helper files](#615-third-party-libraries-and-repository-helper-files)
  - [6.16 Chapter 6 recap](#616-chapter-6-recap)
- [7. End-to-end flows](#7-end-to-end-flows)
  - [7.1 Flow one: "File → New Project" in the Designer](#71-flow-one-file--new-project-in-the-designer)
  - [7.2 Flow two: generating a project from the CLI with `vstg init`](#72-flow-two-generating-a-project-from-the-cli-with-vstg-init)
  - [7.3 Flow three: validate → build → pack](#73-flow-three-validate--build--pack)
  - [7.4 Flow four: inspecting, verifying and creating replays](#74-flow-four-inspecting-verifying-and-creating-replays)
  - [7.5 Flow five: shader compilation and embedding](#75-flow-five-shader-compilation-and-embedding)
  - [7.6 Flow six: how a generated project builds itself](#76-flow-six-how-a-generated-project-builds-itself)
  - [7.7 Flow seven: stringing the toolchain together in a CI script](#77-flow-seven-stringing-the-toolchain-together-in-a-ci-script)
  - [7.8 The life of content: one overview](#78-the-life-of-content-one-overview)
- [8. Study path and hands-on exercises](#8-study-path-and-hands-on-exercises)
  - [8.1 A four-week study path](#81-a-four-week-study-path)
  - [8.2 Suggested reading order](#82-suggested-reading-order)
  - [8.3 Hands-on exercises](#83-hands-on-exercises)
  - [8.4 Self-check list](#84-self-check-list)
- [9. Frequently asked questions (FAQ)](#9-frequently-asked-questions-faq)
  - [9.1 Building and environment](#91-building-and-environment)
  - [9.2 Commands and projects](#92-commands-and-projects)
  - [9.3 Formats and compatibility](#93-formats-and-compatibility)
  - [9.4 Using it as a library and extending it](#94-using-it-as-a-library-and-extending-it)
- [10. Glossary](#10-glossary)

## 1. What the toolchain is

In this chapter: first a one-line positioning, then the concrete problems the toolchain solves, and finally its boundaries. Knowing what it does not do makes the rest of the code much easier to read.

### 1.1 The third of three projects

VulkanSTG Designer is the editor, engine is the game engine, and toolchain is the toolchain. A simple way to remember the division of labour:

| Project | Responsible for | Analogy |
|---|---|---|
| Designer | Editing content, previewing, scheduling validation and builds | The workbench in a workshop |
| engine | Runtime: turns content into frames and sound | The engine of a car |
| toolchain | Content validation, packing, replay inspection, shader compilation, project generation | Quality control and the assembly line |

The toolchain is itself a complete CMake project named `vstg_toolchains`, and it produces two things:

- a library, `vstg_toolchains`, linked by other CMake projects under the target name `vstg::toolchains`;
- a command-line program, `vstg`, offering subcommands such as `vstg init`, `vstg validate` and `vstg pack`.

The library and the CLI are two faces of the same logic. The CLI is a thin shell: it parses arguments, calls the library, prints the result as text or JSON, and returns a process exit code based on the error category. Chapter 5 explains this layering.

In the Designer repository, `toolchain/` is a git submodule (another repository nested inside the main one) pointing at the standalone toolchain repository. The superproject pulls it in with `add_subdirectory(toolchain EXCLUDE_FROM_ALL)` and the Designer links `vstg::toolchains` directly. The same code is therefore both "published and installable on its own" and "embedded in the editor".

### 1.2 What it actually does: six areas

| Area | Main library components | CLI commands | What it does |
|---|---|---|---|
| Project generation | `ProjectGenerator`, `generateProject()` | `vstg init` | Creates a complete, standalone, self-building game project: `project.vstg.json`; schema-v2 `Content/` (one document of every type in the starter template, plus procedurally generated starter PNG art and WAV music); a runnable C++17 game in `Source/`; a `CMakeLists.txt` with engine discovery; CMake presets; build and run scripts; a README; a `.gitignore`; and an optional copy of the engine sources |
| Content validation | `ContentValidator` | `vstg validate` | Structural, type, range, enum, duplicate-id, orphan-file and cross-file reference checks for schema v2 (legacy v1 is also accepted): game manifest, project manifest, characters, backgrounds, dialogue, danmaku, stages, screens, stories, fonts, audio, bullet shapes/motions/lasers/advanced bullets, spell cards, game configuration and screen layout |
| Content packing | `PackFile` | `vstg pack`, `unpack`, `list`, `verify` | Builds deterministic `.vstgpack` v1 archives: sorted paths, 4-byte aligned payloads, a CRC-32 per entry, no timestamps; re-validates every path before extraction; verifies magic, bounds, paths and CRCs |
| Replays | `ReplayFile` | `vstg replay inspect`, `verify`, `create-fixture` | Reads and writes `.vstgreplay` v1 files (a fixed 160-byte header plus 8-byte input records), validates every format invariant and the CRC, prints flags, duration and button statistics; this library only inspects, it does not replay gameplay |
| Shaders | `ShaderCompiler` | `vstg shader` | Finds `glslc`/`glslangValidator` via `VSTG_SHADER_COMPILER`, `PATH`, then `$VULKAN_SDK/bin`, compiles GLSL to SPIR-V through a subprocess, and can emit a C++ header with a `constexpr unsigned char[]` embedding |
| Utilities and legacy scaffold | `Crc32`, `DiagnosticReport`, path/string/file helpers, `ProjectScaffold` | `vstg crc32` | CRC-32/IEEE, diagnostic reports, traversal-safe path handling, UTF-8 checks, glob matching, atomic file I/O; `ProjectScaffold` is the original v1 content scaffold kept for API compatibility (new projects should use `ProjectGenerator`) |

Two things are worth stating here. First, the authoritative definition of the content schema does not live in the toolchain; it lives in the engine's `engine/include/vstg/data/Types.hpp` and `engine/include/vstg/data/ContentDatabase.hpp`. The toolchain validates and generates exactly that model, so reading the toolchain means checking back against the engine's data types. Second, all content documents use schema v2: `formatVersion` is 2, each document has a stable `id`, and the keys correspond one-to-one to member names of engine structs (camelCase). Version 1 documents are still accepted; the v2 reader is a superset of the v1 reader.

### 1.3 Why the Designer embeds it

The toolchain is a library rather than a pile of scripts for one reason: the editor must reuse the same logic.

- **A single source of truth.** Validation rules are written once, so the editor panel and the command-line tool can never disagree. The Designer's validation service simply constructs a `ContentValidator` and runs it in-process (see `designer/framework/validation/ValidationService.cpp`).
- **No subprocesses.** Creating a project and validating content happen inside the editor process; errors travel back as return values and diagnostic reports rather than parsed command-line output. `generateProject()` is deliberately designed never to throw, because a Qt user interface should not be interrupted by a C++ exception.
- **Generated projects must really build.** `vstg init` does not write an empty template; it writes a full source tree including CMake, scripts, a runnable C++ game, content documents and binary assets. That capability is worth calling directly from the editor.
- **Testability.** The library API can be tested on its own; the CLI is just a consumer. The toolchain's own test suite (`tests/`) all links against the same library.
- **Independent distribution.** A CI script or third-party tool does not need Qt or the engine; a `vstg` binary is enough to validate, pack and inspect replays.

### 1.4 What it does not do (boundaries)

Beginners often imagine the toolchain as bigger than it is. Some explicit boundaries:

- **It does not render or simulate.** The replay module parses and validates files; it does not replay gameplay. Playback belongs to the engine.
- **It does not link Qt, the engine or Vulkan.** At build time it depends only on the C++17 standard library; `nlohmann/json` is vendored as a single header under `third_party/`. There is no GUI, network or external-process library dependency.
- **It does not read image or audio pixels.** Packing moves bytes; validation only checks that file-name references exist, not what a PNG contains; the starter art and music in generated projects are computed by fixed algorithms.
- **It is not a template repository.** The generator writes the content directly into the target directory, and the generated project references no file from the toolchain repository when it builds.
- **It does not promise that formats can change freely.** The maintenance guide requires format changes to update the reader, generator, validator and tests together; v1 layouts must never change silently.

One more distinction matters: `.vstgpack` is a distribution/archive format, read, written and verified by the toolchain. The engine's game runtime reads the extracted `Content/` directory, so packing is a release step, not the engine's loading format.

### 1.5 Version, license and dependencies

- **A single source of the version:** `set(VSTG_TOOLCHAINS_VERSION_STRING "Release 26.12.100")` at the top of `CMakeLists.txt`. CMake extracts the numeric part `26.12.100` with a regular expression and passes it to `project(VERSION ...)`; the display string is written into a generated `version.hpp`, which `vstg version` prints. The product line is called "toolchain 2.0".
- **Runtime dependencies:** the C++17 standard library. `nlohmann/json` 3.11.3 lives as a single header under `third_party/nlohmann/`, is used under the MIT license, and is only used by the library implementation — it **never** appears in the installed public headers.
- **Optional dependency:** only `vstg shader` needs `glslc` (shaderc / Vulkan SDK) or `glslangValidator` on the system. Without them, every other command and test still works, and the shader test skips itself.
- **License:** MIT, see `LICENSE` in the repository root.
- **Build requirements:** a C++17 compiler (MSVC 2019+, GCC 9+, Clang 10+) and CMake. The toolchain's own `CMakeLists.txt` requires CMake 3.21; the game projects it generates require only 3.20 or newer.

### 1.6 One capability, one file, one command: a cross-reference table

The first question when reading code is usually where to look when you want to change a behaviour. The table below gives the first answer; Chapter 6 expands every file.

| Capability | Public header | Main implementation | CLI | Test |
|---|---|---|---|---|
| Project generation | `project_generator.hpp` | `src/project_generator.cpp` + `src/detail/project_generator_*.cpp` | `vstg init` | `vstg_test_project_generator` |
| Content validation | `content_validator.hpp` | `src/content_validator.cpp` | `vstg validate` | `vstg_test_validator` |
| Archive | `pack_file.hpp` | `src/pack_file.cpp` | `vstg pack` / `unpack` / `list` / `verify` | `vstg_test_pack` |
| Replay | `replay_file.hpp` | `src/replay_file.cpp` | `vstg replay …` | `vstg_test_replay` |
| Shaders | `shader_compiler.hpp` | `src/shader_compiler.cpp` + `src/detail/process.*` | `vstg shader` | `vstg_test_shader` |
| Legacy scaffold | `project_scaffold.hpp` | `src/project_scaffold.cpp` | (none; superseded by `init`) | `vstg_test_scaffold` |
| Diagnostic model | `diagnostics.hpp` | `src/diagnostics.cpp` | the commands that support `--json` | shared by several tests |
| Errors and exit codes | `error.hpp` | `src/error.cpp` | the top-level `catch` and exit-code mapping | covered by all CLI behaviour |
| CRC-32 | `crc32.hpp` | `src/crc32.cpp` | `vstg crc32` | `vstg_test_crc32` |
| Path/string/file utilities | `path_util.hpp`, `string_util.hpp`, `file_util.hpp` | the matching `src/*.cpp` | (used indirectly by other commands) | `vstg_test_util` |

To use the table: find the capability, look at the public header (the interface) and the main implementation (where the code is), then use the test as a check — tests are usually the shortest runnable examples of how the API is meant to be used.

**Recap**

- The toolchain = the C++17 library `vstg_toolchains` + the `vstg` CLI, covering five business lines: project generation, content validation, packing, replays and shaders.
- It is embedded in the Designer as a git submodule; the Designer calls the library in-process, and the CLI uses the same API.
- It deliberately avoids Qt, the engine and Vulkan; "zero extra dependencies" is what makes it independently installable and testable.
- The authoritative content schema lives in the engine's `Types.hpp` / `ContentDatabase.hpp`; the toolchain is the validator and generator for that model.
- Capability, header, implementation, CLI and test have a stable correspondence; use the table in 1.6 to locate things before reading details in Chapter 6.

## 2. Quick start: build, run, test

In this chapter: get the toolchain to compile, run and pass its tests on your machine, and learn how to use every subcommand. The commands can be copied directly; explanations follow each block.

### 2.1 What you need

| Requirement | Details | Mandatory |
|---|---|---|
| C++17 compiler | MSVC 2019+, GCC 9+, or Clang 10+ | Yes |
| CMake | The toolchain itself requires 3.21+; generated game projects require 3.20+ | Yes |
| Build backend | Ninja recommended, but any CMake generator works | Recommended |
| `glslc` or `glslangValidator` | Needed only for `vstg shader`; all other commands and tests work without it | Optional |

Nothing else is required: `nlohmann/json` 3.11.3 ships with the repository under `third_party/`. If you only want to read the code, you can skip installing a compiler at first; nothing in Chapter 3 requires hands-on work.

### 2.2 Build, run, test (the shortest path)

```sh
cmake -S . -B /tmp/vstg_tc_build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build /tmp/vstg_tc_build
ctest --test-dir /tmp/vstg_tc_build --output-on-failure
```

Line by line:

1. `-S . -B <dir>` sets the source directory and the build directory (all build output goes into the build directory, leaving the source tree clean).
2. `-G Ninja` selects the Ninja generator and `-DCMAKE_BUILD_TYPE=Debug` selects a debug build (with symbols, easy to debug).
3. `cmake --build` performs the compilation and produces the library, CLI and test executables in the build directory.
4. `ctest --test-dir ... --output-on-failure` runs all tests; any failure prints its detailed output.

When the build finishes you get:

- `<build>/vstg` — the command-line program;
- `<build>/tests/vstg_test_*` — one executable per test.

Run the two safest commands first to confirm the environment:

```sh
/tmp/vstg_tc_build/vstg --help
/tmp/vstg_tc_build/vstg version
```

The real shape of `vstg version` output (the version string comes from `VSTG_TOOLCHAINS_VERSION_STRING` at build time):

```text
vstg Release 26.12.100
vstg_toolchains library Release 26.12.100 (C++17)
formats: vstgpack v1, vstgreplay v1, content schema v2 (reads v1)
```

### 2.3 Build options

| Option | Default | Meaning |
|---|---|---|
| `VSTG_TOOLCHAINS_BUILD_CLI` | `ON` in a top-level build | Build the `vstg` command-line program |
| `VSTG_TOOLCHAINS_BUILD_TESTS` | `ON` in a top-level build | Build and register the CTest suite |
| `VSTG_TOOLCHAINS_INSTALL` | `ON` | Generate install rules and CMake package files |
| `VSTG_TOOLCHAINS_WARNINGS_AS_ERRORS` | `OFF` | Treat warnings in this project's targets as errors (`-Werror` / `/WX`) |
| `VSTG_TEST_ENGINE_DIR` | auto-detected | Engine source tree used by the project-generator tests; derived from `../../engine` by default |
| `BUILD_SHARED_LIBS` | `OFF` | Build `vstg_toolchains` as a shared library when `ON` |

Two easily missed behaviours:

- When another project pulls the toolchain in with `add_subdirectory()`, tests default to off and the CLI defaults to off; the library is always built. This way an editor-like project is not forced to build tests and a command-line tool.
- `VSTG_TOOLCHAINS_SUBPROJECT_CLI` is the "build the CLI when used as a subproject" switch; it defaults to `OFF`.

### 2.4 Windows / Linux / macOS

**Windows (MSVC, multi-config generator):**

```bat
cmake -S toolchain -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
build\Release\vstg.exe version
```

Multi-config generators need `--config` (for building) and `-C` (for testing) to select the configuration.

**Linux (GCC / Clang):**

```sh
cmake -S toolchain -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --output-on-failure
```

**macOS (Homebrew toolchain):**

```sh
cmake -S toolchain -B build -G Ninja \
      -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_MAKE_PROGRAM="$(command -v ninja)" \
      -DCMAKE_CXX_COMPILER="$(command -v clang++)"
cmake --build build
ctest --test-dir build --output-on-failure
```

On macOS these explicit paths stop CMake from selecting the older toolchain bundled with Xcode.

### 2.5 Install it and consume it from another CMake project

Install into a chosen prefix:

```sh
cmake --install build --prefix /path/to/prefix
```

The installed layout:

```text
<prefix>/bin/vstg
<prefix>/include/vstg/toolchains/*.hpp
<prefix>/lib/libvstg_toolchains.a        (.so/.dylib when built shared)
<prefix>/lib/cmake/vstg_toolchains/vstg_toolchainsConfig.cmake
<prefix>/lib/cmake/vstg_toolchains/vstg_toolchainsConfigVersion.cmake
<prefix>/lib/cmake/vstg_toolchains/vstg_toolchainsTargets.cmake
<prefix>/share/doc/vstg_toolchains/{LICENSE,README.md}
```

Then consume it from any CMake project:

```cmake
cmake_minimum_required(VERSION 3.21)
project(my_tool LANGUAGES CXX)

find_package(vstg_toolchains 26 CONFIG REQUIRED)
add_executable(my_tool main.cpp)
target_link_libraries(my_tool PRIVATE vstg::toolchains)
```

Three details:

1. The version `26` comes from `project(VERSION 26.12.100)`; the package uses `SameMajorVersion` compatibility (compatible within the same major version). Writing `26` or omitting the version entirely both work.
2. `vstg::toolchains` is the namespaced name added at export time; the library target's own name is `vstg_toolchains`, and the alias in the build tree is `vstg::toolchains`.
3. The build tree is consumable too: the configure step writes `vstg_toolchainsConfig.cmake` and the exported `vstg_toolchainsTargets.cmake` into the build directory, so `find_package(vstg_toolchains CONFIG PATHS <build-dir> NO_DEFAULT_PATH)` can take the package straight from the build tree.

### 2.6 Command-line overview

```sh
vstg <command> [options]
vstg help <command>
vstg <command> --help
```

Conventions: **results and `--json` output go to stdout, errors and diagnostics go to stderr**. Error lines always start with `vstg: error: `. Running `vstg` with no arguments prints the global help and returns 0.

The global help lists every command:

```text
Commands:
  pack        Pack a content directory into a deterministic .vstgpack archive
  unpack      Extract a .vstgpack archive
  list        List archive entries with sizes and CRCs
  verify      Verify a .vstgpack archive (magic, bounds, paths, CRC)
  validate    Validate content JSON against the asset format specification
  replay      Inspect, verify or create .vstgreplay files
  shader      Compile GLSL to SPIR-V and optionally embed it as a C++ header
  init        Create a complete, self-building standalone game project
  crc32       Print the CRC-32 (IEEE) of a file
  version     Print version information
  help        Show help for a command
```

`--json` is available on `init`, `validate`, `list`, `verify`, `replay inspect` and `replay verify`; `--help` / `-h` work on every command.

### 2.7 How each subcommand is used

#### `vstg init` — generate a complete project

```sh
vstg init <directory> --name <Name> [options]
```

The most common form:

```sh
vstg init my_game --name "My Game" --engine ../VulkanSTG_Engine
```

- `--name` is required; when `--id` is omitted a random UUID v4 is generated.
- `--engine <dir>` records the engine source tree and **copies it into `vendor/VulkanSTG_Engine` by default**; use `--no-vendor` to record without copying, or `--vendor` to force copying.
- `--template starter` (default, a playable vertical slice) or `--template empty` (a blank content tree).
- `--layout` selects the game screen layout preset: `touhou_classic` (default), `touhou_wide`, `pc98_classic`, `full_canvas` or `custom`.
- `--width` / `--height` (default 960x720), `--tick-rate` (default 60), `--locales` and `--default-locale` control the initial values in the manifest.
- `--force` allows writing into a non-empty directory; `--json` prints a machine-readable result.

After running, it prints the created file list and a next-steps hint (the following is an excerpt of the output shape; `…` marks omitted lines):

```text
created 60 file(s) in my_game
  + project.vstg.json
  + Content/game.json
  …
next steps:
  vstg validate my_game
  cd my_game && ./scripts/build.sh && ./scripts/run.sh
```

#### `vstg validate` — validate content

```sh
vstg validate <projectDir|contentDir|file.json> [--json] [--strict]
```

The three input kinds are checked with different depth:

- **A project folder** (containing `project.vstg.json`): the project manifest is validated plus the content root it points at.
- **A content root** (containing `game.json`): full schema and cross-file checks for every schema-v2 document type.
- **A single `.json` file**: only that document's schema is checked; cross-file checks are reported as `info` saying they were skipped.

```sh
vstg validate my_game --strict
vstg validate my_game/Content
vstg validate my_game/Content/stages/stage_01.json
```

The default text output is one line per diagnostic followed by a summary line; `--strict` promotes warnings to failures:

```text
summary: valid (0 error(s), 0 warning(s), 28 file(s) checked)
```

The `--json` structure (real fields, numbers depend on the content):

```json
{
  "valid": true,
  "strict": false,
  "filesChecked": 28,
  "errorCount": 0,
  "warningCount": 0,
  "infoCount": 0,
  "issues": []
}
```

#### `vstg pack` — pack content

```sh
vstg pack <contentDir> -o <out.vstgpack> [--exclude <glob>]...
```

```sh
vstg pack my_game/Content -o build/content.vstgpack --exclude "*.md" --exclude "raw/**"
```

Key behaviours: it collects every **regular file** under `contentDir` using content-relative `/`-separated paths; symlinks are skipped; entries are sorted by path bytes; payloads are 4-byte aligned and zero-filled; every entry stores a CRC-32; no timestamps are written. The same input therefore always produces a byte-identical archive. `--exclude` is repeatable: `*` does not cross `/`, `**` does, `?` matches one character; a pattern without `/` also matches the base name.

#### `vstg unpack` — extract

```sh
vstg unpack <pack> -o <directory>
```

```sh
vstg unpack build/content.vstgpack -o extracted/
```

Before writing anything, every path is re-validated as if it might be hostile (not absolute, no `..`, no Windows reserved names, and so on), so an archive is safe to extract on any platform.

#### `vstg list` — list entries

```sh
vstg list <pack> [--json]
```

```text
$ vstg list build/content.vstgpack
Archive: build/content.vstgpack
Entries: 30 (2.1 MiB payload)

      SIZE  CRC32       PATH
       512  0x2b8e0f4c  game.json
      1024  0x9a1c7e33  backgrounds/bg_night.json
…
```

(Example output; the number of entries depends on your content.) `--json` prints the same information as a machine-readable object.

#### `vstg verify` — verify an archive

```sh
vstg verify <pack> [--json]
```

It checks the magic, version, `headerSize`, reserved fields, index offsets and sizes, payload alignment, per-entry bounds, duplicate or traversal-unsafe paths, and every payload CRC. Returns 0 when valid and 1 when not.

#### `vstg replay` — replay files

```sh
vstg replay inspect <file.vstgreplay> [--json]
vstg replay verify  <file.vstgreplay> [--json]
vstg replay create-fixture -o <file.vstgreplay> [options]
```

- `inspect` prints the header, flags, seed, content ids, difficulty, frame count, duration, payload CRC status and per-button usage counts, then the format validation result. A structurally readable but semantically invalid file still displays its header and returns 1.
- `verify` only validates; it returns 0 when valid.
- `create-fixture` writes a deterministic synthetic replay for tests and tools. Common options: `--frames` (default 600, maximum 1,000,000), `--seed` (decimal or `0x` hex), `--tick-rate`, `--difficulty` (0 Easy / 1 Normal / 2 Hard / 3 Lunatic), `--scenario idle|mixed|cleared`, and `--game-id` / `--stage-id` / `--character-id` (UTF-8, at most 32 bytes).

```sh
vstg replay create-fixture -o build/demo.vstgreplay --frames 900 --scenario mixed
vstg replay inspect build/demo.vstgreplay
```

#### `vstg shader` — compile GLSL

```sh
vstg shader <file.vert|file.frag|file.comp> [-o <out.spv>] \
            [--embed-header <out.hpp> [--name <identifier>]]
```

At least one of `-o` and `--embed-header` must be given. Compiler discovery order: the `VSTG_SHADER_COMPILER` environment variable (a full executable path), then `glslc` on `PATH`, then `glslangValidator`, then the same names under `$VULKAN_SDK/bin`. Compilation runs as an explicit argument vector with no shell, so paths containing spaces are safe; the output is sanity-checked (SPIR-V magic `0x07230203`, length a multiple of 4).

```sh
vstg shader shaders/triangle.vert -o build/triangle.vert.spv \
    --embed-header build/triangle_vert.hpp --name triangle_vert
```

The generated embed header contains `namespace vstg::embedded::shaders`, `inline constexpr unsigned char triangle_vert[]` and `inline constexpr std::size_t triangle_vertSize`. It returns 4 when no compiler is found and 5 when compilation fails.

#### `vstg crc32` and `vstg version`

```sh
vstg crc32 content/game.json     # prints one lowercase 32-bit value prefixed with 0x
vstg version                     # equivalent to vstg --version
```

### 2.8 Exit codes

| Exit code | Meaning |
|---:|---|
| `0` | Success |
| `1` | An artifact or content failed validation/verification (also used for internal errors) |
| `2` | Usage error: bad arguments, unknown command/option, invalid value |
| `3` | I/O error: missing/unreadable file or directory, write failure |
| `4` | External tool missing (no GLSL compiler found) |
| `5` | External tool failed (shader compiler reported an error) |

These exit codes are not ad hoc: every failure in the library is reported as an `Error` carrying an `ErrorKind` category, and `exitCodeFor()` maps the category to the value above (`Io→3`, `Usage→2`, `ExternalTool→4`, `Process→5`, `Format`/`Validation`/`Internal→1`). Scripts can match on the exit code instead of parsing English error messages.

### 2.9 Test suite

`ctest` registers 10 tests: 8 standalone test executables plus 2 CLI smoke tests.

| Test | What it covers |
|---|---|
| `vstg_test_crc32` | Published CRC-32 vectors, streaming versus one-shot, empty input |
| `vstg_test_util` | UTF-8 validation, traversal-safe path rules, glob matching, slugs, identifiers, `safeJoin` |
| `vstg_test_pack` | Sorted determinism, exclude rules, header/index layout, alignment, round-trip, CRC corruption detection, malformed archives |
| `vstg_test_replay` | Header layout and CRC, round-trip, statistics, empty replays, structural/semantic rejection, writer validation |
| `vstg_test_validator` | Valid/invalid v1 fixtures, cross references, duplicate ids, orphans, strict mode, textures, parse errors |
| `vstg_test_scaffold` | The legacy `ProjectScaffold` tree, force behaviour, custom ids, pack round-trip |
| `vstg_test_shader` | Compiler discovery, real SPIR-V compilation and header embedding, failure paths; skips automatically when no compiler is installed |
| `vstg_test_project_generator` | Complete generated tree, strict validation of every generated JSON, deterministic output, invalid specs, the Designer non-throwing API, engine vendoring, layout presets |
| `vstg_cli_version` | `vstg version` runs |
| `vstg_cli_help_init` | `vstg help init` runs |

The tests never touch the network and need no GUI. `vstg_test_project_generator` also contains an end-to-end integration check (configure and build a generated project, then run `--smoke`), skipped by default; it runs only with `VSTG_TOOLCHAINS_RUN_INTEGRATION=1` and a graphical session.

### 2.10 Four reminders for your first run

1. **`vstg shader` returning 4 is not a bug**: there really is no GLSL compiler on the machine. Install shaderc/Vulkan SDK or set `VSTG_SHADER_COMPILER`.
2. **Point `ctest` at the build directory**: use `--test-dir <build-dir>` instead of running it from the source tree.
3. **A CMake that is too old fails during configuration**: the toolchain requires 3.21 and generated game projects require 3.20.
4. **The input kind matters for `validate`**: a content root must contain `game.json`; a Designer project folder must contain `project.vstg.json`; a single JSON file skips cross-file checks.

**Recap**

- Three commands are enough to build and pass the tests; the outputs are the `vstg` CLI and 10 CTest tests.
- The library can be installed and consumed by any CMake project through `find_package(vstg_toolchains)` + `vstg::toolchains`.
- Ten subcommands cover project generation, validation, pack/unpack/list/verify, replay inspection, shader compilation and CRC-32.
- Exit codes `0`–`5` are a stable interface derived from the library's `ErrorKind` mapping.

## 3. Prerequisites for complete beginners (read as needed)

In this chapter: no specific project code, only the concepts you will meet again and again while reading it. Skip what you already know; if C++, the command line, binary formats or CMake are new to you, read at least 3.2, 3.4 and 3.6.

### 3.1 C++17 and std::filesystem

The whole toolchain is written in **C++17**. `CMakeLists.txt` sets `CMAKE_CXX_EXTENSIONS OFF`, meaning standard C++ only, no compiler-specific extensions. The C++17 features used most in this project are:

- `std::filesystem::path`: represents filesystem paths. It knows more than `std::string` — what a parent directory is, what an extension is, how to join paths — and handles `/` versus `\` across platforms. The project uses it in public interfaces and internal implementations.
- `std::string_view`: a read-only view of a string that does not copy characters; handy for passing arguments.
- `enum class`: a scoped enumeration such as `ErrorKind::Io` that cannot collide with names from other enums.
- `[[nodiscard]]`: tells the compiler "do not drop this return value"; dropping the object returned by `PackFile::load()`, for example, produces a warning.
- `inline constexpr` variables: since C++17 you can define constants directly in headers, such as the replay format's `kReplayVersion` and `kReplayHeaderSize`.
- `namespace vstg::toolchains { ... }`: the C++17 nested-namespace syntax.

`std::filesystem` has two error-handling styles: throw (`std::filesystem::filesystem_error`) or pass a `std::error_code`. Much of this code uses the `std::error_code` form and then wraps failures in its own `vstg::toolchains::Error`, so the error category stays under control and can be mapped to a process exit code.

### 3.2 How a command-line program is structured

`src/main.cpp` is a textbook "subcommand-style" command-line program. Keep this skeleton in mind before reading it:

1. Copy every `argv` entry into a `std::vector<std::string>` so later handling is safer.
2. Check whether the first argument is a global option (`--help`, `--version`, `help`).
3. Otherwise treat the first argument as the subcommand name and look it up in a "command → handler" dispatch table.
4. Each `commandXxx()` function parses its remaining arguments, calls the library, prints the result and returns an exit code.
5. The top level wraps everything in `try { ... } catch (const Error &e) { ... }`: print `vstg: error: <message>` to stderr, then `return exitCodeFor(e.kind())`.

Argument parsing is also hand-written rather than delegated to a third-party library: an `OptionSpec` table describes "does this option have short and long names, does it take a value, can it repeat". A hand-written parser means zero dependencies and error messages that match this tool exactly; the price is handling every detail yourself (repeated options, missing values, invalid numbers).

Beginners can start with the last fifty lines of `main()` — the most complete example of "entry point + dispatch + error handling" — and then go back to the individual command functions.

### 3.3 JSON and "structural validation"

All content documents are JSON (JavaScript Object Notation): objects `{}`, arrays `[]`, strings, numbers, booleans. It allows no comments, and files must be UTF-8.

The "schema validation" in this project does not load a JSON Schema file; the rules are hand-written in C++ field by field: does the field exist, is the type right (string or object), is the number in range, is the enum value known, is the array shape correct, does a cross-file reference exist, is an id duplicated. The result is not a plain true/false but a set of **diagnostics**:

```text
error [schema.missingField] Content/stages/stage_01.json#/waves/0/pattern: required field "pattern" is missing
```

Every line contains: severity (error / warning / info), a stable diagnostic code (`schema.missingField` — scripts should match this rather than the human-readable message), the file path, a JSON pointer (the `#/waves/0/pattern` style that says where inside the document, formally RFC 6901) and explanatory text. One run collects every issue instead of stopping at the first one, which is the whole point of the "report" API.

Why separate errors from warnings: an error makes content genuinely unusable; a warning is suspicious but possibly intentional, such as a file name that differs from its id or a document nothing references. `--strict` treats warnings as failures.

### 3.4 Binary formats: little-endian, alignment, CRC-32

The toolchain handles two binary files: `.vstgpack` archives and `.vstgreplay` replays. Four concepts are enough to read that code:

- **Bytes and integer widths**: `u16` is an unsigned 2-byte integer, `u32` is 4 bytes, `i64` is a signed 8-byte integer. `src/detail/bytes.hpp` offers small helpers such as `appendU16`/`readU32` that write integers byte by byte into a `std::vector<std::uint8_t>`.
- **Little-endian**: when a multi-byte integer is stored, the least significant byte comes first. A file written this way reads back as the same number on x86 and ARM; "all integers are little-endian" in a format description means exactly this.
- **Magic**: fixed bytes at the start of a file that identify the format at a glance. `.vstgpack` starts with the ASCII bytes `VSTGPACK`; `.vstgreplay` starts with `VSTGRPLY`. A reader checks the magic first and reports "not this format" immediately if it does not match.
- **Alignment**: starting later data at an offset that is a multiple of a chosen number (here 4) makes reading easier. The packer inserts zero bytes between payloads and requires that padding to be all zero — this is what makes identical input produce a byte-identical output.

**CRC-32** is a fast checksum (cyclic redundancy check): it "divides" a byte sequence by a fixed polynomial, bit by bit, yielding a 32-bit value. It catches most accidental corruption during transfer or storage. This project uses IEEE 802.3 CRC-32 (the same polynomial as zlib and PNG, `0xEDB88320`). Two memorable test values: an empty input is `0x00000000`, and the string `"123456789"` is `0xCBF43926`. Every pack payload and the replay input area carry a CRC; the reader recomputes it and reports "data corrupted" on a mismatch.

### 3.5 Invoking external programs

`vstg shader` has to call the system's GLSL compiler; this is the only place in the toolchain that starts another process. Two decisions matter:

1. **No shell.** Instead of building a command string and handing it to `sh -c`, the executable and the argument array go straight to the operating system: `fork` + `execvp` on POSIX, and `CreateProcessA` with MSVCRT-style quoting on Windows. Paths containing spaces, quotes or `&` therefore behave predictably, and there is no command-injection risk.
2. **Capture, do not guess.** The child's standard output and standard error are captured together and read back after it exits. If it cannot be started or exits non-zero, the compiler's output is attached to an `ErrorKind::Process` exception.

A textbook note: code that runs external commands usually also considers environment variables (here `VSTG_SHADER_COMPILER`), search paths (`PATH`, then `$VULKAN_SDK/bin`) and timeouts. **This project does not implement a timeout**; the child is waited for until it exits. That is fine for a short compile, but if the external program hangs, the call hangs too. It is a reasonable trade-off; just be aware of it when reading the code.

### 3.6 CMake: targets, installation and package export

If you have never written CMake, four ideas are enough to start:

- **A target** is the unit of a build. `add_library(vstg_toolchains ...)` creates a library target and `add_executable(vstg ...)` creates an executable target. A target carries its own source files, include directories and compile options.
- **PUBLIC versus PRIVATE include directories** decide who inherits a dependency. `target_include_directories(vstg_toolchains PUBLIC include ...)` means projects linking it can also `#include <vstg/toolchains/pack_file.hpp>`; PRIVATE stays internal.
- **Generator expressions** `$<BUILD_INTERFACE:...>` and `$<INSTALL_INTERFACE:...>`: in the build tree the target points at the source `include/`; after installation it points at the install prefix's `include/`. This is what lets one target both build directly and be exported.
- **Package export and find_package**: `install(TARGETS ... EXPORT ...)` records target information, and `configure_package_config_file` plus `write_basic_package_version_file` generate the two configuration files. When another project writes `find_package(vstg_toolchains CONFIG)`, CMake finds `vstg_toolchainsConfig.cmake`, which loads `vstg_toolchainsTargets.cmake`; the `vstg::toolchains` target then becomes available.

Two smaller concepts: an `ALIAS` (`add_library(vstg::toolchains ALIAS vstg_toolchains)`) gives one target two names, and the `vstg::` prefix is a common convention for exported third-party packages; `GNUInstallDirs` provides standard installation directory variables such as `CMAKE_INSTALL_BINDIR` and `CMAKE_INSTALL_LIBDIR` instead of hard-coding paths that would be wrong on Windows.

### 3.7 What a "self-building generated project" means

It is easy to mistake what `vstg init` produces for "copied template files". In reality it is a complete, independently buildable C++ project:

- its own `CMakeLists.txt`: finds the engine source tree, adds the engine as a subdirectory, builds the game in `Source/` and outputs to `Builds/{preset}/bin/`;
- `CMakePresets.json` (debug / release presets) and `scripts/build.sh|.bat` / `run.sh|.bat` (which check that CMake exists and fail loudly instead of hiding errors);
- `cmake/ProjectDefaults.cmake`: records the engine path used at generation time as a fallback;
- `Content/` (schema-v2 content plus PNG textures and WAV music) and `Source/` (a C++17 game using the engine's public headers);
- `project.vstg.json`: the entry point the Designer recognises when opening a project.

"Self-building" means: as long as the machine has a C++17 compiler, CMake 3.20+ and the engine sources (or the vendored engine copy inside the project), running `scripts/build.sh` in that directory builds the game with no toolchain repository present. The generated CMake file documents its engine discovery order in the header comment: `-DVSTG_ENGINE_DIR` → environment variable → recorded default path → the `vendor/` copy.

### 3.8 Suggested reading order

A good order, matching the organisation of Chapter 6:

1. The map in Chapter 4, to know which directory owns what;
2. The public headers in `include/vstg/toolchains/*.hpp` — read the interfaces before the implementations;
3. One small but complete business line: `crc32` → `pack_file` → `replay_file`;
4. `content_validator.cpp` (the largest file, and the one closest to actual content);
5. `project_generator.cpp` and its `detail/` implementations (large, but clearly structured);
6. `main.cpp` last, to connect the library and the CLI.

### 3.9 A quick C++ syntax reference

This is not a C++ tutorial; it is a "glance here while reading the project" table. Every example comes from real code in the repository (sometimes shortened).

| Syntax | One-line explanation | Example in this project |
|---|---|---|
| `std::filesystem::path` | represents a path; supports joining, parent, extension | `std::filesystem::path directory;` (`ProjectGenerationOptions`) |
| `std::string_view` | read-only string parameter type that does not copy characters | `std::string_view relativePath` (`path_util.hpp`) |
| `std::uint8_t` / `std::uint32_t` | fixed-width unsigned integers; required for binary formats | `std::uint32_t crc32` (`PackFile::Entry`) |
| `std::vector<std::uint8_t>` | a byte array, used to hold serialized output | `std::vector<std::uint8_t> serialize() const;` (`pack_file.hpp`) |
| `enum class` | scoped enumeration that avoids name clashes | `enum class ErrorKind { Io = 0, … }` (`error.hpp`) |
| `[[nodiscard]]` | the return value must not be silently ignored | `[[nodiscard]] static PackFile load(...)` (`pack_file.hpp`) |
| `inline constexpr` | defines a compile-time constant in a header | `inline constexpr std::uint16_t kReplayVersion = 1;` (`replay_file.hpp`) |
| `static` member function | belongs to the type, callable without an object | `static PackFile buildFromDirectory(...)` |
| `throw` / `try` / `catch` | throwing and catching exceptions | `throw Error(ErrorKind::Usage, "...")`; `catch (const Error &error)` (`main.cpp`) |
| `std::move` | transfers an object instead of copying it; avoids large copies | `const ReplayFile replay(std::move(header), makeFixtureInputs(frames, scenario));` (`main.cpp`) |
| `auto` | let the compiler deduce the type | `const auto *bytes = static_cast<const std::uint8_t *>(data);` (`detail/bytes.hpp`) |
| `static_cast<T>` | explicit, checked type conversion | `static_cast<std::uint8_t>(value & 0xFFu)` (`detail/bytes.hpp`) |
| `std::error_code` | an error-code style that does not throw | `std::filesystem::exists(path, error)` |
| range `for` | iterate over a container | `for (const Diagnostic &diagnostic: diagnostics_)` (`diagnostics.cpp`) |
| lambda | a small function written in place; common in validation logic | `const auto readReferenceList = [&](const char *key, Kind target, const char *label)` (`content_validator.cpp`) |
| `namespace a::b { }` | the C++17 nested namespace definition | `namespace vstg::toolchains { ... }` |

When you meet unfamiliar syntax, check this table first; look up the C++ reference only if it is not here. Note that the project does **not** wrap control flow in macros and does not use third-party template metaprogramming — the style is deliberately plain.

**Recap**

- The toolchain uses only C++17 standard-library features: `filesystem`, `string_view`, `enum class`, `[[nodiscard]]`, `inline constexpr`.
- The CLI follows the classic structure "parse arguments → dispatch subcommands → call the library → return an exit code by error category", with no third-party parser.
- Content validation is hand-written rules producing diagnostics with stable codes, JSON pointers and severities; `--strict` promotes warnings to failures.
- The four keywords of the binary formats are little-endian, magic, alignment and CRC-32; external tools are invoked with an explicit argument vector, without a shell.
- CMake targets, PUBLIC/PRIVATE, generator expressions and package export are what let this library be consumed with `find_package`; a generated project is "self-building" because it ships with its own CMake, scripts, sources and content.
- The syntax reference in 3.9 collects the C++ forms you will meet most often; come back to it while reading Chapter 6.

## 4. Repository map

In this chapter: two maps — one of "which file lives where", one of "how these files relate to the Designer and the engine". All paths are relative to the toolchain repository root `toolchain/` unless stated otherwise.

### 4.1 The directory tree

```text
toolchain/
├── CMakeLists.txt                 project definition, version, options, library and CLI targets, install/export rules
├── cmake/
│   ├── version.hpp.in             version header template (generates version.hpp at configure time)
│   └── vstg_toolchainsConfig.cmake.in   package config loaded by find_package
├── include/vstg/toolchains/       public, installable headers (the external contract)
├── src/                           library implementations (not installed) plus main.cpp (the CLI)
│   └── detail/                    internal details (bytes, process, four generator template blocks)
├── tests/                         CTest suite + fixtures/ sample data
├── third_party/nlohmann/          vendored json.hpp and the MIT license
├── third_party/README.md          provenance and upgrade instructions for third-party code
├── README.md                      the most complete reference (features, build, CLI, formats, tests, release)
├── LICENSE                        MIT license
└── .gitignore                     ignores build output, archives, replays, SPIR-V and similar
```

### 4.2 Public headers (`include/vstg/toolchains/`)

These headers are copied into the install prefix's `include/` by the install rules; they are the toolchain's external contract.

| File | Lines (approx.) | Purpose |
|---|---:|---|
| `content_validator.hpp` | 97 | `ContentValidationOptions`, `ValidationReport`, `ContentValidator`: validate a content root or a single document |
| `crc32.hpp` | 50 | The `Crc32` class and the `crc32()` free function: CRC-32/IEEE with streaming support |
| `diagnostics.hpp` | 83 | `Severity`, `Diagnostic`, `DiagnosticReport`: the report model every check funnels into |
| `error.hpp` | 59 | `ErrorKind` (7 categories), the `Error` exception and `exitCodeFor()` |
| `export.hpp` | 19 | The `VSTG_TOOLCHAINS_API` export/import macro (needed for shared builds) |
| `file_util.hpp` | 35 | `readFileBytes`, `writeFileBytes` and other atomic file I/O helpers |
| `pack_file.hpp` | 148 | `PackFile`: `.vstgpack` v1 codec, building, verification and extraction |
| `path_util.hpp` | 61 | Traversal safety, `safeJoin`, glob matching, recursive collection of regular files |
| `project_generator.hpp` | 253 | `ProjectGenerator`, `generateProject`, `ProjectSpec`, `ProjectGenerationOptions` |
| `project_scaffold.hpp` | 75 | The legacy `ProjectScaffold` (minimal v1 content tree only, kept for compatibility) |
| `replay_file.hpp` | 187 | `ReplayFile`, `ReplayHeader`, `ReplayInput`, button and flag constants |
| `shader_compiler.hpp` | 104 | `ShaderCompiler`: locating the external compiler, compiling GLSL, emitting embed headers |
| `string_util.hpp` | 52 | UTF-8 validation, `slugify`, `sanitizeIdentifier`, hex/timestamp formatting |
| `version.hpp` (generated at build time) | 23-line template | `versionMajor/Minor/Patch` and `versionString` |

Two things to notice when reading the public headers: every class or function comment states which `ErrorKind` it throws; and most query-style interfaces return a `DiagnosticReport` instead of throwing, because "the content has a problem" is a normal result, not a program error.

### 4.3 Implementation files (`src/`)

| File | Lines (approx.) | Role |
|---|---:|---|
| `main.cpp` | 1,285 | The `vstg` CLI: help text, hand-written argument parsing, command dispatch, JSON output, exit codes |
| `content_validator.cpp` | 2,949 | The largest file: all schema v2/v1 validation rules and cross-file checks |
| `project_generator.cpp` | 642 | Generator entry point: spec validation, identity creation, directory orchestration, engine vendoring |
| `pack_file.cpp` | 408 | `.vstgpack` reading/writing, deterministic building, CRC verification, extraction |
| `replay_file.cpp` | 543 | `.vstgreplay` reading/writing, header/record encoding, statistics, verification |
| `shader_compiler.cpp` | 312 | Compiler discovery, subprocess invocation, SPIR-V sanity checks, embed header generation |
| `project_scaffold.cpp` | 356 | The legacy minimal content scaffold |
| `path_util.cpp` | 249 | Safe-path rules, glob implementation, directory traversal |
| `string_util.cpp` | 169 | UTF-8, slugs, identifiers and formatting utilities |
| `file_util.cpp` | 133 | Atomic writes (temporary file + rename) and read/write wrappers |
| `diagnostics.cpp` | 125 | Diagnostic counting and JSON/text rendering |
| `error.cpp` | 66 | `Error` implementation, `ErrorKind` names, exit-code mapping |
| `crc32.cpp` | 51 | CRC-32 table and incremental computation |
| `src/detail/bytes.hpp` | 73 | Small little-endian byte helpers (internal header, not installed) |
| `src/detail/process.hpp` / `.cpp` | 31 / 225 | A minimal subprocess runner: explicit argv, merged output capture, no shell |
| `src/detail/project_generator_detail.hpp` | 76 | Internal interface contract between the generator's pieces |
| `src/detail/project_generator_content.cpp` | 1,443 | Generates the contents of the schema-v2 JSON documents |
| `src/detail/project_generator_source.cpp` | 1,929 | Generates the C++ game sources in `Source/` |
| `src/detail/project_generator_build.cpp` | 755 | Generates CMake, presets, scripts, README and `.gitignore` |
| `src/detail/project_generator_assets.cpp` | 502 | Procedurally generates the starter PNG textures and WAV audio |

Line counts are only a hint about which files are large; do not memorise them as exact values. The real point is Chapter 6: what problem each file solves and how its key functions work together.

### 4.4 Tests and fixtures (`tests/`)

- `tests/CMakeLists.txt`: defines the test support library `vstg_test_support`, the 8 test executables and the 2 CLI smoke tests, and passes the fixtures directory to the tests through the compile definition `VSTG_TEST_FIXTURES_DIR`.
- `tests/test_harness.hpp` / `.cpp`: a tiny test tool (assertions, counters, failure output) with no third-party framework.
- The 8 `test_*.cpp` files: crc32, util, pack, replay, validator, scaffold, shader and project_generator.
- `tests/fixtures/`: three content fixture sets (`valid_content`, `invalid_content`, `warnings_content`), single-document invalid JSON files under `invalid/`, and two shader sources (`shaders/triangle.vert`, `broken.vert`). Binary artifacts are never committed; tests generate them in temporary directories at run time.

### 4.5 `cmake/` and `third_party/`

- `cmake/version.hpp.in`: the `configure_file(@ONLY)` template that expands CMake version variables into a C++ header.
- `cmake/vstg_toolchainsConfig.cmake.in`: a three-line package config template — load the targets file, call `check_required_components`.
- `third_party/nlohmann/json.hpp`: the single-header JSON library used by the validator, the generator and diagnostic output.
- `third_party/README.md`: records the version (3.11.3), license (MIT), why it is vendored (offline builds, no system packages) and how to upgrade it.

### 4.6 How it relates to the Designer and the engine

| Relationship | How it shows up |
|---|---|
| With the Designer (embedded) | The Designer repository keeps `toolchain/` as a git submodule and builds it with `add_subdirectory(toolchain EXCLUDE_FROM_ALL)`; `designer/framework/project/Project.cpp` calls `vstg::toolchains::generateProject()`; `designer/framework/validation/ValidationService.cpp` uses `ContentValidator` in-process; the version shown in the Designer's About dialog comes from the `VSTG_TOOLCHAIN_VERSION` variable the toolchain sets in the parent scope |
| With the engine (formats and data model) | The content schema is defined by the engine's `engine/include/vstg/data/Types.hpp` and `ContentDatabase.hpp`; the game inside a generated project uses only the engine's public headers; the 160-byte `.vstgreplay` layout also has an independent implementation in `engine/src/replay/Replay.cpp` (recording and playback), so both sides must keep the same format |
| With CLI users (standalone) | After installation, only the `vstg` executable, the public headers and the static/shared library are needed; CI or third-party tools do not need Qt, the engine or Vulkan |

One easily confused point: the toolchain **does not compile the game itself**. It generates a project, and the project builds itself with CMake; the toolchain is only responsible for writing everything the build needs, correctly.

### 4.7 What is inside the build directory

Outside the source tree, CMake generates a set of files in the build directory. Knowing them helps you answer "where is the library, where is the generated version header, where are the tests":

```text
<build>/
├── vstg                          the CLI executable
├── libvstg_toolchains.a          the static library (.so / .dylib when built shared; Debug builds add a d suffix)
├── generated/vstg/toolchains/version.hpp   the version header generated at configure time
├── vstg_toolchainsConfig.cmake             build-tree package config (for find_package)
├── vstg_toolchainsConfigVersion.cmake
├── vstg_toolchainsTargets.cmake            the exported target information
├── tests/vstg_test_*             one executable per test
├── CMakeCache.txt  CMakeFiles/   CMake's own cache and intermediate files
└── Testing/                      ctest run records
```

Two easy traps: a Debug build's library file name carries a `d` suffix (from `CMAKE_DEBUG_POSTFIX`), so `libvstg_toolchainsd.a` is not a typo; and multi-config generators (such as Visual Studio) put executables in a `<build>/<config>/` subdirectory, so both the command line and `ctest` need `--config` / `-C` to pick the configuration.

**Recap**

- There are 13 public headers plus the generated `version.hpp`; they are the external contract, and nothing under `src/` is installed.
- `src/` is split by business line: validation, packing, replays, shaders, generator, scaffold and shared utilities; `detail/` holds implementation details.
- `tests/` holds 8 standalone tests plus 2 CLI smoke tests, with fixtures in valid, invalid and warning categories.
- The toolchain "embeds and is reused" by the Designer, shares a content model and replay format with the engine, and is "an installable library + CLI" for external users.
- The CLI, library, generated version header, build-tree package config and tests all live at predictable places in the build directory; use the list in 4.7 when hunting for artifacts.

## 5. Architecture and data flow

In this chapter: how the library and CLI are layered, which subsystems exist, how errors and diagnostics are expressed, what the formats look like, and what the project-generation pipeline does. When you finish, you should be able to draw the full path from a command to its final artifact in your head.

### 5.1 Layering

```text
┌──────────────────────────────────────────────────────────────┐
│ CLI layer        src/main.cpp  (help, argument parsing,        │
│                  dispatch, printing, exit codes)               │
├──────────────────────────────────────────────────────────────┤
│ Public API       include/vstg/toolchains/*.hpp                │
│   ProjectGenerator  ContentValidator  PackFile  ReplayFile    │
│   ShaderCompiler  ProjectScaffold  Crc32  path/string/file    │
├──────────────────────────────────────────────────────────────┤
│ Implementation   src/*.cpp  (rules, codecs, template output)  │
│   Internal detail src/detail/ (bytes, process, generator)     │
├──────────────────────────────────────────────────────────────┤
│ Foundation       C++17 standard library + vendored nlohmann/json│
│                  (when needed) OS subprocess APIs:            │
│                  fork/exec, CreateProcess                     │
└──────────────────────────────────────────────────────────────┘
```

Dependencies flow downwards: the CLI depends on the public API, the public API depends on the implementation, and the implementation depends only on the standard library and internal helpers. Not the other way round — the library does not know the CLI exists.

### 5.2 The two build targets: library and CLI

- **`vstg_toolchains`**: the single public library target, a static library by default and a shared library when `BUILD_SHARED_LIBS=ON`; exported as `vstg::toolchains`; its `VERSION` and `SOVERSION` come from the project version.
- **`vstg`**: an executable target containing only `src/main.cpp`, linking `vstg::toolchains`; not built by default when used as a subproject.

Everything else is supporting material: `vstg_test_support` (a static test helper library) and the 8 test executables. This "one library plus a thin CLI" structure means the library API is the upper bound of the CLI's capabilities; the CLI should never do something the library cannot.

### 5.3 Subsystem overview

| Subsystem | Public entry point | Main implementation | Artifact / behaviour |
|---|---|---|---|
| Project generation | `generateProject()` (non-throwing), `ProjectGenerator::generate()` (throwing) | `project_generator.cpp` + `detail/project_generator_*.cpp` | A complete project directory (manifest, Content, Source, CMake, scripts, README, optional vendored engine) |
| Content validation | `ContentValidator::validate()` | `content_validator.cpp` | A `ValidationReport` (diagnostics + file count + strict flag) |
| Archive | `PackFile` | `pack_file.cpp` | A `.vstgpack` byte image/file; a `DiagnosticReport` from verification |
| Replay | `ReplayFile` | `replay_file.cpp` | A `.vstgreplay` byte image/file; header, statistics, verification report |
| Shaders | `ShaderCompiler` | `shader_compiler.cpp` + `detail/process.cpp` | A `.spv` file and/or a C++ embed header; SPIR-V bytes |
| Legacy scaffold | `ProjectScaffold::create()` | `project_scaffold.cpp` | A minimal v1 content tree (kept for compatibility) |
| Shared utilities | `Crc32`, `DiagnosticReport`, `path_util`, `string_util`, `file_util` | `crc32.cpp`, `diagnostics.cpp`, `path_util.cpp`, etc. | Reused by every subsystem above |
| Error model | `Error` / `ErrorKind`, `exitCodeFor()` | `error.cpp` | The unified exception type and process exit codes |

### 5.4 The diagnostics and error model

The toolchain has **two parallel error channels**, and understanding them matters:

1. **Content/file problems use reports (`DiagnosticReport`)**: one diagnostic carries a severity, a stable code, a file, a JSON pointer and a message. Validation, archive verification and replay verification return reports instead of throwing, because "the content has a hundred errors" is a normal business result and the caller needs to see all of them. A report can be rendered with `toText()` for humans or `toJson()` for scripts. There are three severities: `info` never affects the result, `warning` fails only in strict mode, and `error` always fails.
2. **Program-level failures use exceptions (`Error` + `ErrorKind`)**: cannot read a file, a structure is too broken to parse, invalid arguments, an external tool missing or failing, an internal invariant broken. The exception carries a category, and the CLI maps it to exit code `0`–`5` through `exitCodeFor()`; embedders such as the Designer can decide how to inform the user by category.

The division can be summed up in one sentence: **"the user's content is wrong" goes through reports, "the program cannot continue" goes through exceptions**. For example, `PackFile::load()` throws `ErrorKind::Format` on a truncated header (parsing cannot even start), but a payload CRC mismatch is not thrown there — after `load()` succeeds, `verify()` reports CRC problems one by one.

### 5.5 The four data formats at a glance

| Format | Version | Key content | Written/read by |
|---|---|---|---|
| Content documents (schema v2) | `formatVersion: 2` | One JSON per document: an `id` plus camelCase fields matching engine struct members; `LocalizedText` is a "locale → text" object; `Color` is four `[0,1]` numbers, `Vec2` is `[x,y]`, `Rect` is `[x,y,w,h]`; documents live in `characters/`, `backgrounds/`, `dialogue/`, `danmaku/`, `stages/`, `screens/`, `stories/`, `fonts/`, `audio/`, `spellcards/`, `config/`, `bullets/*/` | Model defined by the engine; edited in the Designer; validated and generated by the toolchain |
| Project manifest `project.vstg.json` | `formatVersion: 1` | `projectId` (UUID), localised `name`, `contentRoot`, `sourceRoot`, `enginePath`, `vendoredEngine`, `locales`, `defaultLocale`, etc. | Written by the generator; read by the Designer when opening a project; validated by the validator |
| `.vstgpack` | v1 | 28-byte fixed header (magic `VSTGPACK`, version, entry count, header size, index offset/size, reserved); payloads 4-byte aligned; each index record is `u16 pathLength` + path bytes + `u32 offset/size/crc32`; everything little-endian | Read, written and verified by the toolchain; used for distribution and archiving |
| `.vstgreplay` | v1 | 160-byte fixed header (magic `VSTGRPLY`, version, flags, creation time, seed, tickRate, frame count, difficulty, stage index, three ids of ≤32 bytes, initial score, payload CRC), followed by exactly `frameCount` 8-byte input records (`u32 buttons` + `i8 axisX` + `i8 axisY` + `u16 reserved`) | Read, written and verified by the toolchain, which also creates test replays; the engine performs actual playback |

The details (field offsets, reserved bits that must be zero, path-safety rules and so on) are covered in the corresponding Chapter 6 sections; for now, remember what problem each of the four formats solves and what version it is at.

### 5.6 The project-generation pipeline

`vstg init` and the Designer's "new project" action both reach the same pipeline (different entry points, identical second half):

```text
ProjectSpec / ProjectGenerationOptions
        │  validate: directory, name, locales, tickRate, layout, template name
        ▼
Identity: projectId (UUID v4), gameId (slug of the name), executable name
        ▼
Write manifest: project.vstg.json
        ▼
Write content: schema-v2 JSON documents under Content/ (more for the starter template, fewer for empty)
        ▼
Write sources: Source/*.cpp|.hpp (the game shell that calls public engine APIs)
        ▼
Write build files: CMakeLists.txt, CMakePresets.json, cmake/ProjectDefaults.cmake, scripts/*
        ▼
Write assets: procedurally generated PNG textures and WAV music (starter template)
        ▼
(optional) copy the engine sources into vendor/VulkanSTG_Engine
        ▼
Result: ProjectOutput / ProjectGenerationResult (file list, paths, ids)
```

The same spec always produces a byte-identical project (apart from the randomly generated UUID, everything is deterministic), so "generate twice and compare the directories" works as a regression test.

### 5.7 Dependency rules

- **Public headers depend on no third party**: the installed `include/vstg/toolchains/*.hpp` include only the C++17 standard library and other toolchain headers from the same directory; `nlohmann/json` appears only in implementations, so consumers do not need it.
- **The library does not depend on Qt, the engine or Vulkan**: this is deliberate, so the toolchain can be used independently by CI, scripts and third-party tools.
- **`src/detail/` is not installed**: `bytes.hpp` says "not installed" and `process.hpp` says "Not installed"; they are internal details that can be refactored freely.
- **Generated projects do not reference the toolchain**: the generated CMake files, sources and scripts contain no path into the toolchain repository; they depend only on the engine source tree (or a vendored copy).
- **Only two external dependencies exist**: vendored nlohmann/json and, optionally, a GLSL compiler needed only when the shader command actually runs.

### 5.8 The full data flow of one command (`vstg validate`)

1. `main()` receives `argv` and dispatches `validate <path> --strict` to `commandValidate()`.
2. The argument parser identifies one positional argument and the `--strict` switch; invalid arguments throw `ErrorKind::Usage` (exit code 2).
3. It builds a `ContentValidationOptions` with `strictWarnings` set to true and constructs a `ContentValidator`.
4. `validate(path)` classifies the path: a regular file → single-document check; a directory → content-root check; neither existing → `ErrorKind::Io` (exit code 3).
5. The content-root check reads `game.json`, scans the document directories by type, and for each JSON file performs parsing and schema checks first, then collects cross-file references.
6. All issues go into the same `DiagnosticReport`, wrapped into a `ValidationReport` (with `filesChecked` and `strict`).
7. The CLI prints `toText()` or `toJson()`; it returns 0 when `report.valid()`, otherwise 1.
8. If a program-level failure happens midway (an I/O error while reading a file, for example), the exception propagates to the `catch` in `main()`, which prints `vstg: error: ...` and returns `exitCodeFor(kind)`.

### 5.9 How one failure travels through the layers into an exit code

Following one failure from bottom to top explains the error model, the layering and the exit codes at the same time.

| Failure | How the lower layer reports it | What the CLI receives | Final exit code |
|---|---|---|---|
| An invalid color in content | the validator adds a diagnostic to the `DiagnosticReport`; `ValidationReport::valid()` is false | a normal report object | `1` |
| The path passed to `vstg validate` does not exist | `ContentValidator` throws `Error(ErrorKind::Io, …)` | an exception | `3` |
| One positional argument is missing | the argument parser throws `Error(ErrorKind::Usage, …)` | an exception | `2` |
| No GLSL compiler on the machine | `ShaderCompiler` throws `Error(ErrorKind::ExternalTool, …)` | an exception | `4` |
| `glslc` exits non-zero | the subprocess wrapper throws `Error(ErrorKind::Process, …)` with the compiler output | an exception | `5` |
| An unexpected C++ exception | the top-level `catch (const std::exception &)` catches it | prints `vstg: internal error:` | `1` |

The table makes three points. First, **the classification happens in the layer that knows most**: the validator knows this is a content problem and the subprocess wrapper knows this is a tool failure, so each of them only has to pick the right `ErrorKind`. Second, **only the CLI knows about exit codes**: `exitCodeFor()` is a public library function, but turning a category into a number is the command line's job. Third, **reports and exceptions do not conflict**: one command may first return a report (content problems) and then throw halfway through (a program problem), and the CLI handles each accordingly.

**Recap**

- The architecture is a four-layer dependency chain: thin CLI → public API → implementation → standard library/system calls; the library never depends on the CLI.
- Eight subsystems each have clear artefacts; the public API is the only boundary of capability.
- The error model has two channels: content problems use `DiagnosticReport` (fully collectable, JSON-renderable), program failures use `Error` + `ErrorKind` (mapped to exit codes).
- The four formats are content schema v2, project manifest v1, `.vstgpack` v1 and `.vstgreplay` v1, each with a clear version and layout.
- The project-generation pipeline is deterministic: manifest → content → sources → build files → assets → (optional) vendoring, with no dependency on the toolchain repository.
- 5.9 ties "which layer fails, how it is wrapped, what exit code comes out" together in one table; remember "classify low, map at the top".


## 6. Code walkthrough

The first five chapters built up the big picture: what the toolchain is, how it is built, and how the pieces fit together. This chapter starts reading actual code. The toolchain has three layers: the 13 public headers under `include/vstg/toolchains/` (the library's interface declarations), the implementation files under `src/`, and `src/main.cpp`, which glues the library into the `vstg` command. Section 6.1 introduces the public headers one by one; 6.2 dissects `src/main.cpp`; sections from 6.3 onward explain the `.cpp` implementations, the project-generator details, and the tests. A good reading order is: build the map of "what the library offers and who uses it" in 6.1 first, then watch the commands call those APIs in 6.2.

Three terms need a definition:

- **Library**: a binary file (`.a`/`.lib` for a static library, `.so`/`.dll` for a shared one) holding compiled functions. Other programs "link" it and then call those functions. A library splits into declarations and implementation: the headers say *what functions exist and what they take and return*; the `src/*.cpp` files say *how they work*.
- **API (Application Programming Interface)**: the set of types and functions a library promises to provide. Here it is everything declared in `include/vstg/toolchains/`; `src/detail/` is not installed and is not part of the API.
- **CLI (Command-Line Interface)**: a program you drive by typing a line in a terminal, such as `vstg pack content -o out.vstgpack`. It turns typed text into function calls and prints the result back.

All paths in this chapter are relative to the `toolchain/` repository root, for example `include/vstg/toolchains/pack_file.hpp` or `src/main.cpp`. Code snippets are copied from real source; longer snippets mark omissions with `…`.

### 6.1 `include/vstg/toolchains` public headers

In this chapter: this section reads the 13 headers in four groups: "contract", "general tools", "data formats", and "business capabilities". Each header answers three questions: which subsystem it opens, what types and functions it declares, and where the `vstg` CLI or the Designer calls it. A header contains no implementation, so it reads like a contract; understand the contract first and the `.cpp` files from 6.3 on become much easier.

Start with the whole picture. The table is ordered by dependency (the higher, the more basic); line counts come from the current repository:

| File | Lines | Group | One-line role |
|---|---|---|---|
| `include/vstg/toolchains/export.hpp` | 19 | Contract | Defines the `VSTG_TOOLCHAINS_API` export macro |
| `include/vstg/toolchains/error.hpp` | 59 | Contract | Unified `Error` exception and `ErrorKind` categories |
| `include/vstg/toolchains/diagnostics.hpp` | 83 | Contract | Diagnostic entries and the aggregating `DiagnosticReport` |
| `include/vstg/toolchains/crc32.hpp` | 50 | Tools | Incremental CRC-32/IEEE checksum |
| `include/vstg/toolchains/file_util.hpp` | 35 | Tools | Whole-file reads and atomic writes |
| `include/vstg/toolchains/path_util.hpp` | 61 | Tools | Path safety, globs, directory traversal |
| `include/vstg/toolchains/string_util.hpp` | 52 | Tools | UTF-8 checks, slugs, hex and time formatting |
| `include/vstg/toolchains/pack_file.hpp` | 148 | Formats | Read/write the `.vstgpack` v1 archive |
| `include/vstg/toolchains/replay_file.hpp` | 187 | Formats | Read/write the `.vstgreplay` v1 replay |
| `include/vstg/toolchains/content_validator.hpp` | 97 | Business | Entry point for content JSON validation |
| `include/vstg/toolchains/shader_compiler.hpp` | 104 | Business | Invokes an external GLSL compiler |
| `include/vstg/toolchains/project_scaffold.hpp` | 75 | Business | Legacy minimal content scaffold |
| `include/vstg/toolchains/project_generator.hpp` | 253 | Business | Generates a complete, buildable game project |

One header is missing from the table: `version.hpp`. CMake generates it from `cmake/version.hpp.in` (via `configure_file` in `CMakeLists.txt`); it is not hand-written. It declares constants such as `vstg::toolchains::versionString`, and `vstg version` prints its value.

Behind all these headers sits one library target: `add_library(vstg_toolchains ...)` in `CMakeLists.txt` compiles 17 `.cpp` files into a single library and also provides the alias target `vstg::toolchains`. There are two kinds of consumers. The `vstg` CLI is `add_executable(vstg src/main.cpp)` and links only that library. The Designer embeds the whole toolchain with `add_subdirectory(toolchain EXCLUDE_FROM_ALL)` in the repository-root `CMakeLists.txt` and then links it in `designer/CMakeLists.txt` with `target_link_libraries(vstg_designer PRIVATE ... vstg::toolchains ...)`. In other words, **the same library code gets a thin command-line shell (the CLI) and a graphical shell (the Designer)**.

This table groups "who uses which header"; details follow in the per-file sections:

| Header | Where the `vstg` CLI uses it | Where the Designer uses it |
|---|---|---|
| `error.hpp` | Every `commandXxx` throws; `main()` catches | `catch (const std::exception &)` in `ValidationService` |
| `diagnostics.hpp` | Output of `verify`, `validate`, `replay inspect` | Converted into `ValidationIssue` for a panel |
| `content_validator.hpp` | `vstg validate` | `framework/validation/ValidationService.cpp` |
| `project_generator.hpp` | `vstg init` | `Project::create` in `framework/project/Project.cpp` |
| `pack_file.hpp`, `replay_file.hpp` | `pack`/`unpack`/`list`/`verify`, `replay …` | Not used directly |
| `crc32.hpp` | `vstg crc32` | Not used directly |
| `file_util.hpp` | `crc32` reads a file | Not used directly |
| `path_util.hpp` | `pack --exclude` | Not used directly |
| `string_util.hpp` | `init --layout` trimming, hex output | Not used directly |
| `shader_compiler.hpp` | `vstg shader` | Not used directly |
| `project_scaffold.hpp` | No matching command | Not used directly (library consumers and tests only) |
| `export.hpp` | Included indirectly | Included indirectly |

"Not used directly" does not mean unused: higher-level library functions call these headers, for example `pack_file.cpp` makes heavy use of `file_util.hpp`, `path_util.hpp`, and `string_util.hpp`. The rest of this section walks through each file.

#### `export.hpp` — one macro makes the library shareable on Windows (19 lines)

**What problem it solves**: a C++ library can be static or dynamic. Static-library code is copied into the executable at link time. A dynamic library (a DLL on Windows) is loaded at run time, and the compiler must know which symbols the DLL exports and which it imports. Without those marks, the Windows linker cannot find the symbols. This 19-line header hides the difference behind one macro so the other 12 headers do not care about the platform.

**Key pieces**:

- `VSTG_TOOLCHAINS_API` — the export/import decoration. On non-Windows platforms, or in a static build, it expands to nothing. On Windows with `VSTG_TOOLCHAINS_SHARED` defined, it becomes `__declspec(dllexport)` while the library itself is being compiled (`VSTG_TOOLCHAINS_BUILDING_LIBRARY` is defined) and `__declspec(dllimport)` for consumers.

The real code:

```cpp
#if defined(_WIN32) && defined(VSTG_TOOLCHAINS_SHARED)
#if defined(VSTG_TOOLCHAINS_BUILDING_LIBRARY)
#define VSTG_TOOLCHAINS_API __declspec(dllexport)
#else
#define VSTG_TOOLCHAINS_API __declspec(dllimport)
#endif
#else
#define VSTG_TOOLCHAINS_API
#endif
```

**How it connects**: the other 12 public headers all include `"vstg/toolchains/export.hpp"` and put `VSTG_TOOLCHAINS_API` in front of every class and free function. Two CMake definitions cooperate: `target_compile_definitions(vstg_toolchains PRIVATE VSTG_TOOLCHAINS_BUILDING_LIBRARY)` on the library target, and `target_compile_definitions(vstg_toolchains PUBLIC VSTG_TOOLCHAINS_SHARED)` when `BUILD_SHARED_LIBS` is on. The `PUBLIC` keyword matters: it gives the definition to anyone who links the library too.

**Beginner note**: this is the classic "preprocessor macro plus conditional compilation" pattern: the same text expands to different content per platform. When the macro is empty (`#define VSTG_TOOLCHAINS_API`), a static or non-Windows build pays nothing for symbol visibility.

#### `error.hpp` — one unified exception type with error categories (59 lines)

**What problem it solves**: a large library can fail for many reasons: a file cannot be opened, a format is corrupt, an argument is invalid, an external compiler is missing, and so on. If every function returned an `int` error code, callers would need dozens of `if` checks and could easily forget one. This header uses C++ **exceptions**: on failure it throws an object that carries a category, the object propagates up the call stack, and it is handled once at the program boundary (the CLI's `main`, or a Designer slot).

**Key pieces**:

- `enum class ErrorKind` — seven failure categories: `Io` (file read/write), `Format` (malformed file), `Validation` (content failed validation), `ExternalTool` (external tool missing), `Process` (external tool ran but failed), `Usage` (invalid API/CLI arguments), `Internal` (an invariant broke — a bug).
- `class Error : public std::runtime_error` — the only exception type the library throws. The constructor takes an `ErrorKind` and a human-readable message; `kind()` returns the category and `what()` (inherited from `std::runtime_error`) returns the message.
- `errorKindName(ErrorKind)` — stable lowercase English names such as `"io"` or `"external-tool"`, suitable for JSON and logs.
- `exitCodeFor(ErrorKind)` — maps a category to a `vstg` CLI process exit code (the full mapping appears in 6.2).
- `fail(ErrorKind, const std::string &)` — a one-line helper that constructs and throws an `Error`; `[[noreturn]]` tells the compiler that the call does not return, so no `return` is needed after it.

The real code (abbreviated):

```cpp
enum class ErrorKind
{
    Io = 0, ///< Reading/writing/creating files or directories failed.
    Format = 1, ///< A file is malformed or violates its documented format.
    Validation = 2, ///< Content validation failed.
    ExternalTool = 3, ///< A required external executable could not be found.
    Process = 4, ///< An external executable ran but failed.
    Usage = 5, ///< Invalid API or CLI arguments.
    Internal = 6, ///< An invariant was violated; please report a bug.
};
```

`Error` also declares a copy constructor and copy assignment (plus defaulted move operations and an `override` destructor). The reason is its extra `kind_` member: a copy must carry both the base-class message and the category.

**How it works**: code finds a condition it cannot continue from → calls `fail(ErrorKind::X, "message")` → the exception unwinds the stack → the CLI's `main()` catches it → `error.kind()` gives the exit code and `error.what()` gives the printed message. The whole library has this single failure path, so callers never memorize dozens of return codes.

**How it connects**: every `src/*.cpp` throws `Error` through `fail()`; `src/error.cpp` implements `errorKindName` and `exitCodeFor`; `src/main.cpp` is the final catcher; the Designer's `ValidationService::validateProject` wraps calls in `catch (const std::exception &)` (`Error` is a `std::exception`, so it is caught) and shows the message to the user.

**Beginner note**: the project's division of labour is: **failures that stop progress use exceptions**, **problems inside content use return values** (the next section). `enum class` is the C++11 scoped enumeration: values must be written as `ErrorKind::Io`, they cannot collide with other enums, and they do not implicitly convert to integers.

#### `diagnostics.hpp` — diagnostic entries and the report container (83 lines)

**What problem it solves**: when validating content you do not want to stop at the first error; you want to see every problem at once (which file, which field, how serious), and you want to serve two audiences: humans reading text and scripts reading JSON. This header provides a minimal diagnostic data model and report container, and every validation-style API returns it instead of throwing.

**Key pieces**:

- `enum class Severity` — three levels: `Info` (never affects success), `Warning` (suspicious but legal; fatal in strict mode), `Error` (invalid; always fatal). `severityName()` returns the stable strings `"info"`/`"warning"`/`"error"`.
- `struct Diagnostic` — one issue: severity plus a stable machine-readable `code` (for example `schema.invalidType`; scripts should match the code, not the prose), the `file` path, a `pointer` (an RFC 6901 JSON Pointer for JSON content, such as `/stages/0/events/2/tick`; empty when not applicable), and a human-readable `message`.
- `class DiagnosticReport` — an ordered list of diagnostics with `add()`, `merge()` (append another report), `merge(other, filePrefix)` (append and rewrite the path prefix, for folding per-file reports into a content-root report), plus `diagnostics()`, `size()`, `empty()`, `errorCount()`, `warningCount()`, `infoCount()`, `ok(strictWarnings)`, `toJson()`, and `toText()`.

The real code (the whole `Diagnostic` struct):

```cpp
struct Diagnostic
{
    Severity severity = Severity::Error;
    std::string code;
    std::string file;
    std::string pointer;
    std::string message;
};
```

**How it works**: a validator calls `report.add(...)` for each problem; child validators return their own reports and the parent merges them, rewriting prefixes so `game.json` becomes `Content/game.json`. At the end the CLI calls `toText()` for humans (one line per issue in the form `severity [code] file#pointer: message`) or `toJson()` for machines (a fixed shape documented in the header: `ok`, `errorCount`, `warningCount`, `infoCount`, and a `diagnostics` array).

**How it connects**: `ValidationReport` in `content_validator.hpp` contains a `DiagnosticReport`; `verify()`/`verifyFile()` in `pack_file.hpp` and `replay_file.hpp` also return one. `src/main.cpp` uses it to pick exit codes and print output; the Designer's `ValidationService.cpp` walks `report.diagnostics.diagnostics()` and converts each entry into a Qt-side `ValidationIssue`.

**Beginner note**: `struct` and `class` differ only in default access (`public` vs `private`). `Diagnostic` only holds data, so it is a `struct`; `= Severity::Error` is a default member initializer. RFC 6901 is a standard way to point at one value inside a JSON document with a slash path, much like a file path but for a JSON tree.

#### `crc32.hpp` — incremental CRC-32/IEEE checksum (50 lines)

**What problem it solves**: archives and replay files both need a cheap way to answer "did these bytes get corrupted or changed?". CRC-32 (Cyclic Redundancy Check, a 32-bit checksum) is the standard answer: it turns a run of bytes into a 32-bit integer, and changing one byte almost always changes the result. It is **not encryption** (it cannot stop deliberate forgery), but it catches storage and transfer errors and is fast and simple.

**Key pieces**:

- `class Crc32` — an incremental calculator. It stores one 32-bit state (initial value `0xFFFFFFFF`) and uses the reflected polynomial `0xEDB88320`, the IEEE 802.3 CRC used by zlib and PNG. The public `value()`/`compute()` hide the algorithm's initial and final inversion, so "empty input gives 0" matches intuition.
- `update(const void *, std::size_t)` and `update(const std::uint8_t *, std::size_t)` — feed data in chunks, any number of times. A null pointer with size 0 is allowed.
- `value()` — finalize the bytes fed so far into a `std::uint32_t`; `reset()` — go back to the initial state; static `compute(data, size)` — one-shot.
- The free function `crc32(data, size)` — shorthand for `Crc32::compute`.

The header comments include two self-check values: `Crc32::compute("", 0) == 0x00000000` and `Crc32::compute("123456789", 9) == 0xCBF43926`; the second is the standard CRC-32/IEEE test vector.

**How it connects**: `pack_file.cpp` stores a CRC per archive entry; `replay_file.cpp` stores a CRC of the replay payload (`computedPayloadCrc32()` and `payloadCrcMatches()` use it); `vstg crc32` in `src/main.cpp` prints one value for any file. The engine has its own copy of the same algorithm (`engine/include/vstg/core/Crc32.hpp`) so that toolchain values and engine values agree and saves can validate each other.

**Beginner note**: CRC uses only XOR, shifts, and a precomputed 256-entry table. The important property is not the maths but that **the same byte sequence with the same parameters always produces the same number**. `update()` allocates no memory and does no I/O, so it is fast; `noexcept` says it will not throw.

#### `file_util.hpp` — reading files, writing files, and "atomic writes" (35 lines)

**What problem it solves**: the rest of the library reads and writes files constantly. If each place wrote its own `fstream` code, two problems would appear: inconsistent error handling, and **half-written files** left behind by a crash, which cause confusing format errors on the next read. This header reduces "read a whole file" and "safely write a whole file" to four functions.

**Key pieces**:

- `readFileBytes(path)` — read a whole file into a `std::vector<std::uint8_t>`; `readTextFile(path)` — read it into a `std::string`. Failures throw `ErrorKind::Io`.
- `writeFileBytes(path, data, size)`, its byte-vector overload, and `writeTextFile(path, text)` — write a whole file and create parent directories as needed. The write is **atomic**: bytes go to a unique temporary file in the same directory (named like `<target>.vstg-tmp-<pid>-<serial>`) which is then renamed over the target; on Windows, where rename cannot replace an existing file, the implementation removes the target first. If anything fails midway, the old target stays intact and no truncated file appears.
- Text writes do no newline translation (on Windows too, `\n` stays `\n`), so files generated on Linux and Windows are byte-identical.

**How it connects**: `save()` in `pack_file.cpp` and `replay_file.cpp`, every file the project generator writes, and the scaffold writer all go through it; `vstg crc32` in `src/main.cpp` uses `readFileBytes`. The Designer does not call it directly.

**Beginner note**: temporary file plus rename is a classic operating-system trick: rename within one file system is atomic, so an observer sees either the old file or the complete new one. The temporary name includes the process id and an incrementing serial so two processes writing the same target do not clobber each other's temporary file. The header uses `std::string_view` (a read-only, non-owning string view) instead of `const std::string &`, so passing a string literal does not create a temporary `std::string`.

#### `path_util.hpp` — path safety, globs, and directory traversal (61 lines)

**What problem it solves**: an archive stores "content-relative paths" (such as `stages/stage1.json`), and unpacking joins them onto a target directory. Naive string joining lets a malicious archive write outside the target with a path like `../../.ssh/authorized_keys`; this class of bug is called **path traversal** (or zip-slip). In addition, Windows uses backslashes while Linux uses forward slashes, so archives must normalize to `/`; `pack --exclude` also needs glob matching. This header collects the dangerous path operations in one place and gets them right once.

**Key pieces**:

- `toGenericString(path)` — turn a `std::filesystem::path` into a `/`-separated UTF-8 string for display and JSON.
- `validateSafeRelativePath(relativePath)` — returns an empty string when the path is safe, otherwise a human-readable reason. The rules are detailed: non-empty, relative, `/`-separated, no empty segment and no `.`/`..` segment, no NUL or control characters, no backslashes, none of the Windows-forbidden `< > : " | ? *`, no segment ending in a space or dot, no Windows reserved device names (CON, PRN, AUX, NUL, COM1-9, LPT1-9), no segment longer than 255 bytes, and no total length over 4095 bytes. The comment states the intent: **deliberately stricter than POSIX**, so a pack made on Linux also unpacks safely on Windows.
- `isSafeRelativePath()` — the boolean form, `noexcept`.
- `safeJoin(root, relativePath)` — join a safe relative path onto a root; throws `Format` when it is unsafe.
- `globMatch(pattern, text)` — wildcard matching: `*` matches any run of non-`/` characters, `?` matches one non-`/` character, `**` matches any run including `/`, and `**/` matches zero or more leading directories. There is no escaping and no character-class syntax; matching is case-sensitive and byte-exact.
- `normalizeExcludePatterns()` — normalize user patterns: trim whitespace, turn `\` into `/`, strip a leading `./`, expand a trailing `/` into `/**`, and drop empty patterns.
- `isExcluded()` — true when the relative path matches any normalized pattern; a pattern without `/` is also matched against the file-name part, so `--exclude "*.tmp"` also excludes `a/b/x.tmp` in nested directories.
- `collectRegularFiles(root)` — recursively collect regular files under root and return them as sorted `/`-relative paths; **symbolic links are skipped** (a symlink is not a regular file for archive purposes), and traversal errors throw `Io`.

**How it connects**: `pack_file.cpp` uses it throughout building, loading, unpacking, and verifying archives; `project_generator.cpp`/`project_scaffold.cpp` use `safeJoin` to build output paths; `pack --exclude` in `src/main.cpp` passes user patterns into `PackFile::BuildOptions`, and the normalization and matching functions here do the rest.

**Beginner note**: the key idea in safe code is "**validate first, then use**". A symbolic link is like a shortcut whose real file may be somewhere else, so collection skips it to keep system files out of the archive. `std::filesystem::path` handles platform differences, while archives store cross-platform `std::string`s, hence the `toGenericString` conversion.

#### `string_util.hpp` — UTF-8 checks, slugs, and formatting helpers (52 lines)

**What problem it solves**: content JSON must be valid UTF-8; a project name must become a valid id and file name; JSON and logs need fixed-format hex and ISO-8601 timestamps. These operations are needed in several subsystems, and scattered implementations easily become inconsistent ("folded case here, not there").

**Key pieces**:

- `isValidUtf8(text)` — true when the text is well-formed UTF-8 (rejecting overlong encodings, surrogate code points, and values above U+10FFFF). Content JSON must pass it.
- `toLowerAscii()` / `trimAscii()` — handle only ASCII letters and whitespace (space, `\t`, `\r`, `\n`), independent of the system locale.
- `startsWith()` / `endsWith()`.
- `slugify(text, separator = '_')` — turn a display name into a filesystem- and ID-safe slug: ASCII letters lowercased, digits kept, every other character (including each byte of a non-ASCII UTF-8 sequence) folded into a separator, leading and trailing separators removed. Example: `slugify("My First Game!") == "my_first_game"`.
- `sanitizeIdentifier(text)` — turn arbitrary text into a valid C++ identifier: invalid characters become `_`, a leading digit gets a `_` prefix, and an empty result becomes `"spv"`. Used to turn shader file names into array names.
- `hex32()` / `hex64()` — 8-digit / 16-digit lowercase hex (no `0x` prefix; callers add it when needed).
- `formatUtcTimestamp(unixSeconds)` — Unix seconds to ISO-8601 UTC, such as `"2026-11-29T00:00:00Z"`; returns an empty string on platforms that cannot represent the value (for example negative values on Windows).

**How it connects**: the CLI uses `hex32`/`hex64` for CRCs and seeds, `trimAscii` to clean `--layout`/`--locales` input, and `formatUtcTimestamp` for replay creation time; `toJson()` in `pack_file.cpp`/`replay_file.cpp` uses the hex helpers; the project generator uses `slugify`/`sanitizeIdentifier` for ids and C++ identifiers; the validator uses `isValidUtf8`.

**Beginner note**: case conversion here is **deliberately ASCII-only**: `std::tolower` depends on the locale and can give different results on different systems, while ids and paths must be deterministic. `slugify` folds non-ASCII characters byte by byte into separators, a trade-off for "safe cross-platform file names".

#### `pack_file.hpp` — the `.vstgpack` v1 archive format (148 lines)

**What problem it solves**: when shipping game content, hundreds of small files are hard to distribute and check. The `.vstgpack` format defined in this header packs the whole content directory into **one file** containing an index, payloads, and a CRC per entry, and guarantees **determinism**: the same input directory packs into exactly the same bytes every time. Determinism makes builds reproducible, lets artifacts be cached by hash, and simplifies tests.

**Key pieces**:

- Format constants: `kVersion = 1`, `kHeaderSizeField = 28`, `kFixedHeaderBytes = 28`, and `kMagic = "VSTGPACK"`.
- On-disk layout (from the header comment; all integers little-endian):

```text
u8   magic[8] = "VSTGPACK"
u16  version = 1
u16  entryCount
u32  headerSize = 28
u32  indexOffset
u32  indexSize
u32  reserved = 0
...  entry payloads, each starting on a 4-byte boundary ...
index at indexOffset:
  for each entry: u16 pathLength, path bytes, u32 offset, u32 size, u32 crc32
```

- `struct Entry` — one index record: `path` (`/`-separated relative path), `offset` (absolute byte offset of the payload in the pack), `size`, `crc32`.
- `struct BuildOptions` — packing options; currently only `excludePatterns`.
- Static factories: `buildFromDirectory(contentDir, options)` (collect, sort, pack; throws `Io`/`Format`), `load(packPath)` (read the file and perform **structural** validation: header, index bounds, path safety, duplicate paths; CRCs are not checked here), `parse(bytes, sourceName)` (the in-memory version), `verifyFile(packPath)` (turns load failures into diagnostics instead of throwing).
- Instance methods: `serialize()` (produce the byte image), `save()` (atomic write), `unpackTo(directory)` (re-validate every path as safe and extract; returns the number of files), `entries()`/`size()`/`empty()`/`find()`/`contains()`, `entryBytes()` (payload by index or path), `computeEntryCrc()`, `verify()` (recompute every CRC and warn about paths differing only in case), `toJson()` (the shape printed by `vstg list --json`: `source`, `version`, `entryCount`, `totalSize`, `entries`, with CRCs as `0x`-prefixed strings), `sourceName()`.
- Private members: `entries_` (index), `contents_` (payload bytes per entry), `sourceName_`.

**How it works**:

1. Packing: `buildFromDirectory()` lists files with `collectRegularFiles()` → sorts by byte-wise path → computes each CRC and writes payloads (4-byte aligned, zero padded) → writes the index → `save()` lands it atomically.
2. Reading: `load()` validates the 28-byte fixed header, then reads the index at `indexOffset`/`indexSize`, checks each offset, size, path, and duplicate, and returns a `PackFile`.
3. Verification: `verify()` recomputes each entry's CRC and compares it with the stored value, then aggregates a report; `vstg verify` uses `verifyFile()`.

**How it connects**: the CLI's `pack`/`unpack`/`list`/`verify` commands are thin wrappers around it; `tests/test_pack.cpp` protects the format invariants; the content tree produced by `project_scaffold` can be packed with it. The Designer does not use it directly.

**Beginner note**: **little-endian** means the least significant byte comes first, so `0x1234` is stored as `34 12`; file formats must fix their byte order. Also distinguish "structural validation" (does this look like a pack?) from "integrity validation" (is the content intact?): `load()` does not recompute CRCs because that is slow on large files; call `verify()` when needed.

#### `replay_file.hpp` — the `.vstgreplay` v1 replay format (187 lines)

**What problem it solves**: STG games value reproducibility: the same content, the same random seed, and the same input sequence should produce exactly the same run. A replay file records only "which keys were held each tick, where the stick pointed, and what the seed was" — no video — so it is tiny, and the engine can replay it to reproduce the run. This header lets the toolchain read, check, create, and round-trip replays, but **does not simulate the game**.

**Key pieces**:

- Format constants: `kReplayVersion = 1`, `kReplayHeaderSize = 160`, `kReplayInputSize = 8`, `kReplayButtonCount = 11`, `kReplayMagic = "VSTGRPLY"`; flag bits `kReplayFlagPractice`, `kReplayFlagCleared`, and `kReplayKnownFlags` (the set of defined bits).
- `enum class Button : std::uint32_t` — 11 button bits: Up, Down, Left, Right, Shot, Bomb, Slow, Pause, Menu, Ok, Cancel mapped to `1u << 0` through `1u << 10`, plus the `kAllButtons` array (index = bit index), `buttonName()`, and `difficultyName()`.
- `struct ReplayInput` — one 8-byte input record: `buttons` (bitmask), `axisX`, `axisY` (signed 8-bit axes), and `reserved` (must be zero; it exists precisely so inspection can report bad files).
- `struct ReplayHeader` — the 160-byte header: version, flags, creation time, `seed` (the initial PCG32 random state), tickRate, frameCount, difficulty (0 Easy to 3 Lunatic), stage index, `gameId`/`stageId`/`characterId` (UTF-8, NUL-padded to 32 bytes), initialScore, payloadCrc32.
- `struct ReplayInputStats` — statistics: frames with any input, with buttons, or with axis input; the maximum number of simultaneous buttons; how many frames each button was held.
- `class ReplayFile` — the constructor `ReplayFile(header, inputs)` fixes the version, frame count, and payload CRC automatically; static `load()`/`parse()`/`verifyFile()`; `serialize()`/`save()`; `header()` and `inputs()` each come in const and non-const pairs; `computedPayloadCrc32()`, `payloadCrcMatches()`, `knownFlags()`, `inputStats()`, `durationSeconds()` (`frameCount / tickRate`), `verify()`, `toJson()`, `sourceName()`.
- The private `rawHeader_`: when parsing from bytes it keeps the original 160-byte header so `verify()` can report problems such as non-zero reserved bytes; objects built by the writer have no raw bytes, so it stays empty.

**How it works**: writing a replay fills a `ReplayHeader` and the input array → the constructor fixes `version`/`frameCount`/`payloadCrc32` → `serialize()` emits "the 160-byte header plus `frameCount` 8-byte records" → `save()` writes atomically. Reading runs `load()`, which performs only structural checks (magic, version, headerSize, payload length must equal `frameCount * 8`); semantic problems (reserved bits/bytes, unknown flags, invalid ids, CRC mismatch) are left for `verify()` to report, so `inspect` can still show the header of a broken file.

The real code (the whole `ReplayInput` struct — exactly 8 bytes):

```cpp
struct ReplayInput
{
    std::uint32_t buttons = 0; ///< Button bitmask (see Button).
    std::int8_t axisX = 0; ///< Signed X axis, usually 0.
    std::int8_t axisY = 0; ///< Signed Y axis, usually 0.
    std::uint16_t reserved = 0; ///< Must be zero; kept so inspection can report bad files.
};
```

**How it connects**: the CLI's `replay inspect`/`replay verify`/`replay create-fixture` are all built on it; `tests/test_replay.cpp` protects the format; the engine actually produces replay files while running the game (this library is the reader/verifier side).

**Beginner note**: a **bitmask** uses different bits of one integer to represent several switches: `buttons = (1<<4) | (1<<6)` means Shot and Slow are held together, and one input record costs only 4 bytes. Fixed 8-byte records make the offset of frame N exactly `160 + N*8`. Serialized formats must use width-explicit types such as `std::uint16_t` and must not depend on the local size of `int`.

#### `content_validator.hpp` — the single entry point for content validation (97 lines)

**What problem it solves**: content JSON is written by hand or generated by the Designer, so missing fields, wrong types, misspelled enum values, and references to non-existent ids are common. Finding out only when the game crashes is expensive. The validator implements the "format contract" in one place: it gives you a report saying which file, which field, and how serious each problem is.

**Key pieces**:

- `struct ContentValidationOptions` — three switches: `strictWarnings` (treat warnings as failures; the option is recorded on the report and does not change which diagnostics are emitted), `checkTextureReferences` (check texture references only when `textures/` contains at least one image, so a project with no art yet is not penalized), `checkOrphanFiles` (warn about documents nothing references).
- `struct ValidationReport` — `diagnostics` (a `DiagnosticReport`), `filesChecked`, `strict`, plus convenience methods `valid()` (warnings also fail in strict mode), `errorCount()`, `warningCount()`, `toJson()`, and `toText()` (diagnostic lines plus a one-line summary).
- `class ContentValidator` — the constructor takes options (it can be omitted; `={}` means all defaults); the single main method is `validate(contentRootOrFile)`.

`validate()` accepts three kinds of input: a **Designer project folder** (containing `project.vstg.json`; validates the project manifest as well as the content root it points at), a **content root** (containing `game.json`; full schema and cross-file reference checks), and a **single JSON file** (only that document's schema; cross-file checks are skipped and one Info is recorded). Schema v2 covers every document type: game/manifest, characters, backgrounds, dialogue, danmaku, stages, screens, story, fonts, audio, bullet shapes/motions/lasers, spell cards, and game configuration; v1 documents are accepted under their historical rules. Content problems all go into the report; only "the input path itself cannot be opened" throws `ErrorKind::Io`.

**How it works**: determine the input shape → (project folder) read the manifest and locate the content root → parse each JSON file and check its schema → resolve cross-file references (for example, does the background a stage references exist?) → check duplicate ids, orphan files, event order, and texture references → aggregate into a `ValidationReport`. The CLI prints the report and picks the exit code from it.

**How it connects**: the CLI's `vstg validate`; the Designer's `ValidationService` (which sets `checkOrphanFiles` to `false` for in-project validation to avoid a flood of "unreferenced" warnings while editing); `tests/test_validator.cpp` together with the good/bad cases under `tests/fixtures/`.

**Beginner note**: "schema validation" means checking a JSON document's shape and values against an agreed field table, not running the program to see whether it crashes. Even a passing run may carry warnings worth reading.

#### `shader_compiler.hpp` — invoking an external GLSL compiler (104 lines)

**What problem it solves**: Vulkan does not accept human-written GLSL text; it accepts **SPIR-V**, a standard shader bytecode. Turning GLSL into SPIR-V requires an external tool (`glslc` or `glslangValidator`). This header wraps the whole flow: find the compiler → build arguments → run the subprocess → collect output → optionally generate a C++ header for embedding.

**Key pieces**:

- `enum class ShaderStage` (Vertex/Fragment/Compute/Unknown) + `shaderStageName()` (`"vert"`/`"frag"`/`"comp"`) + `shaderStageFromPath()` (decide by extension, case-insensitively: `.vert` → Vertex, `.frag` → Fragment, `.comp` → Compute).
- `struct ShaderCompileOptions` — `outputPath` (where to write the `.spv`; may be empty), `embedHeaderPath` (path of the C++ header to generate), `embedName` (identifier for the embedded array; defaults to the sanitized file stem), `extraArguments` (extra arguments passed to the compiler).
- `struct ShaderCompileResult` — `spirv` (the compiled bytes), `spirvPath`, `headerPath`, `embeddedIdentifier`, `compilerExecutable`, `compilerName`.
- `class ShaderCompiler` — default construction means "no compiler"; `explicit ShaderCompiler(path)` selects an executable; static `detect()` (search in order and return an object, usable or not), static `locateExecutable()` (path only); `available()`, `executablePath()`, `compilerName()`, `compile()`.

Discovery order: the `VSTG_SHADER_COMPILER` environment variable (an explicit path) → `glslc` on `PATH` → `glslangValidator` → `$VULKAN_SDK/bin`. No third-party process library is used: POSIX uses `fork`/`exec` with an explicit argument vector, Windows uses `CreateProcess` with correct quoting, so **paths containing spaces are safe**. When no compiler exists, `compile()` throws `ExternalTool` with install guidance; a compile failure throws `Process` with the compiler's own output.

**How it connects**: the CLI's `vstg shader`; `tests/test_shader.cpp` (automatically skipped when no compiler is installed); outside the toolchain, engines and build scripts consume the generated `.spv` or embed header. The Designer does not use it directly.

**Beginner note**: **environment variables** are "name=value" settings the operating system gives each process, read with `getenv`; **PATH** lists "where to look for executables". Using an argument vector instead of building a shell command string is the correct modern way to run a subprocess: arguments are passed verbatim, with no space, quote, or injection problems.

#### `project_scaffold.hpp` — the legacy minimal content scaffold (75 lines)

**What problem it solves**: before the generator existed, the toolchain needed "a minimal content project that starts from zero and passes validation": JSON documents only, no executable code and no art. This header is that early implementation, kept for API compatibility and tests; the comment says plainly that new projects should use `ProjectGenerator`.

**Key pieces**:

- `struct ScaffoldOptions` — `name` (required; becomes the game.json title and appears in the README), `gameId` (defaults to `slugify(name)`), `characterId`/`backgroundId`/`dialogueId`/`patternId`/`stageId` (ids of the generated documents; the defaults suit most projects and must follow the content id rules: ASCII letters, digits, `_`, `.`, `-`), `logicalWidth`/`logicalHeight`/`tickRate` (defaults 960×720, 60 Hz), and `force` (allow writing into a non-empty directory; generated files are replaced, unrelated files are left alone).
- `struct ScaffoldResult` — `directory`, `files` (full paths in creation order), `gameId`.
- `class ProjectScaffold` — two static `create()` overloads: one taking full `ScaffoldOptions`, one convenience form `(directory, name, force=false)`. Throws `Usage` (invalid names/ids, or a non-empty directory without force) and `Io` (filesystem failure).

The result is `game.json`, one character, one background, one dialogue, one danmaku pattern, one stage, `textures/README.md`, and `README.md`. That tree validates with `ContentValidator` and packs with `PackFile`, and produces no binary art.

**How it connects**: only `tests/test_scaffold.cpp` and third-party consumers that use the library directly; the CLI's `init` uses the generator, not the scaffold; the Designer does not use it.

**Beginner note**: a "scaffold" only lays out the directory skeleton, while a "generator" also writes runnable code — compare the next section to see the difference. The second `create()` overload demonstrates C++ **overloading**: same function name, distinguished by the parameter list, with `bool force = false` as a default argument.

#### `project_generator.hpp` — the generator for a complete buildable game project (253 lines)

**What problem it solves**: whether you click "New project" in the Designer or type `vstg init` in a terminal, you expect a **complete project you can build and run immediately**, not a pile of JSON that still needs hand-filling. This is the largest header in the toolchain: it defines all generator inputs and outputs and provides **two equivalent entry points** for two kinds of callers.

**Key pieces**:

- Two entry points: the free function `generateProject(ProjectGenerationOptions)` is the Designer-facing **non-throwing** API — on failure it returns `ok=false` plus an `error` message; `ProjectGenerator::generate(ProjectSpec)` is the CLI/test-facing **throwing** rich API — on failure it throws `Error`, on success it returns a detailed `ProjectOutput`. The comment at the top of the header is explicit:

```cpp
//   * generateProject(ProjectGenerationOptions) - the in-process API used by the
//     Designer: never throws, returns ok/error/createdFiles.
//   * ProjectGenerator::generate(ProjectSpec)   - the rich throwing API used by
//     the `vstg` CLI and tests: extra options (template, tick rate, force) and
//     a detailed result (project id, paths, engine path, ...).
```

- `struct ProjectGenerationOptions` — `directory` and `name` (required); `projectId` (empty means a random UUID v4 is generated); `engineSourceDir` (the engine source tree to record); `vendorEngine` (defaults to `true`: copy the engine into `vendor/VulkanSTG_Engine`); `locales` (five by default: `en`, `zh-CN`, `zh-TW`, `ja`, `ko`); `logicalWidth`/`logicalHeight`; `overwrite`; extra fields `defaultLocale`, `tickRate`, `templateName` (`"starter"` or `"empty"`), `layoutPreset`.
- `struct ProjectGenerationResult` — `ok`, `error`, `createdFiles`.
- `enum class ProjectTemplate` — `Starter` (a playable vertical slice: splash → title → story → stage → clear → ending) and `Empty` (writes only the manifest, game, config, a default background, a splash/title screen pair, and the main font, so the project opens in the Designer and starts to the title); `parseProjectTemplate()` (accepts `"starter"`/`"default"` and `"empty"`/`"minimal"`) and `projectTemplateName()`.
- `struct ProjectSpec` — the rich API input: `name` (defaults to `"My STG"`), `id`, `directory`, `locales`, `defaultLocale`, `logicalWidth`/`logicalHeight`, `tickRate`, `engineSourceDir`, `vendorEngine`, `templateName` (the C++ keyword `template` cannot be a member name, hence the `Name` suffix), `layoutPreset`, `force`.
- `struct GeneratedProjectFile` (`path` + `relativePath`) and `struct ProjectOutput` (`directory`, `projectId`, `gameId`, `executableName`, `projectManifest`, `contentRoot`, `sourceRoot`, `vendoredEnginePath`, `files`, `fileCount()`).
- The static methods of `class ProjectGenerator`: `generate()`, `makeProjectId()` (produce a UUID v4 string), `isValidProjectId()` (check the 8-4-4-4-12 hex shape), `executableNameFor()` (derive a CMake target name from a name/id: lowercase ASCII, starting with a letter, falling back to `"vstg_game"`), `recordedEnginePath()` (predict the engine path written to the manifest without touching the filesystem), `layoutPresetIds()`, `isKnownLayoutPreset()`, `layoutPresetGeometry()`.
- `struct LayoutPresetGeometry` — the geometry of one of the five built-in screen-layout presets: canvas size, the playfield rectangle, and whether the sidebar is visible plus its rectangle. `layoutPresetGeometry()` requires a known preset (call `isKnownLayoutPreset()` first); `"custom"` returns the default touhou-style playfield with a hidden sidebar.

The generated project structure (excerpted from the header comment):

```text
<project>/
  project.vstg.json          <- project manifest: openable by the Designer
  Content/                   <- schema-v2 content
  Source/                    <- runnable C++17 game (vstg::Application)
  CMakeLists.txt             <- finds the engine and builds the game
  CMakePresets.json          <- `cmake --preset debug|release`
  cmake/ProjectDefaults.cmake
  scripts/build.sh|build.bat|run.sh|run.bat
  vendor/VulkanSTG_Engine/   <- optional engine copy (vendorEngine = true)
  README.md  .gitignore
```

**How it works**: fill `options`/`spec` → validate name, id, directory, locales, resolution, template, and layout preset → decide the project identity (id, gameId, executable name, engine path) → generate the JSON under `Content/`, the C++ under `Source/`, and the build scripts → copy the engine into `vendor/` when requested → write each file atomically → return the file list. File contents come from the builders in `src/detail/project_generator_*`; `project_generator.cpp` only orchestrates.

**How it connects**: `vstg init` uses the non-throwing entry point (and wraps any failure into a `Usage` error, see 6.2); the Designer's `framework/project/Project.cpp` conditionally includes it with `__has_include("vstg/toolchains/project_generator.hpp")`, calls `generateProject()`, then opens the created project, and shows a friendly message in builds without the generator; `tests/test_project_generator.cpp` covers the generated result.

**Beginner note**: a **UUID (Universally Unique Identifier)** is a random-looking identifier of the form `6f1c0e2a-…`, effectively unique. The same feature has two entry points because a GUI does not want exceptions escaping its event loop (the Designer uses the value-returning version), while a CLI wants clearly categorized exceptions to map onto exit codes (the CLI uses the throwing version).

#### Common C++ idioms in the headers

After reading 13 headers, several patterns repeat. Knowing them makes any C++ code faster to read:

| Idiom | Where it appears | Meaning and purpose |
|---|---|---|
| Public-data `struct` | `Diagnostic`, `PackFile::Entry`, `ReplayInput`, `ProjectSpec`, `ScaffoldOptions`, etc. | "Value objects" that only hold data, with `public` members by default; the `= default value` after a member gives every option a sensible default |
| `[[nodiscard]]` | Nearly every function returning a result | The compiler warns when a return value is ignored; right for `validate()`, `detect()`, `buildFromDirectory()` and similar functions whose result must not be dropped |
| `VSTG_TOOLCHAINS_API` | Every class name and public free function | Export/import macro; expands to nothing on non-Windows or in a static build |
| `enum class` | `ErrorKind`, `Severity`, `Button`, `ShaderStage`, `ProjectTemplate` | Scoped, strongly typed, no implicit integer conversion; right for "a finite set of values" |
| `noexcept` | `value()`, `size()`, `available()`, `isValidProjectId()`, etc. | Promises the function will not throw; aids optimization and tells callers "this is a cheap query" |
| `[[noreturn]]` | `fail()` | Tells the compiler the call never returns, avoiding "missing return" warnings |
| `explicit` | `ContentValidator(options)`, `ShaderCompiler(path)` | Forbids implicit conversion; `ContentValidator v = options;` is rejected |
| Static factories | `PackFile::load()`, `ShaderCompiler::detect()`, `ProjectScaffold::create()` | Clear, named static functions instead of a pile of constructor overloads |
| Returning objects by value | `PackFile`, `ReplayFile`, `ValidationReport` | C++17 guarantees copy elision, so returning a large object is not slow and the interface stays simple |

One design rule matters most; compare the two failure styles:

| Failure type | Examples | Reported as | How callers handle it |
|---|---|---|---|
| Cannot continue | File cannot be opened, corrupt archive, invalid arguments | Throws `Error` (with an `ErrorKind`) | CLI catches and maps to an exit code; Designer catches and shows a message |
| The content itself is wrong | Missing JSON field, dangling reference, CRC mismatch | Returns `DiagnosticReport`/`ValidationReport` | Print `toText()`/`toJson()`; decide the exit code from `ok()`/`valid()` |

This split is what makes "report every problem in one pass" possible: if every error threw an exception, the first error would stop the run.

**Recap**:

- The 13 headers under `include/vstg/toolchains/` form the library's public contract; the four groups "contract → general tools → data formats → business capabilities" are the clearest way to read them.
- `export.hpp` handles Windows DLL export/import; `error.hpp` reports failures through categorized exceptions; `diagnostics.hpp` collects content problems in a report.
- The four tool headers solve checksums, safe file I/O, path safety and globs, and string formatting.
- `pack_file.hpp`/`replay_file.hpp` define two binary formats and both separate structural validation from integrity validation, with deterministic output and atomic writes.
- `content_validator.hpp` owns content correctness; `shader_compiler.hpp` owns external compilers; `project_scaffold.hpp` is the old minimal-tree generator; `project_generator.hpp` is the full project generator with a throwing and a non-throwing entry point.

### 6.2 `src/main.cpp` — the command-line program

In this chapter: 6.1 answered "what does the library provide"; this section answers "how does a real program use it". `src/main.cpp` is the only source file of the CLI (1285 lines) and strings all 10 commands together. You will see the standard skeleton of a command-line program: collect arguments → parse arguments → call library functions → print results → return an exit code; on error, the outermost `main()` translates the exception into an exit code.

First, the terminal concepts that recur in this section:

- **Argument**: one of the space-separated strings after the command. A program receives them through `argc` (the count) and `argv` (an array of strings).
- **Option**: an argument starting with `-`. A single dash is a short option (`-o`), a double dash is a long option (`--output`, `--json`); arguments without a dash are **positional arguments**.
- **Standard output / standard error (stdout/stderr)**: two output channels. This project's rule: normal text and every `--json` result go to stdout, error messages go to stderr.
- **Exit code**: the 0–255 integer a program returns to the shell when it finishes; 0 means success, non-zero means failure, and scripts decide what to do next from it.
- **JSON (JavaScript Object Notation)**: a plain-text data format of the form `{"key": value}` that both people and programs can read.

`main.cpp` is organized into these regions in order (line numbers change, so locate by symbol):

| Region | Main symbols | Purpose |
|---|---|---|
| Help text | `kGlobalHelp`, `kPackHelp` and the other `k*Help`/`k*Usage` constants | Full help plus a one-line usage for every command |
| Argument parsing | `OptionSpec`, `ParsedArgs`, `parseArguments()`, `usageError()` | The hand-written general option parser |
| Small helpers | `humanBytes()`, `parseUnsigned()`, `parseSigned()`, `jsonEscape()`, `describeFlags()` | Number conversion, byte formatting, JSON escaping |
| Archive commands | `commandPack()`, `commandUnpack()`, `commandList()`, `commandVerify()` | `pack`/`unpack`/`list`/`verify` |
| Validation command | `commandValidate()` | `validate` |
| Replay commands | `commandReplay()`, `replayInspect()`, `replayVerify()`, `replayCreateFixture()`, `printReplayInspect()`, `makeFixtureInputs()` | `replay` and its three subcommands |
| Shader command | `commandShader()` | `shader` |
| Generator command | `commandInit()` | `init` |
| Other commands | `commandCrc32()`, `commandVersion()`, `commandHelp()` | `crc32`/`version`/`help` |
| Entry point | `main()` | Dispatch, exception catching, exit codes |

The whole file sits inside an **anonymous namespace** (`namespace { … }`): its symbols are visible only in this file, which is C++'s "file private". The `using namespace vstg::toolchains;` at the top lets the code write `PackFile` without the full name.

#### 6.2.1 Program skeleton: `main()`, dispatch, and exit codes

`main()` does only four things:

1. Copy `argv[1..]` into a `std::vector<std::string>` (skipping the program name `argv[0]`).
2. **Special-case dispatch**: no arguments → print the global help and return 0; `help`/`-h`/`--help` → `commandHelp()`; `version`/`--version` → `commandVersion()`; something that looks like an option (`-` followed by more than one character) → report "unknown global option".
3. **Command dispatch**: a chain of `if (command == "pack") { return commandPack(rest); }` comparisons hands the remaining arguments `rest` to the matching function; no match → print "unknown command" to stderr and return 2.
4. **One safety net**: the whole dispatch is wrapped in `try { … } catch`, which translates exceptions into exit codes.

The real code (the exception handling in `main()`):

```cpp
} catch (const Error &error)
{
    std::cerr << "vstg: error: " << error.what() << "\n";
    if (error.kind() == ErrorKind::Usage)
    {
        std::cerr << "Run 'vstg --help' or 'vstg help <command>' for usage.\n";
    }
    return exitCodeFor(error.kind());
} catch (const std::exception &error)
{
    std::cerr << "vstg: internal error: " << error.what() << "\n";
    return 1;
}
```

The strategy is visible here: the library and the parser only throw `Error`; **only `main()` knows about exit codes**. Reference capture avoids copying the exception object; `catch (const std::exception &)` is the last line of defence (for example `std::bad_alloc`) and returns 1 as an internal error. Error messages always go to stderr, which keeps the JSON on stdout clean and parseable by another program.

The full exit-code mapping (implemented by `exitCodeFor()` in `src/error.cpp`; the README has the same table):

| Exit code | Meaning | Comes from which `ErrorKind`/path |
|---:|---|---|
| 0 | Success | The command returned 0 normally |
| 1 | An artifact or the content failed validation/verification, or an internal error | `Format`, `Validation`, `Internal`; `verify`/`validate`/`replay` returning 1 directly; an unexpected `std::exception` |
| 2 | Usage error (bad argument, unknown command/option, invalid value) | `Usage`; everything thrown by `usageError()` |
| 3 | I/O error (missing file, unreadable directory, write failure) | `Io` |
| 4 | External tool missing (no shader compiler on the system) | `ExternalTool` |
| 5 | External tool failed (compiler reported an error) | `Process` |

Seven `ErrorKind` values map onto six exit codes: `Format`, `Validation`, and `Internal` all become 1 — for a script, "your artifact is bad" matters more than "which category of bad", and the category is still visible in the stderr text.

**Beginner note**: exceptions "bubble up" through the call stack automatically, so `commandPack()` can call library functions without any `try/catch`; when something really fails, the `Error` flies all the way to `main()`, which keeps the business code linear and clean.

#### 6.2.2 Help text: documentation compiled into the program

At the top of `main.cpp` are 13 `constexpr const char *` constants: a full help text per command (`kPackHelp`, `kInitHelp`, …) plus a short usage line per command (`kPackUsage`, …). The full help uses a **raw string literal**: everything inside `R"( … )"` is kept as written, so newlines and quotes need no escaping.

The real code (an excerpt from the global help's command list):

```text
Commands:
  pack        Pack a content directory into a deterministic .vstgpack archive
  unpack      Extract a .vstgpack archive
  list        List archive entries with sizes and CRCs
  verify      Verify a .vstgpack archive (magic, bounds, paths, CRC)
  validate    Validate content JSON against the asset format specification
  replay      Inspect, verify or create .vstgreplay files
  shader      Compile GLSL to SPIR-V and optionally embed it as a C++ header
  init        Create a complete, self-building standalone game project
  crc32       Print the CRC-32 (IEEE) of a file
  version     Print version information
  help        Show help for a command
```

`commandHelp()` is a chain of `if (name == "pack") { std::cout << kPackHelp; }` comparisons: no argument prints the global help, a known command prints its help, and anything else prints "unknown command" to stderr and returns 2. Every `commandXxx()` also supports a local `--help`: when it finds the flag it prints the help and returns 0.

The `k*Usage` lines are used in error messages: when `pack` is missing `-o`, the message is "`pack: missing required -o/--output`" plus a newline plus `kPackUsage`.

**Beginner note**: help texts as `constexpr` constants are placed in read-only data at compile time, costing nothing at run time, and living in the same file as the command makes them easy to maintain. The price is that **there is no automatic synchronization**: adding an option means editing both the `OptionSpec` list and the help text.

#### 6.2.3 The hand-written option parser: `OptionSpec`, `ParsedArgs`, `parseArguments()`

The project does not pull in a command-line parsing library; it hand-writes a roughly 70-line general parser. The project promises "no dependency other than the standard library and the bundled JSON library", and the 10 commands share the same option grammar, so a hand-written parser gives precise error messages more easily.

Two data structures define "what an option looks like" and "the parse result":

```cpp
struct OptionSpec
{
    std::string name;                 // canonical name, e.g. "--output"
    std::vector<std::string> aliases; // aliases, e.g. {"-o"}
    bool takesValue = false;          // whether it consumes a value
    bool repeatable = false;          // whether it may appear more than once
};

struct ParsedArgs
{
    std::vector<std::string> positional;              // positional arguments
    std::map<std::string, std::vector<std::string> > values; // values per option
    std::set<std::string> present;                    // option names seen
    [[nodiscard]] bool has(const std::string &name) const;      // was it present
    [[nodiscard]] std::string value(const std::string &name) const; // last value
    [[nodiscard]] std::vector<std::string> all(const std::string &name) const; // all values
};
```

(The three `ParsedArgs` methods are one-line bodies in the source; the implementations are omitted here.) The algorithm of `parseArguments(arguments, specs, commandName)` is:

1. Build a `lookup` table mapping every spec's **canonical name and all aliases** to the same spec, so `-o` and `--output` take the same path.
2. Scan tokens left to right; after a lone `--`, every token becomes a positional argument (a command-line convention for passing values that look like options).
3. A token starting with `-` and longer than one character is treated as an option; for a long option, look for `=` and split `--name=value` into a name and an inline value; an unknown name calls `usageError(...)`.
4. If the option takes a value: use the inline value if present, otherwise "eat" the next token (so the `-5` in `--created -5` becomes a value); report an error when a non-repeatable option appears twice. A flag with an inline value (`--json=1`) is also an error.
5. Push values into `values[canonical name]` and record the name in `present`; every other token goes to `positional`.

The real code (value handling and duplicate detection, step 4):

```cpp
if (spec.takesValue)
{
    std::string value;
    if (hasInlineValue) { value = inlineValue; } else
    {
        if (index + 1 >= arguments.size())
        {
            usageError(commandName + ": option " + spec.name + " requires a value");
        }
        value = arguments[++index];
    }
    if (!spec.repeatable && parsed.has(spec.name))
    {
        usageError(commandName + ": option " + spec.name + " specified more than once");
    }
    parsed.values[spec.name].push_back(std::move(value));
}
```

The table summarizes the parser's behaviour; you can verify each row yourself:

| Command line | Result |
|---|---|
| `-o out`, `--output out`, `--output=out` | All three work; long options accept an inline `=` value |
| `--exclude "*.md" --exclude "raw/**"` | `--exclude` is declared repeatable, so both values are kept |
| `--output a --output b` | Error "specified more than once" |
| `--json --json` | No error (a repeated flag is recorded once) |
| `-o=out` | Unknown option: only long options accept `=` |
| `vstg pack -- -strange-name` | Everything after `--` is passed to the command as positional arguments |
| `--created -5` | `-5` becomes the value of `--created` (the parser does not reject values starting with `-`) |

**Beginner note**: `std::map` is a dictionary sorted by key and `std::set` is a set of unique values; `present` being a `set` makes "is it present?" fast. Note that **duplicate detection only applies to options that take a value**; repeated boolean flags are not errors (the set deduplicates them). This is a "good enough" engineering implementation, not a complete GNU `getopt` clone.

#### 6.2.4 Value conversion and output helpers

The parser only turns arguments into strings; the actual number conversions come from these functions:

- `parseUnsigned(text, optionName, maximum)` — string to `std::uint64_t`: `0x` means hexadecimal, otherwise decimal; `std::stoull()` consumes the whole string (checked), then the value must not exceed `maximum`; failures throw `Usage` with the option name in the message.
- `parseSigned(text, optionName, minimum, maximum)` — the same idea, supporting negative decimal and hexadecimal values with range checks; used for `--created` (Unix seconds, which may be negative).
- `humanBytes(bytes)` — format a byte count with a `B`/`KiB`/`MiB`/`GiB` suffix, so `pack`/`list` can print "how big in total".
- `jsonEscape(text)` — hand-written JSON string escaping: `"`, `\`, newline, carriage return, and tab become their escapes, and other control characters below 0x20 become `\u00xx`; it keeps the failure objects of `init --json` and `replay inspect --json` valid JSON.
- `describeFlags(flags)` — turn a replay's `flags` integer into the readable description `practice`/`cleared`/`unknown 0x…`.

The real code (the start of `parseUnsigned()`; `usageError()` is a one-line wrapper that throws `Usage`):

```cpp
std::uint64_t parseUnsigned(const std::string &text, const std::string &optionName,
                            std::uint64_t maximum)
{
    if (text.empty()) { usageError(optionName + " requires an unsigned integer"); }
    std::uint64_t value = 0;
    try
    {
        std::size_t consumed = 0;
        if (startsWith(text, "0x") || startsWith(text, "0X"))
        {
            const std::string digits = text.substr(2);
            value = std::stoull(digits, &consumed, 16);
            …
```

These functions bundle "parse + range check + error message" into one call, leaving a single line in a command such as `parseUnsigned(parsed.value("--frames"), "--frames", 1000000)`. The actual bounds can be checked in the source, for example: `--frames` at most 1,000,000, `--tick-rate` at most 1000, `--difficulty` at most 3, `--width`/`--height` at most 16384, `--initial-score` at most `UINT32_MAX`.

**Beginner note**: `std::stoull` throws standard-library exceptions on failure (not the project's `Error`), so `parseUnsigned` catches `std::exception` and converts everything into `Usage`, keeping the user on "argument error" instead of a crash. Also, `std::cout` formatting state "sticks" for later output, so remember to restore it.

#### 6.2.5 The ten commands, one by one

All commands follow the same call chain:

```text
main()  →  commandXxx(arguments)  →  parseArguments()  →  [usageError() throws Usage]
                                        ↓ success
                                  call library API (may throw Error)
                                        ↓
                           std::cout / std::cerr output, return 0 or 1
                                        ↓ exception bubbles up
                             main() catch  →  exitCodeFor()  →  process exits
```

First an overview of the options and library APIs each command uses, then the details worth expanding:

| Command | Main options | Library APIs used | Output | On failure |
|---|---|---|---|---|
| `pack` | `-o/--output` (required), `--exclude` (repeatable) | `PackFile::buildFromDirectory`, `save` | Count + total payload size | Exception → exit code from `ErrorKind` |
| `unpack` | `-o/--output` (required) | `PackFile::load`, `unpackTo` | Number of files written | Same |
| `list` | `--json` | `PackFile::load`, `toJson`, `entries` | Table or JSON | Same |
| `verify` | `--json` | `PackFile::verifyFile` (never throws) | Report text or JSON | Report not OK → 1 |
| `validate` | `--json`, `--strict` | `ContentValidator::validate` | Report text or JSON | `valid()` false → 1 |
| `replay inspect` | `--json` | `ReplayFile::load`, `verify`, `toJson` | Header/stats/validation details | Report not OK → 1; in JSON mode a read failure also → 1 |
| `replay verify` | `--json` | `ReplayFile::verifyFile` | Report text or JSON | Report not OK → 1 |
| `replay create-fixture` | `-o` (required) + 11 optional flags | `ReplayFile(header, inputs)`, `save` | Frame count/duration summary | Bad argument → 2 |
| `shader` | `-o`, `--embed-header`, `--name` | `ShaderCompiler::detect`, `compile` | Compiler name, SPIR-V size, written paths | No compiler → 4, compilation failed → 5 |
| `init` | `--name` (required) + 13 optional flags | `generateProject` | File list + next steps, or JSON | Generation failed → 2 |
| `crc32` | none | `readFileBytes`, `crc32` | One line `0x…` | I/O failure → 3 |
| `version` | none | `versionString` from `version.hpp` | Three lines of version info | Always 0 |

Some points deserve a closer look:

**The four archive commands**: `commandPack()` first checks "exactly one positional argument" and "`-o` is present", then does the work in three lines:

```cpp
PackFile::BuildOptions options;
options.excludePatterns = parsed.all("--exclude");
const PackFile pack = PackFile::buildFromDirectory(contentDirectory, options);
pack.save(outputPath);
```

After that it sums the `size` of `entries()` to print the total payload. `commandList()` prints `pack.toJson()` directly with `--json`, otherwise a `SIZE`/`CRC32`/`PATH` table using `std::setw`. Note the design of `commandVerify()`: `verifyFile()` turns every failure, including "file not found", into diagnostics, so `vstg verify missing.vstgpack` exits with **1 (verification failed) rather than 3 (I/O error)** — the conclusion of "verify this file" is itself "it does not pass".

**validate**: `--strict` only sets `ContentValidationOptions::strictWarnings`, and one line `report.valid() ? 0 : 1` picks the exit code; strict mode does not add or remove diagnostics.

**The three-level replay structure**: `commandReplay()` checks whether the first argument is a subcommand (`inspect`/`verify`/`create-fixture`) and also accepts `help`/`--help`/`-h` to print the replay help; the remaining arguments are sliced and passed to the matching function. `replayInspect()` has a special JSON error path:

```cpp
} catch (const Error &error)
{
    if (parsed.has("--json"))
    {
        std::cout << "{\n  \"valid\": false,\n  \"error\": \"" << jsonEscape(error.what()) << "\"\n}\n";
        return 1;
    }
    throw;
}
```

That is: **a JSON-oriented script still gets valid JSON even when the file cannot be read** (`valid: false` plus the error message), while human mode rethrows so `main()` maps the `ErrorKind` to 3 or 1. `replayCreateFixture()` is the only command that "creates a file without input": it requires `-o`, bounds-checks the 11 options (`--frames` ≤ 1,000,000, `--tick-rate` > 0 and ≤ 1000, `--difficulty` ≤ 3), and then `ReplayFile(header, inputs)` fixes the version/frame count/CRC before `save()`. The inputs come from `makeFixtureInputs()`, which generates them with deterministic modulo patterns (shot on 4 of every 30 frames, bomb on frame 100 of every 180, slow on 20 of every 60, direction cycling with the frame number), so identical arguments always produce identical bytes — ideal as a test fixture.

**shader**: it requires "at least one of `-o` or `--embed-header`", and `--name` only makes sense with `--embed-header` (otherwise it is a usage error). Then `ShaderCompiler::detect()` finds the compiler and `compile()` compiles; the command does not check `available()` itself because `compile()` throws `ExternalTool` when no compiler exists, and the mapping produces exit code 4 naturally.

**init**: it has the most options, but the skeleton is still "convert → validate → call → output". Details: `--layout` is passed through `trimAscii` and then `ProjectGenerator::isKnownLayoutPreset()`; when `--engine` is absent the `VSTG_ENGINE_DIR` environment variable is read; the `vendorEngine` rule is "`--vendor` forces copying; without `--no-vendor` and with an engine directory it also copies; an explicit `--no-vendor` records the path only"; `--locales` is split on commas, each item trimmed, and empty items dropped; `--width`/`--height`/`--tick-rate` go through `parseUnsigned`'s range checks. Then the non-throwing `generateProject()` is called; failures are wrapped uniformly into `Usage` (so every generation failure exits 2, without distinguishing I/O from format):

```cpp
const ProjectGenerationResult result = generateProject(options);
if (!result.ok) { throw Error(ErrorKind::Usage, "init: " + result.error); }
```

In `--json` mode the command hand-writes JSON with `ok`/`directory`/`fileCount`/`files` (the file paths are relative to the project directory); in text mode it prints each created file (with a `+` prefix) and gives next-step build advice that depends on whether the engine was vendored or an engine path was recorded.

**crc32 / version / help**: the three shortest commands. `vstg crc32 <file>` reads the whole file with `readFileBytes()`, computes `crc32(bytes.data(), bytes.size())`, and prints `"0x" + hex32(...)`; `version` prints the `vstg` and library versions, the archive/replay format versions, and the content schema version (from `versionString`, a value such as `Release 26.12.100`); `help` is described in 6.2.2.

**Beginner note**: every `commandXxx()` first checks the positional-argument count and required options; the usual command-line habit is to **fail early**. Extra positional arguments usually mean the user typed the command wrongly.

#### 6.2.6 `--json` output mode: an interface for scripts

People read tables; scripts read JSON. In `main.cpp`, the commands that support `--json` are `list`, `verify`, `validate`, `replay inspect`, `replay verify`, and `init`; `pack`, `unpack`, `shader`, `crc32`, and `version` currently have only human-readable output.

JSON is produced in two places:

1. **JSON from the library** (`list`, `verify`, `validate`, `replay inspect`/`verify`): the library builds ordered objects with `nlohmann/json` (a header-only C++ JSON library) and calls `dump(2)`, producing two-space indentation with a trailing newline. Key order is fixed, CRCs and seeds are `"0x…"` strings (avoiding numeric precision and radix ambiguity), and severities and error codes are fixed lowercase strings.
2. **JSON hand-written in `main.cpp`** (the `init --json` summary and the `replay inspect --json` failure object): assembled as strings with `jsonEscape()`. The CLI itself does not depend on the JSON library, and adding a dependency for these two small outputs is not worth it.

The top-level keys of each command's JSON (checked against the source):

| Command | JSON top-level structure |
|---|---|
| `list --json` | `source`, `version`, `entryCount`, `totalSize`, `entries` (each with `path`/`offset`/`size`/`crc32`) |
| `verify --json` | `ok`, `errorCount`, `warningCount`, `infoCount`, `diagnostics` (each with `severity`/`code`/`file`/`pointer`/`message`) |
| `validate --json` | `valid`, `strict`, `filesChecked`, `errorCount`, `warningCount`, `infoCount`, `issues` (same fields as above) |
| `replay inspect --json` | `source`, `valid`, `header` (the decoded header), `inputStats` (including a `buttons` array), `validation` (`valid`/`errorCount`/`warningCount`/`issues`) |
| `replay verify --json` | The same diagnostic-report structure as `verify --json` |
| `init --json` | `ok`, `directory`, `fileCount`, `files` (an array of strings) |

Two usage rules: **JSON is written only to stdout** (errors still go to stderr), so `vstg validate x --json > report.json` always yields valid JSON; and **the exit code and the JSON content are independent**, so a script must check both — `validate --json` may print `"valid": false` and exit 1, or exit 0 while the JSON still carries warnings.

**Beginner note**: this is the point of "machine-readable output": any JSON parser can retrieve fields reliably, with no regular expressions over human text. Keeping "stable identifiers" (exit codes, error codes, JSON keys) separate from "messages for humans" is the key to tools that automation can reuse.

**Recap**:

- `src/main.cpp` is a single-file CLI: help constants → general parser → small helpers → one `commandXxx()` per command → `main()` dispatch and exception safety net.
- The hand-written parser describes options with `OptionSpec` and stores results in `ParsedArgs`; it supports aliases, `--name=value`, repeatable options, and the `--` terminator, and throws `Usage` for invalid usage.
- All failures end in `main()`'s `catch`, where `exitCodeFor()` maps the seven `ErrorKind` values to 0–5; content/artifact problems return 1 directly through a report's `ok()`/`valid()`.
- The ten commands cover archives, validation, replays, shaders, project generation, and CRC; `--json` lets scripts consume `list`/`verify`/`validate`/`replay`/`init`, and JSON goes only to stdout.
- The best order to read `main.cpp`: `main()` and `parseArguments()` → a simple command (such as `crc32`) → the most complex one, `init`.


### 6.3 `src/content_validator.cpp` — the content validator

In this chapter: this is the longest file in the toolchain (2,949 lines, close to a third of all source). It turns "is this content JSON correct?" into a list of diagnostics that you can read line by line and that scripts can consume. This section first explains the architecture — document kinds, diagnostic codes, the three closing passes — and then walks the rules by document family.

**File map**

| File | Lines | Role |
|---|---|---|
| `src/content_validator.cpp` | 2,949 | All of content validation: per-document schema, cross-file references, orphan files, texture references, the project manifest |
| `include/vstg/toolchains/content_validator.hpp` | 97 | Public interface (covered in 6.1): `ContentValidationOptions`, `ValidationReport`, `ContentValidator` |

#### What problem it solves

A game's content is a tree of JSON documents that reference each other: `game.json` points to stages and screens, a stage points to backgrounds, danmaku, dialogue and a boss character, and a button on a screen points to another screen. Those references are plain strings. A typo does not crash anything immediately; it makes the game fail to find a resource at some later moment. The validator reads the whole tree before you launch the game: it checks each document's own types and value ranges, then checks that every reference points at a document that really exists, and finally warns about "orphan" documents that nothing references.

Its output is not a yes/no flag but a `ValidationReport` that can hold many diagnostics at once. So you fix all reported problems in one pass instead of fixing one, running again, and fixing the next. It throws (`ErrorKind::Io`) only when the input path itself cannot be accessed (missing, neither file nor directory, unreadable directory), because that is no longer a content problem.

#### Key pieces: four layers

Read the file top to bottom in four layers:

1. **Document kinds.** The `Kind` enum has 18 values (17 real kinds plus `Unknown`), `kindNoun()` gives a human-readable noun ("danmaku pattern") and `categoryDirectory()` gives the directory a kind lives in (`characters`, `bullets/lasers`, …). Three helpers guess the kind from the directory name (`kindFromDirectoryName`), from characteristic JSON fields (`inferKindFromJson`) or from a file path (`kindFromPath`); single-file validation relies on them.
2. **Validation state.** `ValidationState` is the ledger for the whole run, `Context` is "where we are" (file path + JSON pointer), and 18 `read*` functions are the reading primitives.
3. **Rules.** 34 `validate*` functions (8 v1 versions, 26 v2 versions). Each document family has a main function; nested structures (danmaku emitters, UI elements, story nodes) get smaller helpers.
4. **Closing passes and entry points.** Three `resolve*` functions do the cross-file checks; `loadAndValidateDocument`/`loadCategory`/`validateContentRoot`/`validateSingleFile` walk the disk; then come the two report renderings and `ContentValidator::validate()`.

The most important fields of `ValidationState`:

| Field | Type | Role |
|---|---|---|
| `report` | `ValidationReport *` | Diagnostics are appended here |
| `docs` | `std::vector<DocRecord>` | Every validated document (kind, id, file, file stem) |
| `ids` | `std::map<Kind, std::set<std::string>>` | All ids collected, per kind |
| `firstFileForId` | `std::map<Kind, std::map<std::string, std::string>>` | Lets a duplicate-id error say where the id was first defined |
| `referenced` | `std::map<Kind, std::set<std::string>>` | Ids referenced by other documents, used by the orphan check |
| `references` | `std::vector<PendingReference>` | References waiting to be resolved (may accept several target kinds) |
| `textureReferences` | `std::vector<TextureReference>` | Texture names waiting to be checked |
| `gameLoaded` | `bool` | Whether `game.json` was successfully read from the content root (enables the orphan check) |

```cpp
struct PendingReference
{
    // A reference may accept more than one document kind (e.g. UiElement
    // actionTarget is a screen or a story id).  At least one kind must contain
    // the id.
    std::vector<Kind> targets;
    std::string id;
    std::string file;
    std::string pointer;
    std::string context;
};
```

The comment explains why `targets` is a vector: a screen button's `actionTarget` may point either at another screen or at a story, so one reference can have several legal target kinds. `context` is the "who is referencing" text used in error messages, for example `"boss phase"` or `field "fontId"`.

`Context` deserves a look on its own: it stores a file path plus an RFC 6901 JSON pointer (for example `/events/3/tick` means the `tick` field of the fourth element of the `events` array). `child("events")` appends a segment, `index(3)` appends an array index and `field("tick")` appends a field name. If a segment contains `~` or `/`, they are escaped to `~0`/`~1`; otherwise the pointer itself would be ambiguous.

```cpp
[[nodiscard]] Context child(const std::string &key) const
{
    return Context{state, file, pointer + "/" + escapePointerToken(key)};
}
```

#### How it works: from a path to a report

```text
validate(path)
  ├─ regular file → validateSingleFile()
  │     └─ kindFromPath() → loadAndValidateDocument() → one "cross-file checks skipped" info
  └─ directory → validateContentRoot()
        ├─ ① decide: project folder or content root
        │     game.json present → content root
        │     only project.vstg.json → validate the manifest, resolve contentRoot
        ├─ ② load each file: game.json + 15 category directories
        │     loadAndValidateDocument(): BOM → UTF-8 → JSON → kind → version → rules
        ├─ ③ three closing passes
        │     resolveReferences() → resolveOrphans() → resolveTextureReferences()
        └─ ④ build the ValidationReport (toText / toJson)
```

The first decision needs a word: a Designer project folder has `project.vstg.json` at its root and the real game content under `Content/` (or under whatever subdirectory the manifest names in `contentRoot`). A bare content root *is* the `Content/` directory itself. The validator probes both file names first and then picks the path.

The load order is fixed: `game.json` first, then the categories `characters`, `backgrounds`, `dialogue`, `danmaku`, `stages`, `screens`, `stories`, `fonts`, `audio`, `spellcards`, `config`, `bullets/shapes`, `bullets/motions`, `bullets/lasers`, `bullets/advanced`. Each category directory contributes only the `.json` files directly inside it (no recursion), sorted by file name; a category directory that does not exist is simply skipped.

`loadAndValidateDocument` is the single-document pipeline that strings together "read the file → check the encoding → parse JSON → decide the kind → dispatch the rules":

```cpp
std::size_t contentOffset = 0;
if (bytes.size() >= 3 && bytes[0] == 0xEF && bytes[1] == 0xBB && bytes[2] == 0xBF)
{
    contentOffset = 3; // Tolerate a UTF-8 BOM.
}
// …turn bytes into text and confirm it is valid UTF-8
if (!isValidUtf8(text))
{
    state.add(Severity::Error, "content.invalidUtf8", display, "", "document is not valid UTF-8");
    return false;
}
json root;
try { root = json::parse(text); } catch (const json::parse_error &error)
{
    state.add(Severity::Error, "json.parseError", display, "",
              std::string("invalid JSON: ") + error.what());
    return false;
}
```

It tolerates a UTF-8 BOM (the three bytes `EF BB BF` that Windows Notepad likes to add): they are skipped before parsing. Any other encoding (GBK, UTF-16) produces one clear "not valid UTF-8" error instead of a pile of confusing parse errors.

#### Diagnostic codes: four namespaces, 34 stable codes

Every diagnostic has five fields: `severity`, `code` (stable), `file`, `pointer` (a JSON pointer) and `message`. **Codes are for machines**: scripts should match on `code`, not on `message`, because messages may be reworded at any time. The pointer locates the problem down to a field, so an editor can jump to the right input box.

Codes are grouped by "whose problem it is":

| Prefix | Count | Meaning | Typical codes |
|---|---|---|---|
| `schema.*` | 14 | One document does not match its schema: missing field, wrong type, out of range, bad enum… | `schema.missingField`, `schema.invalidType`, `schema.invalidRange`, `schema.invalidEnum`, `schema.invalidColor`, `schema.invalidArraySize`, `schema.invalidValue`, `schema.unknownEnumValue`, `schema.duplicateId`, `schema.inconsistentAim`, `schema.formatVersion`, `schema.idCharacters`, `schema.idLength`, `schema.emptyArray` |
| `content.*` | 17 | Relationships between documents, or between files and directories | `content.missingReference`, `content.duplicateId`, `content.filenameMismatch`, `content.unreferencedFile`, `content.missingTexture`, `content.missingGameJson`, `content.invalidContentRoot`, `content.eventOrder`, `content.missingClearEvent`, `content.eventBeyondLength`, `content.unknownPath`, `content.unknownDropItem`, and more |
| `json.*` | 2 | The file is not valid JSON at all | `json.parseError`, `json.rootNotObject` |
| `io.*` | 1 | The file could not be read (permissions, disk…) | `io.readFailed` |

The full list with meanings is in the "Validation rules and diagnostic codes" section of `toolchain/README.md`; the table above only picks the most common ones. The grouping matters more than the count: **`schema.*` is usually fixable inside one file, `content.*` needs cross-file reasoning, `json.*` means the file is broken, and `io.*` means the environment is broken.**

There are only three severities, matching `Severity` in `diagnostics.hpp`: `error` always makes the report invalid; `warning` is only a hint in normal mode and fails the report with `--strict`; `info` never affects the result. The validator chooses the level while writing each rule: "an id with non-ASCII characters" is a warning (still usable, but risky as a file name), while "a reference to a non-existent id" is an error (the game will definitely misbehave).

#### Reading primitives: 18 `read*` functions

All schema checks go through these functions; they are this validator's type system. Each one first calls `member()` to look up a field (if a required field is missing it reports `schema.missingField` and returns a null pointer), then checks the JSON type, then the value range, and only then writes the result into the output parameter.

| Function | Responsibility | Codes |
|---|---|---|
| `readString` | String; optionally must be non-empty | `schema.invalidType` / `schema.invalidValue` |
| `readInteger` | Integer; optional min/max; rejects unsigned values above int64 | `schema.invalidRange` |
| `readNumber` | Floating point; optional range; rejects NaN/Inf | `schema.invalidRange` |
| `readBool` | Boolean | `schema.invalidType` |
| `readObject` / `readArray` | Object or array; an array can have a minimum length | `schema.invalidType` / `schema.invalidArraySize` |
| `readEnum` | Enum; unknown values are errors by default, or warnings on request | `schema.invalidEnum` / `schema.unknownEnumValue` |
| `readColor` | 4-component `[r,g,b,a]`, each in `[0,1]` | `schema.invalidColor` |
| `readVec2` / `readOptionalVec2` | 2-component `[x,y]` | `schema.invalidType` |
| `readRectField` | 4-component `[x,y,w,h]`, also accepts an `{x,y,w,h}` object | `schema.invalidType` |
| `readLocalizedField` | Localized text: a `{"en":"...", ...}` object or a plain string (v1 compatibility) | `schema.invalidType` |
| `checkContentRelativePath` | Content-relative path that must pass `validateSafeRelativePath()` | `schema.invalidValue` |

These functions **never throw**: a wrong type appends a diagnostic and returns `false`, and the caller moves on to the next field. That is why one document can produce dozens of diagnostics in a single run, and why the code looks like "a long sequence of ifs".

```cpp
out = number;
if (number < minimum || number > maximum)
{
    context.error("schema.invalidRange", at,
                  "value " + std::to_string(number) + " " + rangeText(static_cast<double>(minimum),
                      static_cast<double>(maximum)));
    return false;
}
```

The snippet is the range check inside `readInteger`. `rangeText()` turns bounds such as `[1, 1000]`, `>= 0` or `<= 100` into plain English, so the error tells you how to fix the value. The bounds themselves are written at the call site: in `readInteger(context, root, "tickRate", tickRate, true, 1, 1000)` the `1, 1000` *is* the rule.

#### The rules by document family

This table is the practical heart of the section: the left column is what you are likely to author, the right column is what the validator really checks. Note that **there is no data-driven schema table** — every rule lives in the `validate*` function of its family, with hand-written field names, ranges and defaults. Adding a check for a new field means adding a `readNumber(...)` call to that function.

| Family (directory) | Main function | Required fields and key rules |
|---|---|---|
| Game manifest `game.json` | `validateGameV2` (v1: `validateGame`) | `title`, `logicalWidth`/`logicalHeight` (1–16384), `tickRate` (1–1000); references `splashScreen`/`titleScreen`/`story`/`startupStage`/`gameConfig`; reference lists `characters[]`/`stages[]` (duplicate reference warning, empty list warning); `defaultLocale`/`locales` |
| Project manifest `project.vstg.json` | `validateProjectManifestV2` | `formatVersion` must be 1 (content documents use 2); `projectId` required; localized `name`; optional `contentRoot`/`sourceRoot`/`buildRoot`/`cacheRoot`/`enginePath`/`defaultLocale`/`gameManifest`/`buildPreset`; boolean `vendoredEngine`; string array `locales` |
| Characters `characters/` | `validateCharacterV2` (v1: `validateCharacter`) | `name`, `role` enum (`player`/`boss`/`midboss`/`enemy`/`narrator`/`extra`); `sprite`/`focusSprite` textures; `speed`/`focusSpeed`/`hitbox`/`lives` (0–99)/`bombs`; `portraits[]` (id, label, texture, frames, scale, offset, anchor); `defaultFont` reference, `nameColor` |
| Backgrounds `backgrounds/` | `validateBackgroundV2` | Localized `name`, `topColor`/`bottomColor`, `starCount`/`starSpeed`/`starColor`; `layers[]` (texture, scroll, repeat, alpha 0–1, tint, scale, offset) |
| Dialogue `dialogue/` | `validateDialogueV2` | `lines[]` with at least one entry; each line has `speaker`, `portrait` texture, `side` (`left`/`right`/`center`), localized `text`, `duration`, `fontId`/`voiceId` references, `expression` |
| Danmaku `danmaku/` | `validateDanmakuV2` (v1: `validateDanmaku`) | `emitters[]` with at least one emitter; emitter `id` unique **inside this pattern** (`schema.duplicateId`); `type` enum (v1: `ring`/`fan`/`aimed`/`random`; v2 adds `spiral`/`burst`/`laser`); `aim` enum (v2 adds `player_lead`/`fixed`/`random`); `type: "aimed"` requires a player-aim mode or `schema.inconsistentAim`; `bullet` appearance; `shapeId`/`motionId`/`laserId`/`advancedId` references |
| Stages `stages/` | `validateStageV2` (v1: `validateStage`) | `background`/`music`/`bossMusic` references; `length`; `playerSpawn`; `storyScene`/`endingId`; `events[]` must exist; event `tick` must be non-decreasing (`content.eventOrder` warning) and must not exceed `length` (`content.eventBeyondLength` warning); event types in v1 are `wave`/`dialogue`/`boss`/`clear`, v2 adds `music`/`effect`/`spellcard`/`wait`; a stage without a `clear` event gets a warning |
| Bullet definitions `bullets/*/` | `validateBulletShapeV2`, `validateBulletMotionV2`, `validateLaserV2`, `validateAdvancedBulletV2` | Shapes: `kind` (`texture`/`circle`/`ellipse`/`polygon`/`ring`/`star`/`capsule`), `radius`/`outline`/`sides` (3–1024)/`innerRadius`/`points`/`generatorExpression`; motions: `kind` plus formula fields such as `speedExpression`/`angleExpression`/`xExpression` and `variables`; lasers: `kind`, `width`/`length`, `warmupTicks`/`activeTicks`/`cooldownTicks`, `rotateSpeed`/`lengthSpeed`, `texture`, `motionId`; advanced bullets: `aim`/`spread`/`speed`/`accel`/`maxSpeed`/`angularVelocity`/`lifetime`, `splitShapeId`/`splitAtTick`/`splitCount` |
| Spell cards `spellcards/` | `validateSpellCardV2` | `characterId`/`patternId` references; `durationTicks`/`hp`/`bonus`; `effectKind` enum plus flash/shake/tint/slowdown/overlay parameters; `backgroundTexture`; `startSfx`/`declareVoice` audio references |
| Screens `screens/` | `validateScreenV2` → `validateUiElementV2` | `kind` enum (`splash`/`title`/`main_menu`/`stage_select`/`hud`/`pause`/`game_over`/`story`/`ending`/`custom`); `background`/`music`/`ambience` references; `elements[]`, each with `kind` (`label`/`button`/`image`/`bar`/`panel`/`spacer`), `rect`, `rotation`, `color`/`textColor`, `fontId`, `fontSize`, `zOrder`, `action` enum, `actionTarget` (screen **or** story), `value` 0–1; `nextScreen` reference, `fadeInTicks`/`fadeOutTicks` |
| Stories `stories/` | `validateStoryV2` | `scenes[]` with at least one scene; node `kind` enum (`line`/`choice`/`jump`/`end`/`ending`/`music_change`/`background_change`/`effect`/`wait`); a node's `targetScene` must name a scene in **the same story** (otherwise error); an ending's `sceneId` must exist too; `speakerId`/`fontId`/`voiceId`/`backgroundId`/`musicId`/`screenId` references |
| Fonts `fonts/` | `validateFontV2` | `name`/`family`; `file` must be a safe content-relative path; `pixelSize` (1–4096), `weight` (1–1000), `italic`/`pixelArt`, `lineHeight`, `letterSpacing`, `locales`/`usages` arrays, `fallbackId` font reference |
| Audio `audio/` | `validateAudioV2` | Localized `title`; safe relative `path`; `category` (`music`/`sfx`/`ambience`/`voice`); `volume` 0–1, `loop`, `fadeInTicks`/`fadeOutTicks`, `styleTags`, `loopStartTick`/`durationTicks` |
| Game config `config/` | `validateGameConfigV2` + `validateScreenLayoutV2` | Resolution, `resolutionMode` (`letterbox`/`stretch`/`integer_scale`), `resolutionPresets[]`, `vsync`/`frameRateLimit`/`integerScaling`, four volume levels 0–1, `bgmStyles[]` (`trackId` audio references), `keyBindings[]` (`primary`/`secondary` scan codes), `defaultDifficulty` (`Easy`/`Normal`/`Hard`/`Lunatic`), screen/story/stage/font references; the `layout` block's preset, playfield/sidebar rects (coordinates −8192–8192, sizes 0–8192), `hudOverlayScreen` screen reference; an unknown preset is only a warning and a missing `layout` is legal |

Two details are worth calling out:

- **The `type: "aimed"` cross-check.** `aimed` means "fire towards the player", so `aim` must be `player` (v1) or `player`/`player_lead` (v2). If a document says `aimed` but sets `aim` to `none`, the validator reports `schema.inconsistentAim`. This kind of "two fields must agree" rule is called a cross-field constraint; it is easy to miss with single-field type checks, and it is exactly where a hand-written validator earns its keep.
- **The stage timeline.** The validator does not run the game, but it keeps `previousTick` and compares events: a smaller tick is a warning (out-of-order events), a tick past `length` is a warning (it will never trigger), and a stage with no `clear` event is a warning (nothing ends it). None of these are errors, because the engine may still run; but they almost always mean the author made a mistake.

#### Cross-file checks: closing the three ledgers

After all documents are loaded, the validator runs three closing passes:

1. **`resolveReferences()`** looks every `PendingReference` from the loading phase up in the `ids` ledger. If found, the target id is recorded in `referenced` (used by the orphan check); if not, it reports `content.missingReference` with a message saying who references what and where it searched. When a reference accepts several target kinds, any one of them containing the id is enough.
2. **`resolveOrphans()`** walks all documents and warns with `content.unreferencedFile` when nothing references a document's id. There are three exemptions: `game.json` (the root), screens under `screens/` (the runtime opens them by flow, so they need not be statically referenced) and the project manifest; documents with an empty id are skipped too. The check is controlled by the `checkOrphanFiles` option — the Designer turns it off because "just created, not referenced yet" is normal while editing.
3. **`resolveTextureReferences()`** compares every texture name against the image file stems in `textures/` (`bg_night.png` → `bg_night`). There is an important precondition: **the check only runs when `textures/` contains at least one image**. A freshly scaffolded project has no art yet, and it should not be scolded for missing textures; if there is not a single image, the check simply returns.

```cpp
for (const Kind target: reference.targets)
{
    const auto kindIt = state.ids.find(target);
    if (kindIt != state.ids.end() && kindIt->second.count(reference.id) != 0)
    {
        found = true;
        state.referenced[target].insert(reference.id);
    }
    // …build the readable "characters or stories" search-location text
}
if (!found)
{
    state.add(Severity::Error, "content.missingReference", reference.file, reference.pointer,
              reference.context + " references " + kindNoun(primary) + " \"" + reference.id +
              "\" which does not exist in " + searched + "/");
}
```

One easy misunderstanding: **references match by `id`, not by file path.** A document `characters/player.json` with `"id": "player"` is found by `"playerId": "player"`; a file name that does not match the id is only a `content.filenameMismatch` warning (it helps humans find files) and does not affect resolution. Ids are unique only within a kind: a character and a stage may both be called `stage_01` without conflict.

#### Project manifest, project folders and v1 support

**Project folder vs content root.** `validateContentRoot()` checks whether `game.json` exists: if so, it validates the directory as a content root; if not, but `project.vstg.json` exists, it treats the directory as a Designer project folder — it validates the project manifest first (`formatVersion` must be 1), then reads the manifest's `contentRoot` field to find the content. `contentRoot` must pass `validateSafeRelativePath()`; a path like `../../etc` reports `content.invalidContentRoot` and falls back to the default `Content/`. The manifest is parsed twice: the validator has already reported JSON errors, and reading `contentRoot` parses it again and silently falls back on failure, so "the manifest is broken" and "keep validating the content" do not block each other. Display paths change accordingly: in project-folder mode diagnostics say `Content/game.json`, in bare-content-root mode they say `game.json`.

**v1 support.** The content model grew over time: first six document kinds (game, character, background, dialogue, danmaku, stage), later screens, stories, fonts, audio, bullets, spell cards and config. So the validator keeps two rule sets: documents with `formatVersion` 1 go through the historical `validateXxx` functions (the fixtures shipped back then are still valid), documents with 2 go through `validateXxxV2`. Kinds that only exist in v2 report a clear `schema.formatVersion` error when written as 1 (for example `screen documents require "formatVersion": 2`). v1 compatibility also shows up in lenient readings: localized text may be a plain string (treated as English), a `config` without a `layout` block falls back to the default layout, and unknown values in a few enum-like strings (such as a wave's `path` or a config layout `preset`) become warnings instead of errors. The principle: old, legal content should not suddenly turn red because the toolchain was upgraded.

**Scope of the duplicate-id and file-name checks.** Both checks are guarded by `fromContentRoot`: only documents loaded from a content root participate in "two documents in one category share an id is an error" and "file stem vs id mismatch is a warning". The project manifest, loaded on its own, must not compete with content documents for ids.

#### How it connects

- **Upwards.** The `vstg validate` subcommand in `src/main.cpp` builds `ContentValidationOptions` (`--strict` sets `strictWarnings`), calls `ContentValidator::validate()`, prints `report.toJson()` or `report.toText()` and uses `report.valid()` for exit code 0 or 1. The Designer's `designer/framework/validation/ValidationService.cpp` calls the same class in-process (`strictWarnings=false`, `checkOrphanFiles=false`) and converts diagnostics into its own UI issue list — the most direct example of "the toolchain is embedded".
- **Downwards.** Reading files uses `file_util`'s `readFileBytes`; path safety uses `path_util`'s `validateSafeRelativePath`; UTF-8 and case folding come from `string_util`; diagnostics and reports come from `diagnostics`; failures are thrown as `error`. JSON parsing and output use the third-party nlohmann/json library.

#### A beginner's note

Do not read from line 1 downwards. A better order: (1) look at `Kind`/`kindFromDirectoryName` to learn "directory ↔ document kind"; (2) look at `ValidationState`/`Context` and one `read*` function; (3) read `validateCommon()`; (4) compare the shortest family (`validateCharacter`, v1) with its v2 version; (5) read the dispatch switch in `loadAndValidateDocument()`; (6) read the three `resolve*` passes last. Seen in that order, the 2,949 lines are the same pattern — find a field, check its type, check its range, register a reference — repeated 34 times. One more observation: the file has **no data-driven schema table at all**; the rules are the code, so its readability comes from naming and sectioning, not from configuration.

**Recap**

- `content_validator.cpp` is structured as "load → per-document rules → three closing passes (references, orphans, textures) → report", with 34 validator functions split by document family.
- Diagnostic codes come in four groups — `schema.*` (single-document schema), `content.*` (cross-file relationships), `json.*` (parsing) and `io.*` (reading) — 34 codes in total; severities are error/warning/info. Scripts should match on `code`.
- Every field is checked through 18 `read*` primitives: types, ranges, enums, colours/vectors/rects, localized text, safe paths. The rules are hand-written code, not a schema table.
- Cross-file checks match ids only: a missing reference is an error; orphan files, file-name mismatches, missing textures and event ordering are warnings. Texture checks only run once some art exists.
- v1 documents keep their historical rules, v2 documents use the new rules; v2-only kinds must declare `formatVersion: 2`. Old styles such as plain-string localized text and a missing `layout` are still accepted.

### 6.4 `diagnostics.cpp` and `error.cpp` — diagnostics and errors

In this chapter: the validator, the packer and the replay inspector all follow the same "report" convention, and every failure where "the program cannot continue" follows the same exception convention. This section covers two small files: one collects problems into a list that is readable by humans and by machines, the other classifies failures and maps them to exit codes.

**File map**

| File | Lines | Role |
|---|---|---|
| `src/diagnostics.cpp` | 125 | Collecting, counting and merging `DiagnosticReport`, plus text/JSON rendering |
| `include/vstg/toolchains/diagnostics.hpp` | 83 | Declarations of `Severity`, `Diagnostic`, `DiagnosticReport` |
| `src/error.cpp` | 66 | The `Error` exception, `ErrorKind` classification, names and exit-code mapping, `fail()` |
| `include/vstg/toolchains/error.hpp` | 59 | Declarations of the error enum and exception class |

#### `src/diagnostics.cpp` — what one diagnostic looks like (125 lines)

**What problem it solves.** If the validator found 30 problems but could only throw the first one, you would fix one, run again, fix the next. So content-level problems are always *collected*: every checkpoint appends to a `DiagnosticReport`, and the report is printed at the end. This file is that container plus its two output formats.

**Key pieces.**
- `severityName()` — `Severity::Info/Warning/Error` → `"info"/"warning"/"error"`, the stable strings that appear in text and JSON output.
- `DiagnosticReport::add()` — appends one diagnostic, copying its five arguments into the `Diagnostic` struct.
- `DiagnosticReport::merge()` — appends another report after this one; the overload that takes a `filePrefix` prefixes every diagnostic's file path with it (used to fold a single-file report into a content-root report). Inside the library only the plain overload is used today; the prefixed one is for embedders.
- `errorCount()`/`warningCount()`/`infoCount()`/`ok(strictWarnings)` — counting and the success decision; with `ok(true)` warnings also fail.
- `toJson()` — emits `{"ok":bool,"errorCount":N,"warningCount":N,"infoCount":N,"diagnostics":[...]}`; `nlohmann::ordered_json` keeps field order fixed, which is friendlier for script diffs.
- `toText()` — one line per diagnostic, in the form `severity [code] file#pointer: message`; the file or pointer parts are omitted when empty.

**How it works.** The caller creates a report → each checkpoint calls `add()` → optionally `merge()` → `ok()` decides success → `toText()` for humans / `toJson()` for machines. `ok()` deliberately takes a boolean `strictWarnings` rather than a `Severity`, because that is the only switch that affects the outcome:

```cpp
bool DiagnosticReport::ok(bool strictWarnings) const noexcept
{
    for (const Diagnostic &diagnostic: diagnostics_)
    {
        if (diagnostic.severity == Severity::Error) { return false; }
        if (strictWarnings && diagnostic.severity == Severity::Warning) { return false; }
    }
    return true;
}
```

**How it connects.** `ValidationReport` (the validator), `PackFile::verifyFile()` and `ReplayFile::verifyFile()` all contain or return a `DiagnosticReport`; `main.cpp` uses it to implement `--json`; the Designer converts `Diagnostic` values into its UI issue list.

**Beginner's note.** `Diagnostic` is a plain struct (five `std::string` fields), with no virtual functions and no inheritance — in C++, a "value type + container" is often better than a deep class hierarchy.

#### `src/error.cpp` — why failures come in seven kinds (66 lines)

**What problem it solves.** Reports handle "the user's content is wrong"; exceptions handle "the program cannot continue": a file cannot be read, a format is broken beyond parsing, arguments are invalid, no external compiler can be found, the compiler ran but failed, an internal invariant is broken. Each kind implies a different fix (edit content, edit the command line, install software, or file a bug), so `Error` carries an `ErrorKind` and the CLI maps it to a stable exit code.

**Key pieces.**
- `ErrorKind` — `Io=0`, `Format=1`, `Validation=2`, `ExternalTool=3`, `Process=4`, `Usage=5`, `Internal=6`.
- `Error` — derives from `std::runtime_error` and stores one extra `kind_`; the copy constructor and copy assignment are written by hand (both the base message and `kind_` must be copied), while move operations are defaulted. `what()` comes straight from the base class message.
- `errorKindName()` — the stable lowercase name (`"io"`, `"format"`, `"external-tool"`, …).
- `exitCodeFor()` — maps a kind to the process exit code documented for the CLI.
- `fail()` — a one-line throw: `fail(ErrorKind::Io, "...")`.

| `ErrorKind` | Name | Exit code | Typical situation |
|---|---|---|---|
| `Io` | `io` | 3 | File/directory missing, unreadable, write failure |
| `Format` | `format` | 1 | Archive/replay header corrupt, unsafe path, format limit exceeded |
| `Validation` | `validation` | 1 | Content validation failed (the CLI usually returns a report instead of throwing this) |
| `ExternalTool` | `external-tool` | 4 | glslc/glslangValidator not found |
| `Process` | `process` | 5 | The external compiler ran but failed |
| `Usage` | `usage` | 2 | Invalid command-line or API arguments |
| `Internal` | `internal` | 1 | An invariant was broken (should never happen) |

```cpp
int exitCodeFor(ErrorKind kind) noexcept
{
    switch (kind)
    {
        case ErrorKind::Io: return 3;
        case ErrorKind::Format:
        case ErrorKind::Validation:
        case ErrorKind::Internal: return 1;
        case ErrorKind::Usage: return 2;
        case ErrorKind::ExternalTool: return 4;
        case ErrorKind::Process: return 5;
    }
    return 1;
}
```

**How it connects.** `main.cpp` catches `const Error &error` at the outermost level, prints `vstg: error: <what()>` and returns `exitCodeFor(error.kind())`; `pack_file.cpp`/`replay_file.cpp`/`project_generator.cpp`/`content_validator.cpp` throw `Error`; the `*_verifyFile()` functions turn `Error` back into diagnostics, because "verifying a broken file" is normal business rather than a program crash. The Designer's `ValidationService` also has a `catch (const std::exception &)` fallback.

**Beginner's note.** This is the standard C++ exception pattern: a custom exception type plus an error-kind enum. Remember two sentences: `what()` is the human message (may change), `kind()` is the machine classification (stable). To add an exit code to the CLI you only edit `exitCodeFor()` and the README table; no other code changes.

**Recap**

- `DiagnosticReport` is the container for content problems: add/merge/count/`ok()`, rendered as line-oriented text or as JSON with fixed field order.
- One diagnostic = severity + stable code + file + RFC 6901 pointer + message; scripts match the code, humans read the message.
- `ErrorKind` splits program failures into 7 kinds and `exitCodeFor()` maps them to exit codes 0–5; `Error` derives from `std::runtime_error`, `what()` gives the message and `kind()` the classification.
- Two channels with a clear division: content problems go through reports (report everything at once), program problems go through exceptions (stop early).
- `verifyFile()` translates exceptions into diagnostics, so "verify" never crashes on a broken file.

### 6.5 General utilities — crc32 / file_util / path_util / string_util / bytes / process

In this chapter: seven "small parts" files — CRC-32 checksums, whole-file I/O, path safety, string helpers, little-endian byte helpers, and external process launching. They are only dozens to a couple of hundred lines each, yet the correctness and safety of the whole toolchain are built on them.

**File map**

| File | Lines | Role |
|---|---|---|
| `src/crc32.cpp` | 51 | CRC-32/IEEE checksum (table-driven, streamable) |
| `src/file_util.cpp` | 133 | Read/write whole files; writes are atomic "temp file + rename" replacements |
| `src/path_util.cpp` | 249 | Portable relative-path validation, safe joining, glob matching, directory scanning |
| `src/string_util.cpp` | 169 | UTF-8 validation, lower-casing/trimming, slugs, C++ identifiers, hex, UTC time |
| `src/detail/bytes.hpp` | 73 | Internal little-endian read/write helpers (not installed) |
| `src/detail/process.hpp` | 31 | Subprocess interface: `ProcessResult`, `runProcess()`, `describeCommand()` |
| `src/detail/process.cpp` | 225 | POSIX fork/exec and Windows CreateProcess implementation with captured combined output |

(The matching public headers `include/vstg/toolchains/crc32.hpp`, `file_util.hpp`, `path_util.hpp` and `string_util.hpp` were already covered as interfaces in 6.1; this section focuses on the implementation.)

#### First, a tiny primer: bytes, hex and little-endian

A multi-byte integer can be stored on disk in two orders: most-significant byte first is big-endian, least-significant byte first is little-endian. Every binary format in this project is little-endian. For example, the SPIR-V magic number `0x07230203` is written to a file as `03 02 23 07`; `readU32()` assembles those 4 bytes back into `0x07230203`. Hex is handy for reading binary formats because each pair of hex digits is exactly one byte.

#### `src/crc32.cpp` — CRC-32/IEEE (51 lines)

**What problem it solves.** A file can lose a byte or two while being copied, downloaded, packed or unpacked. CRC-32 computes a 4-byte "fingerprint" of arbitrarily long data: the same data gives the same value, and changed data almost certainly gives a different one. Every payload in an archive and the whole input section of a replay carry this fingerprint; recomputing and comparing it on read detects corruption.

**Key pieces.** The algorithm parameters are the reflected polynomial `0xEDB88320` (IEEE 802.3, the same one used by zlib/PNG), an initial value of `0xFFFFFFFF`, a final XOR with `0xFFFFFFFF` and reflected input/output; these details hide in the `kPolynomial`/`kInitial` constants and the final XOR in `value()`, invisible to callers. `makeTable()` builds the 256-entry lookup table at compile time (`constexpr`); `update()` streams data in: `state = table[(state ^ byte) & 0xFF] ^ (state >> 8)`; `value()` returns the final value; `compute()` does it in one shot. Two verifiable test values: an empty input is `0x00000000`, and `"123456789"` is `0xCBF43926`.

```cpp
constexpr std::array<std::uint32_t, 256> makeTable() noexcept
{
    std::array<std::uint32_t, 256> table{};
    for (std::uint32_t i = 0; i < 256; ++i)
    {
        std::uint32_t crc = i;
        for (int bit = 0; bit < 8; ++bit)
        {
            crc = (crc & 1u) != 0u ? (crc >> 1) ^ kPolynomial : (crc >> 1);
        }
        table[i] = crc;
    }
    return table;
}
```

**How it works.** Construct (internal state `0xFFFFFFFF`) → call `update()` any number of times → call `value()`. Because the interface hides the initial and final inversion, the value matches common tools such as `zlib.crc32` exactly.

**How it connects.** `pack_file.cpp` computes a CRC for each payload and writes it into the index; `replay_file.cpp` computes the `payloadCrc32` of the input section; the `vstg crc32` subcommand in `main.cpp` calls `crc32()` directly; `tests/test_crc32.cpp` pins the algorithm with standard test vectors.

**Beginner's note.** A CRC is not encryption: it guards against accidental corruption, not tampering. The table-driven approach is the classic "space for time" trade.

#### `src/file_util.cpp` — whole-file I/O and atomic writes (133 lines)

**What problem it solves.** Every feature of the toolchain reads JSON or writes binary artefacts. Writing with a plain `ofstream` has a risk: if the program crashes or the machine loses power halfway, the destination becomes a half-written file. `writeFileBytes()` writes to a temporary file first and renames it into place, so the destination is always either the old complete version or the new complete version — never a half-product.

**Key pieces.** `readFileBytes()` gets the length with `file_size()` (also checking it against the `size_t` limit), opens the file in binary mode, reads everything into a `std::vector<std::uint8_t>`, and checks `gcount()` for a short read and `bad()` for an error; any failure calls `fail(ErrorKind::Io, ...)`. `writeFileBytes()` creates parent directories recursively, builds a unique temporary name in the same directory with `makeTemporaryPath()` (`<name>.vstg-tmp-<pid>-<counter>`), writes, flushes, checks the stream, then renames over the destination. Windows `rename` cannot replace an existing destination, so on failure it removes the destination and retries the rename — that branch is the key to cross-platform behaviour. `readTextFile()`/`writeTextFile()` are plain-text overloads; text writes do no newline translation (UTF-8 bytes on every platform).

```cpp
const std::filesystem::path temporary = makeTemporaryPath(path);
{
    std::ofstream stream(temporary, std::ios::binary | std::ios::trunc);
    // …write data, flush, remove the temp file on failure
}
std::error_code renameError;
std::filesystem::rename(temporary, path, renameError);
if (renameError)
{
    // Windows does not replace an existing destination with rename().
    removeIfExists(path);
    renameError.clear();
    std::filesystem::rename(temporary, path, renameError);
}
```

**How it works.** Read = check size → open stream → read it fully → verify errors. Write = create parent directories → write temp file → rename → (on Windows failure, remove and retry). All errors carry the path and throw `ErrorKind::Io`, so the CLI can print them directly.

**How it connects.** Nearly every module uses it: the validator reads JSON, the packer reads and writes archives, the replay codec reads and writes replays, the shader compiler writes `.spv` files and headers, the generator writes whole projects. Temporary names combine the process id and an atomic counter so concurrent processes do not overwrite each other.

**Beginner's note.** The `std::error_code` overloads of the filesystem API (`file_size(path, ec)`, `rename(a, b, ec)`) do not throw; they report failure through `ec`. This file uses them and then throws its own `Error`, which lets the message include business context ("cannot read …").

#### `src/path_util.cpp` — portable paths and globs (249 lines)

**What problem it solves.** Unpacking an archive is a classic "path traversal" risk: if the archive contains an entry like `../../.ssh/authorized_keys`, naively joining `root / entry.path` writes outside the extraction directory. `validateSafeRelativePath()` is that guard, and **it is stricter than POSIX allows** so that a pack made on Linux also extracts safely on Windows, and vice versa.

**Key pieces.**
- `toGenericString()` — convert a `std::filesystem::path` to a `/`-separated string; diagnostics and JSON use this form everywhere.
- `validateSafeRelativePath()` — returns an empty string when safe, otherwise a human-readable reason. The rules: non-empty; at most 4095 bytes; not absolute (cannot start with `/`); cannot end with `/`; no empty, `.` or `..` segments; each segment at most 255 bytes; no Windows reserved device names (`CON`/`PRN`/`AUX`/`NUL`/`COM1-9`/`LPT1-9`, compared case-insensitively and ignoring extensions); no NUL or control characters; none of the Windows-forbidden characters `< > : " | ? *` and no backslash; a segment must not end with a space or dot (Windows silently strips them).
- `isSafeRelativePath()` — the boolean version; `safeJoin(root, rel)` — validate, then join, throwing `ErrorKind::Format` when unsafe; extraction re-checks every path through it.
- `globMatch()` — a hand-written recursive glob matcher: `*` does not cross `/`, `?` matches one non-`/` character, `**` may cross `/` and `**/` matches zero or more leading directories; no escaping, no character classes, case-sensitive.
- `normalizeExcludePatterns()` / `isExcluded()` — clean up user-supplied exclude patterns (trim, `\`→`/`, strip `./` and a leading `/`, turn a trailing `/` into `/**`). A pattern without `/` is also matched against the file's basename, so `--exclude "*.tmp"` excludes `.tmp` files at any depth.
- `collectRegularFiles(root)` — recursively collect regular files, **skipping symlinks** (so pack contents are reproducible and never drag in link targets), sorted by bytes.

```cpp
if (segment.empty()) { return "path contains an empty segment"; }
if (segment == "." || segment == "..") { return "path contains a '.' or '..' segment"; }
if (segment.size() > 255) { return "path segment is longer than 255 bytes"; }
if (isReservedWindowsName(segment)) { return "path segment uses a reserved Windows device name"; }
```

**How it works.** Path safety = scan segment by segment → reject absolute paths and escaping segments → reject forbidden characters and lengths → reject cross-platform traps. Glob matching = the recursive `matchGlob()` function; when it meets `**` it tries every `/` boundary, and `**/` has its own specialisation `matchStarStarSlash()`.

**How it connects.** `pack_file.cpp` uses `validateSafeRelativePath()` for entries, `collectRegularFiles()` to find files and `isExcluded()` to filter; `unpackTo()` uses `safeJoin()` against traversal; `content_validator.cpp` uses `validateSafeRelativePath()` for `contentRoot`, `audio.path` and `font.file`; `shader_compiler.cpp` and `file_util.cpp` use `toGenericString()` in error messages.

**Beginner's note.** Read security code by thinking about the worst case: if this path came from an attacker, what could it do? `..`, absolute paths, Windows reserved names, very long paths and NUL bytes are all real attack surfaces. This file turns "safety" into a pure function that returns a reason string, which makes it easy to test and easy to reuse everywhere.

#### `src/string_util.cpp` — small string helpers (169 lines)

**What problem it solves.** JSON must be valid UTF-8; ids should work as file names; hex should be consistently lowercase; replay timestamps should be ISO-8601. These scattered needs live in one file so every module does not reimplement them.

**Key pieces** (small and dense, so a table):

| Function | Purpose | Notes |
|---|---|---|
| `isValidUtf8()` | Validate UTF-8 | Rejects overlong encodings, UTF-16 surrogates, code points above U+10FFFF, truncated sequences and continuation bytes used as leads |
| `toLowerAscii()` / `trimAscii()` | ASCII lower-case, trim whitespace | Only touch ASCII bytes; multi-byte characters are left alone |
| `startsWith()` / `endsWith()` | Prefix/suffix tests | Use `string_view::compare`; no allocation |
| `slugify()` | Display name → file/id-safe slug | `"My First Game!"` → `"my_first_game"`; non-ASCII bytes collapse into one separator; leading/trailing separators are dropped |
| `sanitizeIdentifier()` | Arbitrary text → legal C++ identifier | Invalid characters become `_`, a leading digit gets a `_` prefix, an empty result becomes `"spv"` (for shader embedding) |
| `hex32()` / `hex64()` | 8/16 lowercase hex digits | No `0x` prefix; the caller adds it in JSON |
| `formatUtcTimestamp()` | Unix seconds → `"2026-11-29T00:00:00Z"` | Uses `gmtime_r`/`gmtime_s`; returns an empty string on failure |

```cpp
std::string sanitizeIdentifier(std::string_view text)
{
    std::string out;
    out.reserve(text.size() + 1);
    for (char c: text)
    {
        if (isAsciiAlpha(c) || isAsciiDigit(c) || c == '_') { out.push_back(c); }
        else { out.push_back('_'); }
    }
    if (out.empty()) { out = "spv"; }
    if (isAsciiDigit(out.front())) { out.insert(out.begin(), '_'); }
    return out;
}
```

**How it works.** UTF-8 validation walks byte by byte: ASCII passes straight through; for a multi-byte lead byte the high bits determine how many continuation bytes follow, and then continuation bytes, overlong forms, the surrogate range and the upper bound are all checked. `formatUtcTimestamp` uses the thread-safe platform variants (POSIX `gmtime_r`, Windows `gmtime_s`) to avoid a shared static buffer.

**How it connects.** `content_validator.cpp` uses `isValidUtf8`/`toLowerAscii`; `pack_file.cpp` uses `isValidUtf8`/`toLowerAscii`/`hex32`; `replay_file.cpp` uses `isValidUtf8`/`hex32`/`hex64`/`formatUtcTimestamp`; `shader_compiler.cpp` uses `toLowerAscii`/`trimAscii`/`sanitizeIdentifier`; `path_util.cpp` uses `toLowerAscii`/`trimAscii`/`startsWith`.

**Beginner's note.** `std::string_view` is the C++17 read-only string reference: it copies nothing and owns nothing, which makes it a good parameter type; this file uses it heavily.

#### `src/detail/bytes.hpp` — the little-endian building blocks (73 lines)

**What problem it solves.** When writing binary formats, casting a struct pointer directly to bytes hits alignment, endianness and padding pitfalls. This internal header offers only two actions: append the low bytes of an integer to a `std::vector<uint8_t>`, and read an integer back from a byte array. Everything is explicit and portable.

**Key pieces.** `appendU16`/`appendU32`/`appendU64`/`appendI64`/`appendBytes` write; `setU16` patches in place (currently has no call site, kept for "change a field later"); `readU16`/`readU32`/`readU64`/`readI64` read. All are `inline`; the header notes it is "not installed — an implementation detail".

```cpp
inline void appendU32(std::vector<std::uint8_t> &out, std::uint32_t value)
{
    for (int shift = 0; shift < 32; shift += 8)
    {
        out.push_back(static_cast<std::uint8_t>((value >> shift) & 0xFFu));
    }
}

inline std::uint32_t readU32(const std::uint8_t *data)
{
    return static_cast<std::uint32_t>(data[0]) | static_cast<std::uint32_t>(data[1]) << 8 |
           static_cast<std::uint32_t>(data[2]) << 16 | static_cast<std::uint32_t>(data[3]) << 24;
}
```

**How it works.** Write = shift from low to high, append one byte (8 bits) at a time. Read = shift and combine in the opposite direction. `appendI64` converts to unsigned first and writes the two's-complement bits; `readI64` casts back — two's complement makes that a no-op.

**How it connects.** Only `pack_file.cpp` and `replay_file.cpp` include it. Changing the memory layout (to big-endian, say) means changing one file and the format code is untouched.

**Beginner's note.** This header is the perfect first example of explicit serialization: no pointer aliasing, no endianness assumption, no alignment problem. It is also a good exercise for shift operators and `static_cast`.

#### `src/detail/process.cpp` — launch an external process and capture its output (225 lines)

**What problem it solves.** The shader compiler is an external program (glslc/glslangValidator). The toolchain must launch it, pass arguments verbatim and capture its diagnostics to attach to its own error messages. Building a string with `system("glslc ...")` breaks on paths with spaces or quotes and invites command injection. This file passes an executable plus an argument vector straight to the OS, never through a shell.

**Key pieces.**
- `ProcessResult` — `exitCode` and the combined `output` (stdout + stderr); `process.hpp` exposes only this struct and two functions.
- `runProcess()` — POSIX branch: `fork()`, in the child redirect a temporary log file onto stdout/stderr with `dup2`, `execvp()`, `_exit(127)` on failure; the parent `waitpid()`s (retrying on `EINTR`) and decodes `WIFEXITED`/`WEXITSTATUS` or `WIFSIGNALED`/`WTERMSIG` (a signal death is reported as `128 + signal`). Windows branch: create an inheritable log-file handle, `CreateProcessA` with that handle as stdout/stderr, `WaitForSingleObject(INFINITE)`, `GetExitCodeProcess`.
- `quoteWindowsArgument()` — MSVCRT quoting rules: an empty argument becomes `""`; arguments containing space/tab/newline/quote are wrapped; backslashes before a quote are doubled, and trailing backslashes are doubled too. This is Windows command-line parsing legacy, and the comments explain it clearly.
- The temporary log file is `vstg-process-<pid>-<counter>.log` in the system temp directory, and `LogFileGuard` deletes it on destruction (RAII: the destructor cleans up).
- `describeCommand()` — builds a readable command string (quoting when needed) for error messages only; it is never executed.
- Note: **there is no timeout**. The child process is waited for indefinitely. That is acceptable for short tasks like compiling, but a stuck external program also hangs the caller.

```cpp
if (child == 0)
{
    const int descriptor = ::open(logPath.c_str(), O_WRONLY | O_CREAT | O_TRUNC, 0600);
    if (descriptor < 0) { _exit(127); }
    ::dup2(descriptor, STDOUT_FILENO);
    ::dup2(descriptor, STDERR_FILENO);
    if (descriptor > STDERR_FILENO) { ::close(descriptor); }
    ::execvp(executableString.c_str(), argv.data());
    _exit(127);
}
```

**How it works.** Check the executable path is non-empty → build the log path and attach the RAII cleanup → (POSIX/Windows branches) start the process and redirect output → wait for exit → read the log back → return the exit code and output. A launch failure throws `ErrorKind::Process`.

**How it connects.** The only caller is `shader_compiler.cpp`. `process.hpp` hides the two platform implementations behind the interface.

**Beginner's note.** This is a textbook example of "start a process without a shell": argument vector, redirection, waiting, exit codes, all present. Desktop platform specifics (`fork`/`CreateProcess`) are separated by `#if defined(_WIN32)` with shared logic outside — when reading, start with the `#else` (POSIX) branch and then the `#if` (Windows) branch.

**Recap**

- CRC-32/IEEE is table-driven, with the same parameters as zlib/PNG; the archive and replay formats rely on it to detect corruption.
- `file_util`'s atomic write = temporary file + rename, never a half-written file; `readFileBytes` verifies short reads.
- `path_util`'s `validateSafeRelativePath()` is stricter than POSIX and is the core of traversal-safe, cross-platform packing and extraction; `globMatch` supports `*`/`?`/`**`.
- `string_util` provides UTF-8 validation, slugs, C++ identifier sanitising, hex formatting and ISO-8601 timestamps.
- `detail/bytes.hpp` implements little-endian I/O with explicit shifts; `detail/process.cpp` launches child processes without a shell and captures combined output, but has **no timeout**.

### 6.6 `pack_file.cpp` — the `.vstgpack` archive

In this chapter: the packer turns a whole content directory into a single `.vstgpack` file for distribution, verification and extraction. This section first draws the v1 byte layout (fixed header, aligned payload area, index), then looks at how `pack_file.cpp` implements "deterministic packing" and "thorough verification".

**File map**

| File | Lines | Role |
|---|---|---|
| `src/pack_file.cpp` | 408 | Building, serializing, parsing, verifying and extracting `.vstgpack` v1, plus the JSON listing |
| `include/vstg/toolchains/pack_file.hpp` | 148 | The `PackFile` class, `Entry`, `BuildOptions` and constants (the interface was covered in 6.1) |

#### The `.vstgpack` v1 byte layout

All integers are little-endian. The file has three parts: **28-byte fixed header → payload area → index**.

```text
offset 0                                                          end of file
┌──────────────────────┬──────────────────────────┬──────────────────────┐
│ fixed header (28 B)   │ payloads (4-B aligned)    │ index (indexSize)     │
└──────────────────────┴──────────────────────────┴──────────────────────┘
```

The fixed header, field by field:

| Offset | Size | Field | Value / meaning |
|---:|---:|---|---|
| 0 | 8 | `magic` | ASCII `VSTGPACK` |
| 8 | 2 | `version` | `1` |
| 10 | 2 | `entryCount` | Number of entries (at most 65535) |
| 12 | 4 | `headerSize` | `28` (total fixed-header bytes) |
| 16 | 4 | `indexOffset` | Start of the index (4-byte aligned, ≥28, ≤ file size) |
| 20 | 4 | `indexSize` | Index size in bytes |
| 24 | 4 | `reserved` | Must be 0 |

The payload area starts at offset 28. Each entry's bytes follow the previous entry, and **after every entry zero padding brings the size to a multiple of 4**, so the absolute offset of the next section is always 4-byte aligned. `indexOffset` is the first byte after the payload area. The index is a sequence of records:

| Order | Size | Field | Meaning |
|---|---:|---|---|
| 1 | 2 | `pathLength` | Path length in bytes (no trailing NUL) |
| 2 | pathLength | `path` | UTF-8, `/`-separated content-relative path |
| 3 | 4 | `offset` | **Absolute** payload offset (not relative to the payload area) |
| 4 | 4 | `size` | Payload size in bytes |
| 5 | 4 | `crc32` | CRC-32/IEEE of the payload |

An example: two files `a.json` (10 bytes) and `b.bin` (3 bytes). `a.json` starts at 28; its payload ends, padding brings the position to 40, so `b.bin` starts at 40; the payload area ends at 43 and pads to 44, so `indexOffset = 44`. In the index, `a.json` records `offset=28, size=10` and `b.bin` records `offset=40, size=3`. That is what alignment padding looks like at the byte level. Storing `headerSize` in the header leaves room for future versions; putting the index at the end allows "write payloads sequentially first, then write the index"; `reserved` and the alignment rules let different implementations compare byte for byte; CRCs make any flipped bit detectable.

#### `src/pack_file.cpp` — packing, parsing and verifying (408 lines)

**What problem it solves.** It turns a content directory into a single distributable file while guaranteeing two things: "the same input → exactly the same bytes" and "suspicious input → reject or report instead of crashing". The former makes builds cacheable and reproducible; the latter is the security baseline.

**Key pieces.**
- Constants: `kVersion=1`, `kHeaderSizeField=28`, `kFixedHeaderBytes=28`, `kMagic[8]`; `Entry` is an index record (path/offset/size/crc32); `BuildOptions` only holds `excludePatterns`.
- `buildFromDirectory()` — scan the directory, filter, validate paths, read files, compute CRCs, and finally run `serialize()` + `parse()` through its own format so the returned object's offsets and CRCs match what would be on disk (this is also a writer self-check).
- `load()`/`parse()` — read the whole file and parse it; `parse()` performs all structural checks: file too small, magic, version, `headerSize`, `reserved`, `indexOffset` alignment/bounds, truncated index, empty/non-UTF-8/unsafe/duplicate paths, entry offset alignment/bounds, and leftover bytes at the end of the index.
- `serialize()` — computes offsets and CRCs, zero pads, assembles the index and header; more than 65535 entries, a single file or total size over 4 GiB, or an oversized index throws `ErrorKind::Format`.
- `verifyFile()` — `load()` + `verify()`, turning `Error` into `pack.io`/`pack.format` diagnostics and other exceptions into `pack.internal`; that is why it **never throws on a broken file**.
- `verify()` — recomputes every CRC (`pack.crcMismatch` error) and warns about paths that differ only by case (`pack.caseInsensitiveDuplicate` warning, because Windows/macOS file systems are case-insensitive and extraction would collide).
- `unpackTo()` — re-validates every path with `safeJoin()` before writing (defence in depth even though `parse()` checked it) and returns the number of files written; `find()`/`contains()`/`entryBytes()`/`computeEntryCrc()` are the query interface and `toJson()` is the output of `vstg list --json`.

**How it works** (packing): `collectRegularFiles()` collects in sorted order → exclude patterns filter → each file's path safety and length are checked → `readFileBytes()` + `crc32()` → `serialize()` produces the bytes → `parse()` re-reads them as a self-check → return the `PackFile`; writing = `save()` calling `writeFileBytes()` (atomic write). Reading/verifying goes: `load()` reads the whole file → `parse()` checks the structure and copies every payload into memory → `verify()` recomputes CRCs → `verifyFile()` translates everything into diagnostics.

```cpp
// the core of serialize(): write payloads, compute offsets and CRCs
const std::uint64_t offset = static_cast<std::uint64_t>(kFixedHeaderBytes) + payloadArea.size();
if (offset > std::numeric_limits<std::uint32_t>::max()) { /* ErrorKind::Format */ }
offsets[index] = static_cast<std::uint32_t>(offset);
crcs[index] = crc32(content.data(), content.size());
payloadArea.insert(payloadArea.end(), content.begin(), content.end());
while (payloadArea.size() % 4u != 0u) { payloadArea.push_back(0); }
```

```cpp
// parse() reading one index record
const std::uint16_t pathLength = readU16(bytes.data() + position);
position += 2;
std::string path(reinterpret_cast<const char *>(bytes.data() + position), pathLength);
position += pathLength;
entry.offset = readU32(bytes.data() + position);
entry.size = readU32(bytes.data() + position + 4);
entry.crc32 = readU32(bytes.data() + position + 8);
position += 12;
```

**Determinism.** The entry point sorts (`collectRegularFiles` uses `std::sort` by bytes), no timestamps or user names are stored, padding is all zeros and CRCs depend only on content. For the same input content the resulting `.vstgpack` is byte-identical — `tests/test_pack.cpp` compares the bytes of two pack runs.

**How it connects.** The `pack`/`unpack`/`list`/`verify` commands in `main.cpp`; `crc32` for checksums, `detail/bytes.hpp` for integers, `file_util` for whole-file I/O, `path_util` for file collection and path safety, and `string_util` for UTF-8/hex/case folding.

**Beginner's note.** The usual order for reading binary-format code: read the layout diagram in the comments → find the field order that `serialize()` writes → compare with the field order that `parse()` reads → then look at the bounds checks. `serialize()` and `parse()` are the two sides of the same format, so reading them side by side is the least effort.

**Recap**

- `.vstgpack` v1 = 28-byte fixed header + 4-byte-aligned payload area + index; each index record is "u16 path length + path + u32 offset/size/CRC", all little-endian.
- Packing is deterministic: sorted paths, no timestamps, zero padding, CRCs over payloads only.
- `parse()` handles structural safety (magic/version/bounds/alignment/path safety/duplicates); `verify()` handles content integrity (CRCs and case collisions).
- `verifyFile()` converts exceptions into diagnostics, so the CLI can always report problems instead of crashing.
- Extraction re-validates paths, keeping defence in depth.

### 6.7 `replay_file.cpp` — the `.vstgreplay` replay file

In this chapter: a replay records "which buttons the player pressed on each frame"; by replaying the same inputs the engine can reproduce a run. This section first draws the v1 160-byte header and 8-byte input records, then looks at how `replay_file.cpp` separates "structural parsing" from "semantic verification".

**File map**

| File | Lines | Role |
|---|---|---|
| `src/replay_file.cpp` | 543 | Parsing, serializing, verifying and inspecting `.vstgreplay` v1, plus input statistics and the JSON view |
| `include/vstg/toolchains/replay_file.hpp` | 187 | Constants, `Button`, `ReplayInput`, `ReplayHeader`, `ReplayInputStats`, `ReplayFile` |

#### The `.vstgreplay` v1 byte layout

All integers are little-endian. The file is **a 160-byte fixed header followed by exactly `frameCount` 8-byte input records**, with no trailing bytes.

```text
┌──────────────────────────────────────────────┬───────────────────────────────┐
│ fixed header (160 B)                          │ inputs, frameCount × 8 B       │
└──────────────────────────────────────────────┴───────────────────────────────┘
```

Header fields (every offset has a `kHeaderOffset*` constant in `replay_file.cpp`):

| Offset | Size | Field | Meaning |
|---:|---:|---|---|
| 0 | 8 | `magic` | ASCII `VSTGRPLY` |
| 8 | 2 | `version` | `1` |
| 10 | 2 | `headerSize` | `160` |
| 12 | 4 | `flags` | bit 0 = practice, bit 1 = cleared, the rest reserved |
| 16 | 8 | `createdUnixSeconds` | Creation time (signed 64-bit, informational only) |
| 24 | 8 | `seed` | PCG32 initial state |
| 32 | 4 | `tickRate` | Logic frames per second (normally 60) |
| 36 | 4 | `frameCount` | Number of input records |
| 40 | 4 | `difficulty` | 0 Easy / 1 Normal / 2 Hard / 3 Lunatic |
| 44 | 4 | `stageIndex` | Stage index (zero-based) |
| 48 | 32 | `gameId` | UTF-8, NUL padded |
| 80 | 32 | `stageId` | UTF-8, NUL padded |
| 112 | 32 | `characterId` | UTF-8, NUL padded |
| 144 | 4 | `initialScore` | Initial score (informational) |
| 148 | 4 | `payloadCrc32` | CRC-32/IEEE over the input records |
| 152 | 8 | `reserved` | Must be 0 |

One input record is 8 bytes: `u32 buttons`, `i8 axisX`, `i8 axisY`, `u16 reserved` (must be 0). There are 11 button bits: `Up`=`1<<0`, `Down`=`1<<1`, `Left`=`1<<2`, `Right`=`1<<3`, `Shot`=`1<<4`, `Bomb`=`1<<5`, `Slow`=`1<<6`, `Pause`=`1<<7`, `Menu`=`1<<8`, `Ok`=`1<<9`, `Cancel`=`1<<10`.

**Why it is designed this way.** A fixed 160-byte header and fixed 32-byte id fields mean any version of the tooling can read the header at fixed offsets without "read a length, then skip". `payloadCrc32` covers only the input records (not the header), so the toolchain can recompute the input fingerprint without rewriting the header. The `reserved` field is a seatbelt for future extensions and must be 0 today.

#### `src/replay_file.cpp` — parsing, verifying and statistics (543 lines)

**What problem it solves.** A replay is a binary file that may be corrupted, may come from an old version, or may have been written by a broken writer. The toolchain must do three things: **read it** (`inspect` shows the header and statistics), **verify it** (`verify` reports every kind of problem) and **create it** (`create-fixture` for tests, plus any embedder constructing replays). It does not simulate gameplay — that is the engine's job.

**Key pieces.**
- Constants: `kReplayVersion=1`, `kReplayHeaderSize=160`, `kReplayInputSize=8`, `kReplayButtonCount=11`, `kReplayMagic[8]`, `kReplayFlagPractice`/`kReplayFlagCleared`/`kReplayKnownFlags`.
- `buttonName()`/`difficultyName()` turn enum values into display names; `kAllButtons` lists the buttons in bit order for statistics; `ReplayHeader` (integers plus three id strings), `ReplayInput` (buttons/axisX/axisY/reserved) and `ReplayInputStats` (frames with input, frames each button was held, and so on).
- Internal helpers: `decodeFixedString()` (read until NUL), `encodeFixedString()` (check ≤32 bytes, no embedded NUL, valid UTF-8, then pad with zeros), `idFieldPaddingIsZero()` (all bytes after the NUL must be zero), `idFieldName()`.
- The `ReplayFile` API: `load`/`parse`, `verifyFile`, `serialize`/`save`, `header`/`inputs`, `computedPayloadCrc32`/`payloadCrcMatches`, `knownFlags`, `inputStats`, `durationSeconds`, `verify`, `toJson`.
- A key design decision: `parse()` only performs **structural** checks (magic/version/headerSize/total length); semantic problems (reserved bits, flags, ids, CRC, input record reserved bits) are left to `verify()` — so `inspect` can still display the header of a file whose header parses but whose semantics are wrong. `rawHeader_` is stored only when the object came from bytes, so the raw-text checks in `verify()` (reserved bytes, id padding) apply only to parsed files; writer-built objects guarantee those invariants in `serialize()` instead.

```cpp
const std::uint64_t expectedPayloadSize = static_cast<std::uint64_t>(header.frameCount) * kReplayInputSize;
const std::uint64_t expectedFileSize = static_cast<std::uint64_t>(kReplayHeaderSize) + expectedPayloadSize;
if (bytes.size() != expectedFileSize)
{
    failFormat("payload length mismatch: frameCount=" + std::to_string(header.frameCount) +
               " requires " + std::to_string(expectedPayloadSize) + " payload bytes (" +
               std::to_string(expectedFileSize) + " total) but the file has " +
               std::to_string(bytes.size()) + " bytes");
}
```

**How it works (reading).** `load()` reads the whole file → `parse()` checks length ≥160, magic, version, headerSize → reads the header fields → computes the expected total size from `frameCount` and requires it to match **exactly** (one extra byte is an error) → reads each 8-byte record. `verify()` then checks every item: version, reserved flag bits, `tickRate` (0 is an error, >1000 a warning), `difficulty` ≤3, an empty replay warning, the 8 reserved header bytes are zero, the id fields (UTF-8/length/non-empty/padding), whether the CRC matches, and the reserved bits of input records (up to 16 per-record errors, then one summary). `toJson()` combines the header, statistics and validation results into one JSON document.

```cpp
std::uint32_t ReplayFile::computedPayloadCrc32() const noexcept
{
    Crc32 crc;
    for (const ReplayInput &input: inputs_)
    {
        std::uint8_t buffer[kReplayInputSize];
        buffer[0] = static_cast<std::uint8_t>(input.buttons & 0xFFu);
        // …the other 3 bytes of buttons (little-endian)
        buffer[4] = static_cast<std::uint8_t>(input.axisX);
        buffer[5] = static_cast<std::uint8_t>(input.axisY);
        buffer[6] = 0;
        buffer[7] = 0;
        crc.update(buffer, sizeof(buffer));
    }
    return crc.value();
}
```

That snippet deserves attention: the CRC is computed over a *canonical* 8-byte record — bytes 6 and 7 are always 0 and `input.reserved` is ignored. So the CRC reflects only the real game input (buttons and axes), and garbage in the reserved bits does not change it. Conversely, non-zero reserved bits must be found separately by `verify()` via `replay.reservedInput`.

**How it works (writing).** Constructing `ReplayFile(header, inputs)` force-corrects `version`, `frameCount` and `payloadCrc32`; `serialize()` always writes version 1, a 160-byte header, `frameCount = inputs().size()`, zero reserved bytes and a recomputed CRC, and validates id length/encoding and that every input record's reserved field is 0; `save()` writes atomically. In other words, the "derived" header fields cannot be overridden by the user, which is a simple way to avoid writing inconsistent files.

**How it connects.** `replay inspect`/`replay verify`/`replay create-fixture` in `main.cpp`; `crc32` (payload CRC), `detail/bytes.hpp` (integers), `file_util` (whole-file I/O) and `string_util` (UTF-8, hex32/hex64, `formatUtcTimestamp`). The engine has a matching implementation (`engine/src/replay/Replay.cpp`) that reads and writes the same format; the toolchain's copy is the format's verifier and inspector and does not replay gameplay.

**Beginner's note.** This file is a good example of separating parsing from verification: `parse()` only guarantees the structure can be read safely, `verify()` makes semantic judgements. Why split? Because `inspect` wants to show as much information as possible (even for a semantically broken file), while `verify` must decide whether the file is usable. When reading the code, first copy the offset table of `parse()` onto paper, then follow `serialize()` to see the write order; that is the easiest way to memorise the format.

**Recap**

- `.vstgreplay` v1 = a 160-byte fixed header + exactly `frameCount` × 8-byte input records, all little-endian.
- The header holds magic/version/header size/flags/creation time/seed/tickRate/frameCount/difficulty/stageIndex/three 32-byte ids/initial score/payload CRC/an 8-byte reserved area.
- An input record = `u32 buttons` (11 button bits) + `i8 axisX` + `i8 axisY` + `u16 reserved` (must be 0).
- Structural checks live in `parse()`, semantic checks in `verify()`; `verifyFile()` turns parse failures into diagnostics too.
- The CRC covers only the input records and is computed over the "reserved zeroed" canonical form; on write, derived fields such as version/frame count/CRC are force-corrected.

### 6.8 `shader_compiler.cpp` — GLSL to SPIR-V

In this chapter: Vulkan does not understand GLSL source, only SPIR-V binaries; translating `.vert`/`.frag`/`.comp` into SPIR-V needs an external compiler. This section explains how the toolchain finds it, calls it safely, verifies its output, and can embed the SPIR-V directly into a C++ header.

**File map**

| File | Lines | Role |
|---|---|---|
| `src/shader_compiler.cpp` | 312 | Compiler discovery, invocation, error capture, SPIR-V validation, C++ embed-header generation |
| `include/vstg/toolchains/shader_compiler.hpp` | 104 | `ShaderStage`, `ShaderCompileOptions`, `ShaderCompileResult`, `ShaderCompiler` |

#### `src/shader_compiler.cpp` — discover, invoke, verify, embed (312 lines)

**What problem it solves.** Shader compilation is the only feature in the toolchain that starts an external process. Writing the `glslc` command by hand has several pain points: the compiler may not be installed, may live inside the Vulkan SDK instead of on PATH, paths may contain spaces, and when it fails you need to see its diagnostics. This file wraps the whole flow into a two-step API: `ShaderCompiler::detect()` finds a compiler (never throws), and `compile()` compiles (throwing an exception with a category and the compiler output on failure).

**Key pieces.**
- `ShaderStage` — `Vertex`/`Fragment`/`Compute`/`Unknown`; `shaderStageName()` returns `"vert"/"frag"/"comp"`; `shaderStageFromPath()` decides by extension (case-insensitive); any other extension is `Unknown` and `compile()` reports `ErrorKind::Usage`.
- `ShaderCompileOptions` — `outputPath` (`.spv` path, may be empty), `embedHeaderPath` (C++ header path, may be empty), `embedName` (array name, defaults to the source file stem), `extraArguments` (passed through to the compiler).
- `ShaderCompileResult` — the SPIR-V bytes, both artefact paths, the embedded identifier, and the compiler executable path and name.
- `ShaderCompiler` — a constructor taking an explicit executable, `detect()`, `locateExecutable()`, `available()`, `executablePath()`, `compilerName()`, `compile()`.
- Internal helpers: `uniqueSuffix()` (temporary directory name), `compilerCandidateNames()` (with `.exe` on Windows), `stripQuotes()`, `findOnPath()` (splits `PATH`/`;` itself and handles quotes and whitespace), `findInVulkanSdk()` (`$VULKAN_SDK/bin`), `buildEmbedHeader()`, `TempDirectoryGuard` (RAII temporary-directory deletion); `kSpirvMagic = 0x07230203`.

**How it works (finding the compiler).** `locateExecutable()` searches in a fixed order: (1) if the file named by the `VSTG_SHADER_COMPILER` environment variable exists, use it; (2) look for `glslc` and then `glslangValidator` on `PATH`; (3) look for the same two names under `$VULKAN_SDK/bin`. It returns the path found, or an empty path — which is why `detect()` **never throws**, `available()` returns false, and the CLI can print friendly guidance.

**How it works (compiling).** Check availability (otherwise `ErrorKind::ExternalTool` with install guidance) → determine the stage from the extension (otherwise `Usage`) → check the source file exists (`Io`) → require at least one output (`Usage`) → create a temporary directory → build the arguments for the compiler type → call `detail::runProcess()` → a non-zero exit throws `ErrorKind::Process` (the message includes the command and the compiler output, indented) → check the artefact exists, has the right magic, is at least 20 bytes and a multiple of 4 bytes (otherwise `Format`) → write the `.spv` and/or the embedded header as requested. The two compilers take different arguments:

```cpp
std::vector<std::string> arguments;
if (result.compilerName == "glslc")
{
    arguments.push_back(glslPath.string());
    arguments.push_back("-o");
    arguments.push_back(temporarySpirv.string());
}
else { arguments = {"-V", "-S", shaderStageName(stage), "-o", temporarySpirv.string(), glslPath.string()}; }
for (const std::string &extra: options.extraArguments) { arguments.push_back(extra); }
```

The generated embed header looks like this (structure only, bytes elided):

```cpp
// Generated by vstg shader --embed-header from triangle.vert. Do not edit.
// SPIR-V module: 1234 bytes.
#pragma once

#include <cstddef>

namespace vstg::embedded::shaders {

inline constexpr unsigned char triangle_vert[] = {
    0x03, 0x02, 0x23, 0x07, /* … */
};

inline constexpr std::size_t triangle_vertSize = sizeof(triangle_vert);

}  // namespace vstg::embedded::shaders
```

The point of the embed header: the engine can compile the SPIR-V array straight into the executable, so no `.spv` file has to be loaded at runtime. The identifier is sanitised by `sanitizeIdentifier()` and placed in the `vstg::embedded::shaders` namespace; each line holds 12 bytes and a `…Size` constant follows the array.

**Key trade-offs.** The temporary `.spv` is always written inside a private temporary directory and only copied to the requested path on success, so a failed compilation leaves no half-written `.spv`; the temporary directory is removed by an RAII guard; there is **no timeout** (see 6.5), so a stuck external compiler hangs the call; `extraArguments` are appended verbatim so advanced users can pass `-O`, `--target-env` and similar flags.

**How it connects.** `detail/process.cpp` (the only place that executes an external program), `file_util` (read the `.spv`, write the `.spv` and the header), `string_util` (case folding, trim, `sanitizeIdentifier`), `path_util` (`toGenericString`) and `error` (exception categories). The `vstg shader` subcommand in `main.cpp` is the only caller: `--output` maps to `outputPath`, `--embed-header` to `embedHeaderPath` and `--name` to `embedName`; `tests/test_shader.cpp` uses fixtures to check compilation and embedding (and skips when no compiler is available).

**Beginner's note.** This code illustrates a common engineering boundary: **an external tool is outside the trusted boundary.** So it handles "not found" (`ExternalTool`), "ran but failed" (`Process`) and "succeeded but produced invalid output" (`Format`), and it never builds a shell string. Suggested reading order: `shaderStageFromPath` → `locateExecutable` → the argument assembly in `compile` → `buildEmbedHeader`.

**Recap**

- Shader compilation = discovering an external compiler (`VSTG_SHADER_COMPILER` → `PATH` → `$VULKAN_SDK/bin`) + calling it safely (argument vector, captured combined output) + verifying the output (SPIR-V magic/length) + optional embedding (a C++ header array).
- `.vert/.frag/.comp` map to Vertex/Fragment/Compute; glslc and glslangValidator use different argument styles and the code handles both.
- The three failure categories map to `ExternalTool`/`Process`/`Format`; error messages include the command line and the compiler's raw output.
- The embed header writes the SPIR-V as an `inline constexpr unsigned char[]` array in the `vstg::embedded::shaders` namespace, ready to be compiled into the engine executable.
- Known trade-offs: no timeout; the temporary directory and intermediate `.spv` are cleaned up by RAII.


### 6.9 `project_generator.cpp`: turning a template into a buildable game project

In this chapter: start with the generator's "conductor" — a file that does not write a single byte of file content itself, yet decides what a new project is called, where it lives, which files it contains, which engine it uses, and in what order everything is written. By the end, you will know what really happens behind `vstg init` and the Designer's "New Project" command.

| File | Lines | Role |
|---|---|---|
| `src/project_generator.cpp` | 642 | Validate the spec, decide project identity, drive the four builders, write files, optionally copy the engine (this section) |
| `src/detail/project_generator_detail.hpp` | 76 | Internal type `GeneratedFile` and the four builder declarations (see 6.10, internal contract) |
| `src/detail/project_generator_content.cpp` | 1443 | Generate the schema-v2 content JSON (see 6.10, content documents) |
| `src/detail/project_generator_source.cpp` | 1929 | Generate game C++ source that compiles as-is (see 6.10, generated source) |
| `src/detail/project_generator_build.cpp` | 755 | Generate CMake, presets, scripts, README, `.gitignore` (see 6.10, build system) |
| `src/detail/project_generator_assets.cpp` | 502 | Paint PNG textures and synthesize WAV audio in code (see 6.10, procedural assets) |
| `src/detail/bytes.hpp`, `src/detail/process.*` | 73 / 31 / 225 | General helpers in the same folder; the generator does not call them (see 6.10, helpers) |
| `src/project_scaffold.cpp` | 356 | The earlier minimal content scaffold and the generator's predecessor (6.11) |

#### `src/project_generator.cpp` — the generation pipeline's conductor (642 lines)

**What problem it solves**: A new game project must satisfy three audiences at once. The Designer must be able to open it (the root needs `project.vstg.json`); CMake must be able to build it on its own (it needs a `CMakeLists.txt` that finds the engine and compiles the game under `Source/`); the player must be able to run it (it needs content, textures, music). If every caller had to assemble those dozens of files by hand, one missing or misspelled field would make the project unopenable or unbuildable. This file reduces "generate a project" to two function entry points: one for the Designer (never throws), one for the command line and tests (throws and returns details).

**Key pieces**:

- `generateProject(const ProjectGenerationOptions &)` — the non-throwing entry point used by the Designer and the CLI. It translates the options struct into a `ProjectSpec`, calls `ProjectGenerator::generate()`, and folds success or failure into a `ProjectGenerationResult`; every exception is caught here.
- `ProjectGenerator::generate(const ProjectSpec &)` — the rich throwing entry point. It forwards directly to `runGenerator()` in an anonymous namespace and returns a `ProjectOutput` carrying paths and a file list.
- `runGenerator()` — the only real implementation. In order: validate the spec, decide project identity, check or create the target directory, ask the four builders for every file, sort, check the total size, write file by file, optionally copy the engine.
- `validateSpec()` — rejects invalid input before a single byte is written: empty name or directory, resolution/`tickRate` out of range, empty locale list or a default locale that is not listed, an illegal project id, an unknown template name, an unknown layout preset.
- `prepareDirectory()` — creates the target directory when missing; errors when it exists but is not a directory, or is non-empty without `force`.
- `ProjectGenerator::makeProjectId()` / `isValidProjectId()` — create and check UUID v4 text.
- `ProjectGenerator::executableNameFor()` — squeeze any project name into a CMake-safe executable name.
- `ProjectGenerator::recordedEnginePath()`, `normalizeEnginePath()` — decide the engine path written into `project.vstg.json`.
- `ProjectGenerator::layoutPresetIds()` / `isKnownLayoutPreset()` / `layoutPresetGeometry()` — the ids, validity check and geometry of the five layout presets.
- `parseProjectTemplate()` / `projectTemplateName()` — convert aliases such as "starter / default" and "empty / minimal / blank" to and from the template enum.
- `deriveGameId()`, `randomHex()`, `isIgnoredEngineEntry()`, `copyEngineTree()`, `makeExecutable()` — identity derivation, random hex digits, the ignore list used when copying the engine, recursive copying, and adding the executable bit to `.sh` files.
- `detail::isKnownLocale()`, `detail::escapeCppString()`, `detail::escapeCMakeString()`, `detail::escapeJsonString()` — escaping helpers for each target language (C++ string literals, CMake arguments, JSON), implemented at the end of the file.

**How it works**: `runGenerator()` is a straight line in eight steps.

1. Validate the spec (`validateSpec`).
2. Decide identity: `projectId` (a random UUID when empty), `gameId` (slugified from the name), `executableName` (derived from `gameId`).
3. Resolve the engine: when vendoring is requested, `engineSourceDir` must exist and really be an engine source tree (it has `CMakeLists.txt` and `include/vstg`); when only recording a path, at least the directory and its `CMakeLists.txt` must exist.
4. Prepare the target directory.
5. Let the four builders fill one `staged` array with "relative path + file contents". This step only produces strings and never touches the disk:

```cpp
std::vector<detail::GeneratedFile> staged;
detail::buildContentDocuments(spec, output.projectId, output.gameId, enginePathForManifest, staged);
detail::buildSourceFiles(spec, output.gameId, output.executableName, staged);
detail::buildBuildSystemFiles(spec, output.projectId, output.gameId, output.executableName,
                              enginePathForManifest, staged);
detail::buildAssetFiles(spec, output.gameId, staged);
```

6. Sort by relative path, and add up the total size to check the 64 MiB safety limit (`kMaxGeneratedBytes`). Sorting makes the output independent of builder call order, so the same input always produces the same write order.
7. Write file by file. The target path is "project directory / relative path"; files ending in `.sh` also get the executable permission (skipped on Windows, where `bash script.sh` still works):

```cpp
for (const detail::GeneratedFile &file: staged)
{
    const fs::path target = spec.directory / file.relativePath;
    writeTextFile(target, file.contents);
    if (endsWith(file.relativePath.generic_string(), ".sh")) { makeExecutable(target); }
    output.files.push_back(GeneratedProjectFile{target, file.relativePath.generic_string()});
}
```

8. Optionally copy the engine into `vendor/VulkanSTG_Engine` (an existing copy is first removed with `remove_all`, so no stale file survives), then fill in the path fields of `ProjectOutput`.

**How it connects**: there are two real call sites upstream. The CLI builds `ProjectGenerationOptions` inside `commandInit()` in `src/main.cpp` and calls `generateProject()`; the Designer creates a project through the same function in `Project::create()` in `designer/framework/project/Project.cpp`, then opens it. The test `tests/test_project_generator.cpp` also calls these APIs directly (`tests/test_scaffold.cpp` tests the scaffold in 6.11). Downstream are the four builders (6.10), `writeTextFile()` from `file_util.hpp`, `toGenericString()`/`endsWith()` from `path_util.hpp`, `trimAscii()`/`slugify()`/`toLowerAscii()` from `string_util.hpp`, and `fail()` from `error.hpp`.

**Beginner note**: read `runGenerator()` from top to bottom and hold on to the main line: "decide identity first, collect strings second, write once at the end". Then read `validateSpec()` and `generateProject()` separately to see the layering "throwing implementation plus a shell that catches".

#### Two entry points: non-throwing and throwing

This is a C++ design worth studying: one implementation wrapped in two shells for two kinds of callers.

| Aspect | `generateProject(ProjectGenerationOptions)` | `ProjectGenerator::generate(ProjectSpec)` |
|---|---|---|
| For whom | Designer UI, `vstg init`, programs embedding the library | CLI, tests, advanced callers that need details |
| Failure mode | Returns `ok == false`; the message is in `error` | Throws `vstg::toolchains::Error` (`ErrorKind::Usage` or `ErrorKind::Io`) |
| Returns | `ok`, `error`, `createdFiles` | `ProjectOutput`: id, gameId, executable name, root folders, `files` list |
| Extra options | `overwrite`, `vendorEngine`, `templateName`, `layoutPreset` | `force`, `id` and other fields closer to the internal model |
| Defaults differ | `vendorEngine` defaults to `true` | `vendorEngine` defaults to `false` |

All `generateProject()` does is "translate and catch"; the core is a few lines:

```cpp
try
{
    ProjectSpec spec;
    spec.name = options.name;
    /* … copy the remaining fields one by one … */
    const ProjectOutput output = ProjectGenerator::generate(spec);
    result.ok = true;
    for (const GeneratedProjectFile &file: output.files) { result.createdFiles.push_back(file.path); }
} catch (const Error &error)
{
    result.ok = false;
    result.error = error.what();
    result.createdFiles.clear();
}
```

Notice that it clears `createdFiles` on failure. Writing happens file by file, so a failure in the middle can leave half a tree behind; an empty list tells the caller "do not treat these files as one clean result" and to clean up the directory before trying again.

#### Project identity: projectId, gameId, and executable name

The generator maintains three different "names", each serving a different system:

1. `projectId` — the stable UUID in the project manifest. The caller may supply one, but it must be 1–128 characters of ASCII letters, digits, `_`, `.` or `-` (`isValidIdText` checks this); otherwise `makeProjectId()` can create it.
2. `gameId` — the `id` in the game manifest `Content/game.json`, derived from the project name: `slugify()` first (keep ASCII letters and digits, lowercase everything, fold anything else into underscores, so "My Game!" becomes `my_game` and a purely Chinese name becomes an empty string), fall back to `vstg_game` when empty, truncate to 64 characters and trim trailing punctuation when too long.
3. `executableName` — the CMake target and final binary name. Built from `gameId`: truncate to 48 characters, ensure the first character is a letter (otherwise prefix `g_`), and avoid `test`, `install`, `package` and `all`, which easily collide with CMake built-in targets.

UUID generation follows the RFC 4122 version 4 format: `random_device` seeds an `mt19937_64`, and the text is assembled from 8-4-4-4-12 hex groups where the third group starts with `4` and the fourth group starts with one of `8/9/a/b`:

```cpp
std::string uuid = randomHex(rng, 8);
uuid += "-";
uuid += randomHex(rng, 4);
uuid += "-4";
uuid += randomHex(rng, 3);
uuid += "-";
const char variantDigits[] = "89ab";
uuid.push_back(variantDigits[rng() & 0x03u]);
```

The companion `isValidProjectId()` strictly checks "36 characters, the four separator positions, all the rest hexadecimal, and the 15th character is `4`". Note one detail: **generation does not require an id to be a UUID** (the looser `isValidIdText` is enough); `isValidProjectId()` is a public helper for importing or checking external ids, and the tests use it.

#### Layout presets: sizes with a reason

The generated `Content/config/default.json` contains a `layout` block that decides how big the canvas is, where the playfield sits, and whether the right-hand or bottom HUD bar (sidebar) is visible. Those numbers come from a preset table in the same file, not from guesswork: `layoutPresetIds()` returns the five ids `full_canvas`, `touhou_classic`, `touhou_wide`, `pc98_classic`, `custom` in the order the Designer offers them; `isKnownLayoutPreset()` checks validity; `layoutPresetGeometry()` returns the concrete geometry and recomputes the canvas size from the bounding box of the playfield and sidebar:

```cpp
if (preset == "touhou_classic")
{
    geometry = LayoutPresetGeometry{1280, 720, 0, 0, 960, 720, true, 960, 0, 320, 720};
} else if (preset == "pc98_classic")
{
    geometry = LayoutPresetGeometry{960, 860, 0, 0, 960, 720, true, 0, 720, 960, 140};
}
...
geometry.canvasWidth = std::max(
    geometry.playfieldX + geometry.playfieldWidth,
    geometry.sidebarVisible ? geometry.sidebarX + geometry.sidebarWidth : 0);
geometry.canvasWidth = std::max(320, geometry.canvasWidth);
```

The member order of `LayoutPresetGeometry` is "canvas width/height, playfield x/y/width/height, sidebar visibility, sidebar x/y/width/height". Both `custom` and unknown ids fall back to the `full_canvas` style defaults (960×720, no sidebar), so the function never returns uninitialised numbers even before validation. These geometry values match the preset table in the engine's `vstg::data`, which lets the toolchain write complete content without linking the engine.

#### Where the engine comes from: recorded path and vendoring

The generator builds nothing itself, but it must make sure the generated project "can be built later". The engine has three possible sources, and every one passes through `recordedEnginePath()` before being written into the `enginePath` field of `project.vstg.json`:

```cpp
std::string ProjectGenerator::recordedEnginePath(const ProjectSpec &spec)
{
    std::string path = normalizeEnginePath(spec.engineSourceDir);
    if (spec.vendorEngine) { return "vendor/VulkanSTG_Engine"; }
    return path;
}
```

- Without vendoring: write the absolute path of the engine source tree (`fs::absolute`, then `weakly_canonical`, then use `/` separators so Windows backslashes never upset the JSON).
- With vendoring: write the fixed relative path `vendor/VulkanSTG_Engine` and let `copyEngineTree()` copy the tree recursively. Any existing copy is deleted first. The copy skips 16 directory or file names such as `.git`, `build`, `CMakeFiles`, `cmake-build-*`, `out`, `.idea` and `__pycache__` (`isIgnoredEngineEntry`), and only copies regular files — symlinks and special files are left out. The generated project therefore stays reasonably small and never carries build caches from another machine.

The generated `CMakeLists.txt` looks for the engine in this order: `-DVSTG_ENGINE_DIR` → the `VSTG_ENGINE_DIR` environment variable → the value recorded in `cmake/ProjectDefaults.cmake` → `vendor/VulkanSTG_Engine` (details in 6.10, build system).

#### Safety boundaries and error handling

This file contains a few small but practical guards:

- Size limit: if all staged content adds up to more than 64 MiB, generation fails with `ErrorKind::Internal`. It prevents an accidental huge input from filling the disk and reminds you that "the generator should only produce source and a small amount of assets".
- Do not overwrite strangers: a non-empty target directory without `force`/`overwrite` is rejected, so an existing project is never wiped out; when overwriting is allowed, only same-named files are replaced and nothing else in the directory is deleted (vendored engines are the exception: that tree is refreshed wholesale).
- Validate before writing: `validateSpec()`, the engine checks and the directory checks all happen before the first byte is written, so a bad parameter never leaves a half-finished directory.
- Escape per target language: the same user text may go into a C++ literal, a CMake argument or a JSON document. `escapeCppString()` writes non-ASCII and unprintable bytes as octal escapes so MSVC/GCC/Clang source-charset differences cannot change the result; `escapeCMakeString()` turns backslashes into forward slashes and escapes quotes. `escapeJsonString()` is documented for "hand-written JSON snippets"; content documents are serialised by `nlohmann::json`, so this function has no caller at the moment — do not waste time hunting for one.

**Recap**:

- `src/project_generator.cpp` is the generator's control centre; all concrete file content is delegated to the four builders in 6.10.
- Two entry points share `runGenerator()`: `generateProject()` never throws and serves the UI; `ProjectGenerator::generate()` throws and returns detailed results.
- Parameters, engine and directory are validated once before writing, then files are written one by one in relative-path order for deterministic output.
- A project has three names: a UUID `projectId`, a slugified `gameId`, and a CMake-friendly `executableName`.
- Layout presets are a geometry table mirrored from the engine; the engine is either recorded as an absolute path or copied into `vendor/VulkanSTG_Engine`.
- Generated content is capped at 64 MiB, scripts get the executable bit, and a failure never leaves a half-finished list that looks like success.

### 6.10 `detail/project_generator_*`: four builders and a shared contract

In this chapter: section 6.9 showed how the conductor hands "which files to write" to four builders. This section opens each of them: one builds content documents, one builds the generated game code, one builds the build system and documentation, one builds textures and music. They share one internal header and produce one kind of "staged file". At the end, you will also meet two general helpers in the same folder that do not belong to the generator, and see who really calls them.

| File | Lines | Role |
|---|---|---|
| `src/detail/project_generator_detail.hpp` | 76 | Internal contract: `GeneratedFile`, the four builder declarations and shared escape helpers (see the internal contract subsection) |
| `src/detail/project_generator_content.cpp` | 1443 | Schema-v2 content documents: manifests, config, stage, story, danmaku, screens, fonts, audio (see the content documents subsection) |
| `src/detail/project_generator_source.cpp` | 1929 | The generated `Source/` game code: `main.cpp`, `GameApp.*`, `GameInfo.hpp`, `HudStrings.hpp` (see the generated source subsection) |
| `src/detail/project_generator_build.cpp` | 755 | `CMakeLists.txt`, presets, `cmake/ProjectDefaults.cmake`, four scripts, README, `.gitignore` (see the build system subsection) |
| `src/detail/project_generator_assets.cpp` | 502 | Nine procedurally generated PNGs and four WAVs (see the procedural assets subsection) |
| `src/detail/bytes.hpp`, `src/detail/process.hpp`, `src/detail/process.cpp` | 73 / 31 / 225 | Little-endian binary helpers and subprocess execution, used by packing, replay and the shader compiler (see the helpers subsection) |

#### `src/detail/project_generator_detail.hpp` — the generator's internal contract (76 lines)

**What problem it solves**: the four `.cpp` files all append to the same file list and need the same escape helpers. If each file defined its own types, the meaning would drift; yet these types absolutely should not appear in a public header (users do not need to know about `GeneratedFile`). So the project keeps them in an internal header under `src/detail/`, which the install rules exclude and which no `include/vstg/toolchains/*.hpp` header includes.

**Key pieces**:

- `struct GeneratedFile` — one "file to write": `relativePath` (relative to the project root) and `contents` (a `std::string` treated as binary-safe, because PNG/WAV data travels through it too).
- `buildContentDocuments()`, `buildSourceFiles()`, `buildBuildSystemFiles()`, `buildAssetFiles()` — the four builders share one signature shape: besides their own inputs, the last parameter is always `std::vector<GeneratedFile> &out`, to which they append.
- `isKnownLocale()`, `escapeCppString()`, `escapeCMakeString()`, `escapeJsonString()` — shared helpers whose implementations live in the `detail` namespace at the end of `src/project_generator.cpp` (introduced in 6.9).

**How it works**: this header has no executable logic. It defines the generator's internal protocol: who may write files and in what form they hand them to the conductor. The conductor only knows `GeneratedFile`, so each builder can change and be tested independently.

```cpp
struct GeneratedFile
{
    std::filesystem::path relativePath;
    std::string contents;
};

void buildSourceFiles(const ProjectSpec &spec, const std::string &gameId,
                      const std::string &executableName, std::vector<GeneratedFile> &out);
```

**How it connects**: it is included by the five generator implementation files (`src/project_generator.cpp` plus the four `project_generator_*.cpp`); it depends only on the standard `<filesystem>`/`<string>`/`<vector>` headers and the public `project_generator.hpp` (for `ProjectSpec`). It deliberately includes no engine, Qt or nlohmann headers, which keeps the toolchain's build dependencies minimal.

**Beginner note**: this is the classic use of a private header — placed under `src/`, included only by implementation files, never installed. Compare it with `include/vstg/toolchains/project_generator.hpp` and the boundary between "public API" and "internal implementation detail" becomes very clear.

#### Division of labour: one tree, four authors

| Builder | Files it owns | `starter` template | `empty` template | Inputs it needs |
|---|---|---|---|---|
| `buildContentDocuments()` | `project.vstg.json` + `Content/**.json` | 28 JSON documents | 7 JSON documents | `spec`, `projectId`, `gameId`, engine path |
| `buildSourceFiles()` | Five C++ files under `Source/` | All generated | All generated (game code does not depend on the template) | `spec`, `gameId`, `executableName` |
| `buildBuildSystemFiles()` | `CMakeLists.txt`, `CMakePresets.json`, `cmake/`, `scripts/`, `README.md`, `.gitignore` | All generated | All generated (README wording differs) | The three names, `spec`, engine path |
| `buildAssetFiles()` | `Content/textures/*.png`, `Content/audio/**/*.wav` | 9 PNGs + 4 WAVs + asset notes | Returns immediately; no binary files | The `spec` template name |

Why split into four files? Because these four files add up to roughly 4,600 lines, and most of it is "long string constants plus a little string concatenation". In one file, every change would mean searching through an ocean of strings. Split up, each file has one theme: JSON changes touch content only, CMake changes touch build only, pixel changes touch assets only. All four builders only append to `out`; they neither read nor write the disk, so the order does not matter, they can be called repeatedly, and the sorting step in 6.9 is what makes the output deterministic.

#### What a starter project actually looks like

The fastest way to understand the four builders is to look at the tree they produce together. One `starter` run writes 56 files; the repository keeps one generated result in `../examples/StarterProject/` (the Designer example project), so you can compare directly:

```text
my_game/
├── project.vstg.json                      project manifest (Designer entry point, v1)
├── CMakeLists.txt  CMakePresets.json      build entry + debug/release presets
├── cmake/ProjectDefaults.cmake            engine path recorded at generation time
├── scripts/build.sh  run.sh  build.bat  run.bat
├── README.md  .gitignore
├── Source/
│   ├── main.cpp                           entry: find content, open window, run Application
│   ├── GameApp.hpp / GameApp.cpp          game flow and rendering
│   ├── GameInfo.hpp                       compile-time metadata (name, resolution, tickRate)
│   └── HudStrings.hpp                     sidebar HUD labels in five languages
└── Content/
    ├── game.json  config/default.json     game manifest + all configuration
    ├── backgrounds/bg_night.json
    ├── characters/{player,boss}.json
    ├── dialogue/{intro,boss_intro}.json
    ├── bullets/{shapes/bullet_orb,motions/drift_a,lasers/boss_laser,advanced/bullet_burst}.json
    ├── danmaku/{pattern_intro,pattern_boss}.json
    ├── spellcards/boss_spell.json
    ├── screens/{splash,title,main_menu,hud,game_over,ending}.json
    ├── stages/stage_01.json
    ├── stories/main_story.json
    ├── fonts/main_font.json
    ├── audio/{bgm_night,bgm_battle,bgm_boss,sfx_shot}.json
    ├── audio/bgm/{night_theme,battle_theme,boss_theme}.wav  audio/sfx/shot.wav
    └── textures/*.png (9 files) + README.md
```

Count the sources: 28 JSON documents (including the project manifest), 5 source files, 5 build-and-docs files (`CMakeLists.txt`, `CMakePresets.json`, `ProjectDefaults.cmake`, `README.md`, `.gitignore`), 4 scripts, and 14 asset files (9 PNGs, one texture README, 4 WAVs) — 56 files in total. The `empty` template has no assets and no example content; it keeps only what is needed to boot to the title screen, 21 files in total.

#### `src/detail/project_generator_content.cpp` — schema-v2 content documents (1443 lines)

**What problem it solves**: the engine and the Designer describe game content with one shared JSON model: game manifest, config, characters, backgrounds, dialogue, danmaku patterns, spell cards, stages, stories, screens, fonts, audio. Field names, value types and cross-document references all have to be right, otherwise the Designer cannot open the project, `vstg validate` reports errors, and the game fails to run. This file is the factory that "assembles a complete set of valid JSON from C++ code, following the engine's content model". The output is a complete, playable vertical slice: splash → title → main menu → story prologue → stage (mid-stage enemies + boss + spell card) → clear → ending.

**Key pieces**:

- `kFormatVersion = 2`, `kProjectFormatVersion = 1`, `kEngineVersion = "2.0.0"` — document versions and the target engine version.
- `dumpJson()` / `addJson()` — serialise with `nlohmann::ordered_json`'s `dump(2)` (two-space indent) plus a trailing newline; `addJson` appends the result to `out`.
- `localized()` / `localizedName()` — build a `LocalizedText` object: loop over `spec.locales`, fall back to English where a translation is missing, and always guarantee an `en` key.
- Value helpers: `color()` (`[r,g,b,a]`), `vec2()` (`[x,y]`), `rect()` (`[x,y,w,h]`), `layoutRect()` (an `{x,y,width,height}` object), `stringArray()`, `keyBinding()`, `uiElement()` (every field of one complete UI element).
- The `make*()` functions per document: 3 manifests (project, starter game, empty game), 6 screens plus 2 empty boot screens, 2 backgrounds, 3 character-and-portrait functions, 3 dialogue functions, 4 bullet documents (shape, motion, laser, advanced), 2 danmaku patterns plus 1 spell card, 1 stage, 1 story, 1 font, 1 audio factory.
- `buildContentDocuments()` — the only public entry point; decides which documents each template writes.

**How it works**: the whole file follows the same conventions (the header comment spells them out): field names match the struct members in the engine's `Types.hpp` (camelCase); `LocalizedText` is an object keyed by locale code; `Color` is a four-element array, `Vec2` a two-element array, `Rect` a four-element array; enums are the lowercase strings from the engine's `k*Names` tables; every document carries `"formatVersion": 2`; cross-document ids are plain strings kept mutually consistent so that `vstg validate --strict` reports zero errors and zero warnings.

The generation order is: write the project manifest first, then branch on the template. The empty template writes only the minimum needed to "open and boot to the title screen" (game manifest, config, one gradient starfield background, splash and title screens, the main font). The starter template writes, in order: game manifest, config, background, two characters, two dialogue documents, four kinds of bullet documents, two danmaku patterns, one spell card, six screens, one stage, one story, the main font, and finally four audio assets. Every localised string goes through `localized()`:

```cpp
json localized(const ProjectSpec &spec, const char *english,
               const char *simplifiedChinese = nullptr, const char *traditionalChinese = nullptr,
               const char *japanese = nullptr, const char *korean = nullptr)
{
    json text = json::object();
    for (const std::string &locale: spec.locales)
    {
        const char *value = english;
        if (locale == "zh-CN" && simplifiedChinese != nullptr) { value = simplifiedChinese; }
        /* … zh-TW / ja / ko follow the same pattern … */
        text[locale] = value;
    }
    if (!text.contains(std::string("en"))) { text["en"] = english; }
    return text;
}
```

The result is exactly what you can see in `../examples/StarterProject/` — a copy of starter-template output kept in the repository. The generator evolves over time, so the example may differ slightly from the newest template in small details; its `cmake/ProjectDefaults.cmake` has also been rewritten to a relative path so the repository builds directly. For example, the entry fields of `Content/game.json`:

```json
{
  "formatVersion": 2,
  "id": "starter_project",
  "splashScreen": "splash",
  "titleScreen": "title",
  "story": "main_story",
  "startupStage": "stage_01",
  "gameConfig": "default",
  "characters": ["player", "boss"],
  "stages": ["stage_01"]
}
```

Grouped by theme, the 28 JSON documents written by the starter template are (28 = 27 documents under `Content/` plus the project manifest in the root):

| Document group | File | Builder function | Purpose |
|---|---|---|---|
| Project and manifests | `project.vstg.json` | `makeProjectManifest()` | Designer entry point; records id, name, engine path, content/source folders |
| Project and manifests | `Content/game.json` | `makeGameManifest()` | Game manifest and entry points: splash/title screens, story, stage, config id |
| Config | `Content/config/default.json` | `makeGameConfig()` | Resolution, volumes, key bindings, BGM style rules, layout, startup flow |
| Background | `Content/backgrounds/bg_night.json` | `makeBackground()` | Gradient sky + star parameters + parallax texture layer |
| Characters | `Content/characters/player.json`, `boss.json` | `makePlayerCharacter()`, `makeBossCharacter()` | Movement speed, hitbox, firepower, portrait expressions |
| Dialogue | `Content/dialogue/intro.json`, `boss_intro.json` | `makeIntroDialogue()`, `makeBossIntroDialogue()` | Stage intro lines and boss entrance lines |
| Bullets | `Content/bullets/{shapes/bullet_orb,motions/drift_a,lasers/boss_laser,advanced/bullet_burst}.json` | `makeBulletShape()`, `makeBulletMotion()`, `makeBulletLaser()`, `makeAdvancedBullet()` | Bullet shape, motion expressions, rotating lasers, splitting bullets |
| Danmaku | `Content/danmaku/pattern_intro.json`, `pattern_boss.json` | `makePatternIntro()`, `makePatternBoss()` | Emitters (fan/aimed/ring/laser/spiral) and bullet speeds |
| Spell cards | `Content/spellcards/boss_spell.json` | `makeSpellCard()` | Boss spell duration, HP, bonus score, flash/shake effects |
| Screens | `Content/screens/{splash,title,main_menu,hud,game_over,ending}.json` | `makeSplashScreen()` and five more | Splash, title, menu, HUD, game over and ending screens |
| Stage | `Content/stages/stage_01.json` | `makeStage()` | Event table: dialogue, three waves, music change, three boss phases, clear |
| Story | `Content/stories/main_story.json` | `makeStory()` | Prologue/departure/epilogue scenes + ending definition |
| Font | `Content/fonts/main_font.json` | `makeFont()` | Default font and its usage list |
| Audio | `Content/audio/{bgm_night,bgm_battle,bgm_boss,sfx_shot}.json` | `makeAudio()` | BGM/SFX assets, volume, looping, style tags |

The empty template switches to another set of functions (`makeEmptyGameManifest()`, `makeEmptyBackground()`, `makeEmptySplashScreen()`, `makeEmptyTitleScreen()`) and a `makeGameConfig()` called with `empty = true`; it writes only 7 JSON documents: `project.vstg.json`, `Content/game.json`, `Content/config/default.json`, `Content/backgrounds/bg_default.json`, `Content/screens/{splash,title}.json`, `Content/fonts/main_font.json`.

**How it connects**: it is called by `runGenerator()` in 6.9; internally it builds documents with `nlohmann::json` and uses helpers from `string_util`; the documents are read by the Designer's `ContentDatabase` and looked up by id from the generated C++ game. Texture names and audio paths must match the asset files produced by the procedural-assets part of 6.10 (for example, the background references `bg_stars`, which requires `Content/textures/bg_stars.png` to exist).

**Beginner note**: read `makeGameManifest()` and `makeGameConfig()` first to get a feel for "what a game configuration covers"; then read the event table in `makeStage()` and the node kinds in `makeStory()`, and you will see what "data-driven" really means — the game logic lives in the engine while the concrete content lives entirely in these JSON documents.

#### `src/detail/project_generator_source.cpp` — the generated game source (1929 lines)

**What problem it solves**: data plus a CMake file is not enough. A generated project needs a program that actually runs: open a window, create the Vulkan renderer, run the simulation at a fixed timestep, and advance through the flow described by the content. This file embeds a complete C++17 game as string templates and writes it out verbatim. That has two benefits: the toolchain itself needs no engine or Qt headers to compile (zero coupling, buildable on its own), and the generated game depends only on the engine's public headers.

**Key pieces**:

- `buildGameInfoHeader()` — generates `Source/GameInfo.hpp`: project name, gameId, executable name, default locale, logical resolution and `tickRate` as `constexpr` constants.
- `buildHudStringsHeader()` — generates `Source/HudStrings.hpp`: sidebar HUD labels in five languages (high score, score, lives, bombs, power, graze, difficulty) and four difficulty names; non-ASCII characters are written as octal escapes to avoid MSVC source-charset problems.
- `kMainSource` — generates `Source/main.cpp`: parses the command line (`--content`, `--locale`, `--smoke [ticks]`, `--help`), resolves the content root through several fallbacks, pre-loads the config once to compute the canvas size, then constructs `vstg::Application` and runs.
- `kGameAppHeader` — generates `Source/GameApp.hpp`: the declaration of `game::GameApp`, derived from the engine's `vstg::Game` and overriding `onStart`/`onFixedUpdate`/`onRender`/`onShutdown`; a `Mode` enum (Splash, Title, Menu, Story, Stage, Paused, Result, Ending) represents the flow state.
- `kGameAppSource` — generates `Source/GameApp.cpp`: the real thousand-line game flow implementation — screen switching, menus, the story node machine, the stage session, pause/results, all rendering helpers, layout and sidebar HUD, audio.
- `buildSourceFiles()` — appends the five files to `out` in order.

The generated files and their responsibilities:

| Generated file | Rough size | Responsibility |
|---|---|---|
| `Source/main.cpp` | ~170 lines | Entry: find the content root, pre-load layout, construct `Application` and `GameApp`, catch exceptions |
| `Source/GameApp.hpp` | ~210 lines | Game class declaration: flow functions, per-mode updates, rendering, input, data lookups, audio, state fields |
| `Source/GameApp.cpp` | ~1360 lines | All game logic and drawing |
| `Source/GameInfo.hpp` | ~15 lines | Compile-time metadata constants |
| `Source/HudStrings.hpp` | ~105 lines | Multi-language HUD labels and difficulty names |

The key design of `GameApp` is "sequence only, do not judge content". For example, `enterScreen()` picks a `Mode` from `ScreenSpec::kind` and collects the screen's buttons into menu items; `startStage()` builds one `vstg::stg::GameSession` from the config and content, then feeds input into `session_->tick(input)` every frame and switches modes according to the session state (`StageClear`/`GameOver`):

```cpp
vstg::stg::SessionConfig config;
config.characterId = characterId();
config.stageId = id;
config.difficulty = config_ != nullptr ? config_->defaultDifficulty : vstg::data::Difficulty::Normal;
session_ = std::make_unique<vstg::stg::GameSession>(*content_, config);
session_->setHiScore(hiScore_);
mode_ = Mode::Stage;
```

`main.cpp` solves a problem that is easy to overlook: a layout preset can make the canvas wider than the logical resolution (for example, `touhou_classic` is a 1280×720 canvas with a 960×720 playfield plus a 320-pixel sidebar). The window must be created at the canvas size, so the program temporarily loads the content database, reads `GameConfig::layout` and calls the engine's `layoutMetrics()`:

```cpp
vstg::data::ContentDatabase bootstrap;
std::string loadError;
if (bootstrap.load(contentRoot, &loadError)) {
    const vstg::data::GameManifest& manifest = bootstrap.manifest();
    const vstg::data::GameConfig* gameConfig = bootstrap.findGameConfig(manifest.gameConfig);
    if (gameConfig != nullptr) {
        const vstg::data::ScreenLayoutMetrics metrics = vstg::data::layoutMetrics(gameConfig->layout);
        canvasWidth = metrics.canvasWidth;
        canvasHeight = metrics.canvasHeight;
    }
}
```

A failed pre-load does not stop the game from starting — it falls back to the manifest's logical resolution, prints a warning, and `Application::run()` loads the content again on its own.

The most instructive part of `GameApp.cpp` is the fixed-timestep callback: it first handles the `--smoke` automatic exit, then increments the mode timer, then hands the (possibly synthetic) input to the current mode's update function, and finally stores the input for the "pressed on this frame" edge detection. The story part is a small state machine: it consumes nodes one by one according to their kind (line, choice, jump, music change, background change, wait, end, ending), and a `flags` set supports "conditional nodes" and "set flag" effects.

**How it connects**: it is called by `runGenerator()` in 6.9; the generated `main.cpp`/`GameApp.cpp` are compiled by the `CMakeLists.txt` produced by the build-system part of 6.10; every content id, audio id and texture name referenced in the code comes from the content documents and procedural assets of 6.10; at runtime it touches only public engine APIs: `vstg::Application`, `vstg::Game`, `vstg::stg::GameSession`, `vstg::data::ContentDatabase`, `vstg::render::drawSession`, `vstg::render::drawStageBackground` and `vstg::audio::AudioEngine` (the last one is wrapped in the `VSTG_ENGINE_WITH_AUDIO` macro, so a game built against an engine without audio runs silently).

**Beginner note**: read the checked-in example `../examples/StarterProject/Source/main.cpp` and `GameApp.hpp` first (they were produced by an earlier version of the same generator and formatted); seeing the real code first makes the templates much easier. Notice that the templates use the raw string literal `R"VSTGSRC(...)VSTGSRC"`, so quotes and backslashes inside need no escaping; only `GameInfo.hpp` and `HudStrings.hpp` are concatenated, because project parameters have to be filled in.

#### `src/detail/project_generator_build.cpp` — build system, scripts, docs (755 lines)

**What problem it solves**: a generated project must build on someone else's machine, on its own. That means four things: find the engine (from a command-line argument, an environment variable, the path recorded at generation time, or a copy inside the repository); compile `Source/` into an executable linked against the engine; provide "one command to build / run" scripts; and use a README to explain what the project is, how to use it and how to adjust the layout. Many of these details are platform-specific (Windows DLLs and icons, POSIX executable bits), which is why they also live in their own file.

**Key pieces**:

- `kCMakeLists` — the raw string template for the whole `CMakeLists.txt`; the two placeholders `@PROJECT_NAME@` and `@EXECUTABLE_NAME@` are replaced by `replaceAll()` before writing.
- `buildCMakePresets()` — writes `CMakePresets.json` by hand (keeping the toolchain free of extra dependencies): `version 3`, CMake 3.20 minimum, `debug`/`release` configure presets (Ninja generator, `Builds/<preset>` directory, `VSTG_ENGINE_DIR` taken from the environment) and matching build presets.
- `buildProjectDefaults()` — writes `cmake/ProjectDefaults.cmake`, whose content is a single `set(VSTG_PROJECT_ENGINE_DIR "...")` line (or an empty value plus a comment) recording the engine path at generation time.
- `buildPosixBuildScript()` / `buildPosixRunScript()` / `buildWindowsBuildScript()` / `buildWindowsRunScript()` — the four scripts; the Windows versions use CRLF line endings, `@echo off` and `%~dp0` to locate the script directory.
- `buildReadme()` — generates the whole README from the `ProjectSpec` and template: project id, gameId, locale list, quick start, manual build, opening in the Designer, content listing, game flow, layout preset table, control table, directory structure, verified build commands, troubleshooting.
- `kGitignore` — ignores `Builds/`, `Cache/`, `.vs/`, `.idea/`, `.vscode/`, `*.user`, `CMakeUserPresets.json`, `.DS_Store`.
- `buildBuildSystemFiles()` — assembles and appends these 9 files (`CMakeLists.txt`, `CMakePresets.json`, `cmake/ProjectDefaults.cmake`, four scripts, `README.md`, `.gitignore`).

**How it works**: the heart of `CMakeLists.txt` is "engine discovery in four steps", and both the comment and the implementation are worth reading line by line:

```cmake
set(VSTG_ENGINE_DIR "" CACHE PATH "VulkanSTG_Engine source tree (the folder with CMakeLists.txt)")

if(NOT VSTG_ENGINE_DIR AND DEFINED ENV{VSTG_ENGINE_DIR} AND NOT "$ENV{VSTG_ENGINE_DIR}" STREQUAL "")
    file(TO_CMAKE_PATH "$ENV{VSTG_ENGINE_DIR}" VSTG_ENGINE_DIR)
endif()

if(NOT VSTG_ENGINE_DIR)
    include("${CMAKE_CURRENT_SOURCE_DIR}/cmake/ProjectDefaults.cmake" OPTIONAL)
    ...
endif()

if(NOT VSTG_ENGINE_DIR AND EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/vendor/VulkanSTG_Engine/CMakeLists.txt")
    set(VSTG_ENGINE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/vendor/VulkanSTG_Engine")
endif()
```

The order is: command-line `-DVSTG_ENGINE_DIR` → environment variable → the value recorded in `cmake/ProjectDefaults.cmake` → `vendor/VulkanSTG_Engine`. If none is found, the configure step stops with `FATAL_ERROR` and prints three ways to fix it. Once found, the engine's test/demo/install rules are turned off by default (`VSTG_BUILD_TESTS`, `VSTG_BUILD_EXAMPLES`, `VSTG_INSTALL`), the engine is added with `add_subdirectory`, and the build verifies that it really defined the `vstg_engine` target. Then `add_executable` compiles `Source/main.cpp` and `Source/GameApp.cpp`, links `vstg_engine`, and `target_compile_definitions` bakes the content directory and project file path into the program (that is where `VSTG_GAME_CONTENT_DIR` in `main.cpp` comes from). A few platform-specific blocks follow:

- Windows: copy `$<TARGET_RUNTIME_DLLS>` plus MinGW's `libstdc++-6.dll`, `libgcc_s_*.dll` and `libwinpthread-1.dll` next to the executable so a player machine needs no runtime installed; if `Source/game_icon.ico` exists, embed it with the resource compiler (under MinGW the `.rc` is compiled separately into `.obj` to dodge paths with spaces).
- All platforms: a custom `package` target copies the executable, the engine runtime libraries and `Content/` into `<build>/dist/<exe>/`; sources and object files are never included.
- The binary name is fixed with `OUTPUT_NAME` to `executableName` and always lands in `<build>/bin/`, which is where the scripts check for it.

The four scripts are simple but reliable. The skeleton of `scripts/build.sh` is:

```bash
set -euo pipefail
ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
PRESET="${1:-debug}"
case "$PRESET" in
    debug|release) ;;
    *) echo "error: usage: scripts/build.sh [debug|release]" >&2; exit 2 ;;
esac
...
if command -v ninja >/dev/null 2>&1; then
    ...
    cmake --preset "$PRESET"
    cmake --build --preset "$PRESET" --parallel
else
    ...
    cmake -S "$ROOT" -B "$ROOT/Builds/$PRESET" -DCMAKE_BUILD_TYPE="$BUILD_TYPE"
    cmake --build "$ROOT/Builds/$PRESET" --parallel
fi
```

The guiding rule is "fail loudly": a missing CMake, an invalid argument or a missing executable at the end all exit non-zero instead of being silently skipped. If `VSTG_ENGINE_DIR` is set in the environment, it is forwarded to CMake as `-DVSTG_ENGINE_DIR=...`; without Ninja the script falls back to CMake's default generator and prints a warning. `run.sh` calls `build.sh` first, then `exec`s the binary and passes any extra arguments through to the game.

The README is not decoration: it is generated from real data in `spec` — project id, gameId, locale list, engine path and executable name all appear in it. The layout preset table lists the canvas/playfield/sidebar of all five presets; the "verified build" section gives the `cmake` and `--smoke` commands that match this project's configuration; the empty template rewrites the "game flow" and content listing to remind creators that there is no example stage yet.

**How it connects**: it is called by `runGenerator()` in 6.9; it uses `detail::escapeCMakeString()` when writing `ProjectDefaults.cmake` and `replaceAll()`; it consumes `executableName`, `projectId`, `gameId` and `enginePathForManifest`, the last of which decides whether `ProjectDefaults.cmake` is empty and which build command the README shows. Its output is the project's only build entry point, and `scripts/*` must agree exactly with `CMakeLists.txt` on the names of files generated by 6.10 (for example, it compiles `Source/main.cpp` and `Source/GameApp.cpp`).

**Beginner note**: read the comment block at the top of `kCMakeLists` first; it lists the engine discovery order and the build commands. Then read `buildPosixBuildScript()` and compare it with the real `scripts/build.sh` (there is one in `../examples/StarterProject/scripts/`) to see "a shell script wrapping CMake". Three CMake concepts — `add_subdirectory`, `target_link_libraries` and `$<TARGET_RUNTIME_DLLS>` — all appear in this one file.

#### `src/detail/project_generator_assets.cpp` — textures and music drawn by code (502 lines)

**What problem it solves**: starter content references 9 PNG textures and 4 WAV audio files. Packing those binary files into the toolchain repository would make it heavier and would require licence care; not generating them at all would leave every new project with missing assets on first run. This file's answer is "paint them on the spot": with no image or audio library, by writing the PNG and WAV formats by hand, so that every generation produces the same deterministic assets.

**Key pieces**:

- PNG encoding: `appendBigEndian32()`, `appendLittleEndian16()`, `appendLittleEndian32()`, `appendPngChunk()` (length + type + data + CRC32, reusing the toolchain's own `crc32()`), `adler32()` (the zlib checksum), `zlibStore()` (wraps raw pixels in a "stored, uncompressed" zlib stream) and `encodePng()` (writes the `IHDR`/`IDAT`/`IEND` chunks).
- Painting helpers: the `Rgba` struct, `rgba()` (float colour to 8-bit with clamping), `mix()` (linear blend), `PaintFn` (a `std::function<Rgba(float,float)>`-style "colour for normalised coordinates" function), `paintPng()` (visits every pixel through the `PaintFn` and encodes the PNG), `length2()` and `transparent()`.
- Seven paint functions: `paintPlayerShip(focused)` (64×64, wings and engine flame, plus a hitbox ring when `focused`), `paintBulletOrb()` (32×32 red-white gradient orb), `paintPlayerBullet()` (24×24), `paintEnemyFairy()` (48×48), `paintBoss()` (96×96), `paintStars()` (256×256 tileable starfield) and `paintPortrait(boss)` (192×256 character silhouette: head, hair, shoulders, long strands).
- WAV synthesis: `encodeWav()` (44-byte RIFF/WAVE/fmt/data header plus 16-bit mono PCM), `noteFrequency()` (MIDI note to hertz), `synthesizeMusic()` (bass roots + arpeggio + an octave-up brightness layer + a triangle pad, exponential envelopes, 22050 Hz) and `synthesizeShot()` (a 0.09-second short shot sound sliding down from 1400 Hz).
- `kTexturesReadme` — the text written to `Content/textures/README.md`, listing which file provides each texture name.
- `buildAssetFiles()` — returns immediately for the empty template, because empty content references no textures or audio; for starter it writes 9 PNGs, a `Content/textures/README.md`, and 4 WAVs.

**How it works**: a PNG is "an 8-byte magic number followed by chunks"; each chunk is "4-byte length + 4-byte type + data + 4-byte CRC", the `IDAT` data is a zlib stream, and inside the zlib stream is "one filter byte per row + RGBA pixels". The generator chooses the uncompressed stored mode, so it only needs adler32 and CRC32 and never a real deflate implementation:

```cpp
std::string encodePng(int width, int height, const std::vector<std::uint8_t> &rgba)
{
    std::string raw;
    for (int y = 0; y < height; ++y)
    {
        raw.push_back(static_cast<char>(0)); // filter type: none
        /* … append this row's width*4 RGBA bytes … */
    }
    std::string png("\x89PNG\r\n\x1a\n", 8);
    /* … build IHDR: width, height, bit depth 8, colour type 6=RGBA, compression/filter/interlace 0 … */
    appendPngChunk(png, "IHDR", ihdr);
    appendPngChunk(png, "IDAT", zlibStore(raw));
    appendPngChunk(png, "IEND", {});
    return png;
}
```

Audio works the same way: `encodeWav()` clamps a stream of `float` samples into `[-1,1]`, multiplies by 32767 to get 16-bit integers and appends them little-endian to the `data` chunk; `synthesizeMusic()` adds sine waves to produce bass, arpeggio and pad, with sample count = sample rate × seconds, all computed in memory. The three BGM tracks are 4-second loops at 92, 150 and 168 BPM, and the shot sound is 0.09 seconds; durations and volumes are written directly in the `buildAssetFiles()` calls.

**How it connects**: it is called by `runGenerator()` in 6.9; it uses `crc32()` from `crc32.hpp`; its output paths must match what the content documents reference — `Content/textures/player_ship.png` provides the texture name `player_ship` (the texture name is the file stem), and `Content/audio/bgm/night_theme.wav` matches `"path": "audio/bgm/night_theme.wav"` in the audio document. After generation, the engine's texture and audio loaders read these PNG/WAV files.

**Beginner note**: this is a great example of "a file format is just a byte layout". Read `encodeWav()` first (the shortest structure), then `encodePng()` and `appendPngChunk()`, and finally `paintPlayerShip()` to see a ship drawn from a few mathematical comparisons. Notice that every paint function depends only on maths, so the output is fully deterministic and can be reproduced byte for byte.

#### General-purpose helpers in the same folder: `src/detail/bytes.hpp` and `src/detail/process.*`

These three files sit in the same `src/detail/` directory as the generator and are also in this part's code scope, but one thing must be stated first: **the generator itself does not call them**. They serve other toolchain commands, and checking the call sites confirms it: `bytes.hpp` is included only by `src/pack_file.cpp` and `src/replay_file.cpp`; `process.hpp`/`process.cpp` are used only by `src/shader_compiler.cpp`. They are described here because they share the `src/detail/` directory and the `vstg_toolchains` library target with the four builders.

| File | Lines | What it is | Actual callers |
|---|---|---|---|
| `src/detail/bytes.hpp` | 73 | Inline-only little-endian read/write helpers | `src/pack_file.cpp`, `src/replay_file.cpp` |
| `src/detail/process.hpp` | 31 | Subprocess interface (`ProcessResult`, `runProcess`, `describeCommand`) | `src/shader_compiler.cpp` |
| `src/detail/process.cpp` | 225 | Cross-platform implementation of the subprocess runner | Used through the declarations in `process.hpp` |

**`bytes.hpp`**: a set of inline functions that append little-endian integers to or read them from a `std::vector<std::uint8_t>` — `appendU16/appendU32/appendU64/appendI64`, `appendBytes`, `setU16`, `readU16/readU32/readU64/readI64`. Every function writes or reads byte by byte using shifts, so the resulting binary format is identical on big-endian and little-endian hosts. The pack files (`.vstgpack`) and replay files (`.vstgreplay`) use it for headers, indexes and frame data; the generator produces no custom binary format that would need it (it handles byte order itself when writing PNG/WAV), so it does not need the header.

**`process.hpp` / `process.cpp`**: a minimal subprocess runner. `runProcess(executable, arguments)` starts a program with an explicit argument vector (never through a shell), waits for it to exit and returns `ProcessResult{exitCode, output}`, where `output` is stdout and stderr combined; a failure to start throws `ErrorKind::Process`. `describeCommand()` renders the command as a string for error messages and logs. Implementation-wise: on POSIX it uses `fork` + `execvp`, the child redirects stdout/stderr to a temporary log file, the parent calls `waitpid`, then reads the file back and deletes it; a normal exit yields the exit code, and a signal death is recorded as `128 + signal`. On Windows it uses `CreateProcessA` with `CREATE_NO_WINDOW` and implements `quoteWindowsArgument()` to quote arguments by MSVCRT rules, so paths containing spaces, tabs, quotes or trailing backslashes are never split incorrectly. These are exactly the needs of `shader_compiler.cpp` when it invokes `glslc` to compile shaders — the generator only writes files and never starts a program, so it has no use for this at all.

**Recap**:

- Generated content is split across four independent builders; they agree on `GeneratedFile` from `detail/project_generator_detail.hpp` and only append "path + contents" to one `std::vector`, without touching the disk.
- `project_generator_content.cpp` assembles 28 JSON documents (7 for the empty template) for engine schema v2; localised text goes through `localized()`, and cross-document ids stay consistent so strict validation passes.
- `project_generator_source.cpp` embeds a complete C++17 game as raw string templates: entry point, game class, metadata, multi-language HUD labels; the game depends only on public engine headers and looks every content id up in JSON.
- `project_generator_build.cpp` generates the four-step engine-discovery CMake, debug/release presets, `ProjectDefaults.cmake`, build/run scripts for two platforms, README and `.gitignore`, and handles Windows DLLs, the exe icon and the `package` target.
- `project_generator_assets.cpp` hand-writes PNG/WAV encoders and paints 9 textures and 4 audio clips with maths, so every generation is identical and the repository stores no binary art.
- `bytes.hpp` and `process.*` share the folder with the generator but serve packing, replay and the shader compiler; the generator does not call them.

### 6.11 `project_scaffold.cpp`: the earlier, simpler scaffold

In this chapter: before the full project generator existed, the toolchain used `ProjectScaffold` to create a "minimal content tree" — content documents only, with no C++ source, no CMake and no binary assets. This section reads its implementation and places it next to the generator from 6.9/6.10, so you can understand what "scaffold" and "generator" mean in this project.

| File | Lines | Role |
|---|---|---|
| `src/project_scaffold.cpp` | 356 | Creation flow for a tiny content tree: validate ids, prepare the directory, write 8 files |
| `include/vstg/toolchains/project_scaffold.hpp` | 75 | Public API: `ScaffoldOptions`, `ScaffoldResult`, the two `ProjectScaffold::create()` overloads |

#### `src/project_scaffold.cpp` — a minimal content tree scaffold (356 lines)

**What problem it solves**: this class has one goal: given a directory and a name, write a minimal v1 content project that **passes `vstg validate` and packs into a `.vstgpack`** — `game.json`, one character, one background, one dialogue, one danmaku pattern, one stage, a texture note, plus a README. It generates no C++ code and no build system, so its output cannot be built into a game on its own; its value is a legal, validatable, editable starting point for content creators. When the engine content model moved to schema v2 and the full generator arrived, this class was kept only for API compatibility, and the README labels it "superseded by `init`".

**Key pieces**:

- `ScaffoldOptions` (public header) — `name`, `gameId` (empty means `slugify(name)`), five document ids (`characterId`, `backgroundId`, `dialogueId`, `patternId`, `stageId`), logical resolution, `tickRate` and `force`.
- `ScaffoldResult` — `directory`, `files` (full paths in creation order) and `gameId`.
- `ProjectScaffold::create(directory, options)` and the three-argument `create(directory, name, force)` — the second builds default options and forwards to the first.
- Generation functions: `makeGame()`, `makeCharacter()`, `makeBackground()`, `makeDialogue()`, `makePattern()`, `makeStage()`, `makeContentReadme()`, `makeTexturesReadme()`; all return `nlohmann::ordered_json`, serialised by `dumpJson()` into two-space-indented text.
- Validation helpers: `validateId()` (non-empty, at most 64 characters, only ASCII letters/digits and `_`/`.`/`-`) and `validatePositive()` (value must be greater than zero).
- `ScaffoldFile` — a private struct in this file: `relativePath` and `contents`.

**How it works**:

1. Validate that the project name and directory are non-empty and that the three numbers are positive.
2. Decide `gameId`: use the caller's value if given, otherwise `slugify(name)`, falling back to `vstg_game` when empty; then validate the five document ids.
3. Prepare the directory: create it when missing; error when it exists but is not a directory; error when it is non-empty without `force` (the meaning of `force` matches the generator: it allows writing into a non-empty directory).
4. Build eight documents in memory with `ordered_json`, in a fixed order inside a `std::vector<ScaffoldFile>`:

```cpp
std::vector<ScaffoldFile> files;
files.push_back({"game.json", dumpJson(makeGame(options, gameId))});
files.push_back({"characters/" + options.characterId + ".json", dumpJson(makeCharacter(options))});
files.push_back({"backgrounds/" + options.backgroundId + ".json", dumpJson(makeBackground(options))});
files.push_back({"dialogue/" + options.dialogueId + ".json", dumpJson(makeDialogue(options))});
files.push_back({"danmaku/" + options.patternId + ".json", dumpJson(makePattern(options))});
files.push_back({"stages/" + options.stageId + ".json", dumpJson(makeStage(options))});
files.push_back({"textures/README.md", makeTexturesReadme()});
files.push_back({"README.md", makeContentReadme(options, gameId)});
```

5. Write each file with `writeTextFile()` and collect the target paths into `ScaffoldResult::files`.

The content itself is fixed example data: `game.json` holds only `formatVersion`, `id`, `title`, logical resolution, `tickRate`, and arrays of characters and stages; the character is a basic ship (a two-stream spread shot, 3 lives, 3 bombs), the background is a night-sky gradient with one scrolling star layer, the dialogue is the single line "The night sky is full of bullets...", the danmaku pattern is a 12-bullet fan, and the stage triggers dialogue at tick 60, spawns 5 fairies at tick 120 and clears at tick 1700. The README also spells out the follow-up commands: `vstg validate .`, `vstg pack ...`, `vstg list/verify/unpack`.

**How it connects**: it uses `nlohmann/json`, `fail()` from `error.hpp`, `writeTextFile()` from `file_util.hpp`, `toGenericString()` from `path_util.hpp` and `trimAscii()`/`slugify()` from `string_util.hpp`. The only real call sites are tests: `tests/test_scaffold.cpp` checks "creates a validatable, packable tree, refuses a non-empty directory, supports custom ids, rejects invalid input", and `tests/test_validator.cpp` uses it to build a project for the validator. The CLI's `vstg init` has switched to the full generator (`src/main.cpp` no longer references `ProjectScaffold`), and the Designer does not call it either.

**Beginner note**: if you want the shortest readable piece of host code that generates JSON, this file is far friendlier than the 1,443-line content builder. Three things to notice while reading: `ordered_json` keeps key order stable; `force` only means "may write into a non-empty directory" and never deletes or empties existing files; and its differences from the generator are exactly "content version v1 versus v2" and "content tree only versus a complete buildable project".

#### Scaffold vs. full generator: which one to use

| Aspect | `ProjectScaffold` (6.11) | `ProjectGenerator` (6.9 / 6.10) |
|---|---|---|
| Content format version | v1 (`formatVersion: 1`) | v2 (`formatVersion: 2`, project manifest v1) |
| Files generated | 8 (6 JSON documents + 2 READMEs) | starter 56; empty 21 |
| C++ source included | No | Yes (5 files under `Source/`) |
| Build system included | No | Yes (CMake, presets, four scripts) |
| Binary assets | No (`textures/README.md` only explains naming) | starter: 9 PNGs + 4 WAVs |
| Localisation | No (single-language strings) | Yes (five-language `LocalizedText`) |
| Screen layout | None | Yes (five presets + sidebar/HUD) |
| Engine | Not needed | Records a path or copies into `vendor/` |
| Main use | Creating test content for the validator and packer; legacy API compatibility | Actually creating new game projects (`vstg init`, Designer New Project) |
| Maintenance status | Kept but no longer recommended | The current recommended path |

**Recap**:

- `project_scaffold.cpp` spends 356 lines on a "minimal v1 content tree": 6 JSON documents plus 2 READMEs, validatable and packable as soon as it is written.
- Its API lives in `include/vstg/toolchains/project_scaffold.hpp`: customisable document ids, resolution, `tickRate` and `force`.
- It generates content only, with no code and no build system, so it cannot build on its own; that is its fundamental difference from the full generator.
- Today it is used only by tests; both the CLI `init` command and the Designer have moved to `ProjectGenerator`.
- Its reading value is as a minimal example: you can see the plainest possible way to generate JSON, order output and check a directory.


### 6.12 `tests` — Using tests to prove what the toolchain does

In this chapter: the earlier sections explained how features are implemented; this section takes the opposite view: how do you prove the implementation actually behaves as intended? `tests/` holds a small self-contained test framework and 8 test executables. They feed real files, real bytes and published CRC vectors through every subsystem of the library, covering both success and failure paths. After reading this section you can tell what each test file protects and how to add a new test to the toolchain.

The toolchain does not use GoogleTest, Catch2 or any other test framework. It has its own miniature framework of about 175 lines (`test_harness.hpp` is 111 lines and `test_harness.cpp` is 64 lines). The reason matches its "standard library only" design: tests must also build offline with no extra dependencies. The suite contains 56 test cases spread over the 11 files below. A separate `tests/CMakeLists.txt` turns each file into its own executable (see 6.14.4):

| File | Lines | Role |
|---|---|---|
| `tests/test_harness.hpp` | 111 | Test framework: `VSTG_TEST` registration macro, `CHECK_*` assertion macros |
| `tests/test_harness.cpp` | 64 | Framework implementation: failure exception, test registry, `main()` |
| `tests/test_util.hpp` | 90 | Shared test helpers: fixture path `fixturePath()`, temporary directory `TempDir` |
| `tests/test_crc32.cpp` | 48 | CRC-32 known vectors and incremental hashing (4 cases) |
| `tests/test_util.cpp` | 130 | Path safety, globs, slugs and other string/path helpers (8 cases) |
| `tests/test_pack.cpp` | 297 | `.vstgpack` build, layout, round-trip and corruption detection (6 cases) |
| `tests/test_replay.cpp` | 271 | `.vstgreplay` header layout, statistics and verification (6 cases) |
| `tests/test_validator.cpp` | 202 | Content validator diagnostic codes, strict mode, JSON report (10 cases) |
| `tests/test_scaffold.cpp` | 142 | Legacy `ProjectScaffold` scaffolding (5 cases) |
| `tests/test_shader.cpp` | 120 | Shader compiler discovery, SPIR-V compilation and header embedding (4 cases) |
| `tests/test_project_generator.cpp` | 835 | Full project generator output, content, layouts and integration build (13 cases) |

#### `tests/test_harness.hpp` — a minimal 111-line test framework

**What problem it solves**: test code needs three things: a way to register test functions, assertions that report "which line, what was expected, what was actually there" when they fail, and a single `main()` that runs everything and returns an exit code (a nonzero exit code is how `ctest` learns that an executable failed). Pulling in a third-party framework means maintaining another dependency; this header uses macros and templates to fit all three into a little over a hundred lines.

**Key pieces**:

- `TestFailure` — an exception class derived from `std::exception`. It stores one message string and `what()` returns it. Assertions throw it; the runner catches it and marks the current case as failed.
- `TestCase` — the smallest test record: `name` (the case name as a string) and `function` (a function pointer taking no arguments and returning nothing).
- `registry()` — returns a reference to a function-local `static std::vector<TestCase>`. Every test is registered in this one vector. Using a function-local static instead of a global avoids the undefined order of static initialization across translation units.
- `Registrar` — its constructor appends `TestCase{name, function}` to the registry. Defining one registrar object is enough to register a test.
- `runAllTests()` — walks the registry, calls each test function, prints results; returns 0 when everything passed and 1 otherwise.
- `failCheck()` — builds "file:line: message" and throws `TestFailure`; it is the basis of `CHECK_TRUE`/`CHECK_FALSE`.
- `checkEqual()` (template) — the implementation of `CHECK_EQ`: compares with `==` first and, on mismatch, writes both expressions and both values into the failure message with `std::ostringstream`.
- `checkThrows()` (template) — the implementation of `CHECK_THROWS_AS`: calls the supplied lambda inside `try/catch`; catching the expected exception type passes, catching a different exception or throwing nothing produces a failure message.
- Macros: `VSTG_TEST(name)`, `CHECK_TRUE`, `CHECK_FALSE`, `CHECK_EQ`, `CHECK_THROWS_AS`. There are no further assertion macros; combine these five when you need another check.

The registration macro looks like this:

```cpp
#define VSTG_TEST(name)                                                          \
    static void name();                                                          \
    static const ::vstg::test::Registrar vstg_test_registrar_##name(#name, name); \
    static void name()
```

It declares three things at once: a forward declaration of the test function, a static `Registrar` object (`#name` turns the identifier into a string), and the opening of the test function definition. So the usage is `VSTG_TEST(crc32KnownVectors) { ... }`, and the body directly follows the macro, which reads like an ordinary function to the reader.

`CHECK_EQ` is a template that records the literal expressions of the "actual" and "expected" values in the error message:

```cpp
template<typename Actual, typename Expected>
void checkEqual(const Actual &actual, const Expected &expected,
                const char *actualExpression, const char *expectedExpression,
                const char *file, int line)
{
    if (actual == expected) { return; }
    std::ostringstream message;
    message << file << ":" << line << ": CHECK_EQ(" << actualExpression << ", " << expectedExpression
            << ") failed: " << actual << " != " << expected;
    throw TestFailure(message.str());
}
```

Note that both types must support `operator<<` into a stream and `operator==`. The types used in the tests (`std::uint32_t`, `std::string`, `std::filesystem::path`) satisfy this. If you write tests for a custom type, remember to add both operators.

**How it works**:

1. The program starts; every static `Registrar` object in the test source files is constructed in turn and registers its case in `registry()`.
2. `main()` (at the bottom of `test_harness.cpp`) calls `runAllTests(argc, argv)`; the arguments are currently ignored.
3. For each case the runner prints `[ RUN      ]` and executes it inside a `try` block. A success prints `[       OK ]` and increments the counter; a failure prints `[  FAILED  ]` plus the message and execution continues with the next case.
4. After the last case it prints one summary line, `N passed, M failed, T total`, and returns 1 if anything failed.
5. Returning 0 makes `ctest` consider the executable passed; returning 1 makes CTest mark it failed and keep the output.

**How it connects**: every test `.cpp` includes `"test_harness.hpp"` and links the `vstg_test_support` static library from `tests/CMakeLists.txt`, which contains `test_harness.cpp` and therefore provides `main()`. It does not depend on any toolchain header at all — it is the bottom layer of the test stack.

**Beginner note**: this code is an excellent sample of three C++ mechanisms: macros, templates and static initialization. Pay special attention to `#name` (stringification) and `##name` (token pasting), two operations unique to macros. Read order: the `VSTG_TEST` macro first, then `Registrar`, then `runAllTests`.

#### `tests/test_harness.cpp` — the framework implementation (64 lines)

**What problem it solves**: the header only declares the classes and macros. This file makes them real: it stores the exception message, owns the registry singleton, performs registration, builds failures, runs the loop and provides the program entry point.

**Key pieces**:

- `TestFailure::TestFailure` / `~TestFailure()` / `what()` — store and return the failure message; `what()` is marked `noexcept`.
- `registry()` — a function-local `static std::vector<TestCase>`; there is exactly one in the whole executable.
- `Registrar::Registrar(const char*, void (*)())` — a single `push_back(TestCase{name, function})` performs registration.
- `failCheck()` — concatenates file name and line number, then throws; the function is marked `[[noreturn]]`.
- `runAllTests()` — the main loop; it uses `std::cout << std::flush` so progress printed before a failure or hang is visible (important evidence when diagnosing).
- `main()` — `int main(int argc, char **argv) { return vstg::test::runAllTests(argc, argv); }`; this is the only `main` in each test executable.

The key part of the run loop:

```cpp
try
{
    test.function();
    ++passed;
    std::cout << "[       OK ] " << test.name << "\n";
}
catch (const TestFailure &failure)
{
    ++failed;
    std::cout << "[  FAILED  ] " << test.name << "\n  " << failure.what() << "\n";
}
…
```

**How it connects**: it is compiled into the `vstg_test_support` static library, which `vstg_add_toolchains_test()` in `tests/CMakeLists.txt` links into every test executable. Header and implementation share the `vstg::test` namespace.

**Beginner note**: two engineering habits are visible here. First, `what()` is declared `noexcept` because it overrides a base-class virtual function — an exception's `what()` must not throw. Second, catching three levels (the custom exception, `std::exception`, `...`) separates "test failure", "code unexpectedly threw" and "non-standard exception", which makes the output far more informative.

#### `tests/test_util.hpp` — fixture paths and temporary directories (90 lines)

**What problem it solves**: filesystem tests need two pieces of infrastructure. First, the absolute path of read-only **fixtures** — tests read JSON and GLSL under `tests/fixtures/`, but the process working directory is not guaranteed. Second, a writable **temporary directory** — tests create archives, replays and project trees, and must never pollute the source tree; everything must be cleaned up automatically when the test ends. This 90-line header-only file solves both without adding a link dependency.

**Key pieces**:

- The `VSTG_TEST_FIXTURES_DIR` check — if CMake did not pass this macro when compiling the tests, `#error` stops the build, so a test can never quietly read the wrong directory.
- `fixturePath(relative)` — joins `VSTG_TEST_FIXTURES_DIR` with a relative path; an empty argument returns the fixture root.
- `TempDir` — an RAII (Resource Acquisition Is Initialization) temporary directory:
  - The constructor builds a unique name from `steady_clock` ticks plus a `std::atomic` counter under the system temporary directory; if that fails it falls back to the current directory; if creation fails it throws `std::runtime_error`.
  - The destructor calls `std::filesystem::remove_all()` and ignores errors.
  - Copy construction and copy assignment are `= delete`d so two objects cannot manage the same directory.
  - `path()`, `file(relative)`, `write(relative, contents)` and `writeBytes(relative, bytes)`; the `write` methods call the library's `writeTextFile()`/`writeFileBytes()`.
- `listFiles(root)` — calls the library helper `collectRegularFiles()`, sorts, and returns `/`-separated relative paths so they can be compared directly with an expected array.

Two representative snippets:

```cpp
#ifndef VSTG_TEST_FIXTURES_DIR
#error "VSTG_TEST_FIXTURES_DIR must be defined by the tests CMakeLists.txt"
#endif

inline fs::path fixturePath(std::string_view relative = {})
{
    const fs::path root(VSTG_TEST_FIXTURES_DIR);
    if (relative.empty()) { return root; }
    return root / fs::path(std::string(relative));
}
```

```cpp
~TempDir()
{
    std::error_code ignored;
    std::filesystem::remove_all(path_, ignored);
}
```

**How it works**: a test starts with `TempDir temp;` and creates inputs with `temp.write("game.json", ...)`. When the library needs a real file path, pass `temp.file("x.vstgpack")` to its save function. The destructor cleans up when the case ends. Fixtures are read-only and the temporary directory is write-only; the two never interfere.

**How it connects**: it is used by `test_pack.cpp`, `test_replay.cpp`, `test_scaffold.cpp`, `test_shader.cpp`, `test_validator.cpp` and `test_project_generator.cpp`. It depends on the public library headers `file_util.hpp` (file I/O) and `path_util.hpp` (`collectRegularFiles`).

**Beginner note**: this is the standard C++ RAII demonstration — "acquire the resource in the constructor, release it in the destructor", so it cannot leak even if the middle throws. Also note the `std::error_code` overloads of the `filesystem` API: they do not throw, which makes them suitable for a destructor. Read order: the `TempDir` lifetime, then `fixturePath`, then `listFiles`.

#### `tests/test_crc32.cpp` — checking a checksum against published answers (48 lines)

**What problem it solves**: CRC-32 is the checksum used to detect corruption in pack and replay files. If one detail of the algorithm is wrong, files produced by this tool become incompatible with the engine, scripts and older versions of the tool — and that kind of bug is almost invisible to the eye. The test approach is to use published "known answers": for fixed input strings, standard CRC-32/IEEE must produce fixed values.

**Key pieces**: four cases, all around the free function `vstg::toolchains::crc32()` and the `Crc32` class:

- `crc32KnownVectors` — a null pointer with length 0 gives `0x00000000`; the string `"123456789"` gives `0xCBF43926` (the most famous CRC-32 test vector); `"The quick brown fox jumps over the lazy dog"` gives `0x414FA339`; `Crc32::compute("a", 1)` gives `0xE8B7BE43` and `"abc"` gives `0x352441C2`.
- `crc32IncrementalMatchesOneShot` — feeding the same text in three `update()` calls (10, 20 and the remaining bytes) must equal the one-shot result, proving the streaming API is correct; after `reset()` the value is 0 again.
- `crc32ZeroLengthUpdateIsNoOp` — two consecutive `update(nullptr, 0)` calls do not change the result, proving empty input is safe.
- `crc32AllByteValues` — for the 256-byte sequence 0x00 through 0xFF the checksum must be `0x29058C73`, which exercises every lookup-table branch.

```cpp
VSTG_TEST(crc32KnownVectors)
{
    CHECK_EQ(crc32(nullptr, 0), std::uint32_t(0x00000000u));
    const std::string nine = "123456789";
    CHECK_EQ(crc32(nine.data(), nine.size()), std::uint32_t(0xCBF43926u));
    ...
}
```

**How it connects**: it protects the implementation in `src/crc32.cpp`. `test_pack.cpp` and `test_replay.cpp` also call `crc32()` to compute expected values by hand, so this vector set is also the foundation of those two format tests.

**Beginner note**: note the explicit `std::uint32_t(...)` construction — `CHECK_EQ` compares values whose types must be comparable, and the type of a `0x...u` literal is not necessarily the same as the return type of `crc32()` in the compiler's eyes, so spelling it out is safest.

#### `tests/test_util.cpp` — a behaviour list for the shared helpers (130 lines)

**What problem it solves**: the functions in `path_util` and `string_util` look "too short to need tests", but they define the security boundary: path traversal, Windows reserved names, invalid UTF-8 and glob semantics. A single missed detail can let a malicious archive attack the pack/unpack path. This file turns every function into a list of "input → expected output".

**Key pieces**: eight cases:

- `utf8Validation` — `isValidUtf8()` accepts the empty string, plain ASCII, `café` (two-byte sequence), Japanese (three-byte) and an emoji (four-byte); it rejects the invalid lead byte `0xFF`, the truncated `\xC3`, an overlong encoding `\xC0\xAF` and the UTF-16 surrogate `\xED\xA0\x80`.
- `pathSafety` — `isSafeRelativePath()` accepts `game.json`, `characters/player.json`, `textures/bg sky.png` (with a space) and UTF-8 file names. It rejects the empty string, `../evil`, `a/../../evil`, the absolute path `/absolute`, the drive letter `C:/windows`, the empty segment `a//b`, the current-directory segment `a/./b`, the trailing slash `a/`, backslash `a\b`, the Windows device names `con` and `dir/LPT1.txt`, trailing dots/spaces, a `?` wildcard character and control characters. The last two lines also check `validateSafeRelativePath()`: a non-empty message when unsafe and an empty message when safe.
- `globMatching` — `globMatch()`: `*.json` does not cross directories; `**/*.json` matches both root and subdirectories; `**` matches any depth; `a/**`; `?` matches exactly one character and not a slash; `data/*/x.bin` matches exactly one level.
- `excludePatterns` — `normalizeExcludePatterns()` trims surrounding spaces, converts backslashes, strips a `./` prefix and drops empty entries; `isExcluded()` verifies the semantics of `*.md`, `raw/**` and `*.tmp`.
- `slugAndIdentifiers` — `slugify("My First Game!")` → `my_first_game`, `"already_slug-2"` → `already_slug_2`, `"!!!"` → empty; `sanitizeIdentifier("triangle.vert")` → `triangle_vert`, `"1abc"` → `_1abc`, the empty string → `spv`, `"a-b c"` → `a_b_c`.
- `hexAndTimestamp` — `hex32(0xDEADBEEF)` → `"deadbeef"`; `hex64()` produces 16 lowercase hex digits; `formatUtcTimestamp(0)` → `"1970-01-01T00:00:00Z"`, `1700000000` → `"2023-11-14T22:13:20Z"`.
- `safeJoinBehaviour` — `safeJoin(root, "a/b.txt")` joins normally; `safeJoin(root, "../escape")` and `"C:/absolute"` must throw `Error`.
- `trimAndCaseHelpers` — `trimAscii()` strips whitespace and control characters; `toLowerAscii()`; the prefix/suffix semantics of `startsWith()` and `endsWith()`.

```cpp
VSTG_TEST (pathSafety)
{
    CHECK_TRUE(isSafeRelativePath("game.json"));
    CHECK_TRUE(isSafeRelativePath("characters/player.json"));
    ...
    CHECK_FALSE(isSafeRelativePath("../evil"));
    CHECK_FALSE(isSafeRelativePath("con"));
    CHECK_FALSE(isSafeRelativePath("trailing."));
```

**How it connects**: it protects `src/path_util.cpp` and `src/string_util.cpp`. Those functions are in turn called by `pack_file.cpp` (rejecting unsafe paths), `project_generator.cpp` (executable names, slugs) and `main.cpp` (hex output), so any regression here surfaces elsewhere too.

**Beginner note**: note the shape of the test — legal inputs and illegal inputs are listed in two groups, so reading one group teaches you the API contract. Cases such as `CHECK_FALSE(isSafeRelativePath("con"))` are typical for security code: **listing what you reject matters more than listing what you accept**.

#### `tests/test_pack.cpp` — the archive format, from both sides (297 lines)

**What problem it solves**: `.vstgpack` is a binary archive (28-byte header, index, 4-byte-aligned payload). An archive written by the code must: sort entries deterministically (the same directory packed twice yields identical bytes), follow the layout spec, unpack exactly, allow corruption to be detected, and reject malicious or malformed archives instead of crashing. This file turns each requirement into a test.

**Key pieces**: at the top of the file an anonymous namespace holds test-only helpers:

- `putU16()`/`putU32()` — append integers to a byte vector in little-endian order.
- `setU32()`/`u16At()`/`u32At()` — write or read integers at a given offset, used to inspect the binary layout directly.
- `RawFile` — a `{path, data}` raw file record.
- `makeManualPack(files)` — **hand-builds** a structurally valid archive. Some malformed variants the tests need (bad index offset, duplicate paths, path traversal) are things the writer refuses to produce, so the test must assemble the bytes itself.
- `hasDiagnostic(report, code)` — looks up a diagnostic code in a `DiagnosticReport`; the other two format tests reuse it.

Six cases:

1. `packBuildSortedFilteredAndAligned` — creates a mixed directory (`game.json`, a 256-byte `nested/data.bin`, `nested/note.tmp`, `doc/readme.md`, `empty.txt`) and packs it with `excludePatterns = {"*.tmp", "*.md"}`. It checks: 3 entries, paths in lexicographic order, the empty file is kept, the CRC matches `computeEntryCrc`, and `contains()`/`find()`/`entryBytes()` are correct. It then inspects bytes: magic `VSTGPACK`, version 1, 3 files, header size 28, 4-byte-aligned index offset, index size equal to `Σ(2 + path.size() + 12)`, and every payload offset 4-byte aligned.
2. `packRoundTripIsDeterministicAndVerifies` — packing the same directory twice must produce byte-identical `serialize()` output. After `save()` and `load()`, entries, CRCs and bytes all match. Both the object `verify()` and the static `verifyFile()` pass. `unpackTo()` extracts 3 files with identical content, and `toJson()` contains `"entryCount": 3`.
3. `packEmptyDirectoryProducesMinimalPack` — an empty directory produces an archive exactly as large as the header (28 bytes); save, load, verify and unpack all work.
4. `packCorruptionDetectedByVerify` — after saving, the first payload byte is XORed with `0xFF`. The structure is still parseable, but `computeEntryCrc` no longer matches the recorded CRC, `verifyFile()` reports `pack.crcMismatch`, and the object `verify()` fails too.
5. `packRejectsMalformedArchives` — a lambda `expectFormatFailure` batch-checks that malformed archives all produce `pack.format`: bad magic, version 2, header size changed to 16, nonzero reserved field, out-of-range index offset, a truncated 10-byte file, the traversal path `../evil.txt`, and the duplicate path `same.txt`. The traversal and duplicate cases must additionally make `PackFile::load()` throw `Error`.
6. `packMissingDirectoryThrowsIo` — packing a nonexistent directory throws `Error`, and the test checks `error.kind() == ErrorKind::Io`.

A snippet that shows the hand-built approach:

```cpp
const std::vector<std::uint8_t> traversal = makeManualPack({{"../evil.txt", {'x'}}});
expectFormatFailure(traversal, "traversal.vstgpack");
CHECK_THROWS_AS(PackFile::load(temp.file("traversal.vstgpack")), Error);
```

**How it connects**: it protects `src/pack_file.cpp` and indirectly verifies `path_util.cpp` (path safety), `file_util.cpp` (I/O), `crc32.cpp` (checksum) and `diagnostics.cpp` (reporting). `test_scaffold.cpp` and `test_project_generator.cpp` chain "scaffold/generate, then pack, then verify" into end-to-end flows.

**Beginner note**: this is the best sample for learning binary-format testing. It demonstrates two complementary techniques: **white-box offset checks** (`u16At`/`u32At` read bytes directly) and **black-box behaviour checks** (the return values of save/load/verify/unpack). Read `makeManualPack()` first to see how the 28-byte header is assembled, then return to each malformed variant to see which bytes it changes — the format spec will stick.

#### `tests/test_replay.cpp` — replay header, statistics and verification (271 lines)

**What problem it solves**: a `.vstgreplay` is a recording of button presses: a 160-byte header (magic `VSTGRPLY`, version, header size, flags, timestamp, random seed, tick rate, frame count, difficulty, stage index, three 32-byte ids, initial score, payload CRC) followed by 8-byte input records, one per frame. Engine replay depends on it being reproducible byte for byte; the toolchain must be able to check whether it was tampered with or truncated. This file verifies both the format layout and the semantic checks performed after parsing.

**Key pieces**: the constant `kHeader = 160` plus several read/write helpers; `manualPayloadCrc()` computes the CRC by hand from "4-byte little-endian button bitmask + axisX + axisY + 2 reserved bytes"; `makeSampleReplay()` builds a sample with practice and cleared flags, timestamp 1234567890, seed `0xDEADBEEFCAFEBABE`, 60 ticks, difficulty 3, stage index 2 and 4 input frames (two with buttons, two with stick axes).

Six cases:

1. `replayRoundTripAndHeaderLayout` — serialized size is 160 + 4 × 8; byte offsets are checked: version at 8, header size 160 at 10, flags at 12, tick rate at 32, frame count at 36, difficulty at 40, stage index at 44, payload CRC at 148, and both reserved half-words at 152/156 are zero. After saving and loading, every header field and input record round-trips; `payloadCrcMatches()` and `verify()` pass; `serialize()` equals the original bytes; `toJson()` contains `"valid": true` and `"frameCount": 4`.
2. `replayInputStatisticsAndDuration` — `inputStats()`: 2 frames with buttons, 2 frames with axis, 3 frames with any input, at most 2 simultaneous buttons; Shot (bit 4) appears in 2 frames, Left (bit 2) in 1; `durationSeconds()` = 4/60. Then a 30-tick, 60-frame replay gives 2.0 seconds; `difficultyName(0)` → `Easy`, `(3)` → `Lunatic`, `(9)` → `Unknown`; `buttonName(Button::Shot)` → `Shot`.
3. `replayEmptyIsValidWithWarning` — a replay with no input frames is exactly 160 bytes; `verify()` passes (`ok(false)`) but the report contains a `replay.empty` warning; duration is 0.
4. `replayRejectsStructuralDamage` — bad magic, version 2, header size 64, one extra trailing byte, truncation, and a too-short 20-byte file: `load()` throws `Error` and `verifyFile()` reports `replay.format`.
5. `replayVerifyDetectsSemanticProblems` — this group targets "structurally valid but suspicious": a nonzero reserved header byte → `replay.reservedHeader`; a nonzero reserved input byte → `replay.reservedInput`; the unknown flag bit 0x4 → `replay.flagsReserved`; difficulty 9 → `replay.difficulty`; tick rate 0 → `replay.tickRate`; a modified payload CRC → `payloadCrcMatches()` is false after load and `verifyFile()` reports `replay.crcMismatch`; three empty ids produce only `replay.emptyId` warnings and the replay remains valid.
6. `replayWriterValidatesFields` — the writer also validates: a 33-character `gameId`, a `stageId` containing an embedded NUL, and an input record with `reserved = 1` must all make `serialize()` throw `Error`, so the tool cannot write a file others cannot read.

```cpp
CHECK_EQ(u32At(bytes, 148), manualPayloadCrc(replay.inputs()));
CHECK_EQ(u32At(bytes, 152), std::uint32_t(0)); // reserved low half
CHECK_EQ(u32At(bytes, 156), std::uint32_t(0)); // reserved high half
```

**How it connects**: it protects `src/replay_file.cpp`; it shares the "hand-built binary" approach and the `hasDiagnostic()` pattern with `test_pack.cpp`. The semantic definition of the playback is consumed by the engine's `src/replay`; on the toolchain side the job is format and verification.

**Beginner note**: watch the question "does a warning count as failure?" — the difference between `DiagnosticReport::ok(false)` and `ok(true)` comes from the `strictWarnings` flag; an empty replay or empty ids are **warnings**, not failures by default, and only strict mode fails them. This is the whole project's "error versus warning" model in miniature; you will meet it again in the validator (6.3).

#### `tests/test_validator.cpp` — the diagnostic codes of the content validator (202 lines)

**What problem it solves**: `ContentValidator` is one of the most complex components in the toolchain (6.3 explains it in detail). It turns content JSON into a list of diagnostics: which field is wrong, which reference is broken. This test file **locks down the diagnostic codes**: the codes are a stable interface used by the CLI, the Designer panels and CI scripts, so renaming one or dropping a report breaks every downstream consumer.

**Key pieces**: three small helpers at the top — `hasCode()` checks whether a code appears, `countCode()` counts occurrences, and `hasCodeSeverity()` matches both the code and the severity. All three iterate `report.diagnostics.diagnostics()`. Ten cases:

1. `validContentRootPasses` — validates the whole `fixtures/valid_content` root: valid, 0 errors, 0 warnings, `filesChecked == 6`, and the text report contains `summary: valid`.
2. `validSingleFilePassesWithCrossCheckNote` — validating `valid_content/characters/player.json` alone: valid, with one **Info** diagnostic `content.crossFileChecksSkipped` (single-file mode cannot do cross-file reference checks).
3. `invalidSingleFilesReportExpectedCodes` — a `{file, expected code}` table validates the 7 single-file fixtures (details in 6.13); each must be invalid and contain the given code.
4. `invalidContentRootDetectsReferencesAndDuplicates` — validates `fixtures/invalid_content`: at least 4 `content.missingReference`, plus `content.duplicateId`, `schema.duplicateId` (duplicate emitter id) and `content.unreferencedFile`.
5. `strictModePromotesWarnings` — the same `warnings_content` tree: lenient mode is valid and has at least one `content.unreferencedFile` warning; with `strictWarnings = true` `valid()` becomes false while `errorCount()` stays 0 (the warning is not upgraded into an error, it only makes `valid()` fail), and the text report contains the `[strict]` marker.
6. `missingGameJsonIsReported` — an empty temporary directory reports `content.missingGameJson`.
7. `missingInputThrowsIo` — validating a nonexistent path throws `Error` with `kind() == ErrorKind::Io` (a missing input is an I/O problem, not a content problem).
8. `jsonReportHasMachineReadableShape` — for a valid tree `toJson()` contains `"valid": true`, `"filesChecked": 6`, `"issues": []` and `"errorCount": 0`; for an invalid tree it contains `"valid": false` and `"issues": [`.
9. `textureReferencesAreWarnedWhenArtExists` — first creates a project with `ProjectScaffold`, then writes a fake PNG header at `textures/player_ship.png`. Now that the project contains art, references to missing textures (`player_ship_focus` and others) must produce `content.missingTexture` warnings; strict mode becomes invalid.
10. `invalidJsonAndUtf8AreReported` — syntactically broken JSON reports `json.parseError`, non-UTF-8 reports `content.invalidUtf8`, and a JSON root that is not an object reports `json.rootNotObject`.

```cpp
VSTG_TEST (strictModePromotesWarnings)
{
    const ContentValidator lenient;
    const ValidationReport lenientReport = lenient.validate(fixturePath("warnings_content"));
    CHECK_TRUE(lenientReport.valid());
    CHECK_TRUE(lenientReport.warningCount() >= 1);
    CHECK_TRUE(hasCodeSeverity(lenientReport, "content.unreferencedFile", Severity::Warning));
    ...
}
```

**How it connects**: it protects `src/content_validator.cpp`; the fixtures come from the `valid_content`, `invalid`, `invalid_content` and `warnings_content` directories in 6.13; case 9 also calls `project_scaffold.hpp` to build a project. Validation of v2 documents (schema v2 and screen layouts) is covered by `validatorLayoutSchemas` in `test_project_generator.cpp`; together the two give complete coverage.

**Beginner note**: while reading, focus on the table that maps tests to diagnostic codes — every case is really asking "which diagnostics should this broken content tree produce?". Establishing the error codes first and writing the tests second is far more reliable in real projects than writing the implementation first and adding tests at random.

#### `tests/test_scaffold.cpp` — the behaviour contract of the legacy scaffold (142 lines)

**What problem it solves**: `ProjectScaffold` (6.11) is the predecessor of the generator; it only writes 6 JSON documents plus 2 READMEs. It is still used by tests and by the "make me some test content" path, so its behaviour must be pinned: which 8 files it produces, whether the output validates, how it treats a non-empty directory, whether ids can be customized, and whether the result can be packed and unpacked.

**Key pieces**: five cases:

1. `scaffoldCreatesValidProjectTree` — `ProjectScaffold::create(project, "Test Game")` returns `gameId` `test_game` and writes 8 files whose paths exactly match the expected array (`README.md`, `backgrounds/bg_main.json`, `characters/player.json`, `danmaku/pattern_basic.json`, `dialogue/intro.json`, `game.json`, `stages/stage1.json`, `textures/README.md`). `game.json` contains `"id": "test_game"` and `"title": "Test Game"`; the validator finds it valid with 0 errors and 6 files checked; strict mode is valid too.
2. `scaffoldRefusesNonEmptyDirectoryWithoutForce` — creating a second time in the same directory throws `Error` with `kind() == ErrorKind::Usage`; with `force = true` it succeeds, the `gameId` becomes `second_name`, and the new content validates (old files are kept, new files overwrite).
3. `scaffoldPacksAndUnpacksCleanly` — excluding `*.md` produces a 6-entry pack without `README.md` or `textures/README.md`. Save, verify and unpack into a new directory; the 6 unpacked paths match the archive entries exactly, and the unpacked tree still validates.
4. `scaffoldSupportsCustomIds` — customizing material ids with `ScaffoldOptions` (`hero`, `bg_custom`, `talk`, `shots`, `level_one`) shows up in the role array of `game.json` and in the `background`/`pattern`/`dialogue` references of `stages/level_one.json`; the whole tree stays valid.
5. `scaffoldRejectsInvalidInput` — an empty name and an invalid `gameId` (`not/a/valid/id`) both throw `Error`.

```cpp
const ScaffoldResult result = ProjectScaffold::create(project, "Test Game");
CHECK_EQ(result.gameId, std::string("test_game"));
CHECK_EQ(result.files.size(), std::size_t(8));

const std::vector<std::string> expected = {
    "README.md", "backgrounds/bg_main.json", "characters/player.json",
    "danmaku/pattern_basic.json", "dialogue/intro.json", "game.json",
    "stages/stage1.json", "textures/README.md",
};
CHECK_TRUE(listFiles(project) == expected);
```

**How it connects**: it protects `src/project_scaffold.cpp` and chains the validator (`content_validator.hpp`) and packer (`pack_file.hpp`) into the end-to-end loop "generate → validate → pack → unpack → validate again", the smallest closed loop in which the toolchain subsystems cooperate.

**Beginner note**: `listFiles()` returns sorted relative paths, so it can be compared directly with a `std::vector<std::string>` — a common trick for "assert the whole directory content". Also `ErrorKind::Usage` means "the caller passed bad arguments", as opposed to `Io` (filesystem failure); the error taxonomy is visible directly in the tests.

#### `tests/test_shader.cpp` — calling an external compiler, and skipping gracefully (120 lines)

**What problem it solves**: `ShaderCompiler` (6.8) does not compile GLSL itself; it discovers and invokes `glslc` or `glslangValidator` from the system. That means the test environment may not have a compiler at all. The test must do two things: compile for real when a compiler exists, and **skip without failing** when none exists — otherwise the whole suite turns red on CI or on a fresh machine for no reason.

**Key pieces**: four cases:

1. `shaderStageDetection` — pure function tests that need no compiler: `.vert`/`.frag`/`.comp` map to the corresponding `ShaderStage`, extensions are case-insensitive (`.FRAG` is recognized), `.glsl` is `Unknown`; `shaderStageName()` returns `vert`/`frag`/`comp`.
2. `shaderCompilesToSpirvAndEmbedsHeader` — first `ShaderCompiler::detect()`; when `available()` is false it prints a `SKIP` note and returns (the case counts as passed). With a compiler it compiles `fixtures/shaders/triangle.vert` into the temporary directory and checks that the SPIR-V is longer than 20 bytes, a multiple of 4, and starts with the SPIR-V magic bytes (`03 02 23 07`, little-endian `0x07230203`); the written `.spv` equals the returned bytes. It then compiles in "embed header" mode and checks the generated header contains `#pragma once`, `inline constexpr unsigned char triangle_vert[]`, `triangle_vertSize = sizeof(...)` and the leading bytes. Finally, without `embedName`, the default identifier comes from the file stem `triangle`.
3. `shaderCompilerFailuresAreReported` — compiling the deliberately broken `fixtures/shaders/broken.vert` must throw `Error` with `kind() == ErrorKind::Process` and must not leave a `.spv` file behind (a failed compile must not produce a half-written artifact).
4. `shaderUsageErrors` — specifying neither `outputPath` nor `embedHeaderPath` is an API usage error and throws `ErrorKind::Usage`.

The skip branch is worth remembering:

```cpp
const ShaderCompiler compiler = ShaderCompiler::detect();
if (!compiler.available())
{
    std::cout << "  SKIP: no glslc/glslangValidator found (set PATH, VULKAN_SDK or "
            "VSTG_SHADER_COMPILER to enable this test)\n";
    return;
}
```

**How it connects**: it protects `src/shader_compiler.cpp` and `src/detail/process.cpp` (which actually launches the child process); the fixtures come from the `shaders/` directory in 6.13. The skip strategy is the same engineering idea as "skip when there is no engine directory" in `test_project_generator.cpp`.

**Beginner note**: C++ testing has no standard answer for `SKIP` — here the choice is "print one line and return normally", which makes the case pass. To keep "there really is no compiler" from being confused with "a compiler exists but behaves wrongly", the printed message must state the reason and how to enable the test. While reading, also see 6.8: `detect()` inspects `PATH`, `VULKAN_SDK` and `VSTG_SHADER_COMPILER`.

#### `tests/test_project_generator.cpp` — 835 lines of integration-style testing (13 cases)

**What problem it solves**: `ProjectGenerator` (6.9) produces "a project that can build, run and open in the Designer", and its correctness cannot be described by assertions on a single function. This file uses a real temporary project as an acceptance test: which files must exist, every JSON must pass strict validation, the same input must be byte-for-byte deterministic, customization must take effect, bad arguments must be rejected — plus an **optional** group of integration tests that really invoke CMake to build and run the generated game.

**Key pieces**: at the top of the file, an anonymous namespace provides helpers — `kEngineDir` comes from the compile macro `VSTG_TEST_ENGINE_DIR` (`kHasEngineDir = false` when not configured), `kTestProjectId` is a fixed UUID, `fileExists()`, `jsonFiles()` (collects JSON under `project.vstg.json` and `Content/`, excluding `CMakePresets.json`), `hasCode()`/`countCode()`, `runCommand()` (redirects the output of `std::system()` into a log file and extracts the exit code with `WIFEXITED`/`WEXITSTATUS` on POSIX), `writeMinimalContentRoot()` and `minimalConfig()` (hand-written minimal schema-v2 content root used to test the screen-layout rules), and `makeSpec()` (default spec: `Test Game`, fixed UUID, no engine vendoring, engine directory filled in when available).

The 13 cases fall into 7 groups:

| Group | Cases | What is verified |
|---|---|---|
| Complete output | `generatorCreatesCompleteProjectTree` | Output fields, file count ≥ 40, 54 required files each present and non-empty, PNG/WAV magic bytes, `project.vstg.json` fields, `game.json` v2 localization, `config/default.json` layout block, build wiring in CMake/scripts/README, engine APIs used by `Source/GameApp.cpp` |
| Content validity | `generatorContentValidatesStrictly` | At least 28 JSON files; project folder, content root and per-file validation all pass strictly with 0 warnings; the packed archive verifies too |
| Empty template | `generatorCreatesEmptyProjectTree` | The `empty` template keeps 21 build/manifest files and contains no example gameplay documents; `game.json` has no `characters` and an empty `startupStage`; strict validation has 0 warnings |
| Determinism and customization | `generatorIsDeterministic`, `generatorRespectsCustomization` | Two runs produce byte-identical files; custom locales (`en`/`ja`, default `ja`), width 1280 and the `pc98_classic` preset are written into the content |
| Rejecting bad input | `generatorRejectsInvalidSpecs` | Empty name, invalid locale, default locale not in the list, unknown template, invalid UUID and non-empty directory (succeeds with `force`) all throw `Error` |
| Designer API | `designerApiNeverThrows`, `designerApiVendorsEngine` | The non-throwing `generateProject()`: success; running again in the same directory returns `ok=false` with an error containing `not empty`; `overwrite` succeeds; invalid input only returns an error. Vendor mode copies the engine into `vendor/VulkanSTG_Engine` and records it in the manifest |
| Identity and layout | `generatorIdentityHelpers`, `generatorLayoutPresets`, `validatorLayoutSchemas` | UUID generation/validation, executable-name derivation, template name parsing; the config blocks and geometry of the 5 layout presets, all strictly valid; an unknown preset downgrades to a warning; layout schema range/type/color/reference rules |
| Integration (skipped by default) | `generatedProjectConfiguresBuildsAndRunsLayouts` | Really configures and builds the generated project with CMake, then runs `--smoke 900` to verify the runtime layout |

The core of `generatorCreatesCompleteProjectTree` is naming every artifact individually: it maintains a 54-item `required` path list (from `.gitignore` and `CMakeLists.txt` down to `Content/textures/README.md`), calls `CHECK_TRUE(fileExists(...))` for each, and then samples the binary magic bytes (PNG `89 50`, WAV `RIFF`) and text content:

```cpp
for (const std::string &relative: required)
{
    if (!fileExists(project / relative)) { std::cout << "missing generated file: " << relative << "\n"; }
    CHECK_TRUE(fileExists(project / relative));
    CHECK_TRUE(readFileBytes(project / relative).size() > 0);
}
```

**What a generated-project test really verifies**: the last case is the only one in the whole suite that calls external tools, and it has three steps:

1. **Preconditions**: skip when there is no `VSTG_TEST_ENGINE_DIR`; skip when the environment variable `VSTG_TOOLCHAINS_RUN_INTEGRATION` is not `1` (building and running is slow and needs a GUI session — the generated game creates a Vulkan window). Both checks print a reason and `return`.
2. **Configure and build**: run `cmake -S <project> -B <build> -G Ninja -DCMAKE_BUILD_TYPE=Debug -DVSTG_ENGINE_DIR=<engine> -DVSTG_BUILD_AUDIO=OFF`, then `cmake --build`; on failure print the log contents and fail the assertion.
3. **Run and assert the layout**: execute the generated binary with `--smoke 900` (run 900 ticks, then exit), and assert the log contains `preset 'touhou_classic'`, `canvas 1280x720` and `stage 'stage_01' started`. Then regenerate with the `full_canvas` layout (`force = true`), rebuild and run again, expecting `canvas 960x720`.

```cpp
const std::string configure = "cmake -S \"" + project.generic_string() + "\" -B \"" +
                              buildDirectory.generic_string() +
                              "\" -G Ninja -DCMAKE_BUILD_TYPE=Debug -DVSTG_ENGINE_DIR=\"" +
                              engineDir + "\" -DVSTG_BUILD_AUDIO=OFF";
```

**How it connects**: it protects `src/project_generator.cpp` and the four builders under `src/detail/project_generator_*`; it calls the validator, the packer, the file/path/string helpers, and receives the engine directory from `tests/CMakeLists.txt` (auto-detected from `../../engine`) or from an explicit setting. It is also the only test besides the 6.13 fixtures that builds its own content.

**Beginner note**: this file shows the division of labour between integration and unit tests: the first 12 cases inspect artifacts with assertions, and the last uses a real build to prove that "the artifact really works". Note that every temporary file goes into `TempDir` and logs are redirected into the temporary directory, so everything is cleaned up. Read order: the helper functions in the anonymous namespace, then `generatorCreatesCompleteProjectTree`, then the skip conditions and command assembly of the integration case.

**Recap**:

- The test layer rests on a 175-line miniature framework (`test_harness.hpp`/`.cpp`): `VSTG_TEST` registers cases automatically, `CHECK_*` macros report failures by throwing, and `main()` runs everything and returns 0/1 to CTest.
- `test_util.hpp` provides the read-only fixture path `fixturePath()` and the RAII temporary directory `TempDir`; every test that writes files does so in a temporary directory and cleans up automatically.
- The 8 test executables contain 56 cases, split by subsystem: CRC vectors, path/string helpers, archive format, replay format, content validation, scaffolding, shader compilation and the project generator.
- Three testing styles appear: known answers (CRC), hand-built binaries (pack/replay), and end-to-end loops (generate → validate → pack → unpack); the project-generator test also contains a real-build integration case that is skipped by default.
- Tests that depend on external tools or the engine skip by printing a reason and returning, or by an environment-variable switch, so `ctest` never reports false failures because of a missing environment.

### 6.13 `tests/fixtures` — five kinds of test fixtures

In this chapter: the tests in the previous section repeatedly use paths such as `fixturePath("valid_content")`. A fixture is prepared input data. This section explains what each of the five directories under `tests/fixtures/` is for and describes every JSON and GLSL file one by one. Once you understand the fixtures, most tests read as "feed the fixture to the function under test and assert the diagnostics".

The directory layout (26 files):

| Directory | Files | Purpose | Used by |
|---|---|---|---|
| `valid_content/` | 6 | A complete v1 content tree with correct references and zero warnings | The success path of `test_validator.cpp` |
| `invalid/` | 7 | Seven JSON documents with exactly one mistake each, for single-file validation | The diagnostic-code table of `test_validator.cpp` |
| `invalid_content/` | 6 | A content tree whose documents are valid but whose cross references and ids are not | Cross-file checks in `test_validator.cpp` |
| `warnings_content/` | 5 | A valid content tree that produces warnings (one unreferenced background) | Strict mode in `test_validator.cpp` |
| `shaders/` | 2 | One correct and one deliberately broken GLSL vertex shader | `test_shader.cpp` |

The files are wired in through a compile macro: `tests/CMakeLists.txt` uses `file(TO_CMAKE_PATH ...)` to normalize the absolute path of `tests/fixtures` into CMake style, then passes it to every test target as `VSTG_TEST_FIXTURES_DIR="..."`; `fixturePath()` in `test_util.hpp` builds the final path. Fixtures are **read-only** — tests that need to write always use `TempDir` and never modify the fixture directory.

#### `valid_content/` — the "correct answer" for the validator

The tree is rooted at `game.json`, which references a character and a stage, and the stage in turn references a background, dialogue and a danmaku pattern — a complete reference graph. `test_validator.cpp` asserts "0 errors, 0 warnings, 6 files checked". The six files:

| File | Content highlights | What it demonstrates |
|---|---|---|
| `valid_content/game.json` | `formatVersion: 1`, `id: vstg_fixture`, title, 960×720, `tickRate: 60`, `characters: ["player"]`, `stages: ["stage1"]` | The entry document of a content root; whatever it references, the validator follows |
| `valid_content/backgrounds/bg_forest.json` | Top/bottom gradient colors, a `stars` block (count 90, speed 18, color), one `layers` entry (texture `bg_trees`, scroll `[0.0, 0.15]`, `repeat`, `alpha`, `tint`) | The full field set of a background: colors, particles, parallax layers |
| `valid_content/characters/player.json` | Player character: `sprite`/`focusSprite`, `speed`/`focusSpeed`, `hitbox`, `lives`/`bombs`, `shot` (damage, cooldown, streams, spread, speed, color) and `bomb` (duration, radius) | The complete required field set of a character document |
| `valid_content/danmaku/pattern_basic.json` | One `ring` emitter: `startTick`, `duration`, `interval`, `count`, `angle`, `spread`, `speed`, three jitter fields, `accel`/`maxSpeed`/`angularVelocity`, `aim`, `spinPerWave`, `origin`, an embedded `bullet` block | A danmaku pattern document: emitter and bullet on two levels |
| `valid_content/dialogue/intro.json` | Two dialogue lines: speaker, portrait, `side` (`left`/`right`), text and per-line `duration` | Dialogue documents and the `left`/`right` enum |
| `valid_content/stages/stage1.json` | Background `bg_forest`, length 1800, spawn `[480, 640]`, event table: dialogue `intro` at tick 60, 5 fairies with `pattern_basic` and `dropItem: point` at tick 120, clear at tick 1700 | Stage documents and the event timeline; the most cross-referenced document |

#### `invalid/` — one mistake per file

These seven files are validated as **single documents** (not as a content root), each targeting one rule. `invalidSingleFilesReportExpectedCodes` in `test_validator.cpp` runs them all through a "file → expected diagnostic code" table:

| File | What is deliberately wrong | Expected code |
|---|---|---|
| `invalid/bad_format_version.json` | `formatVersion` is `3` (only 2 is supported, with compatible reading of 1) | `schema.formatVersion` |
| `invalid/missing_id.json` | The character document has no `id` field | `schema.missingField` |
| `invalid/bad_color.json` | The background's `topColor` first component is `2.0`, outside 0–1 | `schema.invalidColor` |
| `invalid/bad_enum.json` | The dialogue `side` is the nonexistent value `center` | `schema.invalidEnum` |
| `invalid/negative_tick.json` | The emitter `startTick` is `-5` | `schema.invalidRange` |
| `invalid/zero_count.json` | The emitter `count` is `0` (must be ≥ 1) | `schema.invalidRange` |
| `invalid/bad_type.json` | The character `speed` is the string `"fast"` where a number is required | `schema.invalidType` |

This group embodies "the diagnostic code is the interface": each file is small enough that the mistake is obvious at a glance, and the test asserts the **stable error code** rather than the human-readable message, so changing a message cannot break the test.

#### `invalid_content/` — valid alone, broken together

These six files form a deliberately inconsistent content tree. `invalidContentRootDetectsReferencesAndDuplicates` in `test_validator.cpp` asserts at least 4 `content.missingReference` diagnostics, plus duplicate ids and orphan files:

| File | Content | Problem it creates in the tree |
|---|---|---|
| `invalid_content/game.json` | id `bad_game`, but `characters: ["ghost"]` and `stages: ["stage1"]` | References the nonexistent character `ghost` → `content.missingReference` |
| `invalid_content/characters/reimu.json` | A valid character document with id `reimu` | Not referenced by `game.json` → `content.unreferencedFile` |
| `invalid_content/characters/duplicate.json` | Another character document whose id is **also** `reimu` | Duplicate id within one category → `content.duplicateId` |
| `invalid_content/backgrounds/bg_forest.json` | A valid background document | No stage references it → `content.unreferencedFile` |
| `invalid_content/danmaku/dup_emitter.json` | Two emitters inside one pattern both use `same-id` | Duplicate emitter ids inside a single document → `schema.duplicateId` |
| `invalid_content/stages/stage1.json` | The stage references `missing_bg`, `missing_dialogue` and `missing_pattern` | Three missing references; together with the one in `game.json` they add up to ≥ 4 `content.missingReference` |

Note that `invalid_content/danmaku/dup_emitter.json` is 60 lines and `invalid_content/stages/stage1.json` is 38 — both are structurally complete and only contain wrong reference names, which is how the test distinguishes "schema error" from "cross-file reference error".

#### `warnings_content/` — valid but worth a note

This tree exists only to test the middle severity level, warning. Five files: `warnings_content/game.json` (id `warn_fixture`, references character `player` and stage `stage1`), `warnings_content/characters/player.json` (the referenced valid character), `warnings_content/stages/stage1.json` (background `bg_main`, length 1200, a single `clear` event at tick 1100), `warnings_content/backgrounds/bg_main.json` (the background used by the stage) and `warnings_content/backgrounds/bg_unused.json` (**no document references it**). The result: lenient mode is valid with at least one `content.unreferencedFile` warning; with `strictWarnings = true` `valid()` becomes false while `errorCount()` stays 0. This fixture verifies "a warning does not block the build, only strict mode does".

#### `shaders/` — one compiles, one cannot

Two GLSL vertex shader files that exercise the success and failure paths of `test_shader.cpp`:

| File | Content | Purpose |
|---|---|---|
| `shaders/triangle.vert` | A valid 10-line GLSL 450 vertex shader: two input attributes (position, color), one output color; converts the input position into clip space | Real compilation to SPIR-V; checks the magic bytes, 4-byte alignment and the byte array of the embedded header |
| `shaders/broken.vert` | Deliberately broken GLSL: the function body contains a line of invalid text | Makes the compiler return a nonzero exit code; the test asserts `ErrorKind::Process` and no leftover `.spv` |

The full `triangle.vert` (these 10 lines are the only input the shader compiler test depends on):

```glsl
#version 450

layout(location = 0) in vec2 inPosition;
layout(location = 1) in vec3 inColor;
layout(location = 0) out vec3 fragColor;

void main() {
    gl_Position = vec4(inPosition, 0.0, 1.0);
    fragColor = inColor;
}
```

**How it connects**: fixtures contain no code, but they are the input contract of the six test files in 6.12: renaming a field in a fixture makes the corresponding test fail immediately. The path is configured in `tests/CMakeLists.txt` (`VSTG_TEST_FIXTURES_DIR`), read through `fixturePath()` in `tests/test_util.hpp`, and validated by `src/content_validator.cpp`.

**Beginner note**: writing the fixture first and the assertions second is a good habit — the fixture defines "what a valid world looks like", and the test only has to describe "what was broken and which diagnostic should appear". Also note the difference between `invalid/` and `invalid_content/`: the first tests a single file's schema, the second tests relations across the whole tree.

**Recap**:

- `tests/fixtures/` holds 26 files in five categories: valid_content (success samples), invalid (one mistake, one document), invalid_content (cross-file errors), warnings_content (warning samples) and shaders (compile success/failure).
- Every invalid single-file fixture maps to one stable diagnostic code; the tests assert codes, not message text.
- Cross-file problems (missing references, duplicate ids, orphan files) can only be found at content-root level, which is why `invalid_content/` exists.
- Fixtures are read-only inputs; all test writes happen in `TempDir` temporary directories.
- `triangle.vert` and `broken.vert` form a positive/negative pair that covers the shader compiler's success and failure paths.

### 6.14 The build system and the CMake package configuration

In this chapter: this section answers "how does the code become a library, and how do others use that library?". The build system is only four files totalling 334 lines. The top-level `CMakeLists.txt` (241 lines) handles the version, the targets, installation and export; `tests/CMakeLists.txt` (65 lines) turns each test source file into its own executable and registers it with CTest; `cmake/version.hpp.in` (23 lines) is the "write the version in one place" template; `cmake/vstg_toolchainsConfig.cmake.in` (5 lines) is the key that lets `find_package()` find this library after installation. Read these 334 lines and you understand how the project ships to the outside world.

| File | Lines | Role |
|---|---|---|
| `CMakeLists.txt` | 241 | Top-level build script: version, options, library target, CLI target, test switch, install/export |
| `tests/CMakeLists.txt` | 65 | Test build: test support library, `vstg_add_toolchains_test()` function, 8 tests and 2 CLI smoke tests |
| `cmake/version.hpp.in` | 23 | Version header template, turned into `version.hpp` by `configure_file()` |
| `cmake/vstg_toolchainsConfig.cmake.in` | 5 | Installed CMake package configuration template that loads the `vstg::toolchains` target |

#### `CMakeLists.txt` — from a version number to an installable package (241 lines)

**What problem it solves**: a C++ library has to play three roles at once: a project that builds on its own (a developer runs `cmake -S . -B build`), a subproject that can be embedded with `add_subdirectory()` (that is how the Designer uses it), and a CMake package that can be consumed with `find_package()` after installation. Those roles have different requirements for targets, options and install rules; this one file reconciles them.

**Key pieces**, following the comment sections in the file:

1. **Version (first section)**: the whole repository writes the version once, in `set(VSTG_TOOLCHAINS_VERSION_STRING "Release 26.12.100")`. A regex `"[0-9]+\\.[0-9]+(\\.[0-9]+)?"` extracts the numeric part `26.12.100`, and `message(FATAL_ERROR ...)` aborts if it cannot. The numeric version feeds `project(vstg_toolchains VERSION ... DESCRIPTION ... LANGUAGES CXX)`, so `PROJECT_VERSION_MAJOR/MINOR/PATCH` become available; the full string is kept for the generated `version.hpp` (that is exactly what `vstg version` prints).
2. **Version variables**: assigns the `PROJECT_VERSION` family to `VSTG_TOOLCHAINS_VERSION*`, which are the placeholders that `configure_file()` replaces. When embedded with `add_subdirectory()`, it also does `set(VSTG_TOOLCHAIN_VERSION "${VSTG_TOOLCHAINS_VERSION_STRING}" PARENT_SCOPE)` (note the singular `TOOLCHAIN` here) to report the version to the parent scope; the Designer's About dialog displays it.
3. **Language settings**: `CMAKE_CXX_STANDARD 17`, `CMAKE_CXX_STANDARD_REQUIRED ON`, `CMAKE_CXX_EXTENSIONS OFF` (no compiler extensions, so it stays portable); `CMAKE_POSITION_INDEPENDENT_CODE ON` (so it can go into a shared library); a `d` postfix is added to Debug artifacts when `CMAKE_DEBUG_POSTFIX` is unset.
4. **Options**: four `option()` calls plus a block of subproject defaults (see the table below).
5. **Generated version header**: `configure_file(cmake/version.hpp.in -> ${PROJECT_BINARY_DIR}/generated/vstg/toolchains/version.hpp @ONLY)`.
6. **Warning policy**: the function `vstg_toolchains_enable_warnings(target)`: `/W4` under MSVC, `-Wall -Wextra -Wpedantic` for other compilers; when the option `VSTG_TOOLCHAINS_WARNINGS_AS_ERRORS` is on, `/WX` or `-Werror` is added. Every first-party target calls it, so the flags are not copied by hand.
7. **Library target** `vstg_toolchains`: a list of 17 `.cpp` files; alias `vstg::toolchains`; `cxx_std_17` as a `PUBLIC` compile feature; include directories in three categories (`BUILD_INTERFACE` for `include/` and the generated header directory, `INSTALL_INTERFACE` for the installed include directory); `third_party/` and `src/` are `PRIVATE` directories (consumers never see nlohmann/json); defines `VSTG_TOOLCHAINS_BUILDING_LIBRARY`; on Windows it adds `NOMINMAX`, `WIN32_LEAN_AND_MEAN` and `_CRT_SECURE_NO_WARNINGS`; when `BUILD_SHARED_LIBS` is on it defines `VSTG_TOOLCHAINS_SHARED` as `PUBLIC`; finally it sets `OUTPUT_NAME`, `EXPORT_NAME "toolchains"` (which decides that the exported name is `vstg::toolchains`), `VERSION` and `SOVERSION` (the shared-library major version on Linux/macOS).
8. **CLI target** `vstg`: a single source file `src/main.cpp`, linked `PRIVATE` to `vstg::toolchains`.
9. **Test switch**: when `VSTG_TOOLCHAINS_BUILD_TESTS` is on, `enable_testing()` plus `add_subdirectory(tests)`.
10. **Install/export**: installs the library target (`EXPORT vstg_toolchainsTargets`), optionally installs the CLI, installs every `*.hpp` under `include/` plus the generated `version.hpp`, and installs `LICENSE` and `README.md` into the documentation directory; `install(EXPORT ... NAMESPACE vstg::)` writes `vstg_toolchainsTargets.cmake`; `configure_package_config_file()` generates `vstg_toolchainsConfig.cmake`; `write_basic_package_version_file(... COMPATIBILITY SameMajorVersion)` generates the version compatibility file; finally `export(EXPORT ...)` writes another copy into the build directory so that an "uninstalled build tree" can also be found by `find_package`.
11. **Summary messages**: a top-level build prints the version and the current values of the four options.

The core of the version and options section:

```cmake
set(VSTG_TOOLCHAINS_VERSION_STRING "Release 26.12.100")

string(REGEX MATCH "[0-9]+\\.[0-9]+(\\.[0-9]+)?" VSTG_TOOLCHAINS_VERSION_NUMERIC
        "${VSTG_TOOLCHAINS_VERSION_STRING}")
if (NOT VSTG_TOOLCHAINS_VERSION_NUMERIC)
    message(FATAL_ERROR "VSTG_TOOLCHAINS_VERSION_STRING contains no numeric x.y.z version: ...")
endif ()

project(vstg_toolchains
        VERSION ${VSTG_TOOLCHAINS_VERSION_NUMERIC}
        DESCRIPTION "Reusable C++17 build toolchains …"
        LANGUAGES CXX)
```

The four key lines of install and export:

```cmake
install(EXPORT vstg_toolchainsTargets
        NAMESPACE vstg::
        FILE vstg_toolchainsTargets.cmake
        DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/vstg_toolchains")

configure_package_config_file(
        "${CMAKE_CURRENT_SOURCE_DIR}/cmake/vstg_toolchainsConfig.cmake.in"
        "${PROJECT_BINARY_DIR}/vstg_toolchainsConfig.cmake"
        INSTALL_DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/vstg_toolchains")
```

**What the four options actually mean** (the same as the README table):

| Option | Default | Effect |
|---|---|---|
| `VSTG_TOOLCHAINS_BUILD_CLI` | `ON` at top level | Build the `vstg` command-line program |
| `VSTG_TOOLCHAINS_BUILD_TESTS` | `ON` at top level | Build and register the test suite |
| `VSTG_TOOLCHAINS_INSTALL` | `ON` | Generate install rules and the CMake package files |
| `VSTG_TOOLCHAINS_WARNINGS_AS_ERRORS` | `OFF` | Turn warnings into errors (`-Werror` / `/WX`) |

When embedded with `add_subdirectory()`, the file forces the CLI and tests off (the Designer explicitly overrides them with `set(... FORCE)`): `VSTG_TOOLCHAINS_BUILD_TESTS OFF`, while the CLI is controlled by another subproject option, `VSTG_TOOLCHAINS_SUBPROJECT_CLI`, which also defaults to `OFF`. So a Designer build only gets the library, and neither the toolchain tests nor the CLI slow down the main build.

**Build artifacts and targets at a glance**:

| CMake target | Type | Description |
|---|---|---|
| `vstg_toolchains` | Static library (shared when `BUILD_SHARED_LIBS=ON`) | All toolchain implementation |
| `vstg::toolchains` | Alias target | The stable name used for linking; still this name after export |
| `vstg` | Executable | The command-line program, controlled by `VSTG_TOOLCHAINS_BUILD_CLI` |
| `vstg_test_support` | Static library | The test framework (`test_harness.cpp`), see `tests/CMakeLists.txt` |
| `vstg_test_<name>` | 8 executables | One per test source file |
| `vstg_toolchainsTargets` | Export set | Loaded by `find_package` after installation |

**How it connects**: `configure_file()` consumes `cmake/version.hpp.in`; `add_subdirectory(tests)` pulls in `tests/CMakeLists.txt`; `configure_package_config_file()` consumes `cmake/vstg_toolchainsConfig.cmake.in`; the install rules install `LICENSE` and `README.md`. The repository root's `CMakeLists.txt` embeds it into the Designer build with `add_subdirectory(toolchain EXCLUDE_FROM_ALL)`.

**Beginner note**: the biggest obstacle to reading CMake is "which scope is this variable in?". Watch three details: `PROJECT_IS_TOP_LEVEL` distinguishes "built standalone" from "embedded"; `PARENT_SCOPE` is the only way for a subdirectory to pass a variable to its parent; and `BUILD_INTERFACE` versus `INSTALL_INTERFACE` are two different include paths for the same target "while building" and "after installation".

#### `cmake/version.hpp.in` — one source of truth for the version (23 lines)

**What problem it solves**: C++ code wants to read the version number, but the version lives in `CMakeLists.txt` and is not available to the compiler. The standard CMake answer is template plus configuration: write a header template with `@placeholders@`, let `configure_file()` replace them with CMake variables, and generate the result into the header search path. Changing the version then means editing one line in `CMakeLists.txt`, and the program, the package configuration and the installed tree all follow.

**Key pieces**: the file exposes the version in two ways at once — macros (for the preprocessor) and `inline constexpr` constants (for ordinary C++ code):

```cpp
#define VSTG_TOOLCHAINS_VERSION_MAJOR @VSTG_TOOLCHAINS_VERSION_MAJOR@
#define VSTG_TOOLCHAINS_VERSION_MINOR @VSTG_TOOLCHAINS_VERSION_MINOR@
#define VSTG_TOOLCHAINS_VERSION_PATCH @VSTG_TOOLCHAINS_VERSION_PATCH@
#define VSTG_TOOLCHAINS_VERSION "@VSTG_TOOLCHAINS_VERSION@"
#define VSTG_TOOLCHAINS_VERSION_STRING "@VSTG_TOOLCHAINS_VERSION_STRING@"

namespace vstg::toolchains {
inline constexpr int versionMajor = @VSTG_TOOLCHAINS_VERSION_MAJOR@;
inline constexpr int versionMinor = @VSTG_TOOLCHAINS_VERSION_MINOR@;
inline constexpr int versionPatch = @VSTG_TOOLCHAINS_VERSION_PATCH@;
inline constexpr const char* versionString = "@VSTG_TOOLCHAINS_VERSION_STRING@";
}
```

The macro `@VSTG_TOOLCHAINS_VERSION@` comes from `PROJECT_VERSION` (that is, `26.12.100`), while the string keeps the original `Release 26.12.100`; `versionString` is exactly what `vstg version` prints in `src/main.cpp`. The header has an `#ifndef` guard and notes "Generated by CMake, do not edit".

**How it connects**: generated by `configure_file()` in the top-level `CMakeLists.txt`, installed with the other headers into `<prefix>/include/vstg/toolchains/version.hpp`; `src/main.cpp` uses `versionString`, and version numbers are used in "about"-style output.

**Beginner note**: the `@ONLY` argument means "replace only `@VAR@`, not `${VAR}`", so a literal `${...}` that happens to appear in the template is not replaced by mistake. Also note `inline constexpr` (a C++17 inline variable): it lets a header define global constants without violating the One Definition Rule (ODR).

#### `cmake/vstg_toolchainsConfig.cmake.in` — the 5-line key to the installed package (5 lines)

**What problem it solves**: the installed library must be discoverable by other projects with `find_package(vstg_toolchains CONFIG REQUIRED)`. CMake's CONFIG mode requires that the package directory contains a `<package>Config.cmake` file responsible for loading the target definitions. This template is the raw material for that file.

**Key pieces**: the whole file is five lines, each with a clear job:

```cmake
@PACKAGE_INIT@

include("${CMAKE_CURRENT_LIST_DIR}/vstg_toolchainsTargets.cmake")

check_required_components(vstg_toolchains)
```

- `@PACKAGE_INIT@` — replaced by `configure_package_config_file()` with a standard boilerplate block that computes the install prefix, sets `PACKAGE_PREFIX_DIR`, and defines helpers such as `set_and_check()`.
- `include("${CMAKE_CURRENT_LIST_DIR}/vstg_toolchainsTargets.cmake")` — loads the target file generated by `install(EXPORT ...)`; `CMAKE_CURRENT_LIST_DIR` guarantees the sibling targets file is found no matter where the package was installed.
- `check_required_components(vstg_toolchains)` — checks that any components requested with `find_package(vstg_toolchains COMPONENTS ...)` exist; this package has no components, so the line is mostly a standard finish.

**How it connects**: processed by `configure_package_config_file()` in the top-level `CMakeLists.txt` and installed into `<prefix>/lib/cmake/vstg_toolchains/`, alongside `vstg_toolchainsTargets.cmake` (the exported targets) and `vstg_toolchainsConfigVersion.cmake` (the version compatibility check, `SameMajorVersion`: any version with the same major version is accepted). Consumers need only two lines:

```cmake
find_package(vstg_toolchains CONFIG REQUIRED)
target_link_libraries(my_tool PRIVATE vstg::toolchains)
```

**Beginner note**: `find_package` has two modes — module mode (find `FindXXX.cmake`) and config mode (find `XXXConfig.cmake`). This project supports only config mode, so call it with `CONFIG`. The `vstg::` prefix comes from `NAMESPACE vstg::` at export time plus the target's `EXPORT_NAME "toolchains"`, which is why the link name is not `vstg_toolchains`.

#### `tests/CMakeLists.txt` — turning each test into a CTest case (65 lines)

**What problem it solves**: the test source files have no `main()` of their own (`main()` lives in `test_harness.cpp`), and every test needs to know the absolute path of its fixture directory. This file automates both steps: first it builds a shared test support library, then it uses a function to create the test executables in bulk and register them with CTest.

**Key pieces**:

- `add_library(vstg_test_support STATIC test_harness.cpp)` — the test framework compiled into a static library, linked `PUBLIC` to `vstg::toolchains` and `PUBLIC` including the `tests/` directory (so tests can `#include "test_harness.hpp"` and `"test_util.hpp"`), with its own `-Wall -Wextra -Wpedantic` (or MSVC `/W4`). It is not installed; it exists only inside the build.
- `file(TO_CMAKE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/fixtures" VSTG_TEST_FIXTURES_DIR)` — normalizes the fixture path to CMake form (backslashes become forward slashes on Windows).
- `function(vstg_add_toolchains_test name)` — does five things at once: `add_executable(vstg_test_${name} test_${name}.cpp)`; links `vstg_test_support`; enables C++17 and warnings; passes the fixture path into the source with `target_compile_definitions(... "VSTG_TEST_FIXTURES_DIR=\"${VSTG_TEST_FIXTURES_DIR}\"")`; registers `add_test(NAME vstg_test_${name} COMMAND vstg_test_${name})` and sets `TIMEOUT 180` (seconds).
- Eight calls register eight tests: `crc32`, `util`, `pack`, `replay`, `validator`, `scaffold`, `shader`, `project_generator`, corresponding to the source `test_<name>.cpp`, the target `vstg_test_<name>` and the CTest name `vstg_test_<name>`.
- Engine directory discovery: `set(VSTG_TEST_ENGINE_DIR "" CACHE PATH ...)` allows a manual value; if it is empty and `../../engine/CMakeLists.txt` exists (that is the engine submodule inside the Designer repository), the absolute path is taken automatically; then `vstg_test_project_generator` is compiled with `VSTG_TEST_ENGINE_DIR="..."` so cases such as `designerApiVendorsEngine` have an engine to copy.
- CLI smoke tests: when the `vstg` target exists, registers `vstg_cli_version` (runs `vstg version`) and `vstg_cli_help_init` (runs `vstg help init`) with a 60-second timeout. These are the cheapest whole-product health checks: the executable starts and the help system is intact.

The key lines of the function:

```cmake
function(vstg_add_toolchains_test name)
    add_executable(vstg_test_${name} test_${name}.cpp)
    target_link_libraries(vstg_test_${name} PRIVATE vstg_test_support)
    target_compile_definitions(vstg_test_${name} PRIVATE
            "VSTG_TEST_FIXTURES_DIR=\"${VSTG_TEST_FIXTURES_DIR}\"")
    …
    add_test(NAME vstg_test_${name} COMMAND vstg_test_${name})
    set_tests_properties(vstg_test_${name} PROPERTIES TIMEOUT 180)
endfunction()
```

**How it works**: after the top level's `enable_testing()` plus `add_subdirectory(tests)`, each test is a separate process. Running `ctest --test-dir build --output-on-failure` executes them by name, collects exit codes (the framework returns 0/1), fails anything over 180 seconds, and prints the full output of a failing test. `ctest -R pack` runs only the tests whose names contain `pack`.

**How it connects**: it depends on the test switch and the `vstg` target from the top-level `CMakeLists.txt`; it provides the `VSTG_TEST_FIXTURES_DIR` used by `test_util.hpp`; it works together with the `VSTG_TEST_ENGINE_DIR` compile macro in `test_project_generator.cpp`. In total it defines 8 `vstg_test_*` targets (carrying 56 cases) plus 2 CLI smoke tests, 10 CTest entries.

**Beginner note**: `add_test` only records "a name plus a command line" and performs no dependency analysis; the tests are deliberately independent of each other (each creates its own data), so they can run in parallel or individually. Also note that `TIMEOUT 180` leaves room for the optional CMake build inside `project_generator`.

**Recap**:

- The version is written once in `CMakeLists.txt` (currently `Release 26.12.100`); the numeric part drives `project(VERSION)` and SOVERSION, the full string is generated into a header through `cmake/version.hpp.in`, and `vstg version` prints it.
- The top-level `CMakeLists.txt` uses `option()` to control the CLI, tests, installation and warnings-as-errors; the targets are the library `vstg_toolchains` (alias `vstg::toolchains`), the CLI `vstg`, the test support library and eight tests.
- C++17, no compiler extensions, static by default with an optional shared library; the warning policy lives in the function `vstg_toolchains_enable_warnings()`.
- Installation generates the trio `vstg_toolchainsConfig.cmake` / `ConfigVersion.cmake` / `Targets.cmake`; consumers do `find_package(vstg_toolchains CONFIG REQUIRED)` and link `vstg::toolchains`; the 5-line `Config.cmake.in` is the entry point.
- `tests/CMakeLists.txt` uses `vstg_add_toolchains_test()` to create test targets in bulk, pass the fixture path, register them with CTest and set a 180-second timeout, plus 2 CLI smoke tests.

### 6.15 Third-party libraries and repository helper files

In this chapter: the toolchain's slogan is "no dependency other than the C++17 standard library", but zero dependencies does not mean no third-party code — the one library it needs is **vendored** as source. This section explains what the bundled `nlohmann/json` is, why it is bundled and under which licence, and introduces a few repository files that are not code but still affect building and releasing.

Files covered by this section:

| File | Size | Role |
|---|---|---|
| `third_party/README.md` | 27 lines | Third-party dependency provenance, version, licence and update procedure |
| `third_party/nlohmann/json.hpp` | Single header, about 1 MB | The bundled JSON parser/writer (3.11.3) |
| `third_party/nlohmann/LICENSE.MIT` | About 1 KB | The MIT licence text of nlohmann/json itself |
| `.gitignore` | 40 lines | The toolchain repository ignore rules (build outputs, binary archives, editor files) |
| `LICENSE` | 21 lines | This repository's MIT licence |
| `README.md` | 940 lines | The repository documentation: build, CLI, format specs, diagnostic codes, tests and release process |

#### `third_party/nlohmann/json.hpp` and `third_party/README.md` — the bundled JSON library

**What problem it solves**: everything the toolchain processes is JSON (`game.json`, `project.vstg.json`, replay and pack reports), so it needs to parse, traverse and emit JSON in a stable order. The C++ standard library has no JSON support, and requiring users to install a JSON library first would defeat the goal of "clone it and it builds, even offline". So the project puts the **single-header** release of nlohmann/json into the repository and ships it with the source.

**Key pieces**:

- `third_party/nlohmann/json.hpp` — the well-known C++ JSON library nlohmann/json, currently bundled at version **3.11.3**. It is a single-header library: the whole library is one `.hpp` with no other source files and no transitive dependencies, so bundling costs almost nothing. The comments at the top of the file and the `NLOHMANN_JSON_VERSION_MAJOR/MINOR/PATCH` macros state the version. The library provides `nlohmann::json` and `nlohmann::ordered_json` (the latter preserves insertion order of keys) and supports parsing, serialization and STL-like access.
- `third_party/nlohmann/LICENSE.MIT` — the library's own MIT licence text. **MIT is a very permissive licence**: it allows use, modification and redistribution, even in closed-source commercial projects, with the only requirement being to keep the copyright and licence notice. Bundling it with the source and shipping it with this project is therefore compliant.
- `third_party/README.md` — a one-page note: only one third-party library is used, nlohmann/json; version 3.11.3; licence MIT; **why it is bundled** (the tool must build offline and must not depend on system packages; a single header has no transitive dependencies); and the four-step update procedure — download the new `json.hpp`, replace `LICENSE.MIT`, update the version in this file, rebuild and run the full test suite, then re-run `vstg validate` against the fixtures.

**How it is used**: the top-level `CMakeLists.txt` makes `third_party/` a **private include directory**:

```cmake
target_include_directories(vstg_toolchains
        ...
        PRIVATE
        "${CMAKE_CURRENT_SOURCE_DIR}/third_party"
        "${CMAKE_CURRENT_SOURCE_DIR}/src")
```

`PRIVATE` is the key: while compiling the library the code can `#include <nlohmann/json.hpp>`, but **the header never appears in the installed public headers**, and anything linking `vstg::toolchains` neither needs nor sees it. The first-party code that uses it is: `src/content_validator.cpp` (parsing content JSON), `src/project_scaffold.cpp` and `src/detail/project_generator_content.cpp` (generating JSON content), and `src/main.cpp` (the `--json` output mode and report printing). Using `ordered_json` instead of plain `json` keeps the key order of generated files stable — the determinism test in 6.12 (two runs producing identical bytes) depends on it.

**Why bundle instead of using a package manager**: `third_party/README.md` gives the reasons "offline builds" and "no system packages required". For a toolchain that is embedded in the Designer and also cloned and built directly by users, one fewer external dependency means one fewer class of "it will not build on my machine"; the price is an extra header of about 1 MB in the repository.

**Beginner note**: a header-only library is a common shape in the C++ ecosystem: no binary, no link step: all you do is `#include` it. When reading the calling code, focus on how `nlohmann::ordered_json` is used rather than on the library internals — third-party internals do not need to be read line by line.

#### Repository helper files — `.gitignore`, `LICENSE` and `README.md`

These files are not code, but they decide "what gets committed", "under which licence the code is released" and "how users get started".

- **`.gitignore` (40 lines)** — grouped by category: build directories (`build/`, `build-*/`, `cmake-build-*/`, `out/`, `bin/`, `lib/`, `install/`); CMake/IDE output (`CMakeCache.txt`, `CMakeFiles/`, `CTestTestfile.cmake`, `Testing/`, `compile_commands.json`, `.cache/`, `.clangd/`, `.idea/`, `.vscode/`); **binary artifacts** (`*.vstgpack`, `*.vstgreplay`, `*.vstgreplay.json`, `*.spv`, `*.spv.hpp`, the generated shader embed headers `*_spv.hpp` and `triangle_vert.hpp`); the shader compiler cache (`vstg-shader-*/`, `vstg-process-*.log`, `*.tmp`); and OS junk (`.DS_Store`, `Thumbs.db`). The intent is clear: **source and docs are committed, build outputs and binary archives never are** — which also explains why the tests must write to temporary directories (as stressed in 6.12 and 6.13).
- **`LICENSE` (21 lines)** — this repository uses the MIT licence. Note that the file is still the MIT template: the copyright line reads `Copyright (c) [year] [fullname]`, so the year and author are still placeholders. This does not change the MIT terms themselves, but a formal release should replace the placeholders with the real year and copyright holder. The top-level `CMakeLists.txt` install rule installs `LICENSE` and `README.md` together into the documentation directory (`CMAKE_INSTALL_DOCDIR`), so they ship with the installed package.
- **`README.md` (940 lines)** — the repository's only complete document: project overview, features, requirements, build and test commands, the build option table, cross-platform notes, install and `find_package` usage, library usage examples, the project generator and layout presets, the reference for the ten CLI commands, exit codes, the content schema, format implementation notes for `.vstgpack`/`.vstgreplay`, validation rules with a **table of all diagnostic codes**, the test coverage table, the repository layout, and maintenance and release guidance. It was one of the main sources of fact for this guide; the source comments stay consistent with it.

One fact about the build environment is worth explaining: inside the Designer repository the toolchain directory is a **git submodule**. `toolchain/.git` is not a directory but a 34-byte text file containing `gitdir: ../.git/modules/toolchain`, pointing at the real git directory under the parent repository's `.git/modules/`; the parent `.gitmodules` records the submodule path and upstream address and declares branch `main`. That is why the Designer's top-level build can embed the toolchain with `add_subdirectory(toolchain)` as if it were an ordinary subdirectory, while the toolchain keeps the identity of an independent repository.

**How it connects**: `.gitignore` and the temporary-directory strategy in 6.12 corroborate each other; `LICENSE` is referenced by the install rule in the top-level `CMakeLists.txt`; `README.md` and `third_party/README.md` form a documentation chain (the first for users, the second for maintainers). `nlohmann/json` is used by the validator, the scaffold, the generator and the CLI, but never appears in a public header.

**Beginner note**: when opening an open-source project, read `.gitignore` first to see what is generated, `LICENSE` first to see whether and how you may use it, and `third_party/README.md` first to see where the dependencies come from and how they are upgraded. Together these three files take under ten minutes to read and save a lot of downstream trouble.

**Recap**:

- The toolchain's only third-party dependency is the bundled nlohmann/json 3.11.3: single header, MIT licence, no transitive dependencies, shipped with the source to support offline builds.
- It is used only by first-party implementation code (validation, generation, CLI JSON output) and is a `PRIVATE` include directory in CMake, so it never enters the installed public headers.
- `third_party/README.md` records the version, provenance, licence and update steps; upgrading must consider key order (`ordered_json`) for deterministic output.
- `.gitignore` keeps build outputs, binary archives, compiled SPIR-V and generated headers out of the repository; `LICENSE` is MIT (copyright placeholders not yet filled); `README.md` is the authoritative document of the repository.
- `toolchain/.git` is the gitlink file of a submodule: the toolchain is both an independent repository and a submodule of the Designer, which is exactly why it can be embedded with `add_subdirectory()`.

### 6.16 Chapter 6 recap

In this chapter: chapter 6 has walked through the toolchain from the "explain the code" angle. This section introduces no new files; it turns the knowledge from 6.1 to 6.15 into one map, highlights what matters and suggests what to read next, as a checkpoint before chapter 7 (end-to-end flows).

**Knowledge map of this chapter**:

| Section | Topic | Key takeaway |
|---|---|---|
| 6.1 | The 13 public headers in `include/vstg/toolchains` | The library's public contract: errors, diagnostics, utilities, formats, validation, generator; the `VSTG_TOOLCHAINS_API` export macro |
| 6.2 | `src/main.cpp` | CLI skeleton: help text, hand-written option parser, command dispatch table, `--json` output, exit-code mapping |
| 6.3 | `src/content_validator.cpp` | Validation architecture and diagnostic codes: schema checks plus cross-file checks, v2 documents and layout rules |
| 6.4 | `src/diagnostics.cpp`, `src/error.cpp` | The diagnostic model (Info/Warning/Error) and the error taxonomy (ErrorKind → exit codes) |
| 6.5 | `crc32/file_util/path_util/string_util/bytes/process` | Shared utilities: checksums, atomic I/O, path safety, UTF-8/slug, subprocesses |
| 6.6 | `src/pack_file.cpp` | `.vstgpack` v1: header/index/payload, deterministic ordering, verification and unpacking |
| 6.7 | `src/replay_file.cpp` | `.vstgreplay` v1: 160-byte header plus 8-byte input records, statistics and semantic verification |
| 6.8 | `src/shader_compiler.cpp` | Discovering and invoking glslc/glslangValidator, SPIR-V header embedding |
| 6.9 | `src/project_generator.cpp` | Generator orchestration: spec validation, two entry points, vendoring, layout presets |
| 6.10 | `src/detail/project_generator_*` | The four builders: content JSON, generated C++ source, CMake/scripts, procedural art and audio |
| 6.11 | `src/project_scaffold.cpp` | The legacy minimal scaffold: an 8-file v1 content tree |
| 6.12 | `tests/*.cpp`, `tests/*.hpp` | The miniature framework, 56 cases, 8 test executables organized by subsystem |
| 6.13 | `tests/fixtures/**` | Five kinds of fixtures: success, single-file errors, cross-file errors, warnings, shaders |
| 6.14 | `CMakeLists.txt`, `tests/CMakeLists.txt`, `cmake/*.in` | Build, installation, export and the CMake package configuration |
| 6.15 | `third_party/`, `.gitignore`, `LICENSE`, `README.md` | The only third-party dependency, nlohmann/json, and repository helper files |

**Eight things worth remembering**:

1. **There are two kinds of errors**: content problems return a `DiagnosticReport`/`ValidationReport` (run to completion, report every issue), while operation failures throw `Error` (carrying an `ErrorKind` that the CLI maps to an exit code). The tests assert both kinds separately.
2. **Binary formats are verified twice**: both pack and replay first check the structure (magic, version, sizes, offsets) and then the content (CRC, reserved fields, enumerated values); the tests build bytes by hand to create broken structures, which is the most effective way to test a format.
3. **Determinism is a first-class requirement**: sorted pack entries, `ordered_json` and byte-identical generator output all exist so that archives are reproducible and builds are cacheable.
4. **The security boundary lives in paths**: `isSafeRelativePath()`/`safeJoin()` reject traversal, absolute paths, Windows reserved names and invalid UTF-8, and unpacking re-validates every path so malicious archives cannot escape.
5. **A generated project is "a world that builds"**: the starter template produces more than 50 files, and after strict validation the content can still be packed; the integration test really invokes CMake and runs `--smoke 900`, but is skipped by default to protect ordinary developer machines.
6. **Tests do not depend on external tools**: the shader test prints a reason and skips when no compiler exists; the project-generator test skips vendoring and the integration build when no engine directory exists. On any machine `ctest` can run to completion.
7. **The version is maintained in one place**: `VSTG_TOOLCHAINS_VERSION_STRING` in `CMakeLists.txt` → `project(VERSION)` → `version.hpp` → `vstg version`, and the installed package uses the same source.
8. **The library boundary is clear**: the public headers depend only on the C++17 standard library; nlohmann/json is a `PRIVATE` dependency; the exported target is `vstg::toolchains`, and after installation `find_package(vstg_toolchains CONFIG REQUIRED)` is enough.

**What to read next**: if you are reading in order, chapter 6 is finished — chapter 7 follows six threads ("new project from the Designer", `vstg init` from the command line, "validate → build → pack", replay inspection, shader embedding, and how a generated project builds itself) and strings the modules from this chapter into complete flows. If you are about to change code yourself, try the exercise in 8.3 first: add a new rule to the validator (it touches `content_validator.cpp`, adds an `invalid/` fixture and an assertion in `test_validator.cpp`), which connects the validator, the fixtures and the test framework from this chapter in one path.

**Recap**:

- Chapter 6 has 16 sections covering the toolchain's 13 public headers, all `src/` implementations, the tests and fixtures, the build system and the third-party dependency.
- After reading you should be able to answer: where the validator's diagnostic codes come from, how `.vstgpack`/`.vstgreplay` are laid out, what the project generator produces, how the tests run, and how the library is installed for others.
- The engineering patterns worth reusing: separating diagnostic reports from exceptions, deterministic output, path safety, environment-dependent tests that can skip, and a single source for the version.
- The next chapter walks through end-to-end flows; after that come the learning path (chapter 8), the FAQ (chapter 9) and the glossary (chapter 10).


## 7. End-to-end flows

In this chapter: Chapter 6 explains the code file by file; this chapter strings the files together around "one thing the user wants to do". The seven flows cover everything the toolchain can do: creating a project in the Designer, generating one from the CLI, validate → build → pack, replays, shaders, the self-build of a generated project, and stringing the commands together in CI. When you finish, you should be able to say exactly who calls whom, what the artefact is and what happens on failure in each flow.

### 7.1 Flow one: "File → New Project" in the Designer

This is where most creators first meet the toolchain, and it is the clearest demonstration of "the library is embedded". Project creation and validation start no subprocesses; everything happens inside the Designer process. Building is a different matter (see step 7).

1. **Collect input.** The "New Project" dialog asks for the project name, parent directory, template (starter / empty), logical resolution and whether to copy the engine into the project. After the dialog returns, `newProject()` in `designer/app/DesignerApplication.cpp` reads these values into `ProjectCreationOptions` and hands them to `Project::create()`.
2. **Translate into the toolchain's options struct.** `designer/framework/project/Project.cpp` builds a `vstg::toolchains::ProjectGenerationOptions`: `directory`, `name`, `templateName`, `engineSourceDir`, `vendorEngine`, `locales`, `logicalWidth`, `logicalHeight`, with `overwrite` fixed to false (a new project never overwrites an existing directory).
3. **Call the non-throwing entry point.** `Project::create()` calls `vstg::toolchains::generateProject(options)` and receives a `ProjectGenerationResult`. The contract of this entry point is "never throw": filesystem errors and spec validation failures both become `result.ok == false` plus a `result.error` message, and the UI shows it in a dialog.
4. **Generate the project.** Inside, the generator does exactly what the CLI does: validate the spec, determine the project identity (UUID, game id, executable name), write the manifest and content, write sources and build files, write assets, optionally copy the engine, and return the list of written files.
5. **Open the project.** On success, `Project::open(directory)` reads `<project>/project.vstg.json` and parses it into `vstg::data::ProjectManifest` through the engine's data layer. If the manifest is missing, the UI says clearly "this is not a VulkanSTG project".
6. **Later validation is another entry point.** When the user clicks "Validate", `ValidationService::validateProject()` builds `ContentValidationOptions` (`strictWarnings = false`, `checkTextureReferences = true`, `checkOrphanFiles = false`) and runs `ContentValidator` in-process, then converts the toolchain's `Diagnostic` values (severity, code, file, message) into the UI's own issue list.
7. **The Designer drives the build itself.** The build button goes through `BuildRunner`, which uses Qt's `QProcess` to call the system `cmake` — not the `vstg` CLI. The toolchain's job ends at "generate a project that can be built".

```text
user input ──> NewProjectDialog ──> Project::create()
                                        │ ProjectGenerationOptions
                                        ▼
                               generateProject() (library, in-process, no throw)
                                        │ project directory + file list
                                        ▼
                               Project::open() ──> read project.vstg.json
                                        │
             ┌──────────────────────────┴──────────────────────────┐
             ▼                                                     ▼
    ValidationService::validateProject()                    BuildRunner (cmake)
    ContentValidator → Diagnostic → UI issue list           QProcess builds the game
```

One lesson from this flow: **the Designer does not call the toolchain through the command line**. It links the same library, so the validation rules, diagnostic codes and generation results seen in the editor come from the same code that the CLI runs.

### 7.2 Flow two: generating a project from the CLI with `vstg init`

The same generator, driven from the command line, is the "visible" version and a good way to understand the generated tree.

```sh
vstg init my_game --name "My Game" --engine ../VulkanSTG_Engine
```

1. `main()` dispatches `init` to `commandInit()`; the parser requires exactly one positional argument (the target directory) and the mandatory `--name`, and also understands `--engine`, `--vendor` / `--no-vendor`, `--template`, `--layout` and so on.
2. If there is no `--engine` but the `VSTG_ENGINE_DIR` environment variable is set, that path is used as the engine; when an engine path exists and `--no-vendor` was not given, vendoring is on by default.
3. The options are filled into `ProjectGenerationOptions` and the same `generateProject()` is called; a failure result is turned into `ErrorKind::Usage` (exit code 2).
4. On success it prints "created N file(s)", the file list and a next-steps hint; with `--json` it prints a machine-readable summary (`ok`, `directory`, `fileCount`, `files`).
5. The generated project directory looks roughly like this:

```text
my_game/
├── project.vstg.json          project manifest: the Designer's entry point
├── Content/                   content (schema-v2 JSON + textures + audio)
│   ├── game.json              game manifest (references entry screens, story, stage, config)
│   ├── config/default.json    key bindings, BGM rules, resolution, screen layout
│   ├── stages/ characters/ backgrounds/ danmaku/ dialogue/ …
│   └── textures/ audio/       binary assets
├── Source/                    C++17 game sources (main.cpp, GameApp.*, GameInfo.hpp, ...)
├── CMakeLists.txt             engine discovery + game executable target
├── CMakePresets.json          debug / release presets
├── cmake/ProjectDefaults.cmake  recorded engine path from generation time
├── scripts/build.sh|build.bat    self-build entry points (fail loudly)
├── scripts/run.sh|run.bat        build then run
├── README.md  .gitignore
└── vendor/VulkanSTG_Engine/   optional engine copy (present when vendorEngine = true)
```

6. The generator's two entry points return slightly different information: the non-throwing one returns only `ok`/`error`/`createdFiles`, which suits a UI; `ProjectGenerator::generate()` returns a `ProjectOutput` with `projectId`, `gameId`, `executableName`, `contentRoot`, `sourceRoot`, `vendoredEnginePath` and a sorted file list, which suits the CLI and tests.

The natural next steps after generating from the CLI are validation and a build:

```sh
vstg validate my_game --strict
cd my_game && ./scripts/build.sh && ./scripts/run.sh
```

### 7.3 Flow three: validate → build → pack

This is the main line from "content being edited" to "content ready to ship".

**Step one: validate.** There are two entry points with the same results:

- in the editor: `ValidationService` calls `ContentValidator` in-process, so one click shows the issue list;
- on the command line: `vstg validate <project dir|content dir|single JSON>`, which suits CI and batch checks.

Validation does three kinds of work: per-document schema checks (fields, types, ranges, enums, colour/vector/rect shapes), consistency inside a category (duplicate ids, file name versus id mismatches, event ordering, a missing clear event), and cross-file references (whether the screens/story/stage/config/characters referenced by `game.json` exist, whether the background/audio/dialogue/danmaku/spell-card references of a stage exist, whether a screen's `nextScreen` and action targets exist, whether a story's scenes/endings/screens exist, and whether authoring references such as `shapeId`/`motionId`/`fontId` resolve). `--strict` also fails on warnings, which are "suspicious but possibly intentional".

**Step two: build.** Note that the toolchain **does not build the game**; it only generates the project. Building happens inside the generated project directory:

```sh
cd my_game
./scripts/build.sh            # internally runs CMake/Ninja, output in Builds/debug/bin/
# or manually:
cmake -S . -B Builds/debug -G Ninja -DCMAKE_BUILD_TYPE=Debug \
      -DVSTG_ENGINE_DIR=/path/to/VulkanSTG_Engine
cmake --build Builds/debug
```

During the build the toolchain is no longer involved; failures come from CMake, the compiler and the engine. This also means validation passing does not imply the build passes — validation only guarantees the content follows the schema and reference rules, while C++ errors are found by the compiler.

**Step three: pack.** Content distribution uses `.vstgpack`:

```sh
vstg pack my_game/Content -o build/content.vstgpack --exclude "*.md"
vstg verify build/content.vstgpack
vstg unpack build/content.vstgpack -o build/unpacked
```

`pack` is deterministic (sorting, alignment, zeroed padding, no timestamps), so the same content directory produces a byte-identical archive on any machine; the hash can be used to check a release. `verify` checks magic, version, index bounds, path safety, duplicate paths and every CRC. `unpack` re-validates paths before writing anything, so a malicious archive cannot write outside the target directory. In the Designer UI, packaging is currently only a hint entry point; the actual packing is done with the `vstg` command line (see the note in `docs/OPERATION_MANUAL.md`).

### 7.4 Flow four: inspecting, verifying and creating replays

A replay records "which buttons the player pressed on each frame" in the `.vstgreplay` v1 format: a 160-byte fixed header followed by 8-byte input records. The toolchain does not simulate gameplay; it does three things:

- **`inspect`: decode and display.** It prints the version, header size, flags, creation time, PCG32 seed, tickRate, frame count, duration, difficulty, stage index, game/stage/character ids, initial score, whether the payload CRC matches, and how many frames each button was held. Even when the file is semantically invalid, as long as the header is structurally readable, `inspect` shows the content and then reports the errors — very useful when a player sends in a broken replay.
- **`verify`: pure validation.** It checks magic, version, headerSize, tickRate validity, whether `frameCount * 8 + 160` equals the file size, whether reserved header bytes are zero, whether each record's reserved bits are zero, whether the flags use only known bits, whether ids are valid UTF-8, NUL-padded and within length, and whether the payload CRC is correct. Returns 0 when valid, 1 otherwise.
- **`create-fixture`: create a deterministic synthetic replay.** Given a frame count, seed, tickRate, difficulty, scenario (`idle` no input / `mixed` deterministic button input / `cleared` also sets the cleared flag) and content ids, it produces a valid replay. Tests and tool development do not need to commit binary replay files; the command generates them on the spot.

```sh
vstg replay inspect run.vstgreplay
vstg replay verify run.vstgreplay --json
vstg replay create-fixture -o build/demo.vstgreplay --frames 900 --scenario cleared
```

The relationship with the engine: `engine/src/replay/Replay.cpp` implements the same 160-byte layout and performs actual recording and playback, while the toolchain's `ReplayFile` inspects, reports and creates test data. Both sides must stay in sync, which is why the maintenance guide insists that format changes start with tests and that v1 layouts are never changed silently.

### 7.5 Flow five: shader compilation and embedding

A game that draws anything needs shaders. Vulkan consumes SPIR-V bytecode while authors write GLSL text, so an intermediate step is required: "compile + embed". The toolchain provides `vstg shader` for it:

1. **Find a compiler.** The order is: the `VSTG_SHADER_COMPILER` environment variable (a direct executable path) → `glslc` on `PATH` → `glslangValidator` on `PATH` → the same names under `$VULKAN_SDK/bin`. If nothing is found it throws `ErrorKind::ExternalTool`, the CLI exits with 4 and prints what to install and where to put it.
2. **Determine the stage.** By extension: `.vert` vertex, `.frag` fragment, `.comp` compute; any other extension is a usage error.
3. **Compile.** The subprocess is started with an explicit argument vector (`fork`/`execvp` on POSIX, `CreateProcess` on Windows) and its merged output is captured. A compiler failure throws `ErrorKind::Process`, exit code 5, with the compiler's own output in the message.
4. **Sanity-check.** The SPIR-V is read back and checked for magic `0x07230203` and a length of at least 20 that is a multiple of 4; anything else is treated as a compilation failure.
5. **Write output.** On request it writes the `.spv` file and/or a C++ embed header (`inline constexpr unsigned char <name>[]` plus `<name>Size` inside the `vstg::embedded::shaders` namespace), so a game can compile the SPIR-V into its executable and read no file at run time.

```sh
vstg shader shaders/triangle.vert \
    -o build/triangle.vert.spv \
    --embed-header build/triangle_vert.hpp --name triangle_vert
```

The engine repository also has its own shader embedding flow (`engine/tools/embed_shaders.py`, which generates the committed C++ arrays so engine builds do not need glslc); `vstg shader` is a general C++ implementation of the same need, aimed at tools, CI and custom projects.

### 7.6 Flow six: how a generated project builds itself

This is the final acceptance test for project generation: hand the generated directory to a machine that only has a compiler, CMake and the engine sources, and it should build and run on its own.

1. **Enter the project directory and run the script.** `scripts/build.sh` (or `build.bat` on Windows) first checks that `cmake` exists; with Ninja it uses `cmake --preset debug|release`, otherwise it falls back to the default generator with an explicit build directory and `CMAKE_BUILD_TYPE`. Finally it checks that the executable was really produced and fails if not — it "fails loudly" instead of hiding problems.
2. **CMake finds the engine.** The generated `CMakeLists.txt` looks for the engine source tree in four steps: `-DVSTG_ENGINE_DIR=<path>` (preferred) → the `VSTG_ENGINE_DIR` environment variable → the path recorded in `cmake/ProjectDefaults.cmake` → `<project>/vendor/VulkanSTG_Engine`. If none works it raises `FATAL_ERROR` and lists all four solutions.
3. **Add the engine as a subdirectory.** Before `add_subdirectory(<engine>)`, the project switches off the engine's test suite, examples and install rules by default (through the `VSTG_BUILD_TESTS`, `VSTG_BUILD_EXAMPLES` and `VSTG_INSTALL` cache variables) — a game build should not build the engine test suite and demo along with it.
4. **Build the game target.** The generated executable target (for example `starter_project`) compiles `Source/main.cpp` and `Source/GameApp.cpp`, links the engine target `vstg_engine`, passes the content directory and project manifest path as compile definitions, and writes its output to `Builds/<preset>/bin/`.
5. **Resolve the content root at run time.** The generated game's `main()` looks for `Content/` in order: the `--content` argument → the `VSTG_CONTENT_DIR` environment variable → the content directory compiled in → `Content` next to the executable → `Content` in the current directory. Once found it pre-loads the content database only to read `GameConfig.layout` and size the window/canvas, then starts `vstg::Application`.
6. **Run unattended.** With `--smoke <ticks>` the game runs a fixed number of logic frames and exits cleanly, with no keyboard input and nobody watching the window — which makes CI and screenshot automation possible. Note that this step still needs a graphical session able to create a Vulkan window, which is why the end-to-end "build + run a generated project" test is opt-in.
7. **The toolchain leaves the stage here.** Building, linking, running and replay recording are done by CMake, the engine and the generated code. The toolchain's product is "a correct source tree", not a runtime dependency.

### 7.7 Flow seven: stringing the toolchain together in a CI script

The toolchain is designed to be called from scripts: stable exit codes, stable `--json` output, no network, no GUI. A typical continuous-integration (CI) script strings together the automatable parts of the previous six flows:

```sh
#!/usr/bin/env bash
set -euo pipefail
# assumes the script runs at the Designer repository root; BUILD / WORK / ENGINE come from CI

# 1. build the toolchain and run its tests (fails immediately on error)
cmake -S toolchain -B "$BUILD" -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build "$BUILD"
ctest --test-dir "$BUILD" --output-on-failure

# 2. generate a project and validate its content strictly
"$BUILD/vstg" init "$WORK/game" --name "CI Game" --no-vendor --engine "$ENGINE"
"$BUILD/vstg" validate "$WORK/game" --strict --json > "$WORK/validation.json"

# 3. pack, verify, and create a replay for the toolchain's own checks
"$BUILD/vstg" pack "$WORK/game/Content" -o "$WORK/content.vstgpack"
"$BUILD/vstg" verify "$WORK/content.vstgpack" --json > "$WORK/pack-report.json"
"$BUILD/vstg" replay create-fixture -o "$WORK/smoke.vstgreplay" --frames 600
"$BUILD/vstg" replay verify "$WORK/smoke.vstgreplay"
```

The script works because of a few design contracts: `set -e` relies on the exit-code contract (validation failure is 1, usage error is 2, I/O is 3, external tools are 4/5); `--json` leaves reports for later steps to parse; and no command touches the network or needs a window. A CI pipeline usually does two more things: actually build the generated project once (which needs the engine sources and a C++ compiler), and run `vstg shader` on a machine with the Vulkan SDK (without a compiler the command returns 4, which can be used to skip the step).

### 7.8 The life of content: one overview

```text
  author edits in the Designer
        │  save
        ▼
  Content/*.json + textures/ audio/  ──►  vstg validate (schema + cross references)
        │                                        │ passes
        │                                        ▼
        │                              vstg pack → content.vstgpack
        │                                        │ vstg verify
        ▼                                        ▼
  project generated by vstg init  ──►  scripts/build.sh  distribution/archive
        │  CMake + engine                              (after unpack: still a Content/ dir)
        ▼
  game executable  ──►  run (the engine plays/records .vstgreplay)
        │                                   │
        │                                   ▼
        │                          vstg replay inspect / verify
        ▼
  shaders: GLSL ── vstg shader ──► SPIR-V / embed header ──► compiled into the game
```

**Recap**

- Creating a project in the Designer means calling `generateProject()` in-process; `vstg init` on the CLI is the visible version of the same generator.
- Validation has two entry points (inside the editor, on the command line) sharing the same rules and diagnostic codes; building and packing are the upstream and downstream parts of the release line.
- The replay module only inspects, verifies and creates test data; actual playback belongs to the engine, and both share the same v1 layout.
- The shader flow = discover an external compiler → compile in a subprocess → sanity-check the SPIR-V → write `.spv`/embed header.
- A generated project's self-build chain is "script → CMake → engine → game"; the toolchain is only responsible for writing every file that chain needs correctly.
- In CI the chain "build the toolchain → run tests → generate → validate → pack/verify → check replays" works directly; everything communicates through exit codes and `--json` reports.

## 8. Study path and hands-on exercises

In this chapter: reading code and writing code are different skills. This chapter gives a week-by-week path plus a set of exercises you can start immediately, each with a clear expected result. Most of them need only the toolchain repository — no full Designer or engine.

### 8.1 A four-week study path

| Week | Goal | Suggested reading | Exercises |
|---|---|---|---|
| Week 1 | Build it, run the tests, use the CLI | Chapter 2, Chapter 4, section 3.2 | 1, 2, 3 |
| Week 2 | Understand one complete subsystem (pack or replay) | The matching Chapter 6 sections, section 3.4 | 5, 6, 7 |
| Week 3 | Understand validation and the diagnostic model | Section 5.4, the Chapter 6 validation sections | 4, 10 |
| Week 4 | Understand the generator and self-build | The Chapter 6 generator sections, sections 7.2 and 7.6 | 3, 8, 9, 11 |

You do not need to read everything each week: week 1 is about getting it running, week 2 about reading one business line through, and weeks 3–4 about the larger files.

### 8.2 Suggested reading order

If you prefer reading by file, use this order (matching the Chapter 6 numbering):

1. `crc32.hpp` / `crc32.cpp` (the shortest; understand the style of a binary tool);
2. `diagnostics.hpp` / `diagnostics.cpp` (understand "report-style" results);
3. `pack_file.hpp` / `pack_file.cpp` (the first complete "format + codec + verification" business line);
4. `replay_file.hpp` / `replay_file.cpp` (a second format with a different layout);
5. `shader_compiler.hpp` / `shader_compiler.cpp` + `detail/process.cpp` (understand external processes);
6. `content_validator.hpp` / `content_validator.cpp` (the largest file; read it block by block per document type);
7. `project_generator.hpp` / `project_generator.cpp` + `detail/project_generator_*.cpp` (the generator);
8. `main.cpp` last, to connect the library and the CLI.

### 8.3 Hands-on exercises

**Exercise 1: build and run the tests.** Build as described in section 2.2 and run `ctest --test-dir <build-dir> --output-on-failure`. Confirm that all 10 tests pass (without a shader compiler, `vstg_test_shader` skips rather than fails).

**Exercise 2: generate and validate a project.** Run `vstg init /tmp/my_game --name "My Game"` and look at the output, then run `vstg validate /tmp/my_game --strict`. Expected: validation passes and prints `summary: valid (...)`. Then count the generated files with `find /tmp/my_game -type f | wc -l`.

**Exercise 3: compare the two templates.** Generate two projects, one with `--template starter` and one with `--template empty`, and compare the directories and document counts under `Content/`, whether `Source/` is the same, and the differences in `README.md`. Think about why the empty template still generates `game.json`, `config/default.json`, the boot screens and a font.

**Exercise 4: create an error and read the diagnostic.** Copy `tests/fixtures/invalid/bad_color.json` into a project's `Content/` directory and run `vstg validate` again. Expected: a diagnostic such as `error [schema.invalidColor] ...` and exit code 1. Then use `--json` and look at the `code`, `file` and `pointer` fields of the `issues` array.

**Exercise 5: pack round-trip.** Pack the same content directory twice, renaming the output in between, and compare the two archives with `cmp` (expected: identical, because packing is deterministic). Then `vstg unpack` into a fresh directory and compare the directories with `diff -r`.

**Exercise 6: break an archive.** Copy a `.vstgpack`, change one byte in the middle with a hex editor or a small script, and run `vstg verify`. Expected: exit code 1 and a CRC-related error in the report. Then think: what happens if you change only the padding bytes at the end of the file?

**Exercise 7: replay triple.** Use `vstg replay create-fixture` to generate three replays with `--scenario idle`, `mixed` and `cleared`; compare the button statistics with `vstg replay inspect`; and use `vstg replay verify --json` to inspect the flags and CRC fields.

**Exercise 8: shaders.** If your machine has `glslc`, compile `tests/fixtures/shaders/triangle.vert` and generate the embed header, then open the header and confirm the shape of the `inline constexpr unsigned char` array. If there is no compiler, run the command and observe exit code 4 and the hint text — that also counts as completing the exercise.

**Exercise 9: use the toolchain as a library.** Create a minimal CMake project, call `find_package(vstg_toolchains CONFIG REQUIRED)`, link `vstg::toolchains`, and write a `main.cpp` that calls `crc32()` and one `PackFile`-related function. This exercise shows the benefit of "public headers have no third-party dependencies".

**Exercise 10: trace a diagnostic code back to its rule.** Pick a diagnostic code (for example `content.missingTexture` or `schema.inconsistentAim`), search for that string in `src/content_validator.cpp`, find the check that produces it, and write a minimal JSON document that triggers it. Expected: the code in the diagnostic you produce matches the string in the source exactly.

**Exercise 11 (advanced): change the generator's output.** Find the code that generates the README or scripts in `src/detail/project_generator_build.cpp`, change one sentence of the template, rebuild the toolchain and run `vstg init` again; confirm the change appears in the generated project. This is the fastest way to understand that "template code is still code".

**Exercise 12 (advanced): add a validation rule.** Following the maintenance guide in the repository README: add a check in `content_validator.cpp`, add one positive and one negative fixture under `tests/fixtures/`, and assert the exact diagnostic code in `tests/test_validator.cpp`. Run the tests afterwards to confirm the new rule is covered.

### 8.4 Self-check list

After finishing this guide, try to answer the following eight questions without looking anything up; six or more means you have grasped the backbone of the toolchain:

- Which two targets does the toolchain build, and who uses each one?
- Why does the Designer call the library in-process instead of calling the CLI?
- When do you use `DiagnosticReport` and when do you use `Error`?
- How many bytes is the `.vstgpack` fixed header, and which fields does it contain?
- How large is one `.vstgreplay` input record, and which bytes does the payload CRC cover?
- Which checks does `vstg validate` perform for each of its three input kinds?
- What are the four paths a generated project uses to find the engine?
- What do exit codes 0–5 mean?

**Recap**

- The four-step path "get it running → read one business line → understand validation and diagnostics → understand the generator" is the least effortful way to learn the code.
- Reading order: start with the shortest `crc32` and finish with `main.cpp`, connecting library and CLI.
- The 12 exercises go from running commands to modifying the generator and adding validation rules; most need neither the engine nor a GPU.
- The self-check list covers the core concepts and works well as a revision outline.

## 9. Frequently asked questions (FAQ)

In this chapter: the questions beginners most often get stuck on, grouped by topic. Answers are kept short; where detail matters, they point back to earlier chapters.

### 9.1 Building and environment

**Q: CMake fails during configuration with a version error.**
The toolchain's `CMakeLists.txt` requires CMake 3.21 or newer; generated projects require 3.20 or newer. Upgrade CMake (for example `brew upgrade cmake`) or use a newer installer.

**Q: Will the tests fail without `glslc`?**
No. `vstg_test_shader` prints a note and skips when no compiler is found; only explicitly running `vstg shader` returns exit code 4.

**Q: On Windows, `ctest` cannot find the tests.**
With a multi-config generator, pass the configuration: `ctest --test-dir build -C Release --output-on-failure`.

### 9.2 Commands and projects

**Q: `vstg validate` reports `content.missingGameJson` (does not contain game.json), even though the directory was passed correctly.**
It treats that directory as a content root, and a content root must contain `game.json`. If you passed the project root directory, check that it contains `project.vstg.json`; if neither file exists, the toolchain cannot tell what the directory is.

**Q: The generated project fails to build with "VulkanSTG_Engine not found".**
The generated CMake file supports four engine sources: `-DVSTG_ENGINE_DIR=`, the `VSTG_ENGINE_DIR` environment variable, the path recorded in `cmake/ProjectDefaults.cmake`, and `vendor/VulkanSTG_Engine`. The easiest fix is to regenerate with `--engine <path>` (which vendors by default), or pass `-DVSTG_ENGINE_DIR` explicitly when configuring.

**Q: Validation passes in the Designer but fails on the command line with `--strict`.**
The Designer does not treat warnings as failures by default (`strictWarnings = false`) and disables the "unreferenced documents" check (`checkOrphanFiles = false`); `--strict` promotes warnings to failures. The rule sets are the same; only the switches differ.

**Q: Can `vstg pack` exclude some files?**
Yes, with the repeatable `--exclude <glob>`, for example `--exclude "*.md" --exclude "raw/**"`. A pattern without `/` also matches the base name, so `--exclude "*.tmp"` excludes temporary files at every level.

### 9.3 Formats and compatibility

**Q: Content is now schema v2 — what about old projects?**
The v2 reader is a superset of the v1 reader: v1 documents keep being accepted under their historical rules, so old projects do not suddenly break. New documents should write `"formatVersion": 2`.

**Q: Can the engine load `.vstgpack` directly?**
Its current purpose is distribution and archiving: extract it with `vstg unpack` into a `Content/` directory, and the game reads content from that directory. It is not the engine's runtime package format.

**Q: `vstg replay verify` reports a CRC mismatch, but another tool opens the file fine.**
The CRC covers the input-record area (not the header). Any changed byte in any frame breaks the CRC; "another tool opens it" usually only means that tool does not check the CRC.

**Q: Why are there no timestamps in packed archives?**
For determinism: identical input must produce byte-identical output. Timestamps, random numbers and locale-dependent formatting would break that, so the format deliberately stores none.

### 9.4 Using it as a library and extending it

**Q: Why does the old documentation's `find_package(vstg_toolchains 2.0 CONFIG REQUIRED)` fail?**
The current package version comes from `VSTG_TOOLCHAINS_VERSION_STRING` (`Release 26.12.100`, numeric part 26.12.100) with `SameMajorVersion` compatibility, so requesting `2.0` does not match. Drop the version or write `26`.

**Q: Can the CLI be installed without the library and headers?**
The install rules install the CLI, library, public headers and CMake package files together. If you only need the command, you can copy just the `vstg` executable; for secondary development by others, the full installation is needed.

**Q: Can the generator's output templates be changed?**
Yes, the template code is in `src/detail/project_generator_*.cpp`. Rebuild and run the project-generator test afterwards, because the test asserts the completeness and determinism of the generated tree.

**Q: Which files must be touched to add a validation rule?**
Validation rules live in `src/content_validator.cpp`; add positive and negative fixtures under `tests/fixtures/` and assert the diagnostic code in `tests/test_validator.cpp`. The repository README's maintenance guide describes this as a fixed workflow.

**Q: Why is there no `vstg build` command?**
Because building the game needs a C++ compiler, CMake and the engine sources, while the toolchain deliberately does not link the engine and does not depend on Qt/Vulkan. Building is done by the generated project's CMake (in the Designer, `BuildRunner` calls the system `cmake`); the toolchain is responsible for generating every file the build needs correctly, and for validation and packing before and after the build.

**Q: Is the public API stable?**
The public API of `project_generator.hpp` is the contract the Designer relies on in-process, and the maintenance guide explicitly requires keeping it stable; new capabilities should be added as options and overloads rather than by changing existing signatures.

**Recap**

- Build issues cluster around CMake versions, the multi-config `-C` flag and the optional GLSL compiler.
- Project issues mostly concern the kind of path passed in and the engine search order.
- Format issues are about v1 compatibility, pack as a distribution format, what the CRC covers, and determinism.
- When using it as a library, watch the package version (26.x) and the stability contract of the public API.
- Questions such as "why is there no build command" come back to the boundary: the toolchain generates projects, and CMake plus the engine do the building.

## 10. Glossary

In this chapter: the terms used throughout the guide, grouped roughly by topic. Definitions avoid circular wording. Come back here whenever the code uses a word you do not know.

| Term | Explanation |
|---|---|
| toolchain | This project: the `vstg_toolchains` library plus the `vstg` command-line program |
| CLI | Command-line interface, here the `vstg` executable |
| public headers | The headers under `include/vstg/toolchains/` that are installed and form the external contract |
| CMake target | CMake's build unit, either a library or an executable; this project has `vstg_toolchains`, `vstg` and others |
| alias target | A second name for the same target, for example `vstg::toolchains` for `vstg_toolchains` |
| package export / `find_package` | Installing target information as a CMake package that other projects can find with `find_package` |
| generator expression | CMake syntax such as `$<BUILD_INTERFACE:...>` that takes a value depending on context |
| diagnostic | One issue produced by validation/verification: severity, code, file, JSON pointer, message |
| severity | `info` (never affects the result), `warning` (fails in strict mode), `error` (always fails) |
| diagnostic code | A stable machine-readable identifier such as `schema.invalidType`; scripts should match it |
| JSON pointer | The RFC 6901 notation such as `/stages/0/events/2/tick` that locates a place inside a document |
| schema | The field/type/value rules for content; in this project, content document schema v2 |
| `formatVersion` | The format version field of every content document, currently v2; v1 is still readable |
| manifest | `project.vstg.json`, the entry point the Designer uses to open a project; format version 1 |
| content root | The directory containing `game.json`, from which the game loads content |
| LocalizedText | A "locale → text" JSON object such as `{"en": "...", "ja": "..."}` |
| fallback | Falling back to English or the first filled locale when the current locale has no text |
| validation | Checking content against schema and cross-file rules; one of the toolchain's main functions |
| archive / pack | Compressing a content directory into a single `.vstgpack` file; this project's pack format v1 |
| magic | Fixed bytes at the start of a file, such as `VSTGPACK` or `VSTGRPLY`, used to recognise the format |
| little-endian | Multi-byte integers store the least significant byte first; every binary integer in this project is little-endian |
| alignment | Starting data at an offset that is a multiple of some number; pack payloads are 4-byte aligned and zero-padded |
| CRC-32 | IEEE 802.3 checksum with polynomial `0xEDB88320`; both packs and replays use it to detect corruption |
| determinism | Identical input produces byte-identical output; packing and project generation both guarantee it |
| path traversal | Paths such as `../` that escape the target directory; extraction and validation both reject them |
| subprocess | Another program started by this program; `vstg shader` uses one to run glslc |
| argv | The command-line argument array; this project starts subprocesses with an explicit argv and no shell |
| exit code | The integer a process returns to its caller; this tool defines 0–5 |
| replay | A `.vstgreplay` v1 file recording per-frame input; the toolchain inspects it, the engine plays it |
| header | The fixed metadata area of a binary file: 28 bytes for a pack, 160 bytes for a replay |
| payload | The actual data after the header: entry contents in a pack, input records in a replay |
| seed | The PCG32 random seed stored in a replay, determining the random sequence of the simulation |
| tick / tickRate | A tick is one logic step; tickRate is logic steps per second (default 60) |
| scaffold | The minimal content tree produced by the legacy `ProjectScaffold`, superseded by the generator |
| engine vendoring | Copying the engine sources into a generated project's `vendor/` so it does not depend on an external engine path |
| self-building project | A generated project that ships with CMake, scripts, sources and content and can build on its own |
| CMake preset | A named configure/build combination in `CMakePresets.json`, such as debug or release |
| compile definition | A `-D` macro passed to the compiler; generated projects use them to embed the content directory and similar paths |
| GLSL | OpenGL Shading Language; the shader sources authors write, which must be compiled to SPIR-V |
| SPIR-V | The shader bytecode format Vulkan consumes; `vstg shader` compiles GLSL into it |
| build tree | The directory holding build output; the CLI, library, generated version header and tests all live there |
| continuous integration (CI) | An automated build-and-test pipeline; the toolchain's exit codes and JSON output are designed for it |

**Recap**

- The glossary follows "build → content → format → runtime" order so it is easy to search.
- The three most confusable ideas are "diagnostic report versus exception", "pack is a distribution format while the engine reads a directory", and "v1 is still readable while new documents write v2".
- Remember three numbers: the pack fixed header is 28 bytes, the replay fixed header is 160 bytes, and one replay input record is 8 bytes.

## Appendix A — File index

This index maps every toolchain code file to the chapter that explains it, so you can study or look up files quickly. Line counts were measured when this guide was written and are only a reading-size indicator.

| Section | File | Lines |
|---|---|---|
| 6.1 | `include/vstg/toolchains/content_validator.hpp` | 97 |
| 6.1 | `include/vstg/toolchains/crc32.hpp` | 50 |
| 6.1 | `include/vstg/toolchains/diagnostics.hpp` | 83 |
| 6.1 | `include/vstg/toolchains/error.hpp` | 59 |
| 6.1 | `include/vstg/toolchains/export.hpp` | 19 |
| 6.1 | `include/vstg/toolchains/file_util.hpp` | 35 |
| 6.1 | `include/vstg/toolchains/pack_file.hpp` | 148 |
| 6.1 | `include/vstg/toolchains/path_util.hpp` | 61 |
| 6.1 | `include/vstg/toolchains/project_generator.hpp` | 253 |
| 6.1 | `include/vstg/toolchains/project_scaffold.hpp` | 75 |
| 6.1 | `include/vstg/toolchains/replay_file.hpp` | 187 |
| 6.1 | `include/vstg/toolchains/shader_compiler.hpp` | 104 |
| 6.1 | `include/vstg/toolchains/string_util.hpp` | 52 |
| 6.10 | `src/detail/project_generator_assets.cpp` | 502 |
| 6.10 | `src/detail/project_generator_build.cpp` | 755 |
| 6.10 | `src/detail/project_generator_content.cpp` | 1443 |
| 6.10 | `src/detail/project_generator_detail.hpp` | 76 |
| 6.10 | `src/detail/project_generator_source.cpp` | 1929 |
| 6.11 | `src/project_scaffold.cpp` | 356 |
| 6.12/6.13 | `tests/CMakeLists.txt` | 65 |
| 6.12/6.13 | `tests/fixtures/invalid/bad_color.json` | 18 |
| 6.12/6.13 | `tests/fixtures/invalid/bad_enum.json` | 13 |
| 6.12/6.13 | `tests/fixtures/invalid/bad_format_version.json` | 10 |
| 6.12/6.13 | `tests/fixtures/invalid/bad_type.json` | 30 |
| 6.12/6.13 | `tests/fixtures/invalid/missing_id.json` | 29 |
| 6.12/6.13 | `tests/fixtures/invalid/negative_tick.json` | 30 |
| 6.12/6.13 | `tests/fixtures/invalid/zero_count.json` | 30 |
| 6.12/6.13 | `tests/fixtures/invalid_content/backgrounds/bg_forest.json` | 18 |
| 6.12/6.13 | `tests/fixtures/invalid_content/characters/duplicate.json` | 30 |
| 6.12/6.13 | `tests/fixtures/invalid_content/characters/reimu.json` | 30 |
| 6.12/6.13 | `tests/fixtures/invalid_content/danmaku/dup_emitter.json` | 60 |
| 6.12/6.13 | `tests/fixtures/invalid_content/game.json` | 14 |
| 6.12/6.13 | `tests/fixtures/invalid_content/stages/stage1.json` | 38 |
| 6.12/6.13 | `tests/fixtures/shaders/broken.vert` | 5 |
| 6.12/6.13 | `tests/fixtures/shaders/triangle.vert` | 10 |
| 6.12/6.13 | `tests/fixtures/valid_content/backgrounds/bg_forest.json` | 44 |
| 6.12/6.13 | `tests/fixtures/valid_content/characters/player.json` | 30 |
| 6.12/6.13 | `tests/fixtures/valid_content/danmaku/pattern_basic.json` | 43 |
| 6.12/6.13 | `tests/fixtures/valid_content/dialogue/intro.json` | 20 |
| 6.12/6.13 | `tests/fixtures/valid_content/game.json` | 14 |
| 6.12/6.13 | `tests/fixtures/valid_content/stages/stage1.json` | 39 |
| 6.12/6.13 | `tests/fixtures/warnings_content/backgrounds/bg_main.json` | 18 |
| 6.12/6.13 | `tests/fixtures/warnings_content/backgrounds/bg_unused.json` | 18 |
| 6.12/6.13 | `tests/fixtures/warnings_content/characters/player.json` | 30 |
| 6.12/6.13 | `tests/fixtures/warnings_content/game.json` | 14 |
| 6.12/6.13 | `tests/fixtures/warnings_content/stages/stage1.json` | 17 |
| 6.12/6.13 | `tests/test_crc32.cpp` | 48 |
| 6.12/6.13 | `tests/test_harness.cpp` | 64 |
| 6.12/6.13 | `tests/test_harness.hpp` | 111 |
| 6.12/6.13 | `tests/test_pack.cpp` | 297 |
| 6.12/6.13 | `tests/test_project_generator.cpp` | 835 |
| 6.12/6.13 | `tests/test_replay.cpp` | 271 |
| 6.12/6.13 | `tests/test_scaffold.cpp` | 142 |
| 6.12/6.13 | `tests/test_shader.cpp` | 120 |
| 6.12/6.13 | `tests/test_util.cpp` | 130 |
| 6.12/6.13 | `tests/test_util.hpp` | 90 |
| 6.12/6.13 | `tests/test_validator.cpp` | 202 |
| 6.14 | `CMakeLists.txt` | 241 |
| 6.14 | `cmake/version.hpp.in` | 23 |
| 6.14 | `cmake/vstg_toolchainsConfig.cmake.in` | 5 |
| 6.2 | `src/main.cpp` | 1285 |
| 6.3 | `src/content_validator.cpp` | 2949 |
| 6.4 | `src/diagnostics.cpp` | 125 |
| 6.4 | `src/error.cpp` | 66 |
| 6.5 | `src/crc32.cpp` | 51 |
| 6.5 | `src/detail/bytes.hpp` | 73 |
| 6.5 | `src/detail/process.cpp` | 225 |
| 6.5 | `src/detail/process.hpp` | 31 |
| 6.5 | `src/file_util.cpp` | 133 |
| 6.5 | `src/path_util.cpp` | 249 |
| 6.5 | `src/string_util.cpp` | 169 |
| 6.6 | `src/pack_file.cpp` | 408 |
| 6.7 | `src/replay_file.cpp` | 543 |
| 6.8 | `src/shader_compiler.cpp` | 312 |
| 6.9 | `src/project_generator.cpp` | 642 |
