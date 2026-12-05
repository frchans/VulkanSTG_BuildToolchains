# VulkanSTG 工具链（`vstg`）代码导读

> 写给零基础读者的 Toolchain 项目通读指南：一个只依赖 C++17 标准库的工具链库与 `vstg` 命令行程序，负责内容校验、打包、回放检查、着色器编译和项目生成。

VulkanSTG 是一套制作弹幕射击游戏（STG，shoot 'em up）的工具，由编辑器（Designer）、引擎（engine）和构建工具链（toolchain）三个项目组成。本文档只讲第三个：`VulkanSTG_Designer/toolchain` 里的代码。它构建出一个可复用的 C++17 库 `vstg_toolchains` 和一个名为 `vstg` 的命令行程序。它不负责画面，也不负责游戏逻辑；它负责内容在进入游戏之前、以及游戏跑完之后发生的那些工程事务。

本指南假设你会写简单的程序（变量、循环、函数），但没有认真用过 C++、CMake、JSON 或命令行工具；每个概念第一次出现时都会用一两句话解释。第 1–5 章建立全景、把工具链跑起来并讲清预备知识，第 6 章逐个文件讲解代码，第 7–10 章串起端到端流程并给出学习路线、常见问题和术语表。如果你只想先跑起来，可以直接跳到第 2 章；如果你要读代码，建议按 3.8 节的顺序推进。

## 目录

- [1. 工具链是什么](#1-工具链是什么)
  - [1.1 三个项目里的第三个](#11-三个项目里的第三个)
  - [1.2 它具体做六件事](#12-它具体做六件事)
  - [1.3 为什么 Designer 要把它内嵌进去](#13-为什么-designer-要把它内嵌进去)
  - [1.4 它不做什么（边界）](#14-它不做什么边界)
  - [1.5 版本、许可证与依赖](#15-版本许可证与依赖)
  - [1.6 一张功能—文件—命令对照表](#16-一张功能文件命令对照表)
- [2. 快速开始：构建、运行、测试](#2-快速开始构建运行测试)
  - [2.1 环境准备](#21-环境准备)
  - [2.2 构建、运行、测试（最短路径）](#22-构建运行测试最短路径)
  - [2.3 构建选项](#23-构建选项)
  - [2.4 Windows / Linux / macOS](#24-windows--linux--macos)
  - [2.5 安装，并从其他 CMake 项目使用](#25-安装并从其他-cmake-项目使用)
  - [2.6 命令行总览](#26-命令行总览)
  - [2.7 子命令的实际用法](#27-子命令的实际用法)
  - [2.8 退出码](#28-退出码)
  - [2.9 测试套件](#29-测试套件)
  - [2.10 第一次运行的四条提醒](#210-第一次运行的四条提醒)
- [3. 零基础预备知识（按需阅读）](#3-零基础预备知识按需阅读)
  - [3.1 C++17 与 std::filesystem](#31-c17-与-stdfilesystem)
  - [3.2 一个命令行程序的结构](#32-一个命令行程序的结构)
  - [3.3 JSON 与“结构化校验”](#33-json-与结构化校验)
  - [3.4 二进制格式：小端序、对齐、CRC-32](#34-二进制格式小端序对齐crc-32)
  - [3.5 调用外部程序](#35-调用外部程序)
  - [3.6 CMake：目标、安装与包导出](#36-cmake目标安装与包导出)
  - [3.7 什么叫“可自构建的生成项目”](#37-什么叫可自构建的生成项目)
  - [3.8 读这套代码的顺序](#38-读这套代码的顺序)
  - [3.9 常用 C++ 语法速查](#39-常用-c-语法速查)
- [4. 目录地图](#4-目录地图)
  - [4.1 一张目录树](#41-一张目录树)
  - [4.2 公共头文件（`include/vstg/toolchains/`）](#42-公共头文件includevstgtoolchains)
  - [4.3 实现文件（`src/`）](#43-实现文件src)
  - [4.4 测试与夹具（`tests/`）](#44-测试与夹具tests)
  - [4.5 `cmake/` 与 `third_party/`](#45-cmake-与-third_party)
  - [4.6 和 Designer、engine 的关系](#46-和-designerengine-的关系)
  - [4.7 构建目录里有什么](#47-构建目录里有什么)
- [5. 总体架构与数据流](#5-总体架构与数据流)
  - [5.1 分层图](#51-分层图)
  - [5.2 两个构建目标：库与 CLI](#52-两个构建目标库与-cli)
  - [5.3 子系统一览表](#53-子系统一览表)
  - [5.4 诊断与错误模型](#54-诊断与错误模型)
  - [5.5 四种数据格式的摘要](#55-四种数据格式的摘要)
  - [5.6 生成项目流水线](#56-生成项目流水线)
  - [5.7 依赖规则](#57-依赖规则)
  - [5.8 一次命令的完整数据流（以 `vstg validate` 为例）](#58-一次命令的完整数据流以-vstg-validate-为例)
  - [5.9 一次失败的分层旅行：错误如何变成退出码](#59-一次失败的分层旅行错误如何变成退出码)
- [6. 代码详解](#6-代码详解)
  - [6.1 `include/vstg/toolchains` 公共头文件](#61-includevstgtoolchains-公共头文件)
  - [6.2 `src/main.cpp` 命令行程序](#62-srcmaincpp-命令行程序)
  - [6.3 `src/content_validator.cpp` — 内容校验器](#63-srccontent_validatorcpp--内容校验器)
  - [6.4 `diagnostics.cpp` 与 `error.cpp` — 诊断与错误](#64-diagnosticscpp-与-errorcpp--诊断与错误)
  - [6.5 通用工具 —— crc32 / file_util / path_util / string_util / bytes / process](#65-通用工具--crc32--file_util--path_util--string_util--bytes--process)
  - [6.6 `pack_file.cpp` — `.vstgpack` 归档格式](#66-pack_filecpp--vstgpack-归档格式)
  - [6.7 `replay_file.cpp` — `.vstgreplay` 回放格式](#67-replay_filecpp--vstgreplay-回放格式)
  - [6.8 `shader_compiler.cpp` — 把 GLSL 编译成 SPIR-V](#68-shader_compilercpp--把-glsl-编译成-spir-v)
  - [6.9 `project_generator.cpp`：把「模板」变成可构建的游戏工程](#69-project_generatorcpp把模板变成可构建的游戏工程)
  - [6.10 `detail/project_generator_*`：四个构建器与共享契约](#610-detailproject_generator_四个构建器与共享契约)
  - [6.11 `project_scaffold.cpp`：更早、更简单的脚手架](#611-project_scaffoldcpp更早更简单的脚手架)
  - [6.12 `tests`：用测试证明工具链的行为](#612-tests用测试证明工具链的行为)
  - [6.13 `tests/fixtures`：五类测试夹具](#613-testsfixtures五类测试夹具)
  - [6.14 构建系统与 CMake 包配置](#614-构建系统与-cmake-包配置)
  - [6.15 第三方库与仓库辅助文件](#615-第三方库与仓库辅助文件)
  - [6.16 第六章小结](#616-第六章小结)
- [7. 端到端流程串讲](#7-端到端流程串讲)
  - [7.1 流程一：Designer 里“文件 → 新建项目”](#71-流程一designer-里文件--新建项目)
  - [7.2 流程二：命令行 `vstg init` 从零生成项目](#72-流程二命令行-vstg-init-从零生成项目)
  - [7.3 流程三：校验 → 构建 → 打包](#73-流程三校验--构建--打包)
  - [7.4 流程四：回放的检查、验证与创建](#74-流程四回放的检查验证与创建)
  - [7.5 流程五：着色器编译与嵌入](#75-流程五着色器编译与嵌入)
  - [7.6 流程六：生成项目如何自己构建起来](#76-流程六生成项目如何自己构建起来)
  - [7.7 流程七：在 CI 脚本里把工具链串起来](#77-流程七在-ci-脚本里把工具链串起来)
  - [7.8 内容的一生：一张总图](#78-内容的一生一张总图)
- [8. 学习路线与动手练习](#8-学习路线与动手练习)
  - [8.1 四周学习路线](#81-四周学习路线)
  - [8.2 建议的阅读顺序](#82-建议的阅读顺序)
  - [8.3 动手练习](#83-动手练习)
  - [8.4 自查清单](#84-自查清单)
- [9. 常见问题 FAQ](#9-常见问题-faq)
  - [9.1 构建与环境](#91-构建与环境)
  - [9.2 命令与项目](#92-命令与项目)
  - [9.3 格式与兼容性](#93-格式与兼容性)
  - [9.4 作为库使用与扩展](#94-作为库使用与扩展)
- [10. 术语表](#10-术语表)

## 1. 工具链是什么

本章导读：先用一句话说清工具链的定位，再看它具体解决的几个问题，最后了解它的边界。知道它“不做什么”，后面的代码会好读很多。

### 1.1 三个项目里的第三个

VulkanSTG Designer 是编辑器，engine 是游戏引擎，toolchain 是工具链。三者的分工可以这样记：

| 项目 | 负责 | 类比 |
|---|---|---|
| Designer | 编辑内容、预览、调度校验与构建 | 车间的操作台 |
| engine | 运行时：把内容变成一帧帧画面和声音 | 发动机 |
| toolchain | 内容校验、打包、回放检查、着色器编译、项目生成 | 质检与装配线 |

工具链本身也是一个完整的 CMake 项目，项目名是 `vstg_toolchains`，构建出两个产物：

- 一个库 `vstg_toolchains`，在别的 CMake 项目里以 `vstg::toolchains` 这个目标名链接；
- 一个命令行程序 `vstg`，提供 `vstg init`、`vstg validate`、`vstg pack` 等子命令。

库和命令行是同一套逻辑的两张面孔。命令行是“很薄的一层壳”：解析参数、调用库、把结果打印成文字或 JSON、最后按错误类别返回退出码。第 5 章会展开这个分层。

在 Designer 仓库里，`toolchain/` 是一个 git 子模块（submodule，即“仓库里嵌套的另一个仓库”），指向独立的工具链仓库。顶层（superproject）用 `add_subdirectory(toolchain EXCLUDE_FROM_ALL)` 把它编进来，Designer 直接链接 `vstg::toolchains`。所以同一份代码既“可以单独发布和安装”，又“被编辑器内嵌使用”。

### 1.2 它具体做六件事

| 领域 | 库里的主要组件 | 对应 CLI 命令 | 它做什么 |
|---|---|---|---|
| 项目生成 | `ProjectGenerator`、`generateProject()` | `vstg init` | 生成一个完整、独立、能自己构建的游戏项目：`project.vstg.json`、schema v2 的 `Content/`（starter 模板下每种文档各一份，外加程序化生成的起始 PNG 图片和 WAV 音乐）、可运行的 `Source/` C++17 游戏、带引擎查找逻辑的 `CMakeLists.txt`、CMake 预设、构建与运行脚本、README、`.gitignore`，以及可选的引擎源码副本 |
| 内容校验 | `ContentValidator` | `vstg validate` | 对 schema v2（也接受旧 v1）的内容做结构、类型、范围、枚举、重复 id、孤儿文件、跨文件引用检查，覆盖游戏清单、项目清单、角色、背景、对话、弹幕、关卡、画面、剧情、字体、音频、子弹形状/运动/激光/高级子弹、符卡、游戏配置和画面布局 |
| 内容打包 | `PackFile` | `vstg pack`、`unpack`、`list`、`verify` | 生成确定性的 `.vstgpack` v1 归档：按路径排序、载荷 4 字节对齐、每条记录带 CRC-32、没有时间戳；解包前重新校验每条路径是否安全；校验 magic、边界、CRC 和重复路径 |
| 回放 | `ReplayFile` | `vstg replay inspect`、`verify`、`create-fixture` | 读取/写入 160 字节固定头加 8 字节输入记录的 `.vstgreplay` v1 文件，校验全部格式不变量与 CRC，打印旗标、时长、按键统计；本库只检查，不重放游戏 |
| 着色器 | `ShaderCompiler` | `vstg shader` | 在 `VSTG_SHADER_COMPILER`、`PATH`、`$VULKAN_SDK/bin` 里查找 `glslc`/`glslangValidator`，用子进程把 GLSL 编译成 SPIR-V；可选生成 `constexpr unsigned char[]` 形式的 C++ 嵌入头文件 |
| 通用工具与旧脚手架 | `Crc32`、`DiagnosticReport`、路径/字符串/文件工具、`ProjectScaffold` | `vstg crc32` | CRC-32/IEEE、诊断报告、路径穿越安全、UTF-8 校验、glob 匹配、原子文件读写；`ProjectScaffold` 是最初的 v1 内容脚手架，保留 API 兼容，新项目应改用 `ProjectGenerator` |

有两件事值得在这里点明。第一，内容 schema 的权威定义不在工具链里，而在引擎的 `engine/include/vstg/data/Types.hpp` 与 `engine/include/vstg/data/ContentDatabase.hpp`；工具链验证和生成的就是那个模型，所以读工具链时要经常回头对照引擎的数据类型。第二，所有内容文档都使用 schema v2：`formatVersion` 为 2、带稳定 `id`、键名与引擎结构体成员逐个对应（camelCase）。v1 文档仍被接受，读取 v2 的代码是 v1 的超集。

### 1.3 为什么 Designer 要把它内嵌进去

把工具链做成库、而不是一堆脚本，原因都在“编辑器要复用同一份逻辑”上：

- **单一事实来源。** 校验规则只写一份，编辑器面板和命令行工具就不会给出不同结论。Designer 的校验服务就是构造一个 `ContentValidator` 在进程内跑（见 `designer/framework/validation/ValidationService.cpp`）。
- **不启动子进程。** 新建项目、校验内容都在编辑器进程里完成，错误通过返回值和诊断报告交给界面，而不是解析命令行输出。`generateProject()` 特意设计成“永不抛异常”，正因为 Qt 界面不应该被 C++ 异常打断。
- **生成的项目必须真的能构建。** `vstg init` 写的不是一个空模板，而是一棵完整源码树：CMake、脚本、可运行的 C++ 游戏、内容文档和二进制素材。这个能力很适合被编辑器直接调用。
- **可测试。** 库的 API 可以被独立测试；命令行只是消费者。工具链自己的测试套件（`tests/`）全部链接同一个库。
- **可独立发布。** CI 脚本或第三方工具不必安装 Qt 和引擎，只要拿到 `vstg` 就能校验、打包、检查回放。

### 1.4 它不做什么（边界）

初学者常把“工具链”想得过大，这里明确几条边界：

- **不渲染、不模拟。** 回放模块只解析和校验文件，不重放游戏；重放是引擎的工作。
- **不链接 Qt、引擎或 Vulkan。** 构建期只依赖 C++17 标准库；`nlohmann/json` 以单头文件形式捆绑在 `third_party/`。没有 GUI、网络或外部进程库依赖。
- **不读图像和音频像素。** 归档只按字节搬运；校验只检查文件名引用是否存在，不检查 PNG 内容；生成项目时的起始美术和音乐由程序按固定算法画/合成。
- **不是模板仓库。** 生成器把内容直接写进目标目录，构建时不引用工具链仓库的任何文件。
- **不承诺格式随便改。** 维护指南要求改格式必须同时更新读取方、生成器、校验器和测试，`v1` 布局不能悄悄改变。

另外要区分 `.vstgpack` 的用途：它是内容分发/归档格式，由工具链读写与校验。引擎的游戏运行时读取的是解包后的 `Content/` 目录，所以“打包”是发布环节，不是引擎的加载格式。

### 1.5 版本、许可证与依赖

- **版本号只有一个来源**：`CMakeLists.txt` 顶部的 `set(VSTG_TOOLCHAINS_VERSION_STRING "Release 26.12.100")`。CMake 用正则从中取出数字部分 `26.12.100` 传给 `project(VERSION ...)`；显示串则写进配置阶段生成的 `version.hpp`，由 `vstg version` 打印。产品线对外称“工具链 2.0”。
- **运行依赖**：C++17 标准库。`nlohmann/json` 3.11.3 以单头文件形式放在 `third_party/nlohmann/`，使用 MIT 许可证，只被库的内部实现使用，**不会**出现在安装出去的公共头文件里。
- **可选依赖**：只有 `vstg shader` 需要系统里有 `glslc`（shaderc / Vulkan SDK）或 `glslangValidator`；没有它们时其余命令和测试照常工作，着色器测试会自动跳过。
- **许可证**：MIT，见仓库根目录 `LICENSE`。
- **构建要求**：C++17 编译器（MSVC 2019+、GCC 9+、Clang 10+）与 CMake。工具链自身的 `CMakeLists.txt` 要求 CMake 3.21；由它生成的游戏项目只要求 3.20 以上。

### 1.6 一张功能—文件—命令对照表

初读代码时最常问的问题是“想改某个行为时应该找哪个文件”。下表给出第一层答案；第 6 章会逐文件展开。

| 能力 | 公共头文件 | 主要实现 | 对应 CLI | 对应测试 |
|---|---|---|---|---|
| 项目生成 | `project_generator.hpp` | `src/project_generator.cpp` + `src/detail/project_generator_*.cpp` | `vstg init` | `vstg_test_project_generator` |
| 内容校验 | `content_validator.hpp` | `src/content_validator.cpp` | `vstg validate` | `vstg_test_validator` |
| 归档 | `pack_file.hpp` | `src/pack_file.cpp` | `vstg pack` / `unpack` / `list` / `verify` | `vstg_test_pack` |
| 回放 | `replay_file.hpp` | `src/replay_file.cpp` | `vstg replay …` | `vstg_test_replay` |
| 着色器 | `shader_compiler.hpp` | `src/shader_compiler.cpp` + `src/detail/process.*` | `vstg shader` | `vstg_test_shader` |
| 旧脚手架 | `project_scaffold.hpp` | `src/project_scaffold.cpp` | （无，已被 `init` 取代） | `vstg_test_scaffold` |
| 诊断模型 | `diagnostics.hpp` | `src/diagnostics.cpp` | 支持 `--json` 的命令 | 多个测试共用 |
| 错误与退出码 | `error.hpp` | `src/error.cpp` | 顶层 `catch` 与退出码映射 | 被所有 CLI 行为覆盖 |
| CRC-32 | `crc32.hpp` | `src/crc32.cpp` | `vstg crc32` | `vstg_test_crc32` |
| 路径/字符串/文件工具 | `path_util.hpp`、`string_util.hpp`、`file_util.hpp` | 对应的 `src/*.cpp` | （被其他命令间接使用） | `vstg_test_util` |

读这张表的方法：先确定你要找的能力，再看“公共头文件”（接口）与“主要实现”（代码位置），最后用“对应测试”验证你的理解——测试通常是最短的、可运行的用法示例。

**本章小结**

- 工具链 = C++17 库 `vstg_toolchains` + 命令行 `vstg`，负责项目生成、内容校验、打包、回放、着色器五条业务线。
- 它在 Designer 里以 git 子模块的形式内嵌，Designer 进程内直接调用库，命令行走同一套 API。
- 它刻意不依赖 Qt、引擎和 Vulkan，“零额外依赖”是它能被独立安装和测试的关键。
- 内容 schema 的权威定义在引擎的 `Types.hpp` / `ContentDatabase.hpp`，工具链是那份模型的验证器与生成器。
- 能力、头文件、实现、CLI 和测试之间存在稳定的对应关系，先用 1.6 的对照表定位，再进第 6 章读细节。

## 2. 快速开始：构建、运行、测试

本章导读：这一章只做一件事——让工具链在你自己的机器上编译、跑起来、通过测试，并知道每个子命令怎么用。命令都可以直接复制执行；解释放在命令后面。

### 2.1 环境准备

| 需要什么 | 具体要求 | 是否必需 |
|---|---|---|
| C++17 编译器 | MSVC 2019+、GCC 9+ 或 Clang 10+ | 必需 |
| CMake | 工具链自身要求 3.21 及以上；生成的游戏项目要求 3.20 及以上 | 必需 |
| 构建后端 | Ninja 推荐，但任何 CMake 生成器都行 | 推荐 |
| `glslc` 或 `glslangValidator` | 只在跑 `vstg shader` 时需要；其余命令和测试不需要 | 可选 |

除此之外不需要任何系统包：`nlohmann/json` 3.11.3 已经随仓库捆绑在 `third_party/` 下。如果你只是想读代码，连编译器都可以先不装——第 3 章的概念不需要动手也能看懂。

### 2.2 构建、运行、测试（最短路径）

```sh
cmake -S . -B /tmp/vstg_tc_build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build /tmp/vstg_tc_build
ctest --test-dir /tmp/vstg_tc_build --output-on-failure
```

逐行解释：

1. `-S . -B <目录>` 指定源码目录和构建目录（构建产物都进构建目录，不污染源码）。
2. `-G Ninja` 选 Ninja 生成器，`-DCMAKE_BUILD_TYPE=Debug` 选调试构建（带符号、便于断点）。
3. `cmake --build` 真正编译，在构建目录里生成库、CLI 和测试可执行文件。
4. `ctest --test-dir ... --output-on-failure` 运行全部测试；任何失败会打印详细输出。

构建完成后你会得到：

- `<构建目录>/vstg` —— 命令行程序；
- `<构建目录>/tests/vstg_test_*` —— 每个测试一个可执行文件。

先跑两条最安全的命令确认环境：

```sh
/tmp/vstg_tc_build/vstg --help
/tmp/vstg_tc_build/vstg version
```

`vstg version` 的真实输出形状如下（版本号来自构建时的 `VSTG_TOOLCHAINS_VERSION_STRING`）：

```text
vstg Release 26.12.100
vstg_toolchains library Release 26.12.100 (C++17)
formats: vstgpack v1, vstgreplay v1, content schema v2 (reads v1)
```

### 2.3 构建选项

| 选项 | 默认值 | 含义 |
|---|---|---|
| `VSTG_TOOLCHAINS_BUILD_CLI` | 顶层构建时 `ON` | 是否构建 `vstg` 命令行程序 |
| `VSTG_TOOLCHAINS_BUILD_TESTS` | 顶层构建时 `ON` | 是否构建并注册 CTest 测试套件 |
| `VSTG_TOOLCHAINS_INSTALL` | `ON` | 是否生成安装规则和 CMake 包配置文件 |
| `VSTG_TOOLCHAINS_WARNINGS_AS_ERRORS` | `OFF` | 把本项目的编译警告当作错误（`-Werror` / `/WX`） |
| `VSTG_TEST_ENGINE_DIR` | 自动探测 | 项目生成器测试使用的引擎源码树，默认从 `../../engine` 推导 |
| `BUILD_SHARED_LIBS` | `OFF` | 为 `ON` 时把 `vstg_toolchains` 构建成共享库 |

两个容易忽略的行为：

- 当工具链被别的项目用 `add_subdirectory()` 拉进去时，测试默认关闭、CLI 默认关闭，库总是构建；这样编辑器类项目不会被迫构建测试和命令行。
- `VSTG_TOOLCHAINS_SUBPROJECT_CLI` 是“作为子项目时是否构建 CLI”的开关，默认 `OFF`。

### 2.4 Windows / Linux / macOS

**Windows（MSVC，多配置生成器）：**

```bat
cmake -S toolchain -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
build\Release\vstg.exe version
```

多配置生成器要用 `--config`（构建）和 `-C`（测试）指定配置。

**Linux（GCC / Clang）：**

```sh
cmake -S toolchain -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --output-on-failure
```

**macOS（Homebrew 工具链）：**

```sh
cmake -S toolchain -B build -G Ninja \
      -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_MAKE_PROGRAM="$(command -v ninja)" \
      -DCMAKE_CXX_COMPILER="$(command -v clang++)"
cmake --build build
ctest --test-dir build --output-on-failure
```

这两个显式路径在 macOS 上能避免 CMake 选中 Xcode 自带的旧工具链。

### 2.5 安装，并从其他 CMake 项目使用

安装到指定前缀：

```sh
cmake --install build --prefix /path/to/prefix
```

安装后的目录结构：

```text
<prefix>/bin/vstg
<prefix>/include/vstg/toolchains/*.hpp
<prefix>/lib/libvstg_toolchains.a        （共享库构建时是 .so/.dylib）
<prefix>/lib/cmake/vstg_toolchains/vstg_toolchainsConfig.cmake
<prefix>/lib/cmake/vstg_toolchains/vstg_toolchainsConfigVersion.cmake
<prefix>/lib/cmake/vstg_toolchains/vstg_toolchainsTargets.cmake
<prefix>/share/doc/vstg_toolchains/{LICENSE,README.md}
```

然后在任意 CMake 项目里这样消费：

```cmake
cmake_minimum_required(VERSION 3.21)
project(my_tool LANGUAGES CXX)

find_package(vstg_toolchains 26 CONFIG REQUIRED)
add_executable(my_tool main.cpp)
target_link_libraries(my_tool PRIVATE vstg::toolchains)
```

三个细节：

1. 版本 `26` 来自 `project(VERSION 26.12.100)`，包的兼容策略是 `SameMajorVersion`（同一大版本内兼容）。写成 `26` 或干脆不写版本都可以。
2. `vstg::toolchains` 是导出时加上的命名空间；库目标的本名是 `vstg_toolchains`，别名在构建树里叫 `vstg::toolchains`。
3. 构建树也能被消费：配置阶段生成的 `vstg_toolchainsConfig.cmake` 和导出的 `vstg_toolchainsTargets.cmake` 都写在构建目录里，因此可以用 `find_package(vstg_toolchains CONFIG PATHS <构建目录> NO_DEFAULT_PATH)` 直接从构建树取包。

### 2.6 命令行总览

```sh
vstg <command> [options]
vstg help <command>
vstg <command> --help
```

约定：**结果和 `--json` 输出走 stdout，错误和诊断走 stderr**。错误行统一以 `vstg: error: ` 开头。不带参数运行 `vstg` 会打印全局帮助并返回 0。

全局帮助里列出了全部命令：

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

`--json` 在 `init`、`validate`、`list`、`verify`、`replay inspect`、`replay verify` 上可用；`--help` / `-h` 在每个命令上可用。

### 2.7 子命令的实际用法

#### `vstg init` —— 生成一个完整项目

```sh
vstg init <directory> --name <Name> [options]
```

最常用的形式：

```sh
vstg init my_game --name "My Game" --engine ../VulkanSTG_Engine
```

- `--name` 必填；`--id` 省略时生成随机 UUID v4。
- `--engine <dir>` 记录引擎源码树路径，并**默认把引擎复制到 `vendor/VulkanSTG_Engine`**；不想复制就加 `--no-vendor`，想强制复制就加 `--vendor`。
- `--template starter`（默认，可玩的纵向切片）或 `--template empty`（空白内容树）。
- `--layout` 选择游戏画面布局预设：`touhou_classic`（默认）、`touhou_wide`、`pc98_classic`、`full_canvas`、`custom`。
- `--width` / `--height`（默认 960×720）、`--tick-rate`（默认 60）、`--locales`、`--default-locale` 控制清单里的初始值。
- `--force` 允许写进非空目录；`--json` 输出机器可读的生成结果。

运行后会打印创建的文件清单和下一步建议（下面是输出形状的节选，`…` 表示省略）：

```text
created 60 file(s) in my_game
  + project.vstg.json
  + Content/game.json
  …
next steps:
  vstg validate my_game
  cd my_game && ./scripts/build.sh && ./scripts/run.sh
```

#### `vstg validate` —— 校验内容

```sh
vstg validate <projectDir|contentDir|file.json> [--json] [--strict]
```

三种输入走不同深度：

- **项目文件夹**（含 `project.vstg.json`）：校验项目清单 + 它指向的内容根；
- **内容根目录**（含 `game.json`）：对每种 schema v2 文档做完整 schema 与跨文件检查；
- **单个 `.json` 文件**：只校验这一个文档，跨文件检查会以 `info` 报告“已跳过”。

```sh
vstg validate my_game --strict
vstg validate my_game/Content
vstg validate my_game/Content/stages/stage_01.json
```

默认文本输出是一行行诊断加一行总结；`--strict` 把警告升级为失败：

```text
summary: valid (0 error(s), 0 warning(s), 28 file(s) checked)
```

`--json` 的输出结构（真实字段，数值随内容变化）：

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

#### `vstg pack` —— 打包内容

```sh
vstg pack <contentDir> -o <out.vstgpack> [--exclude <glob>]...
```

```sh
vstg pack my_game/Content -o build/content.vstgpack --exclude "*.md" --exclude "raw/**"
```

行为要点：收集 `contentDir` 下所有**普通文件**，用内容相对的 `/` 分隔路径；符号链接跳过；条目按路径字节序排序；载荷 4 字节对齐并用 0 填充；每条记录带 CRC-32；不写时间戳。因此同样的输入永远得到逐字节相同的归档。`--exclude` 可重复，`*` 不跨 `/`、`**` 跨 `/`、`?` 匹配一个字符；不含 `/` 的模式也会匹配文件名。

#### `vstg unpack` —— 解包

```sh
vstg unpack <pack> -o <directory>
```

```sh
vstg unpack build/content.vstgpack -o extracted/
```

写盘前会重新把每条路径当作“可能恶意”的输入校验一遍（不能是绝对路径、不能含 `..`、不能是 Windows 保留名等），所以归档在哪个平台解开都安全。

#### `vstg list` —— 列出条目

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

（示例输出，条目数量取决于你的内容。）`--json` 会把同样的信息输出成机器可读对象。

#### `vstg verify` —— 校验归档

```sh
vstg verify <pack> [--json]
```

检查项：magic、版本、`headerSize`、保留字段、索引偏移与大小、载荷对齐、每条记录的边界、重复或穿越不安全的路径、以及每条载荷的 CRC。有效返回 0，无效返回 1。

#### `vstg replay` —— 回放文件

```sh
vstg replay inspect <file.vstgreplay> [--json]
vstg replay verify  <file.vstgreplay> [--json]
vstg replay create-fixture -o <file.vstgreplay> [options]
```

- `inspect`：打印头部、旗标、seed、内容 id、难度、帧数、时长、载荷 CRC 状态、每个按键的使用帧数，最后是格式校验结果。文件结构性可读但不合法时仍能显示头部并返回 1。
- `verify`：只做校验，有效返回 0。
- `create-fixture`：生成确定性的合成回放，供测试/工具使用。常用选项：`--frames`（默认 600，最大 1,000,000）、`--seed`（支持 `0x` 前缀）、`--tick-rate`、`--difficulty`（0 Easy / 1 Normal / 2 Hard / 3 Lunatic）、`--scenario idle|mixed|cleared`、`--game-id` / `--stage-id` / `--character-id`（UTF-8 且不超过 32 字节）。

```sh
vstg replay create-fixture -o build/demo.vstgreplay --frames 900 --scenario mixed
vstg replay inspect build/demo.vstgreplay
```

#### `vstg shader` —— 编译 GLSL

```sh
vstg shader <file.vert|file.frag|file.comp> [-o <out.spv>] \
            [--embed-header <out.hpp> [--name <identifier>]]
```

`-o` 与 `--embed-header` 至少要给一个。编译器发现顺序：环境变量 `VSTG_SHADER_COMPILER`（完整可执行路径）→ `PATH` 上的 `glslc` → `glslangValidator` → `$VULKAN_SDK/bin` 下的同名程序。编译用“显式参数数组 + 无 shell”的方式调用，所以路径里有空格也不会出问题；编译结果会做基本体检（SPIR-V magic 是否为 `0x07230203`、长度是否为 4 的倍数）。

```sh
vstg shader shaders/triangle.vert -o build/triangle.vert.spv \
    --embed-header build/triangle_vert.hpp --name triangle_vert
```

生成的嵌入头文件里有 `namespace vstg::embedded::shaders`、`inline constexpr unsigned char triangle_vert[]` 和 `inline constexpr std::size_t triangle_vertSize`。找不到编译器返回 4，编译失败返回 5。

#### `vstg crc32` 与 `vstg version`

```sh
vstg crc32 content/game.json     # 打印一个 0x 前缀的小写 32 位值
vstg version                     # 等价于 vstg --version
```

### 2.8 退出码

| 退出码 | 含义 |
|---:|---|
| `0` | 成功 |
| `1` | 产物或内容未通过校验/验证（也用于内部错误） |
| `2` | 用法错误：参数不对、未知命令/选项、取值非法 |
| `3` | I/O 错误：文件/目录缺失、不可读、写入失败 |
| `4` | 缺少外部工具（找不到 GLSL 编译器） |
| `5` | 外部工具执行失败（着色器编译报错） |

这套退出码不是随手写的：库里的失败都用 `Error` 异常表示，异常携带 `ErrorKind` 类别，`exitCodeFor()` 负责把类别映射成上表的值（`Io→3`、`Usage→2`、`ExternalTool→4`、`Process→5`、`Format`/`Validation`/`Internal→1`）。写脚本时匹配退出码即可，不必解析英文错误消息。

### 2.9 测试套件

`ctest` 一共注册 10 个测试：8 个独立测试可执行文件，加 2 个 CLI 冒烟测试。

| 测试 | 覆盖什么 |
|---|---|
| `vstg_test_crc32` | 公开的 CRC-32 测试向量、流式与一次性计算、空输入 |
| `vstg_test_util` | UTF-8 校验、路径穿越安全规则、glob 匹配、slug、标识符、`safeJoin` |
| `vstg_test_pack` | 排序确定性、排除规则、头/索引布局、对齐、往返、CRC 损坏检测、畸形归档 |
| `vstg_test_replay` | 头部布局与 CRC、往返、统计、空回放、结构/语义拒绝、写入校验 |
| `vstg_test_validator` | 合法/非法 v1 夹具、跨引用、重复 id、孤儿文件、strict 模式、纹理、解析错误 |
| `vstg_test_scaffold` | 旧版 `ProjectScaffold` 的目录树、force 行为、自定义 id、打包往返 |
| `vstg_test_shader` | 编译器发现、真实 SPIR-V 编译与头文件嵌入、失败路径；没有编译器时自动跳过 |
| `vstg_test_project_generator` | 完整生成树、每个生成 JSON 的严格校验、确定性输出、非法 spec、Designer 非抛出 API、引擎 vendoring、布局预设 |
| `vstg_cli_version` | `vstg version` 能跑通 |
| `vstg_cli_help_init` | `vstg help init` 能跑通 |

测试不访问网络、不需要 GUI。`vstg_test_project_generator` 里还有一段“端到端集成”检查（配置并构建生成的项目、跑 `--smoke`），默认跳过，需要设置环境变量 `VSTG_TOOLCHAINS_RUN_INTEGRATION=1` 且有图形会话才执行。

### 2.10 第一次运行的四条提醒

1. **`vstg shader` 返回 4 不是 bug**：机器上确实没有 GLSL 编译器。装 shaderc/Vulkan SDK 或设置 `VSTG_SHADER_COMPILER` 即可。
2. **`ctest` 要指向构建目录**：用 `--test-dir <构建目录>`，不要站在源码目录里跑。
3. **CMake 太旧会在配置阶段直接报错**：工具链要求 3.21，生成的游戏项目要求 3.20。
4. **`validate` 的输入类型很重要**：内容根目录必须有 `game.json`；Designer 项目文件夹必须有 `project.vstg.json`；传单个 JSON 时会跳过跨文件检查。

**本章小结**

- 三条命令就能构建并跑通测试；产物是 `vstg` CLI 与 10 个 CTest 测试。
- 库可以被安装，并通过 `find_package(vstg_toolchains)` + `vstg::toolchains` 被任何 CMake 项目消费。
- 10 个子命令覆盖项目生成、校验、打包/解包/列表/验证、回放检查、着色器编译和 CRC-32。
- 退出码 `0`–`5` 是稳定的接口，来源于库里的 `ErrorKind` 映射。

## 3. 零基础预备知识（按需阅读）

本章导读：这一章不解释项目的具体代码，只把读代码时会反复遇到的概念讲清楚。你已经会的可以跳过；第一次接触 C++、命令行、二进制格式或 CMake 的读者，建议至少读 3.2、3.4、3.6 三节。

### 3.1 C++17 与 std::filesystem

整个工具链用 **C++17** 编写，`CMakeLists.txt` 里设置了 `CMAKE_CXX_EXTENSIONS OFF`，意思是只用标准 C++，不用编译器私有的扩展语法。项目里用到的 C++17 特性主要有：

- `std::filesystem::path`：表示文件系统路径。它比 `std::string` 多知道“什么是父目录、什么是扩展名、怎么拼接路径”，还能跨平台处理 `/` 与 `\`。项目在对外接口和内部实现里都尽量用它。
- `std::string_view`：只读的字符串“视图”，不复制字符，用来传递参数很省事。
- `enum class`：带作用域的枚举，例如 `ErrorKind::Io`，不会和别的枚举名字撞车。
- `[[nodiscard]]`：告诉编译器“这个函数的返回值不能丢”，例如 `PackFile::load()` 返回的对象如果被丢弃，编译器会提醒你。
- `inline constexpr` 变量：C++17 起可以在头文件里直接定义常量，例如回放格式的 `kReplayVersion`、`kReplayHeaderSize`。
- `namespace vstg::toolchains { ... }`：C++17 的嵌套命名空间写法。

`std::filesystem` 的错误处理有两种风格：抛异常（`std::filesystem::filesystem_error`）或者传 `std::error_code`。项目内部多处使用 `std::error_code` 的版本，再把错误包装成自己的 `vstg::toolchains::Error`，这样错误类别可控、可以映射成退出码。

### 3.2 一个命令行程序的结构

`src/main.cpp` 是一个标准“子命令式”命令行程序的样板，读它之前先记住这个骨架：

1. 把 `argv` 的每个参数搬进 `std::vector<std::string>`，后面处理起来更安全；
2. 看第一个参数是不是全局选项（`--help`、`--version`、`help`）；
3. 否则把第一个参数当子命令名，查一张“命令 → 处理函数”的分派表；
4. 每个 `commandXxx()` 函数自己解析剩下的参数、调用库、打印结果、返回退出码；
5. 顶层用 `try { ... } catch (const Error &e) { ... }` 兜底：把 `vstg: error: <消息>` 打到 stderr，再 `return exitCodeFor(e.kind())`。

参数解析也没有用第三方库，而是手写了一张 `OptionSpec` 表，描述“这个选项有没有长短名、要不要取值、能不能重复”。手写解析器的好处是零依赖、错误消息可以完全贴合本工具；代价是每个细节都要自己处理（重复选项、缺值、非法数字等）。

初学者可以先读 `main()` 的最后五十行——那是最完整的“入口 + 分派 + 错误处理”示例——再回头读各命令函数。

### 3.3 JSON 与“结构化校验”

内容文档全部是 JSON（JavaScript Object Notation）：对象 `{}`、数组 `[]`、字符串、数字、布尔值。它不允许注释，文件必须是 UTF-8。

本项目的“schema 校验”不是加载一份 JSON Schema 文件，而是在 C++ 里逐字段手工检查：字段是否存在、类型对不对（字符串还是对象）、数值范围、枚举取值、数组形状、跨文件引用是否存在、有没有重复 id 等。检查结果不是简单的 true/false，而是一组**诊断信息（diagnostic）**：

```text
error [schema.missingField] Content/stages/stage_01.json#/waves/0/pattern: required field "pattern" is missing
```

每一行包含：严重级别（error / warning / info）、稳定的诊断代码（`schema.missingField`，脚本应该匹配它而不是匹配人类可读的消息）、文件路径、JSON 指针（`#/waves/0/pattern` 这种“这个文档里哪个位置”的定位写法，规范名是 RFC 6901）和说明文字。一次运行会收集所有问题而不是遇到第一个就停，这是“报告式”API 的设计目标。

为什么区分 error 和 warning：error 是真正让内容不可用的问题；warning 是“可疑但可能是有意的”，例如文件名与 id 不一致、有文档没有被引用；`--strict` 会把 warning 也当作失败。

### 3.4 二进制格式：小端序、对齐、CRC-32

工具链要处理两种二进制文件：`.vstgpack` 归档和 `.vstgreplay` 回放。读它们的代码前需要四个概念：

- **字节与整数宽度**：`u16` 是 2 字节无符号整数，`u32` 是 4 字节，`i64` 是 8 字节有符号整数。`src/detail/bytes.hpp` 提供了 `appendU16`/`readU32` 这类小工具，把整数按字节写进 `std::vector<std::uint8_t>`。
- **小端序（little-endian）**：多字节整数存盘时，低位字节在前。这样同一份文件在 x86、ARM 上读出来是同一个数；格式文档里的“所有整数都是 little-endian”说的就是这件事。
- **magic（魔数）**：文件开头的固定字节，用来一眼认出格式。`.vstgpack` 开头是 ASCII `VSTGPACK`，`.vstgreplay` 开头是 `VSTGRPLY`。读文件时先检查 magic，不对就直接报“不是这种格式”。
- **对齐（alignment）**：让后面的数据从一个“4 的倍数”位置开始，方便读取。打包器在载荷之间插入 0 字节填充，并规定填充必须全为 0——这样同样的输入才能得到逐字节相同的输出。

**CRC-32** 是一种快速校验和（cyclic redundancy check）：把一段字节按位“除”一个固定的多项式，得到一个 32 位值。它能发现传输或存储中的大部分随机损坏。本项目用的是 IEEE 802.3 的 CRC-32（和 zlib、PNG 相同的多项式 `0xEDB88320`），两个好记的测试值是：空输入等于 `0x00000000`，字符串 `"123456789"` 等于 `0xCBF43926`。归档的每条载荷和回放的输入区都带 CRC，读回时重新计算并比对，不一致就报告“数据损坏”。

### 3.5 调用外部程序

`vstg shader` 要调用系统里的 GLSL 编译器，这是工具链里唯一会启动别的进程的地方。实现上有两个关键决定：

1. **不用 shell。** 不是把命令拼成一个字符串交给 `sh -c`，而是把可执行文件和参数数组直接交给操作系统：POSIX 上用 `fork` + `execvp`，Windows 上用 `CreateProcessA` 并按 MSVCRT 规则给参数加引号。这样路径里有空格、引号、`&` 等字符时行为仍然是确定的，也不会有命令注入问题。
2. **只捕获、不猜测。** 子进程的标准输出和标准错误合并捕获，进程退出后读回文本；启动失败或退出码非 0 时，把编译器的输出附在错误消息里抛 `ErrorKind::Process`。

课堂式的说明：这类“跑外部命令”的代码一般还要考虑环境变量（这里查 `VSTG_SHADER_COMPILER`）、搜索路径（先 `PATH` 再 `$VULKAN_SDK/bin`）和超时。**本项目没有实现超时**，子进程会一直等到退出——对编译这种短任务够用，但如果外部程序卡死，调用也会卡住。这是一个可以理解的取舍，读代码时知道即可。

### 3.6 CMake：目标、安装与包导出

如果你没写过 CMake，只需要先建立这四个认识：

- **目标（target）** 是构建的基本单位。`add_library(vstg_toolchains ...)` 创建一个库目标，`add_executable(vstg ...)` 创建一个可执行目标。目标自己带着“我有哪些源文件、我的头文件在哪、我的编译选项是什么”。
- **PUBLIC / PRIVATE 的包含目录** 决定依赖会传播给谁。`target_include_directories(vstg_toolchains PUBLIC include ...)` 意味着链接它的项目也能 `#include <vstg/toolchains/pack_file.hpp>`；PRIVATE 则只有库自己能用。
- **生成器表达式** `$<BUILD_INTERFACE:...>` 与 `$<INSTALL_INTERFACE:...>`：构建树里引用源码目录的 `include/`，安装后引用安装前缀的 `include/`。这是同一个目标既能直接构建又能被安装导出的关键。
- **包导出与 find_package**：`install(TARGETS ... EXPORT ...)` 记录目标信息，`configure_package_config_file` 和 `write_basic_package_version_file` 生成两个配置文件。别的项目写 `find_package(vstg_toolchains CONFIG)` 时，CMake 找到 `vstg_toolchainsConfig.cmake`，它再加载 `vstg_toolchainsTargets.cmake`，于是 `vstg::toolchains` 这个目标就可用了。

再补两个小概念：`ALIAS`（`add_library(vstg::toolchains ALIAS vstg_toolchains)`）让同一个目标有两个名字，`vstg::` 前缀是“导出的第三方包”的常见约定；`GNUInstallDirs` 提供 `CMAKE_INSTALL_BINDIR`、`CMAKE_INSTALL_LIBDIR` 这类标准安装目录变量，避免在 Windows 上把库装到 `lib` 这种不合适的目录。

### 3.7 什么叫“可自构建的生成项目”

`vstg init` 生成的东西，初学者容易误以为是“模板文件复制”。实际上它是一个完整的、能独立构建的 C++ 项目：

- 有自己的 `CMakeLists.txt`：查找引擎源码树、`add_subdirectory` 引擎、编译 `Source/` 里的游戏、输出到 `Builds/{preset}/bin/`；
- 有 `CMakePresets.json`（debug / release 两套预设）和 `scripts/build.sh|.bat`、`run.sh|.bat`（先检查 cmake 是否存在、失败就大声退出）；
- 有 `cmake/ProjectDefaults.cmake`：记录生成时使用的引擎路径，作为找不到引擎时的兜底；
- 有 `Content/`（schema v2 内容 + PNG 贴图 + WAV 音乐）和 `Source/`（调用引擎公开头文件的 C++17 游戏）；
- 有 `project.vstg.json`：Designer 打开项目时认的入口。

“自构建”意味着：只要机器上有 C++17 编译器、CMake 3.20+ 和引擎源码（或项目里 vendored 的引擎副本），进入目录执行 `scripts/build.sh` 就能编译出游戏，不需要工具链仓库在场。生成的 CMake 里查找引擎的顺序写在文件头注释里：`-DVSTG_ENGINE_DIR` → 环境变量 → 记录的默认路径 → `vendor/` 副本。

### 3.8 读这套代码的顺序

建议的顺序，和本书第 6 章的组织一致：

1. 第 4 章的地图 → 明确“哪个目录管什么”；
2. 公共头文件 `include/vstg/toolchains/*.hpp` → 先看接口，不必急着看实现；
3. 挑一个最小但完整的业务线读通：建议 `crc32` → `pack_file` → `replay_file`；
4. 再读 `content_validator.cpp`（最大的文件，也是最贴近“内容”的部分）；
5. 然后读 `project_generator.cpp` 及其 `detail/` 实现（生成器，体量大但结构清楚）；
6. 最后读 `main.cpp`，把“库”和“命令行”接起来。

### 3.9 常用 C++ 语法速查

下面这张表不是 C++ 教程，而是一份“读本项目时扫一眼”的速查表。每个例子都来自仓库里的真实代码（可能做了截短）。

| 语法 | 一句话解释 | 本项目的例子 |
|---|---|---|
| `std::filesystem::path` | 表示路径，支持拼接、取父目录、取扩展名 | `std::filesystem::path directory;`（`ProjectGenerationOptions`） |
| `std::string_view` | 只读、不复制字符的字符串参数类型 | `std::string_view relativePath`（`path_util.hpp`） |
| `std::uint8_t` / `std::uint32_t` | 固定宽度的无符号整数，二进制格式必须用它 | `std::uint32_t crc32`（`PackFile::Entry`） |
| `std::vector<std::uint8_t>` | 字节数组，用来装序列化结果 | `std::vector<std::uint8_t> serialize() const;`（`pack_file.hpp`） |
| `enum class` | 带作用域的枚举，避免重名 | `enum class ErrorKind { Io = 0, … }`（`error.hpp`） |
| `[[nodiscard]]` | 返回值不允许被悄悄丢弃 | `[[nodiscard]] static PackFile load(...)`（`pack_file.hpp`） |
| `inline constexpr` | 头文件里定义编译期常量 | `inline constexpr std::uint16_t kReplayVersion = 1;`（`replay_file.hpp`） |
| `static` 成员函数 | 属于类型、不需要对象就能调用 | `static PackFile buildFromDirectory(...)` |
| `throw` / `try` / `catch` | 抛出与捕获异常 | `throw Error(ErrorKind::Usage, "...")`；`catch (const Error &error)`（`main.cpp`） |
| `std::move` | 把对象“搬走”而不是复制，避免大数组拷贝 | `const ReplayFile replay(std::move(header), makeFixtureInputs(frames, scenario));`（`main.cpp`） |
| `auto` | 让编译器推导类型 | `const auto *bytes = static_cast<const std::uint8_t *>(data);`（`detail/bytes.hpp`） |
| `static_cast<T>` | 显式的、受检查的类型转换 | `static_cast<std::uint8_t>(value & 0xFFu)`（`detail/bytes.hpp`） |
| `std::error_code` | 不抛异常的错误码风格 | `std::filesystem::exists(path, error)` |
| 范围 `for` | 遍历容器 | `for (const Diagnostic &diagnostic: diagnostics_)`（`diagnostics.cpp`） |
| lambda | 就地写的小函数，常用于校验逻辑 | `const auto readReferenceList = [&](const char *key, Kind target, const char *label)`（`content_validator.cpp`） |
| `namespace a::b { }` | C++17 的嵌套命名空间定义 | `namespace vstg::toolchains { ... }` |

看到不认识的写法时，先查这张表；表里没有的再查 C++ 参考手册。注意本项目**没有**用宏来包装控制流、没有用第三方模板元编程，语法风格相当克制。

**本章小结**

- 工具链只用 C++17 标准库特性：`filesystem`、`string_view`、`enum class`、`[[nodiscard]]`、`inline constexpr`。
- 命令行程序是“解析参数 → 分派子命令 → 调库 → 按错误类别返回退出码”的经典结构，没有第三方解析库。
- 内容校验是手工编写规则并输出带稳定代码、JSON 指针、严重级别的诊断报告；`--strict` 把警告升级为失败。
- 二进制格式的四个关键词：小端序、magic、对齐、CRC-32；外部工具调用用“显式参数数组、无 shell”的方式实现。
- CMake 的目标、PUBLIC/PRIVATE、生成器表达式和包导出，是这套库能被 `find_package` 消费的基础；“生成项目”之所以叫自构建，是因为它带齐了 CMake、脚本、源码和内容。
- 3.9 的语法速查表把代码里最常见的 C++ 写法集中列出，读第 6 章时可以随时回查。

## 4. 目录地图

本章导读：这一章给你两张地图——一张是“文件放在哪”，一张是“这些文件和 Designer、engine 是什么关系”。本节的路径都相对于工具链仓库根目录 `toolchain/`，除非特别说明。

### 4.1 一张目录树

```text
toolchain/
├── CMakeLists.txt                 项目定义、版本、选项、库与 CLI 目标、安装/导出规则
├── cmake/
│   ├── version.hpp.in             版本头文件模板（配置阶段生成 version.hpp）
│   └── vstg_toolchainsConfig.cmake.in   find_package 时加载的包配置
├── include/vstg/toolchains/       公共、可安装的头文件（对外契约）
├── src/                           库的实现（不对外），以及 main.cpp（CLI）
│   └── detail/                    内部实现细节（bytes、process、生成器的四块模板代码）
├── tests/                         CTest 测试套件 + fixtures/ 夹具数据
├── third_party/nlohmann/          捆绑的 json.hpp 与 MIT 许可证
├── third_party/README.md          第三方依赖来源与升级说明
├── README.md                      最完整的参考手册（功能、构建、CLI、格式、测试、发布）
├── LICENSE                        MIT 许可证
└── .gitignore                     忽略构建产物、归档、回放、SPIR-V 等
```

### 4.2 公共头文件（`include/vstg/toolchains/`）

这些头文件会随安装规则被复制到安装前缀的 `include/` 下，是工具链对外的契约。

| 文件 | 行数（约） | 作用 |
|---|---:|---|
| `content_validator.hpp` | 97 | `ContentValidationOptions`、`ValidationReport`、`ContentValidator`：校验内容或单个文档 |
| `crc32.hpp` | 50 | `Crc32` 类与 `crc32()` 自由函数：CRC-32/IEEE，支持流式更新 |
| `diagnostics.hpp` | 83 | `Severity`、`Diagnostic`、`DiagnosticReport`：所有校验收敛到的报告模型 |
| `error.hpp` | 59 | `ErrorKind`（7 类）、`Error` 异常、`exitCodeFor()` 退出码映射 |
| `export.hpp` | 19 | `VSTG_TOOLCHAINS_API` 的导出/导入宏（共享库构建时需要） |
| `file_util.hpp` | 35 | `readFileBytes`、`writeFileBytes` 等原子文件读写 |
| `pack_file.hpp` | 148 | `PackFile`：`.vstgpack` v1 编解码、构建、校验、解包 |
| `path_util.hpp` | 61 | 路径穿越安全、`safeJoin`、glob 匹配、递归收集普通文件 |
| `project_generator.hpp` | 253 | `ProjectGenerator`、`generateProject`、`ProjectSpec`、`ProjectGenerationOptions` |
| `project_scaffold.hpp` | 75 | 旧版 `ProjectScaffold`（只生成最小 v1 内容树，保留兼容） |
| `replay_file.hpp` | 187 | `ReplayFile`、`ReplayHeader`、`ReplayInput`、按键与旗标常量 |
| `shader_compiler.hpp` | 104 | `ShaderCompiler`：发现外部编译器、编译 GLSL、生成嵌入头 |
| `string_util.hpp` | 52 | UTF-8 校验、`slugify`、`sanitizeIdentifier`、十六进制/时间格式化 |
| `version.hpp`（构建时生成） | 23（模板） | `versionMajor/Minor/Patch`、`versionString` |

读公共头文件时注意两点：每个类/函数的注释都写明了会抛哪种 `ErrorKind`；多数查询型接口返回 `DiagnosticReport` 而不是抛异常，因为“内容有问题”是正常结果，不是程序错误。

### 4.3 实现文件（`src/`）

| 文件 | 行数（约） | 角色 |
|---|---:|---|
| `main.cpp` | 1,285 | `vstg` CLI：帮助文本、手写参数解析、命令分派、JSON 输出、退出码 |
| `content_validator.cpp` | 2,949 | 最大的文件：schema v2/v1 的全部校验规则与跨文件检查 |
| `project_generator.cpp` | 642 | 项目生成器的入口：spec 校验、身份生成、目录编排、引擎 vendoring |
| `pack_file.cpp` | 408 | `.vstgpack` 读写、确定性构建、CRC 校验、解包 |
| `replay_file.cpp` | 543 | `.vstgreplay` 读写、头部/记录编码、统计、校验 |
| `shader_compiler.cpp` | 312 | 编译器发现、子进程调用、SPIR-V 体检、嵌入头生成 |
| `project_scaffold.cpp` | 356 | 旧版最小内容脚手架 |
| `path_util.cpp` | 249 | 安全路径规则、glob 实现、目录遍历 |
| `string_util.cpp` | 169 | UTF-8、slug、标识符、格式化工具 |
| `file_util.cpp` | 133 | 原子写（临时文件 + rename）、读写封装 |
| `diagnostics.cpp` | 125 | 诊断报告计数、JSON/文本渲染 |
| `error.cpp` | 66 | `Error` 实现、`ErrorKind` 名字、退出码映射 |
| `crc32.cpp` | 51 | CRC-32 查表与增量计算 |
| `src/detail/bytes.hpp` | 73 | 小端序读写字节的小工具（内部头，不安装） |
| `src/detail/process.hpp` / `.cpp` | 31 / 225 | 极简子进程运行器：显式 argv、合并捕获输出、无 shell |
| `src/detail/project_generator_detail.hpp` | 76 | 生成器内部各分块之间的接口约定 |
| `src/detail/project_generator_content.cpp` | 1,443 | 生成 schema v2 的各类 JSON 文档内容 |
| `src/detail/project_generator_source.cpp` | 1,929 | 生成 `Source/` 里的 C++ 游戏源码 |
| `src/detail/project_generator_build.cpp` | 755 | 生成 CMake、预设、脚本、README、`.gitignore` |
| `src/detail/project_generator_assets.cpp` | 502 | 程序化生成起始 PNG 贴图与 WAV 音频 |

行数只是帮你判断“哪个是大部头”，不必当准确值背下来。真正的重点在第 6 章：每个文件解决什么问题、关键函数怎么协作。

### 4.4 测试与夹具（`tests/`）

- `tests/CMakeLists.txt`：定义测试辅助库 `vstg_test_support`、8 个测试可执行文件，以及 2 个 CLI 冒烟测试；把夹具目录通过编译定义 `VSTG_TEST_FIXTURES_DIR` 传给测试。
- `tests/test_harness.hpp` / `.cpp`：不依赖第三方框架的迷你测试工具（断言、计数、失败输出）。
- 8 个 `test_*.cpp`：crc32、util、pack、replay、validator、scaffold、shader、project_generator。
- `tests/fixtures/`：三类内容夹具（`valid_content`、`invalid_content`、`warnings_content`）、单文档的非法 JSON（`invalid/`）、两个着色器源文件（`shaders/triangle.vert`、`broken.vert`）。二进制产物不放进仓库，测试运行时在临时目录生成。

### 4.5 `cmake/` 与 `third_party/`

- `cmake/version.hpp.in`：`configure_file(@ONLY)` 的模板，把 CMake 里的版本变量展开成 C++ 头文件。
- `cmake/vstg_toolchainsConfig.cmake.in`：只有三行的包配置模板——加载 targets 文件、调用 `check_required_components`。
- `third_party/nlohmann/json.hpp`：单头文件 JSON 库，被校验器、生成器、诊断输出使用。
- `third_party/README.md`：记录版本（3.11.3）、许可证（MIT）、为什么 vendored（离线构建、无系统包）以及升级步骤。

### 4.6 和 Designer、engine 的关系

| 关系 | 具体表现 |
|---|---|
| 与 Designer（内嵌） | Designer 仓库把 `toolchain/` 作为 git 子模块，用 `add_subdirectory(toolchain EXCLUDE_FROM_ALL)` 编入库；`designer/framework/project/Project.cpp` 调 `vstg::toolchains::generateProject()`，`designer/framework/validation/ValidationService.cpp` 用 `ContentValidator` 在进程内校验；Designer 的“关于”里显示的版本来自工具链传回父作用域的 `VSTG_TOOLCHAIN_VERSION` |
| 与 engine（格式与数据模型） | 内容 schema 由引擎的 `engine/include/vstg/data/Types.hpp`、`ContentDatabase.hpp` 定义；生成项目里的游戏只使用引擎公开头文件；`.vstgreplay` 的 160 字节布局在引擎的 `engine/src/replay/Replay.cpp` 里也有一份独立实现（负责录制/播放），两边必须保持同一格式 |
| 与 CLI 使用者（独立） | 安装后只有 `vstg` 可执行文件 + 公共头文件 + 静态/共享库；CI 或第三方工具不需要 Qt、引擎或 Vulkan |

一个容易混淆的点：工具链**不编译游戏本身**。它生成一个项目，项目自己用 CMake 构建；工具链只负责“把构建所需的一切正确写出来”。

### 4.7 构建目录里有什么

源码目录之外，CMake 会在构建目录里生成一批文件。认识它们能帮你回答“库在哪、生成的版本头在哪、测试在哪”：

```text
<构建目录>/
├── vstg                          CLI 可执行文件
├── libvstg_toolchains.a          静态库（共享构建时为 .so / .dylib；Debug 构建文件名带 d 后缀）
├── generated/vstg/toolchains/version.hpp   配置阶段生成的版本头文件
├── vstg_toolchainsConfig.cmake             构建树里的包配置（供 find_package 使用）
├── vstg_toolchainsConfigVersion.cmake
├── vstg_toolchainsTargets.cmake            导出的目标信息
├── tests/vstg_test_*             每个测试一个可执行文件
├── CMakeCache.txt  CMakeFiles/   CMake 自己的缓存与中间文件
└── Testing/                      ctest 的运行记录
```

两个容易踩的细节：Debug 构建的库文件名带 `d` 后缀（来自 `CMAKE_DEBUG_POSTFIX`），链接时看到的 `libvstg_toolchainsd.a` 不是笔误；多配置生成器（如 Visual Studio）会把可执行文件放进 `<构建目录>/<配置>/` 子目录，命令行和 `ctest` 都要用 `--config` / `-C` 指定配置。

**本章小结**

- 公共头文件 13 个，加上构建时生成的 `version.hpp`；它们是对外契约，`src/` 里的实现全部不安装。
- `src/` 按业务分成几条线：校验、打包、回放、着色器、生成器、脚手架、通用工具；`detail/` 是内部实现细节。
- `tests/` 是 8 个独立测试 + 2 个 CLI 冒烟测试，夹具分为合法、非法、告警三类。
- 工具链与 Designer 是“内嵌复用”关系，与 engine 是“同一内容模型 + 同一回放格式”的关系，与外部使用者是“可安装的库 + CLI”的关系。
- 构建目录里的 CLI、库、生成的版本头、构建树包配置和测试都是可预期的位置，找产物时按 4.7 的清单核对。

## 5. 总体架构与数据流

本章导读：这一章把“库和 CLI 怎么分层、有哪几个子系统、错误和诊断怎么表达、格式长什么样、生成项目的流水线是什么”串起来。读完后你应该能在脑中画出从一条命令到最终产物的完整路径。

### 5.1 分层图

```text
┌──────────────────────────────────────────────────────────────┐
│ 命令行层      src/main.cpp  （帮助、参数解析、分派、打印、退出码） │
├──────────────────────────────────────────────────────────────┤
│ 公共 API 层   include/vstg/toolchains/*.hpp                   │
│   ProjectGenerator  ContentValidator  PackFile  ReplayFile    │
│   ShaderCompiler  ProjectScaffold  Crc32  路径/字符串/文件工具  │
├──────────────────────────────────────────────────────────────┤
│ 实现层        src/*.cpp  （规则、编解码、模板生成）              │
│   内部细节    src/detail/ （bytes、process、生成器分块实现）     │
├──────────────────────────────────────────────────────────────┤
│ 基础层        C++17 标准库 + vendored nlohmann/json             │
│               （需要时）操作系统子进程 API：fork/exec、CreateProcess │
└──────────────────────────────────────────────────────────────┘
```

从上到下是“依赖方向”：命令行依赖公共 API，公共 API 依赖实现，实现只依赖标准库和内部工具。反过来不允许——库不知道命令行的存在。

### 5.2 两个构建目标：库与 CLI

- **`vstg_toolchains`**：唯一的公共库目标，默认静态库，`BUILD_SHARED_LIBS=ON` 时变共享库；导出名 `vstg::toolchains`；`VERSION` 与 `SOVERSION` 取自项目版本。
- **`vstg`**：只包含 `src/main.cpp` 的可执行目标，链接 `vstg::toolchains`；作为子项目时默认不构建。

其余目标都是辅助：`vstg_test_support`（测试辅助静态库）和 8 个测试可执行文件。这种“一个库 + 一层薄 CLI”的结构意味着：库的 API 就是 CLI 的能力上限，CLI 不应该有库做不到的功能。

### 5.3 子系统一览表

| 子系统 | 公共入口 | 主要实现 | 产物/行为 |
|---|---|---|---|
| 项目生成 | `generateProject()`（非抛出）、`ProjectGenerator::generate()`（抛出） | `project_generator.cpp` + `detail/project_generator_*.cpp` | 一个完整项目目录（清单、Content、Source、CMake、脚本、README、可选 vendor 引擎） |
| 内容校验 | `ContentValidator::validate()` | `content_validator.cpp` | `ValidationReport`（诊断列表 + 文件计数 + strict 标记） |
| 归档 | `PackFile` | `pack_file.cpp` | `.vstgpack` 字节串/文件；`DiagnosticReport` 验证报告 |
| 回放 | `ReplayFile` | `replay_file.cpp` | `.vstgreplay` 字节串/文件；头部、统计、验证报告 |
| 着色器 | `ShaderCompiler` | `shader_compiler.cpp` + `detail/process.cpp` | `.spv` 文件与/或 C++ 嵌入头；SPIR-V 字节 |
| 旧脚手架 | `ProjectScaffold::create()` | `project_scaffold.cpp` | 最小 v1 内容树（历史兼容） |
| 通用工具 | `Crc32`、`DiagnosticReport`、`path_util`、`string_util`、`file_util` | `crc32.cpp`、`diagnostics.cpp`、`path_util.cpp` 等 | 被上面所有子系统复用 |
| 错误模型 | `Error` / `ErrorKind`、`exitCodeFor()` | `error.cpp` | 统一异常类型与进程退出码 |

### 5.4 诊断与错误模型

工具链有**两条并行的错误通道**，理解它们非常重要：

1. **内容/文件层面的问题用报告（`DiagnosticReport`）**：一条诊断包含严重级别、稳定代码、文件、JSON 指针、消息。校验、归档验证、回放验证都返回报告而不是抛异常，因为“内容有一百个错误”是正常业务结果，调用方需要看全部问题。报告可以 `toText()` 给人看，也可以 `toJson()` 给脚本看。严重级别有三档：`info` 永远不影响结果，`warning` 只在 strict 模式失败，`error` 总是失败。
2. **程序层面的失败用异常（`Error` + `ErrorKind`）**：读不了文件、格式结构错到无法解析、参数不合法、外部工具缺失/失败、内部不变量被破坏。异常带一个类别，CLI 用 `exitCodeFor()` 映射成 `0`–`5` 的退出码；嵌入方（比如 Designer）可以按类别决定怎么提示用户。

两条通道的分工可以记成一句话：**“用户的内容不对”走报告，“程序没法继续”走异常**。比如 `PackFile::load()` 遇到截断的头会抛 `ErrorKind::Format`（连解析都无法开始），但载荷 CRC 不符不在这里抛——`load()` 成功后调用 `verify()` 才逐条报告 CRC 问题。

### 5.5 四种数据格式的摘要

| 格式 | 版本 | 关键内容 | 由谁写/读 |
|---|---|---|---|
| 内容文档（schema v2） | `formatVersion: 2` | 每种文档一个 JSON：`id` + 与引擎结构体成员同名的 camelCase 字段；`LocalizedText` 是“语言 → 文本”的对象；`Color` 是 4 个 `[0,1]` 数字，`Vec2` 是 `[x,y]`，`Rect` 是 `[x,y,w,h]`；文档按类型放在 `characters/`、`backgrounds/`、`dialogue/`、`danmaku/`、`stages/`、`screens/`、`stories/`、`fonts/`、`audio/`、`spellcards/`、`config/`、`bullets/*/` 等目录 | 引擎定义模型；Designer 编辑；工具链校验与生成 |
| 项目清单 `project.vstg.json` | `formatVersion: 1` | `projectId`（UUID）、本地化的 `name`、`contentRoot`、`sourceRoot`、`enginePath`、`vendoredEngine`、`locales`、`defaultLocale` 等 | 生成器写；Designer 打开项目时读；校验器校验 |
| `.vstgpack` | v1 | 28 字节固定头（magic `VSTGPACK`、版本、条目数、头大小、索引偏移/大小、保留字段）；载荷 4 字节对齐；索引每条为 `u16 pathLength` + 路径字节 + `u32 offset/size/crc32`；全部小端序 | 工具链读写/校验；分发/归档用 |
| `.vstgreplay` | v1 | 160 字节固定头（magic `VSTGRPLY`、版本、flags、创建时间、seed、tickRate、帧数、难度、关卡序号、三个 ≤32 字节的 id、初始分、载荷 CRC），后接恰好 `frameCount` 条 8 字节输入记录（`u32 buttons` + `i8 axisX` + `i8 axisY` + `u16 reserved`） | 工具链读写/校验/生成测试回放；引擎负责实际重放 |

细节（字段偏移、保留位必须为 0、路径安全规则等）会在第 6 章对应的代码章节展开；这里先记住四种格式各自解决什么问题和它们的版本号。

### 5.6 生成项目流水线

`vstg init` / Designer 新建项目最终都走同一条流水线（入口不同，后半段完全相同）：

```text
ProjectSpec / ProjectGenerationOptions
        │  校验：目录、name、locale、tickRate、layout、模板名
        ▼
身份确定：projectId（UUID v4）、gameId（由名字 slug 化）、可执行文件名
        ▼
写清单：project.vstg.json
        ▼
写内容：Content/ 下各类 schema v2 JSON（starter 模板多、empty 模板少）
        ▼
写源码：Source/*.cpp|.hpp（调用引擎公开 API 的游戏外壳）
        ▼
写构建：CMakeLists.txt、CMakePresets.json、cmake/ProjectDefaults.cmake、scripts/*
        ▼
写素材：程序化生成的 PNG 贴图与 WAV 音乐（starter 模板）
        ▼
（可选）复制引擎源码到 vendor/VulkanSTG_Engine
        ▼
结果：ProjectOutput / ProjectGenerationResult（文件列表、路径、id）
```

同样的 spec 永远生成逐字节相同的项目（除随机生成的 UUID 外，所有内容都是确定的），所以可以用“生成两次、比较目录”来做回归测试。

### 5.7 依赖规则

- **公共头文件不依赖第三方**：安装出去的 `include/vstg/toolchains/*.hpp` 只包含 C++17 标准库和同目录的其他工具链头文件；`nlohmann/json` 只出现在实现里，消费者不需要它。
- **库不依赖 Qt / engine / Vulkan**：这是刻意的设计，让工具链能被 CI、脚本、第三方工具独立使用。
- **`src/detail/` 不安装**：`bytes.hpp` 注明“not installed”，`process.hpp` 注明“Not installed”；它们是可以自由重构的内部细节。
- **生成项目不引用工具链**：生成出来的 CMake、源码、脚本里不出现工具链仓库的任何路径；只依赖引擎源码树（或 vendored 副本）。
- **外部依赖只有两个**：vendored 的 nlohmann/json，以及可选的 GLSL 编译器（只在 shader 命令运行时需要）。

### 5.8 一次命令的完整数据流（以 `vstg validate` 为例）

1. `main()` 收到 `argv`，把 `validate <路径> --strict` 分派给 `commandValidate()`。
2. 参数解析器识别出位置参数 1 个、`--strict` 开关；参数不合法就抛 `ErrorKind::Usage`（退出码 2）。
3. 构造 `ContentValidationOptions`，把 `strictWarnings` 设为 true；构造 `ContentValidator`。
4. `validate(path)` 先判断路径类型：普通文件 → 单文档检查；目录 → 内容根检查；都不存在 → 抛 `ErrorKind::Io`（退出码 3）。
5. 内容根检查：读 `game.json`，按文档类型扫描目录，每读到一个 JSON 就先做解析和 schema 校验，再收集跨文件引用。
6. 所有问题进入同一个 `DiagnosticReport`；包装成 `ValidationReport`（含 `filesChecked`、`strict`）。
7. CLI 选择 `toText()` 或 `toJson()` 打印；`report.valid()` 为真返回 0，否则返回 1。
8. 如果中途出现程序级失败（例如读文件时的 I/O 错误），异常一路抛到 `main()` 的 `catch`，打印 `vstg: error: ...` 并返回 `exitCodeFor(kind)`。

### 5.9 一次失败的分层旅行：错误如何变成退出码

把同一次失败的完整路径走一遍，能同时理解错误模型、分层和退出码三件事。

| 失败场景 | 下层如何报告 | CLI 收到什么 | 最终退出码 |
|---|---|---|---|
| 内容里有一个非法颜色 | 校验器把问题加进 `DiagnosticReport`，`ValidationReport::valid()` 为 false | 正常返回的报告对象 | `1` |
| `vstg validate` 的路径根本不存在 | `ContentValidator` 抛 `Error(ErrorKind::Io, …)` | 异常 | `3` |
| 参数少写了一个位置参数 | 参数解析器抛 `Error(ErrorKind::Usage, …)` | 异常 | `2` |
| 机器上没有 GLSL 编译器 | `ShaderCompiler` 抛 `Error(ErrorKind::ExternalTool, …)` | 异常 | `4` |
| `glslc` 退出码非 0 | 子进程封装抛 `Error(ErrorKind::Process, …)`，附编译器输出 | 异常 | `5` |
| 某个未被预期的 C++ 异常 | 顶层 `catch (const std::exception &)` 兜底 | 打印 `vstg: internal error:` | `1` |

这张表说明三件事。第一，**错误的分类发生在最了解情况的层**：校验器知道这是内容问题，子进程封装知道这是工具失败，它们只需要选对 `ErrorKind`。第二，**只有 CLI 知道退出码**：`exitCodeFor()` 是库的公共函数，但把类别映射成数字是命令行的职责。第三，**报告和异常并不冲突**：同一个命令可能先返回报告（内容问题），再在中途抛异常（程序问题），CLI 分别处理。

**本章小结**

- 架构是“薄 CLI → 公共 API → 实现 → 标准库/系统调用”的四层依赖链，库不反向依赖 CLI。
- 八个子系统各有明确的产物；公共 API 是能力的唯一边界。
- 错误模型分两条通道：内容问题走 `DiagnosticReport`（可全量收集、可 JSON 化），程序失败走 `Error` + `ErrorKind`（映射退出码）。
- 四种格式分别是内容 schema v2、项目清单 v1、`.vstgpack` v1、`.vstgreplay` v1，各自有明确的版本与布局。
- 生成项目的流水线是确定性的：清单 → 内容 → 源码 → 构建文件 → 素材 →（可选）vendoring，生成结果不依赖工具链仓库。
- 5.9 用一张表把“失败发生在哪一层、被包装成什么、最终退出码是多少”串了起来；记住“下层分类、顶层映射”即可。


## 6. 代码详解

前五章建立了对工具链的宏观认识，本章开始读代码。代码分三层：`include/vstg/toolchains/` 下的 13 个公共头文件（库对外的接口声明）、`src/` 下的实现文件、以及把库组装成 `vstg` 命令的 `src/main.cpp`。6.1 认识公共头文件，6.2 拆解 CLI；6.3 之后讲各 `.cpp` 的实现、项目生成器细节与测试。建议先建立「有哪些能力、谁在用」的地图，再看命令如何调用它们。

三个词先说清楚：

- **库（library）**：把一批函数编译成一个二进制文件（`.a`/`.lib` 静态库，或 `.so`/`.dll` 动态库），其他程序「链接（link）」它之后就能调用。库分成「声明」和「实现」两部分：头文件写「有哪些函数、参数和返回值是什么」，`src/*.cpp` 写「具体怎么做」。
- **API（Application Programming Interface，应用程序编程接口）**：库对外承诺可用的类型和函数，即 `include/vstg/toolchains/` 里声明的一切；`src/detail/` 不安装、不算 API。
- **CLI（Command-Line Interface，命令行界面）**：在终端里用一行命令操作的程序，例如 `vstg pack content -o out.vstgpack`。它把终端里敲的字符变成函数调用，再把结果显示回终端。

本章所有路径都相对 `toolchain/` 仓库根，例如 `include/vstg/toolchains/pack_file.hpp`、`src/main.cpp`。代码片段均摘自真实源码，较长的片段用 `…` 表示省略。

### 6.1 `include/vstg/toolchains` 公共头文件

本章导读：这一节把 13 个头文件按「约定层 → 通用工具 → 数据格式 → 业务能力」四组读完。每个头文件回答三件事：为哪个子系统提供入口、声明了哪些类型和函数、被 CLI 或 Designer 的哪一处调用。头文件像一份「合同」，先理解合同，再看 6.3 起的 `.cpp` 会轻松很多。

先看全景。下表按依赖关系排列（越靠上越基础），行数取自当前仓库：

| 文件 | 行数 | 分组 | 一句话角色 |
|---|---|---|---|
| `include/vstg/toolchains/export.hpp` | 19 | 约定 | 定义导出宏 `VSTG_TOOLCHAINS_API` |
| `include/vstg/toolchains/error.hpp` | 59 | 约定 | 统一异常 `Error` 与错误分类 `ErrorKind` |
| `include/vstg/toolchains/diagnostics.hpp` | 83 | 约定 | 诊断条目与可聚合的报告 `DiagnosticReport` |
| `include/vstg/toolchains/crc32.hpp` | 50 | 工具 | 增量 CRC-32/IEEE 校验和 |
| `include/vstg/toolchains/file_util.hpp` | 35 | 工具 | 整文件读写、原子写入 |
| `include/vstg/toolchains/path_util.hpp` | 61 | 工具 | 路径安全、通配符、目录遍历 |
| `include/vstg/toolchains/string_util.hpp` | 52 | 工具 | UTF-8 检查、slug、十六进制与时间格式化 |
| `include/vstg/toolchains/pack_file.hpp` | 148 | 格式 | `.vstgpack` v1 归档读写 |
| `include/vstg/toolchains/replay_file.hpp` | 187 | 格式 | `.vstgreplay` v1 回放读写 |
| `include/vstg/toolchains/content_validator.hpp` | 97 | 业务 | content JSON 校验入口 |
| `include/vstg/toolchains/shader_compiler.hpp` | 104 | 业务 | 调用外部 GLSL 编译器 |
| `include/vstg/toolchains/project_scaffold.hpp` | 75 | 业务 | 旧版最小内容脚手架 |
| `include/vstg/toolchains/project_generator.hpp` | 253 | 业务 | 生成完整、可构建的游戏项目 |

还有一个不在上表里的 `version.hpp`：它由 CMake 从 `cmake/version.hpp.in` 生成（见 `CMakeLists.txt` 里的 `configure_file`），不是手写文件。它声明 `vstg::toolchains::versionString` 等常量，`vstg version` 打印的版本号就来自它。

这些头文件背后是同一个库目标：`CMakeLists.txt` 里的 `add_library(vstg_toolchains ...)` 把 17 个 `.cpp` 编译成一个库，并给出别名目标 `vstg::toolchains`。项目有两种使用者：`vstg` CLI 是 `add_executable(vstg src/main.cpp)`，只链接这个库；Designer 在仓库根的 `CMakeLists.txt` 里用 `add_subdirectory(toolchain EXCLUDE_FROM_ALL)` 把整个 toolchain 嵌进构建，再在 `designer/CMakeLists.txt` 里 `target_link_libraries(vstg_designer PRIVATE ... vstg::toolchains ...)`。也就是说，**同一份库代码，CLI 是「薄命令行外壳」，Designer 是「图形外壳」**。

下表把「谁会用到哪个头文件」放在一起，细节留给后面的逐文件小节：

| 头文件 | `vstg` CLI 中的位置 | Designer 中的位置 |
|---|---|---|
| `error.hpp` | 各 `commandXxx` 抛错、`main()` 捕获 | `ValidationService` 里 `catch (const std::exception &)` |
| `diagnostics.hpp` | `verify`、`validate`、`replay inspect` 的输出 | 转换成 `ValidationIssue` 显示在面板里 |
| `content_validator.hpp` | `vstg validate` | `framework/validation/ValidationService.cpp` |
| `project_generator.hpp` | `vstg init` | `framework/project/Project.cpp` 的 `Project::create` |
| `pack_file.hpp`、`replay_file.hpp` | `pack`/`unpack`/`list`/`verify`、`replay …` | 不直接使用 |
| `crc32.hpp` | `vstg crc32` | 不直接使用 |
| `file_util.hpp` | `crc32` 读文件 | 不直接使用 |
| `path_util.hpp` | `pack --exclude` | 不直接使用 |
| `string_util.hpp` | `init --layout` 去空白、十六进制输出 | 不直接使用 |
| `shader_compiler.hpp` | `vstg shader` | 不直接使用 |
| `project_scaffold.hpp` | 无对应命令 | 不直接使用（只有库消费者与测试） |
| `export.hpp` | 间接包含 | 间接包含 |

「不直接使用」不等于没用：它们被更上层的库函数调用，例如 `pack_file.cpp` 的实现会大量使用 `file_util.hpp`、`path_util.hpp`、`string_util.hpp`。下面逐个文件展开。

#### `export.hpp` — 一个宏让库在 Windows 上也能共享 (19 行)

**它解决什么问题**：C++ 库有静态和动态两种形态。静态库的代码在链接时直接复制进使用者的可执行文件；动态库（Windows 上叫 DLL）则是运行时加载，编译器必须知道哪些符号是从 DLL 里「导出」出去、哪些是从 DLL 里「导入」进来。没有这层标记，Windows 上的链接器会找不到符号。这个只有 19 行的头文件用一个宏把差异封装起来，让其余 12 个头文件不必关心平台。

**关键内容**：

- `VSTG_TOOLCHAINS_API` — 导出/导入标记。非 Windows，或不是动态库构建时，它展开为空（什么都不写）；在 Windows 且定义了 `VSTG_TOOLCHAINS_SHARED` 时：编译库本身（定义了 `VSTG_TOOLCHAINS_BUILDING_LIBRARY`）展开为 `__declspec(dllexport)`（导出），编译使用者时展开为 `__declspec(dllimport)`（导入）。

真实代码：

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

**它和谁协作**：另外 12 个公共头文件都 `#include "vstg/toolchains/export.hpp"`，并在每个类名和自由函数前写 `VSTG_TOOLCHAINS_API`。CMake 侧配合两行定义：库目标上 `target_compile_definitions(vstg_toolchains PRIVATE VSTG_TOOLCHAINS_BUILDING_LIBRARY)`，以及 `if (BUILD_SHARED_LIBS) target_compile_definitions(vstg_toolchains PUBLIC VSTG_TOOLCHAINS_SHARED)`。最后这句 `PUBLIC` 很关键：它让「链接这个库的人」自动也拿到 `VSTG_TOOLCHAINS_SHARED`。

**初学者提示**：这是「预处理宏 + 条件编译」的典型用法：同一段文字在不同平台展开成不同内容；静态库和非 Windows 构建时宏为空，不付可见性代价。

#### `error.hpp` — 统一的异常类型与错误分类 (59 行)

**它解决什么问题**：一个大型库失败的原因有很多：文件打不开、格式损坏、参数非法、外部编译器缺失……如果每个函数都返回 `int` 错误码，调用者要写大量 `if` 判断，而且很容易漏判。这个头文件选择 C++ 的**异常（exception）**机制：失败时抛出一个带分类信息的对象，一路向上传播，最后只在程序边界（CLI 的 `main`、Designer 的槽函数）处理一次。

**关键内容**：

- `enum class ErrorKind` — 七种失败大类：`Io`（文件读写）、`Format`（文件格式错误）、`Validation`（校验失败）、`ExternalTool`（找不到外部工具）、`Process`（外部工具运行失败）、`Usage`（参数非法）、`Internal`（库内部不变量被破坏，属于 bug）。
- `class Error : public std::runtime_error` — 唯一被抛出的异常类型。构造时传入 `ErrorKind` 和一段给人看的消息；`kind()` 取回分类，`what()`（继承自 `std::runtime_error`）取回消息。
- `errorKindName(ErrorKind)` — 稳定的英文小写名，如 `"io"`、`"external-tool"`，适合写进 JSON/日志。
- `exitCodeFor(ErrorKind)` — 把分类映射为 `vstg` CLI 的退出码（下一节 6.2 会看到完整映射）。
- `fail(ErrorKind, const std::string &)` — 一行创建并抛出 `Error` 的辅助函数，`[[noreturn]]` 告诉编译器「调用它之后不会返回」，因此后面不必再写 `return`。

真实代码（节选）：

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

`Error` 类里还特意手写了拷贝构造函数与拷贝赋值（连同默认的移动构造/赋值、`override` 的析构函数）。原因是它多存了一个 `kind_` 成员，拷贝时必须和基类 `std::runtime_error` 一起复制。

**工作流程**：发现无法继续 → `fail(ErrorKind::X, "消息")` 抛异常 → 沿调用栈向上 → CLI 的 `main()` 捕获 → 用 `error.kind()` 得退出码、`error.what()` 打印消息。整个库只有这一条失败通道。

**它和谁协作**：所有 `src/*.cpp` 都通过 `fail()` 抛 `Error`；`src/error.cpp` 实现 `errorKindName` 与 `exitCodeFor`；`src/main.cpp` 是最终捕获者；Designer 的 `ValidationService::validateProject` 用 `catch (const std::exception &)` 兜底（`Error` 也是 `std::exception`），把消息显示给用户。

**初学者提示**：本项目的分工是：**无法继续的失败用异常**，**内容里的问题用返回值报告**（下一节）。`enum class` 是 C++11 的「有作用域枚举」，取值必须写 `ErrorKind::Io`，不与其他枚举撞名，也不隐式转整数。

#### `diagnostics.hpp` — 诊断信息与报告容器 (83 行)

**它解决什么问题**：校验一份内容时，你不希望「遇到第一个错误就停下」，而是希望一次看到全部问题（哪一行、哪个字段、严重程度如何），并同时服务两种读者：人看彩色文本，脚本读 JSON。这个头文件提供最小的「诊断（diagnostic）」数据模型和报告容器，全部校验类 API 都返回它而不是抛异常。

**关键内容**：

- `enum class Severity` — 三档：`Info`（信息，不影响成功）、`Warning`（可疑但合法；严格模式下算失败）、`Error`（非法，永远失败）。`severityName()` 返回稳定的 `"info"`/`"warning"`/`"error"`。
- `struct Diagnostic` — 一条诊断：严重程度 + 稳定错误码 `code`（如 `schema.invalidType`，脚本应匹配它而不是消息文本）+ 文件路径 `file` + 定位指针 `pointer`（JSON 内容用 RFC 6901 JSON Pointer，例如 `/stages/0/events/2/tick`；不适用时为空）+ 人类可读的 `message`。
- `class DiagnosticReport` — 有序诊断列表，提供 `add()` 追加、`merge()` 合并另一份报告、`merge(other, filePrefix)` 合并并改写路径前缀（把单文件报告的路径改成相对于内容根）；以及 `diagnostics()`、`size()`、`empty()`、`errorCount()`、`warningCount()`、`infoCount()`、`ok(strictWarnings)`、`toJson()`、`toText()`。

真实代码（`Diagnostic` 结构体全文）：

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

**工作流程**：校验器每发现一个问题就 `report.add(...)`；子校验器返回自己的报告，父级用 `merge()` 拼起来，拼的过程中用 `filePrefix` 把 `game.json` 变成 `Content/game.json` 这样的完整路径。最后 CLI 调用 `toText()` 打印人类可读文本（格式为 `severity [code] file#pointer: message`，每行一条），或调用 `toJson()` 输出机器可读对象（见头文件注释里的固定形状：`ok`、`errorCount`、`warningCount`、`infoCount`、`diagnostics` 数组）。

**它和谁协作**：`content_validator.hpp` 的 `ValidationReport` 里就包含一个 `DiagnosticReport`；`pack_file.hpp`、`replay_file.hpp` 的 `verify()`/`verifyFile()` 也返回它。`src/main.cpp` 用它决定退出码并打印输出；Designer 的 `ValidationService.cpp` 遍历 `report.diagnostics.diagnostics()` 转成 Qt 面板用的 `ValidationIssue`。

**初学者提示**：`struct` 与 `class` 的区别只是默认访问权限（`public`/`private`）。`Diagnostic` 只装数据，所以用 `struct`；`= Severity::Error` 是默认成员初始值。RFC 6901 用斜杠路径指向 JSON 内部某个值，类似文件路径。

#### `crc32.hpp` — 增量 CRC-32/IEEE 校验和 (50 行)

**它解决什么问题**：归档和回放文件都需要一种廉价的办法回答「这些字节有没有坏掉/被改过」。CRC-32（Cyclic Redundancy Check，循环冗余校验）就是最常用的方案：对一段字节算出一个 32 位整数，内容变一个字节，结果几乎必然改变。它**不是加密**（不防恶意伪造），但足以发现传输/存储错误，而且实现简单、速度极快。

**关键内容**：

- `class Crc32` — 增量计算器。内部只保存一个 32 位状态（初值 `0xFFFFFFFF`），使用反射多项式 `0xEDB88320`（即 zlib/PNG 用的那套 IEEE 802.3 CRC）。对外的 `value()`/`compute()` 会隐藏算法要求的初值取反与末尾异或，所以「空输入 CRC 为 0」符合直觉。
- `update(const void *, std::size_t)`、`update(const std::uint8_t *, std::size_t)` — 分块喂入数据，可调用任意多次。空指针 + 长度 0 合法。
- `value()` — 把已喂入的所有字节「定稿」成 `std::uint32_t`；`reset()` — 回到初始状态；静态 `compute(data, size)` — 一次性计算。
- 自由函数 `crc32(data, size)` — `Crc32::compute` 的简写。

头文件注释里给了两个可自测的基准值：`Crc32::compute("", 0) == 0x00000000`、`Crc32::compute("123456789", 9) == 0xCBF43926`。后者是 CRC-32/IEEE 的标准测试向量。

**它和谁协作**：`pack_file.cpp` 给每个归档条目存 CRC；`replay_file.cpp` 给回放负载存 CRC（`computedPayloadCrc32()` 与 `payloadCrcMatches()` 就用它）；`src/main.cpp` 的 `vstg crc32` 命令对任意文件算一个值打印。引擎里另有一份同算法实现（`engine/include/vstg/core/Crc32.hpp`），保证「工具链算出的值」和「引擎算出的值」一致，存档才能互相校验。

**初学者提示**：CRC 只用到异或、移位和查表，关键不是数学，而是「**同样的字节、同样的参数，一定得到同一个数**」。`update()` 不分配内存、不做 I/O，所以快；`noexcept` 表示不会抛异常。

#### `file_util.hpp` — 读文件、写文件与「原子写入」 (35 行)

**它解决什么问题**：库的其余部分都要读写文件，如果每处都自己写 `fstream`，很容易出现两个问题：一是错误处理不统一（有的抛异常、有的忽略），二是**写一半就崩溃**会留下截断的文件，下一次读取时出现难以理解的格式错误。这个头文件把「整份文件读进来」和「安全地整份写出去」收敛成四个函数。

**关键内容**：

- `readFileBytes(path)` — 把整个文件读成 `std::vector<std::uint8_t>`（字节数组）；`readTextFile(path)` — 读成 `std::string`。失败一律抛 `ErrorKind::Io`。
- `writeFileBytes(path, data, size)` 与向量重载、`writeTextFile(path, text)` — 写入整个文件，自动创建父目录。写入过程是「**原子**」的：先写一个同目录下的临时文件（名字形如 `<目标名>.vstg-tmp-<进程号>-<序号>`），成功后用 `std::filesystem::rename` 替换目标；Windows 上 rename 不能覆盖已存在的目标，所以实现会先删再 rename。中途失败时目标文件保持原样，不会出现半截文件。
- 文本写入不做换行符转换（Windows 上也不会把 `\n` 变成 `\r\n`），保证 Linux/Windows 生成的文件字节一致。

**它和谁协作**：`pack_file.cpp` 的 `save()`、`replay_file.cpp` 的 `save()`、`project_generator.cpp` 生成项目文件、`project_scaffold.cpp` 写脚手架文件都走这里；`src/main.cpp` 的 `vstg crc32` 用 `readFileBytes` 读输入文件。Designer 不直接调用它。

**初学者提示**：临时文件 + rename 是操作系统级的经典技巧：同一文件系统内 rename 是原子操作，观察者要么看到旧文件、要么看到完整新文件；临时名带进程号与序号，避免并发写互相覆盖。头文件用 `std::string_view`（只读、不拥有内存的字符串视图），传字面量不会产生临时 `std::string`。

#### `path_util.hpp` — 路径安全、通配符与目录遍历 (61 行)

**它解决什么问题**：归档里存的是「内容相对路径」（如 `stages/stage1.json`），解包时要把它们拼到目标目录下。如果直接用字符串拼接，一个恶意归档只要放入 `../../.ssh/authorized_keys` 这样的路径，就能把文件写到目标目录之外——这类漏洞叫**目录穿越（path traversal，又叫 zip-slip）**。此外 Windows 用反斜杠、Linux 用正斜杠，归档必须统一成 `/`；`pack --exclude` 还需要通配符匹配。这个头文件把这些与路径有关的危险操作集中起来，一次做对。

**关键内容**：

- `toGenericString(path)` — 把 `std::filesystem::path` 转成用 `/` 分隔的 UTF-8 字符串，用于显示和写 JSON。
- `validateSafeRelativePath(relativePath)` — 返回空串表示安全；否则返回一句人话解释为什么拒绝。安全条件很细：非空、相对路径、`/` 分隔、没有空段或 `.`/`..` 段、没有 NUL 与控制字符、没有反斜杠、没有 Windows 禁用的 `< > : " | ? *`、段不以空格或句点结尾、不含 Windows 保留设备名（CON、PRN、AUX、NUL、COM1-9、LPT1-9）、每段不超过 255 字节、总长不超过 4095 字节。注释明确说明：**故意比 POSIX 更严格**，这样 Linux 打的包在 Windows 上解包也安全。
- `isSafeRelativePath()` — 上面函数结果的布尔版，`noexcept`。
- `safeJoin(root, relativePath)` — 把安全相对路径拼到根目录；路径不安全时抛 `Format`。
- `globMatch(pattern, text)` — 通配符匹配：`*` 匹配任意多个非 `/` 字符，`?` 匹配一个非 `/` 字符，`**` 匹配任意多个字符（可跨 `/`），`**/` 匹配零或多层前导目录；不支持转义和字符类，区分大小写、按字节比较。
- `normalizeExcludePatterns()` — 规范化用户给的排除模式：去空白、`\` 转 `/`、去掉前导 `./`、末尾 `/` 展开成 `/**`、丢弃空模式。
- `isExcluded()` — 判断相对路径是否命中任一规范化模式；不含 `/` 的模式还会再匹配一次「文件名部分」，所以 `--exclude "*.tmp"` 连嵌套目录里的 `a/b/x.tmp` 也能排除。
- `collectRegularFiles(root)` — 递归收集 root 下的普通文件，返回排序后的 `/` 相对路径列表；**跳过符号链接**（符号链接不是归档意义上的普通文件），遍历出错抛 `Io`。

**它和谁协作**：`pack_file.cpp` 在构建、加载、解包、校验归档时全程使用；`project_generator.cpp`/`project_scaffold.cpp` 用 `safeJoin` 拼输出路径；`src/main.cpp` 的 `pack --exclude` 把用户模式放进 `PackFile::BuildOptions`，最终由这里的规范化与匹配函数执行。

**初学者提示**：安全代码的关键思路是「**先验证、后使用**」。符号链接像快捷方式，真实文件可能在别处，收集时跳过它，避免把系统文件打进归档。`std::filesystem::path` 负责平台差异，归档里存跨平台的 `std::string`，所以有 `toGenericString` 转换。

#### `string_util.hpp` — UTF-8 检查、slug 与格式化小工具 (52 行)

**它解决什么问题**：内容 JSON 要求是合法 UTF-8；项目名要变成合法的 id 和文件名；JSON 与日志要输出固定格式的十六进制和 ISO-8601 时间；这些操作在多个子系统里都要用，分散实现容易出现「这里转小写、那里没转」的不一致。

**关键内容**：

- `isValidUtf8(text)` — 是否为合法 UTF-8（拒绝过长编码、拒绝代理区码点、拒绝大于 U+10FFFF 的值）。内容 JSON 必须通过它。
- `toLowerAscii()` / `trimAscii()` — 只处理 ASCII 字母/空白（空格、`\t`、`\r`、`\n`），不受系统 locale 影响。
- `startsWith()` / `endsWith()`。
- `slugify(text, separator = '_')` — 把显示名变成文件系统/ID 安全的 slug：ASCII 字母小写、数字保留、其他字符（包括非 ASCII UTF-8 的每个字节）折叠成一个分隔符、去掉首尾分隔符。例子：`slugify("My First Game!") == "my_first_game"`。
- `sanitizeIdentifier(text)` — 把任意文本变成合法 C++ 标识符：非法字符换成 `_`、数字开头前补 `_`、空结果变成 `"spv"`。用于把着色器文件名变成数组名。
- `hex32()` / `hex64()` — 8 位 / 16 位小写十六进制（不带 `0x` 前缀，调用者需要时自己加）。
- `formatUtcTimestamp(unixSeconds)` — Unix 秒转 ISO-8601 UTC，如 `"2026-11-29T00:00:00Z"`；平台无法表示时（例如 Windows 上的负值）返回空串。

**它和谁协作**：CLI 用 `hex32`/`hex64` 输出 CRC 与 seed、用 `trimAscii` 清理 `--layout`/`--locales` 输入、用 `formatUtcTimestamp` 显示回放创建时间；`pack_file.cpp`/`replay_file.cpp` 的 `toJson()` 用十六进制函数；项目生成器用 `slugify`/`sanitizeIdentifier` 生成 id 与 C++ 标识符；校验器用 `isValidUtf8`。

**初学者提示**：这里**故意只做 ASCII 大小写转换**：`std::tolower` 受 locale 影响，会让同一份代码在不同系统给出不同结果，而 id 与路径必须确定。`slugify` 把非 ASCII 字符逐字节折叠成分隔符，是为「跨平台安全文件名」做的取舍。

#### `pack_file.hpp` — `.vstgpack` v1 归档格式 (148 行)

**它解决什么问题**：发布游戏内容时，目录里成百上千个小文件不利于分发与校验。这个头文件定义的 `.vstgpack` 格式把整个 content 目录打包成**一个文件**，内含「索引 + 负载 + 每项 CRC」，并且保证**确定性（deterministic）**：同样的输入目录，两次打包得到的字节完全相同。确定性让构建可复现、让产物可以按哈希缓存，也方便测试。

**关键内容**：

- 格式常量：`kVersion = 1`、`kHeaderSizeField = 28`、`kFixedHeaderBytes = 28`、`kMagic = "VSTGPACK"`。
- 磁盘布局（来自头文件注释，全部整数为小端序）：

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

- `struct Entry` — 索引里的一条：`path`（`/` 分隔的相对路径）、`offset`（负载在文件中的绝对字节偏移）、`size`、`crc32`。
- `struct BuildOptions` — 打包选项，目前只有 `excludePatterns`。
- 静态工厂：`buildFromDirectory(contentDir, options)`（收集、排序、打包；`Io`/`Format` 异常）、`load(packPath)`（读文件并做**结构**校验：头部、索引边界、路径安全、重复路径；CRC 不在这里查）、`parse(bytes, sourceName)`（内存版）、`verifyFile(packPath)`（把 load 的失败转成诊断而不是抛异常）。
- 实例方法：`serialize()`（生成字节镜像）、`save()`（原子写）、`unpackTo(directory)`（重新验证每条路径安全后解包，返回文件数）、`entries()`/`size()`/`empty()`/`find()`/`contains()`、`entryBytes()`（按索引或路径取负载）、`computeEntryCrc()`、`verify()`（重算每项 CRC，并对「仅大小写不同」的路径发警告）、`toJson()`（`vstg list --json` 的输出形状：`source`、`version`、`entryCount`、`totalSize`、`entries`，CRC 是 `0x` 开头的字符串）、`sourceName()`。
- 私有成员：`entries_`（索引）、`contents_`（每项负载字节）、`sourceName_`。

**工作流程**：

1. 打包：`buildFromDirectory()` 用 `collectRegularFiles()` 列文件 → 按路径字节序排序 → 逐项算 CRC 并写负载（4 字节对齐、零填充）→ 写索引 → `save()` 原子落盘。
2. 读取：`load()` 先校验 28 字节固定头，再按 `indexOffset`/`indexSize` 读索引，逐条检查偏移、大小、路径、重复，得到 `PackFile` 对象。
3. 校验：`verify()` 重算每个条目的 CRC 与索引值比较并汇总成报告；`vstg verify` 用的是 `verifyFile()`。

**它和谁协作**：CLI 的 `pack`/`unpack`/`list`/`verify` 四个命令是它的直接封装；`tests/test_pack.cpp` 保护格式不变量；`project_scaffold` 生成的内容树可以被它打包。Designer 不直接使用。

**初学者提示**：**小端序（little-endian）**指最低有效字节放在前面，例如 `0x1234` 存成 `34 12`；文件格式必须写死字节序。还要分清「结构校验」（像不像一个包）与「完整性校验」（内容有没有坏）：`load()` 不重算 CRC（大文件慢），需要时再调 `verify()`。

#### `replay_file.hpp` — `.vstgreplay` v1 回放格式 (187 行)

**它解决什么问题**：STG 游戏强调可复现——同一份内容、同一个随机种子、同一串输入，应该得到完全相同的一局。回放文件只记录「每个 tick 按了哪些键、摇杆推到哪、种子是多少」，不记录画面，所以非常小；引擎拿它重放即可复现。这个头文件让工具链能读取、检查、创建和往返读写回放，但**不模拟游戏本身**。

**关键内容**：

- 格式常量：`kReplayVersion = 1`、`kReplayHeaderSize = 160`、`kReplayInputSize = 8`、`kReplayButtonCount = 11`、`kReplayMagic = "VSTGRPLY"`；标志位 `kReplayFlagPractice`（练习模式）、`kReplayFlagCleared`（通关）、`kReplayKnownFlags`（已知位集合）。
- `enum class Button : std::uint32_t` — 11 个按键位：Up、Down、Left、Right、Shot、Bomb、Slow、Pause、Menu、Ok、Cancel，分别对应 `1u << 0` 到 `1u << 10`。配套 `kAllButtons` 数组（下标 = 位序）、`buttonName()`、`difficultyName()`。
- `struct ReplayInput` — 一条 8 字节输入记录：`buttons`（位掩码）、`axisX`、`axisY`（有符号 8 位轴）、`reserved`（必须为 0；保留它正是为了让检查工具能报告坏文件）。
- `struct ReplayHeader` — 160 字节头：版本、flags、创建时间、`seed`（PCG32 随机数发生器的初始状态）、tickRate、frameCount、难度（0 简单～3 Lunatic）、关卡序号、`gameId`/`stageId`/`characterId`（UTF-8，NUL 补齐到 32 字节）、initialScore、payloadCrc32。
- `struct ReplayInputStats` — 统计：有输入/有按键/有轴的帧数、同时按下的最大按键数、每个按键各被按了多少帧。
- `class ReplayFile` — 构造 `ReplayFile(header, inputs)` 会自动修正版本、帧数、负载 CRC；静态 `load()`/`parse()`/`verifyFile()`；`serialize()`/`save()`；`header()` 与 `inputs()` 各有一对 const/非 const 访问器；`computedPayloadCrc32()`、`payloadCrcMatches()`、`knownFlags()`、`inputStats()`、`durationSeconds()`（`frameCount / tickRate`）、`verify()`、`toJson()`、`sourceName()`。
- 私有 `rawHeader_`：从字节解析时保存原始 160 字节头，让 `verify()` 能报告「保留字节非零」这类问题；写入器构造的对象没有原始字节，所以为空。

**工作流程**：写回放时填好 `ReplayHeader` 与输入数组 → 构造函数修正 `version`/`frameCount`/`payloadCrc32` → `serialize()` 输出「160 字节头 + `frameCount` 条 8 字节记录」→ `save()` 原子写盘。读回放时 `load()` 只做结构检查（magic、版本、headerSize、负载长度 = `frameCount * 8`），语义问题（保留位/字节、未知 flags、id 合法性、CRC 不匹配）留给 `verify()` 报告，所以文件有毛病时 `inspect` 仍能显示头部。

真实代码（`ReplayInput` 结构体全文，注意它正好 8 字节）：

```cpp
struct ReplayInput
{
    std::uint32_t buttons = 0; ///< Button bitmask (see Button).
    std::int8_t axisX = 0; ///< Signed X axis, usually 0.
    std::int8_t axisY = 0; ///< Signed Y axis, usually 0.
    std::uint16_t reserved = 0; ///< Must be zero; kept so inspection can report bad files.
};
```

**它和谁协作**：CLI 的 `replay inspect`/`replay verify`/`replay create-fixture` 全部基于它；`tests/test_replay.cpp` 保护格式；引擎在运行游戏时负责真正生成回放文件（本库是读取/校验的一方）。

**初学者提示**：**位掩码（bitmask）**用一个整数的不同二进制位表示多个开关：`buttons = (1<<4) | (1<<6)` 表示同时按 Shot 和 Slow，一条输入只占 4 字节。固定 8 字节记录让第 N 帧偏移等于 `160 + N*8`。序列化格式必须用 `std::uint16_t` 这类明确位宽的类型，不能依赖 `int` 在本机的大小。

#### `content_validator.hpp` — 内容校验的唯一入口 (97 行)

**它解决什么问题**：content JSON 由人手写或由 Designer 生成，很容易出现漏字段、类型写错、枚举值拼错、引用不存在的 id 等问题。如果等到运行游戏时才崩溃，排查成本很高。校验器把「格式合同」集中实现：给你一份报告，指出每个问题在哪个文件、哪个字段、多严重。

**关键内容**：

- `struct ContentValidationOptions` — 三个开关：`strictWarnings`（把警告视为失败；该选项记录在报告上，不改变发出哪些诊断）、`checkTextureReferences`（当 `textures/` 里至少有一张图时才检查贴图引用，避免「还没有美术」的新项目被误报）、`checkOrphanFiles`（对没人引用的文档发警告）。
- `struct ValidationReport` — `diagnostics`（`DiagnosticReport`）、`filesChecked`、`strict`，以及便捷方法 `valid()`（严格模式下警告也算失败）、`errorCount()`、`warningCount()`、`toJson()`、`toText()`（诊断行 + 一行 summary）。
- `class ContentValidator` — 构造函数接收选项（可省略，`={}` 表示全默认）；唯一主方法 `validate(contentRootOrFile)`。

`validate()` 接受三种输入：**Designer 项目文件夹**（含 `project.vstg.json`；会同时校验项目清单和它指向的内容根）、**内容根**（含 `game.json`；做完整 schema 与跨文件引用检查）、**单个 JSON 文件**（只检查该文档的 schema，跨文件检查跳过并记一条 Info）。schema v2 覆盖 game/manifest、角色、背景、对话、弹幕、关卡、界面、剧情、字体、音频、子弹形状/运动/激光、符卡与游戏配置等全部文档类型；v1 文档按历史规则接受。内容问题全部进报告，只有「输入路径本身打不开」才抛 `ErrorKind::Io`。

**工作流程**：判断输入形态 →（项目文件夹）读 manifest 并定位内容根 → 逐个 JSON 解析并做 schema 检查 → 跨文件解析引用（如 stage 引用的 background 是否存在）→ 检查 id 重复、孤立文件、事件顺序、贴图引用 → 汇总成 `ValidationReport`。CLI 打印报告并据此决定退出码。

**它和谁协作**：CLI 的 `vstg validate`；Designer 的 `ValidationService`（项目内校验时把 `checkOrphanFiles` 设为 `false`，避免编辑过程中大量「未引用」警告）；`tests/test_validator.cpp` 与 `tests/fixtures/` 下的正例/反例。

**初学者提示**：「schema 校验」是按事先约定的字段表检查 JSON 的形状与取值，而不是运行程序看会不会崩。即使通过校验，诊断列表也可能有警告值得看。

#### `shader_compiler.hpp` — 调用外部 GLSL 编译器 (104 行)

**它解决什么问题**：Vulkan 不直接接受人写的 GLSL 文本，只接受 **SPIR-V**（一种标准化的着色器字节码）。把 GLSL 编成 SPIR-V 需要外部工具（`glslc` 或 `glslangValidator`）。这个头文件封装「找到编译器 → 拼参数 → 运行子进程 → 收集输出 → 可选生成嵌入用的 C++ 头文件」的完整流程。

**关键内容**：

- `enum class ShaderStage`（Vertex/Fragment/Compute/Unknown）+ `shaderStageName()`（`"vert"`/`"frag"`/`"comp"`）+ `shaderStageFromPath()`（按扩展名判断，大小写不敏感；`.vert` → Vertex，`.frag` → Fragment，`.comp` → Compute）。
- `struct ShaderCompileOptions` — `outputPath`（写 `.spv` 的位置，可为空）、`embedHeaderPath`（同时生成的 C++ 头文件路径）、`embedName`（嵌入数组的标识符，默认用清洗过的文件名）、`extraArguments`（额外传给编译器的参数）。
- `struct ShaderCompileResult` — `spirv`（编译出的字节）、`spirvPath`、`headerPath`、`embeddedIdentifier`、`compilerExecutable`、`compilerName`。
- `class ShaderCompiler` — 默认构造表示「没有编译器」；`explicit ShaderCompiler(path)` 指定可执行文件；静态 `detect()`（按顺序搜索，找到就返回，找不到返回不可用对象）、静态 `locateExecutable()`（只返回路径）；`available()`、`executablePath()`、`compilerName()`、`compile()`。

发现顺序：环境变量 `VSTG_SHADER_COMPILER`（显式路径）→ `PATH` 上的 `glslc` → `glslangValidator` → `$VULKAN_SDK/bin`。不使用第三方进程库：POSIX 用 `fork`/`exec` 传参数向量，Windows 用 `CreateProcess` 并正确加引号，所以**带空格的路径也安全**。没有编译器时 `compile()` 抛 `ExternalTool` 并附安装建议；编译失败抛 `Process` 并附编译器输出。

**它和谁协作**：CLI 的 `vstg shader`；`tests/test_shader.cpp`（系统没有编译器时自动跳过）；工具链之外由引擎/构建脚本消费生成的 `.spv` 或嵌入头文件。Designer 不直接使用。

**初学者提示**：**环境变量**是操作系统给每个进程的「名字=值」配置，程序用 `getenv` 读取；**PATH** 列出「去哪些目录找可执行文件」。用「参数向量」而不是拼 shell 命令字符串，是现代程序调用子进程的正确做法：参数原样传递，没有空格、引号与注入问题。

#### `project_scaffold.hpp` — 旧版最小内容脚手架 (75 行)

**它解决什么问题**：在生成器出现之前，工具链需要一个「从零得到一个能通过校验的最小内容项目」的能力：只有 JSON 文档，没有可执行代码和美术。这个头文件就是那个早期实现，现在保留是为了 API 兼容和测试；注释明确写着「新项目应使用 `ProjectGenerator`」。

**关键内容**：

- `struct ScaffoldOptions` — `name`（必填，写入 game.json 的标题和 README）、`gameId`（默认取 `slugify(name)`）、`characterId`/`backgroundId`/`dialogueId`/`patternId`/`stageId`（生成的文档 id，默认值适合大多数项目，必须符合内容 id 规则：ASCII 字母、数字、`_`、`.`、`-`）、`logicalWidth`/`logicalHeight`/`tickRate`（默认 960×720、60Hz）、`force`（允许写入非空目录；已生成文件被替换，无关文件保持不动）。
- `struct ScaffoldResult` — `directory`、`files`（按创建顺序的完整路径）、`gameId`。
- `class ProjectScaffold` — 两个静态 `create()` 重载：一个收完整 `ScaffoldOptions`，一个收 `(directory, name, force=false)` 便利版。抛 `Usage`（名字/id 非法，或目录非空且没给 force）与 `Io`（文件系统失败）。

生成后得到：`game.json`、一个角色、一个背景、一个对话、一个弹幕、一个关卡、`textures/README.md` 与 `README.md`。这棵树能被 `ContentValidator` 校验、被 `PackFile` 打包，不产生任何二进制美术。

**它和谁协作**：只有 `tests/test_scaffold.cpp` 与直接使用库的第三方消费者；CLI 的 `init` 用的是生成器而不是脚手架；Designer 不使用。

**初学者提示**：「脚手架」只搭目录骨架，「生成器」连可运行代码一起生成——对比下一节就能看清定位。第二个 `create()` 重载演示了 C++ 的**重载（overload）**：同名函数靠参数列表区分，`bool force = false` 是默认参数。

#### `project_generator.hpp` — 完整可构建游戏项目的生成器 (253 行)

**它解决什么问题**：Designer 里点「新建项目」、或在终端敲 `vstg init`，用户期待得到一个**立刻能构建、能运行**的完整游戏工程，而不是一堆还需要手工补全的 JSON。这个头文件是工具链里最大的一份：它定义生成器的全部输入/输出，并给出**两条等价的入口**，分别服务两种调用者。

**关键内容**：

- 两个入口：自由函数 `generateProject(ProjectGenerationOptions)` 是 Designer 面向的 **非抛异常** API——失败时返回 `ok=false` 和 `error` 消息；`ProjectGenerator::generate(ProjectSpec)` 是 CLI/测试面向的**抛异常**富 API——失败抛 `Error`，成功返回细节丰富的 `ProjectOutput`。头文件顶部注释写得很清楚：

```cpp
//   * generateProject(ProjectGenerationOptions) - the in-process API used by the
//     Designer: never throws, returns ok/error/createdFiles.
//   * ProjectGenerator::generate(ProjectSpec)   - the rich throwing API used by
//     the `vstg` CLI and tests: extra options (template, tick rate, force) and
//     a detailed result (project id, paths, engine path, ...).
```

- `struct ProjectGenerationOptions` — `directory`、`name`（必填）；`projectId` 留空则生成 UUID v4；`engineSourceDir`（要记录的引擎源码目录）；`vendorEngine`（默认 `true`：把引擎复制进 `vendor/VulkanSTG_Engine`）；`locales`（默认五种：`en`、`zh-CN`、`zh-TW`、`ja`、`ko`）；`logicalWidth`/`logicalHeight`；`overwrite`；扩展项 `defaultLocale`、`tickRate`、`templateName`（`"starter"` 或 `"empty"`）、`layoutPreset`。
- `struct ProjectGenerationResult` — `ok`、`error`、`createdFiles`。
- `enum class ProjectTemplate` — `Starter`（可玩的竖切示例：开场 → 标题 → 剧情 → 关卡 → 通关 → 结局）、`Empty`（只写 manifest、game、config、默认背景、启动/标题界面和主字体，能在 Designer 打开并跑到标题）；`parseProjectTemplate()`（接受 `"starter"`/`"default"`、`"empty"`/`"minimal"`）、`projectTemplateName()`。
- `struct ProjectSpec` — 富 API 的输入：`name`（默认 `"My STG"`）、`id`、`directory`、`locales`、`defaultLocale`、`logicalWidth`/`logicalHeight`、`tickRate`、`engineSourceDir`、`vendorEngine`、`templateName`（C++ 关键字 `template` 不能当成员名，所以加 Name 后缀）、`layoutPreset`、`force`。
- `struct GeneratedProjectFile`（`path` + `relativePath`）与 `struct ProjectOutput`（`directory`、`projectId`、`gameId`、`executableName`、`projectManifest`、`contentRoot`、`sourceRoot`、`vendoredEnginePath`、`files`、`fileCount()`）。
- `class ProjectGenerator` 的静态方法：`generate()`、`makeProjectId()`（生成 UUID v4 字符串）、`isValidProjectId()`（校验 8-4-4-4-12 的十六进制形状）、`executableNameFor()`（从名字/id 推导 CMake 目标名：小写 ASCII、字母开头、否则回退 `"vstg_game"`）、`recordedEnginePath()`（不碰文件系统，预测会写进清单的引擎路径）、`layoutPresetIds()`、`isKnownLayoutPreset()`、`layoutPresetGeometry()`。
- `struct LayoutPresetGeometry` — 五个内置屏幕布局预设之一对应的一组几何量：画布尺寸、玩区（playfield）矩形、侧栏（sidebar）是否可见与矩形。`layoutPresetGeometry()` 要求预设已知（先调 `isKnownLayoutPreset()`），`"custom"` 返回默认的东方风格玩区加隐藏侧栏。

生成的工程结构（头文件顶部注释节选）：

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

**工作流程**：填 `options`/`spec` → 校验名字、id、目录、语言、分辨率、模板、布局预设 → 决定项目标识（id、gameId、可执行名、引擎路径）→ 生成 `Content/` 的 JSON、`Source/` 的 C++ 与构建脚本 → 需要时把引擎复制到 `vendor/` → 用原子写逐文件落盘 → 返回文件列表。文件内容由 `src/detail/project_generator_*` 的 builder 产出，`project_generator.cpp` 只做编排。

**它和谁协作**：CLI 的 `vstg init` 使用非抛异常入口（失败时把它包装成 `Usage` 错误，见 6.2）；Designer 的 `framework/project/Project.cpp` 用 `__has_include("vstg/toolchains/project_generator.hpp")` 条件包含它，调用 `generateProject()` 后打开生成的项目，并在没有生成器的构建里给出友好提示；`tests/test_project_generator.cpp` 覆盖生成结果。

**初学者提示**：**UUID（Universally Unique Identifier）**是形如 `6f1c0e2a-…` 的随机标识符，几乎不会重复。同一个功能有两个入口：图形界面不希望异常飞出来，所以 Designer 用返回值报告失败的版本；命令行希望拿到分类清晰的异常映射退出码，所以 CLI 用抛异常的版本。

#### 头文件里反复出现的 C++ 惯用法

读完 13 个头文件，有几组写法反复出现。认识它们，之后读任何 C++ 代码都会快很多：

| 惯用法 | 出现位置 | 含义与作用 |
|---|---|---|
| 公开数据 `struct` | `Diagnostic`、`PackFile::Entry`、`ReplayInput`、`ProjectSpec`、`ScaffoldOptions` 等 | 只装数据的「值对象」，成员默认 `public`；成员后的 `= 默认值` 让每个选项都有合理缺省 |
| `[[nodiscard]]` | 几乎每个返回结果的函数 | 编译器警告「忽略了返回值」；适合 `validate()`、`detect()`、`buildFromDirectory()` 这类结果不能丢的函数 |
| `VSTG_TOOLCHAINS_API` | 每个类名、每个公开自由函数 | 导出/导入宏；非 Windows 或静态库时展开为空 |
| `enum class` | `ErrorKind`、`Severity`、`Button`、`ShaderStage`、`ProjectTemplate` | 有作用域、强类型、不隐式转整数；适合「有限取值集合」 |
| `noexcept` | `value()`、`size()`、`available()`、`isValidProjectId()` 等 | 承诺不抛异常，便于编译器优化，也向调用者表达「这是廉价查询」 |
| `[[noreturn]]` | `fail()` | 告诉编译器「调用后不会返回」，避免误报「缺少 return」 |
| `explicit` | `ContentValidator(options)`、`ShaderCompiler(path)` | 禁止隐式类型转换，`ContentValidator v = options;` 这种写法会被拒绝 |
| 静态工厂 | `PackFile::load()`、`ShaderCompiler::detect()`、`ProjectScaffold::create()` | 用命名清楚的静态函数代替五花八门的构造函数 |
| 按值返回对象 | `PackFile`、`ReplayFile`、`ValidationReport` | C++17 保证拷贝消除，返回大对象并不慢，而且接口简单 |

还有一条最重要的设计约定，用表格对比：

| 失败类型 | 例子 | 上报方式 | 调用者怎么处理 |
|---|---|---|---|
| 无法继续执行 | 文件打不开、归档格式坏、参数非法 | 抛 `Error`（带 `ErrorKind`） | CLI 捕获后映射退出码；Designer 捕获后弹提示 |
| 内容本身有问题 | JSON 字段缺失、引用不存在、CRC 不匹配 | 返回 `DiagnosticReport`/`ValidationReport` | 打印 `toText()`/`toJson()`，用 `ok()`/`valid()` 决定退出码 |

这种分工让「一次校验报告全部问题」成为可能：若一遇错就抛异常，第一次出错便中断了。

**小结 / Recap**：

- 13 个头文件构成库的公开合同，按「约定层 → 通用工具 → 数据格式 → 业务能力」四组理解最清楚。
- `export.hpp` 处理 Windows DLL 导出/导入；`error.hpp` 用带分类的异常统一失败上报；`diagnostics.hpp` 用报告收集内容问题。
- 四个工具头文件解决校验和、文件读写安全、路径安全与通配符、字符串格式化这些地基问题。
- `pack_file.hpp`/`replay_file.hpp` 定义两种二进制格式，都强调结构校验与完整校验分离、写入确定性与原子写。
- `content_validator.hpp` 管内容正确性；`shader_compiler.hpp` 管外部编译器；`project_scaffold.hpp` 是旧的最小树生成器；`project_generator.hpp` 是完整工程生成器，有抛异常与非抛异常两个入口。

### 6.2 `src/main.cpp` 命令行程序

本章导读：6.1 回答「库提供了什么」，这一节回答「一个真实程序怎么使用它们」。`src/main.cpp` 是整个 CLI 的唯一源文件（1285 行），从头到尾串起 10 个命令。你会看到一个命令行程序的标准骨架：收集参数 → 解析参数 → 调用库函数 → 打印结果 → 返回退出码；出错时由最外层的 `main()` 统一翻译成退出码。

先把本节反复出现的终端概念说清楚：

- **参数（argument）**：命令后空格分隔的字符串，程序通过 `argc`（个数）与 `argv`（字符串数组）拿到它们。
- **选项（option）**：以 `-` 开头的参数，单横线是短选项（`-o`），双横线是长选项（`--output`、`--json`）；不带横线的是**位置参数（positional argument）**。
- **标准输出/标准错误（stdout/stderr）**：两条输出通道。本项目约定：正常文本与所有 `--json` 结果走 stdout，错误提示走 stderr。
- **退出码（exit code）**：程序结束时交给 shell 的 0–255 整数，0 成功、非 0 失败，脚本据此决定下一步。
- **JSON（JavaScript Object Notation）**：一种 `{"键": 值}` 形式的纯文本数据格式，人和程序都能读。

`main.cpp` 内部按顺序分成这些区域（行号会变，用符号定位）：

| 区域 | 主要符号 | 作用 |
|---|---|---|
| 帮助文本 | `kGlobalHelp`、`kPackHelp` 等一组 `k*Help`/`k*Usage` | 每个命令的完整帮助与一句话用法 |
| 参数解析 | `OptionSpec`、`ParsedArgs`、`parseArguments()`、`usageError()` | 手写的通用选项解析器 |
| 小工具 | `humanBytes()`、`parseUnsigned()`、`parseSigned()`、`jsonEscape()`、`describeFlags()` | 数值转换、字节数格式化、JSON 转义 |
| 归档命令 | `commandPack()`、`commandUnpack()`、`commandList()`、`commandVerify()` | `pack`/`unpack`/`list`/`verify` |
| 校验命令 | `commandValidate()` | `validate` |
| 回放命令 | `commandReplay()`、`replayInspect()`、`replayVerify()`、`replayCreateFixture()`、`printReplayInspect()`、`makeFixtureInputs()` | `replay` 与三个子命令 |
| 着色器命令 | `commandShader()` | `shader` |
| 生成命令 | `commandInit()` | `init` |
| 其他命令 | `commandCrc32()`、`commandVersion()`、`commandHelp()` | `crc32`/`version`/`help` |
| 入口 | `main()` | 分发、异常捕获、退出码 |

整个文件被包在一个**匿名命名空间**（`namespace { … }`）里：符号只在本文件可见，相当于 C++ 的「文件私有」。开头的 `using namespace vstg::toolchains;` 让后面写 `PackFile` 而不必写全名。

#### 6.2.1 程序骨架：`main()`、命令分发与退出码

`main()` 只做四件事：

1. 把 `argv[1..]` 复制进 `std::vector<std::string>`（跳过程序名 `argv[0]`）。
2. **特例分发**：无参数 → 打印全局帮助返回 0；`help`/`-h`/`--help` → `commandHelp()`；`version`/`--version` → `commandVersion()`；看起来像选项（`-` 开头且长度大于 1）→ 报「未知全局选项」。
3. **命令分发**：一串 `if (command == "pack") { return commandPack(rest); }` 比较，把剩余参数 `rest` 交给对应函数；无匹配则往 stderr 打「未知命令」并返回 2。
4. **统一兜底**：整段包在 `try { … } catch` 里，把异常翻译成退出码。

真实代码（`main()` 的异常处理部分）：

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

可见策略是：库和解析器只管抛 `Error`，**只有 `main()` 知道退出码**。引用捕获避免拷贝异常对象；`catch (const std::exception &)` 是最后防线（如 `std::bad_alloc`），统一按内部错误返回 1。错误信息一律写 stderr，保证 stdout 上的 JSON 始终干净、可被其他程序解析。

退出码的完整映射如下（`src/error.cpp` 的 `exitCodeFor()` 实现，README 里也有同一张表）：

| 退出码 | 含义 | 来自哪些 `ErrorKind`/路径 |
|---:|---|---|
| 0 | 成功 | 命令正常返回 0 |
| 1 | 产物或内容未通过校验/验证，或内部错误 | `Format`、`Validation`、`Internal`；`verify`/`validate`/`replay` 直接返回 1；未预期的 `std::exception` |
| 2 | 用法错误（参数错、未知命令/选项、非法取值） | `Usage`；`usageError()` 抛出的都是它 |
| 3 | I/O 错误（文件不存在、目录不可读、写入失败） | `Io` |
| 4 | 外部工具缺失（系统里找不到着色器编译器） | `ExternalTool` |
| 5 | 外部工具执行失败（编译器报错） | `Process` |

7 种 `ErrorKind` 被映射到 6 个退出码：`Format`、`Validation`、`Internal` 都归为 1——对脚本而言「产物有问题」比「具体哪类问题」更重要，具体分类仍可从 stderr 看到。

**初学者提示**：异常会沿调用栈自动「冒泡」，所以 `commandPack()` 里调用库函数完全不用 `try/catch`——真出错时 `Error` 会一路飞到 `main()`，业务代码因此保持线性、干净。

#### 6.2.2 帮助文本：把文档写进程序

`main.cpp` 开头是 13 个 `constexpr const char *` 常量：每个命令一份完整帮助（`kPackHelp`、`kInitHelp` 等）加一句简短用法（`kPackUsage` 等）。完整帮助用**原始字符串字面量（raw string literal）**写：`R"( … )"` 里的内容原样保留，换行、引号都不用转义。

真实代码（全局帮助的命令列表节选）：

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

`commandHelp()` 是一串 `if (name == "pack") { std::cout << kPackHelp; }` 比较：无参数打印全局帮助，认识命令打印对应帮助，不认识则往 stderr 打「未知命令」并返回 2。每个 `commandXxx()` 也支持就地 `--help`：发现后打印帮助并返回 0。

`k*Usage` 用于报错：例如 `pack` 缺少 `-o` 时，消息是「`pack: missing required -o/--output`」加换行再加 `kPackUsage`。

**初学者提示**：帮助写成 `constexpr` 常量，编译期放入只读数据段、运行时零成本；与命令同文件也便于顺手维护。代价是**没有自动同步**：新增选项必须同时改 `OptionSpec` 与帮助文本。

#### 6.2.3 手写选项解析器：`OptionSpec`、`ParsedArgs` 与 `parseArguments()`

项目没有引入命令行解析库，而是手写了约 70 行的通用解析器：项目承诺「除标准库与内置 JSON 库外无依赖」，而 10 个命令的选项语法一致，手写更容易给出精确的错误消息。

两个数据结构定义了「选项的样子」和「解析结果」：

```cpp
struct OptionSpec
{
    std::string name;                 // 规范名，例如 "--output"
    std::vector<std::string> aliases; // 别名，例如 {"-o"}
    bool takesValue = false;          // 是否要吃一个值
    bool repeatable = false;          // 是否允许重复出现
};

struct ParsedArgs
{
    std::vector<std::string> positional;              // 位置参数
    std::map<std::string, std::vector<std::string> > values; // 每个选项收集到的值
    std::set<std::string> present;                    // 出现过的选项名
    [[nodiscard]] bool has(const std::string &name) const;      // 是否出现
    [[nodiscard]] std::string value(const std::string &name) const; // 最后一个值
    [[nodiscard]] std::vector<std::string> all(const std::string &name) const; // 所有值
};
```

（`ParsedArgs` 的三个方法在源码里是一行函数体，这里省略了实现。）`parseArguments(arguments, specs, commandName)` 的算法如下：

1. 建一张 `lookup` 表，把每个 spec 的**规范名和所有别名**都映射到同一个 spec，这样 `-o` 与 `--output` 走同一条路。
2. 从左到右扫 token；单独的 `--` 之后所有 token 都当位置参数（命令行惯例，用于传「看起来像选项」的值）。
3. 以 `-` 开头且长度大于 1 的 token 按选项处理；长选项再找 `=` 把 `--name=value` 拆成名字与内联值；查不到就 `usageError(...)`。
4. 若选项要取值：优先内联值，否则「吃掉」下一个 token（所以 `--created -5` 里的 `-5` 会被当成值）；不可重复且已出现过则报错。不取值却带内联值（如 `--json=1`）也报错。
5. 值推进 `values[规范名]`，名字记进 `present`；其余 token 进 `positional`。

真实代码（第 5 步的取值与重复检测）：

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

下表总结了这套解析器的行为，读完可以自己验证：

| 命令行写法 | 结果 |
|---|---|
| `-o out`、`--output out`、`--output=out` | 三种都合法，长选项支持 `=` 内联值 |
| `--exclude "*.md" --exclude "raw/**"` | `--exclude` 声明为可重复，两个值都拿到 |
| `--output a --output b` | 报错「specified more than once」 |
| `--json --json` | 不报错（开关类选项的重复只记一次） |
| `-o=out` | 报未知选项：只有长选项支持 `=` |
| `vstg pack -- -strange-name` | `--` 之后的内容作为位置参数传给命令 |
| `--created -5` | `-5` 被当作 `--created` 的值（解析器不检查值是否以 `-` 开头） |

**初学者提示**：`std::map` 是按键排序的字典，`std::set` 是不重复集合，`present` 用 `set` 让查询很快。注意**重复检测只对「要取值」的选项生效**，布尔开关重复不报错（`set` 天然去重）——这是「够用就好」的工程实现，不是完备的 GNU `getopt` 克隆。

#### 6.2.4 参数值转换与输出小工具

解析器只负责把参数变成字符串，具体数值转换由这几个函数完成：

- `parseUnsigned(text, optionName, maximum)` — 字符串转 `std::uint64_t`：`0x` 开头按十六进制、否则十进制；用 `std::stoull()` 检查整个字符串是否都被消耗，再检查不超过 `maximum`；失败抛 `Usage` 且消息带选项名。
- `parseSigned(text, optionName, minimum, maximum)` — 同样的思路，支持负数的十进制与十六进制，并做上下界检查；用于 `--created`（Unix 秒，可以为负）。
- `humanBytes(bytes)` — 把字节数格式化成 `B`/`KiB`/`MiB`/`GiB` 后缀，方便 `pack`/`list` 输出「总共多大」。
- `jsonEscape(text)` — 手写 JSON 字符串转义：`"`、`\`、换行、回车、制表符转成对应转义，其余小于 0x20 的控制字符转成 `\u00xx`；`init --json` 与 `replay inspect --json` 的失败对象靠它保证合法。
- `describeFlags(flags)` — 把回放的 `flags` 整数翻译成 `practice`/`cleared`/`unknown 0x…` 的可读描述。

真实代码（`parseUnsigned()` 的开头，`usageError()` 是抛 `Usage` 异常的一行封装）：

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

这些函数把「解析 + 范围检查 + 错误消息」封装成一次调用，命令里只剩一行 `parseUnsigned(parsed.value("--frames"), "--frames", 1000000)`。源码里的实际上限例如：`--frames` 最大 1,000,000、`--tick-rate` 最大 1000、`--difficulty` 最大 3、`--width`/`--height` 最大 16384、`--initial-score` 最大 `UINT32_MAX`。

**初学者提示**：`std::stoull` 解析失败会抛标准库异常（不是项目的 `Error`），所以 `parseUnsigned` 用 `try/catch (const std::exception &)` 统一转成 `Usage`，用户看到的始终是「参数错误」。另外 `std::cout` 的格式化状态会「粘住」后续输出，要留意恢复。

#### 6.2.5 十个命令逐个看

所有命令都遵循同一条调用链：

```text
main()  →  commandXxx(arguments)  →  parseArguments()  →  [usageError() 抛 Usage]
                                        ↓ 成功
                                  调用库 API（可能抛 Error）
                                        ↓
                           std::cout / std::cerr 输出，return 0 或 1
                                        ↓ 异常一路冒泡
                             main() 的 catch  →  exitCodeFor()  →  进程退出
```

先总览每个命令用到的选项与库 API，再看值得展开的细节：

| 命令 | 主要选项 | 调用的库 API | 输出 | 失败时 |
|---|---|---|---|---|
| `pack` | `-o/--output`（必填）、`--exclude`（可重复） | `PackFile::buildFromDirectory`、`save` | 计数 + 总负载大小 | 异常 → 退出码按 `ErrorKind` |
| `unpack` | `-o/--output`（必填） | `PackFile::load`、`unpackTo` | 写出的文件数 | 同上 |
| `list` | `--json` | `PackFile::load`、`toJson`、`entries` | 表格或 JSON | 同上 |
| `verify` | `--json` | `PackFile::verifyFile`（永不抛） | 报告文本或 JSON | 报告不通过 → 1 |
| `validate` | `--json`、`--strict` | `ContentValidator::validate` | 报告文本或 JSON | `valid()` 为假 → 1 |
| `replay inspect` | `--json` | `ReplayFile::load`、`verify`、`toJson` | 头部/统计/校验详情 | 报告不通过 → 1；JSON 模式下读失败也 → 1 |
| `replay verify` | `--json` | `ReplayFile::verifyFile` | 报告文本或 JSON | 报告不通过 → 1 |
| `replay create-fixture` | `-o`（必填）+ 11 个可选项 | `ReplayFile(header, inputs)`、`save` | 帧数/时长汇总 | 参数错 → 2 |
| `shader` | `-o`、`--embed-header`、`--name` | `ShaderCompiler::detect`、`compile` | 编译器名、SPIR-V 字节数、写出路径 | 无编译器 → 4，编译失败 → 5 |
| `init` | `--name`（必填）+ 13 个可选项 | `generateProject` | 文件清单 + 下一步提示，或 JSON | 生成失败 → 2 |
| `crc32` | 无 | `readFileBytes`、`crc32` | 一行 `0x…` | I/O 失败 → 3 |
| `version` | 无 | `version.hpp` 的 `versionString` | 三行版本信息 | 恒为 0 |

几个值得单独说明的地方：

**归档四兄弟**：`commandPack()` 先检查「恰好一个位置参数」与「必须有 `-o`」，然后三行完成工作：

```cpp
PackFile::BuildOptions options;
options.excludePatterns = parsed.all("--exclude");
const PackFile pack = PackFile::buildFromDirectory(contentDirectory, options);
pack.save(outputPath);
```

之后累加 `entries()` 的 `size` 打印总负载；`commandList()` 在 `--json` 时直接输出 `pack.toJson()`，否则用 `std::setw` 对齐打印 `SIZE`/`CRC32`/`PATH` 表。注意 `commandVerify()` 的设计：`verifyFile()` 把包括「文件不存在」在内的所有失败都转成诊断，所以 `vstg verify missing.vstgpack` 的退出码是 **1（校验失败）而不是 3（I/O 错误）**——「验证」这个动作的结论本身就是「不通过」。

**validate**：`--strict` 只设置 `ContentValidationOptions::strictWarnings`，然后一行 `report.valid() ? 0 : 1` 决定退出码；诊断本身不会因为严格模式而增减。

**replay 的三级结构**：`commandReplay()` 先看第一个参数是不是子命令（`inspect`/`verify`/`create-fixture`），也接受 `help`/`--help`/`-h` 打印回放总帮助；把剩余参数切片后交给对应函数。`replayInspect()` 的 JSON 错误处理很特别：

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

也就是说：**要 JSON 的脚本即使在文件读不出来时也能拿到合法 JSON**（`valid: false` + 错误消息），人类模式则重新抛出，由 `main()` 按 `ErrorKind` 给出 3 或 1。`replayCreateFixture()` 是唯一「无输入也能造出文件」的命令：要求 `-o`，对 11 个可选项做上界检查（`--frames` ≤ 1,000,000、`--tick-rate` > 0 且 ≤ 1000、`--difficulty` ≤ 3），再由 `ReplayFile(header, inputs)` 修正版本/帧数/CRC 并 `save()`。输入由 `makeFixtureInputs()` 按确定性取模规律生成（每 30 帧中有 4 帧 Shot、每 180 帧的第 100 帧 Bomb、每 60 帧中有 20 帧 Slow、方向按帧号周期变化），同样参数永远得到同样字节，适合当测试夹具（fixture）。

**shader**：要求「至少给了 `-o` 或 `--embed-header` 之一」，且 `--name` 只有配合 `--embed-header` 才有意义（否则报用法错误）。随后 `ShaderCompiler::detect()` 找编译器、`compile()` 实际编译；命令本身不检查 `available()`，因为 `compile()` 在找不到编译器时会抛 `ExternalTool`，异常映射自然会给出退出码 4。

**init**：选项最多，但骨架仍是「转换 → 校验 → 调用 → 输出」。细节：`--layout` 先 `trimAscii` 再用 `ProjectGenerator::isKnownLayoutPreset()` 校验；`--engine` 缺省时读环境变量 `VSTG_ENGINE_DIR`；`vendorEngine` 的规则是「`--vendor` 强制复制；未给 `--no-vendor` 且有引擎目录也复制；显式 `--no-vendor` 只记录路径」；`--locales` 按逗号拆分、逐个 `trimAscii` 并丢弃空项；`--width`/`--height`/`--tick-rate` 走 `parseUnsigned` 的范围检查。随后调用非抛异常的 `generateProject()`；失败统一包装成 `Usage`（所以生成失败一律退出 2，不区分 I/O 与格式）：

```cpp
const ProjectGenerationResult result = generateProject(options);
if (!result.ok) { throw Error(ErrorKind::Usage, "init: " + result.error); }
```

`--json` 模式手写 JSON 输出 `ok`/`directory`/`fileCount`/`files` 四个字段（`files` 相对项目目录）；文本模式打印每个创建的文件（前缀 `+`），并按「是否 vendor 引擎 / 是否记录引擎路径」给出不同的下一步构建建议。

**crc32 / version / help**：最短的三个命令。`vstg crc32 <file>` 用 `readFileBytes()` 读入整文件，`crc32(bytes.data(), bytes.size())` 算值，再以 `"0x" + hex32(...)` 打印；`version` 打印 `vstg` 与库版本、归档/回放格式版本、内容 schema 版本（读 `versionString`，值形如 `Release 26.12.100`）；`help` 见 6.2.2。

**初学者提示**：每个 `commandXxx()` 都先检查「位置参数个数」与「必填选项」；命令行程序的普遍习惯是**尽早报错**。多给的参数通常意味着用户写错了命令。

#### 6.2.6 `--json` 输出模式：给脚本看的界面

人读表格，脚本读 JSON。`main.cpp` 里支持 `--json` 的有 `list`、`verify`、`validate`、`replay inspect`、`replay verify`、`init` 六个；`pack`、`unpack`、`shader`、`crc32`、`version` 目前只有人类可读输出。

JSON 的产生位置分两类：

1. **库生成的 JSON**（`list`、`verify`、`validate`、`replay inspect`/`verify`）：库内部用 `nlohmann/json`（只有头文件的 C++ JSON 库）构造有序对象再 `dump(2)`，输出两空格缩进、末尾带换行。键顺序固定，CRC 与 seed 用 `"0x…"` 字符串（避免数字精度/进制歧义），严重度与错误码用固定小写字符串。
2. **`main.cpp` 手写的 JSON**（`init --json` 的摘要、`replay inspect --json` 读文件失败时的错误对象）：用 `jsonEscape()` 拼字符串。原因是 CLI 本身不直接依赖 JSON 库，只为这两处小输出引入依赖不值得。

各命令 JSON 的顶层键（从源码核对）：

| 命令 | JSON 顶层结构 |
|---|---|
| `list --json` | `source`、`version`、`entryCount`、`totalSize`、`entries`（每项 `path`/`offset`/`size`/`crc32`） |
| `verify --json` | `ok`、`errorCount`、`warningCount`、`infoCount`、`diagnostics`（每项 `severity`/`code`/`file`/`pointer`/`message`） |
| `validate --json` | `valid`、`strict`、`filesChecked`、`errorCount`、`warningCount`、`infoCount`、`issues`（同上字段） |
| `replay inspect --json` | `source`、`valid`、`header`（解码后的头）、`inputStats`（含 `buttons` 数组）、`validation`（`valid`/`errorCount`/`warningCount`/`issues`） |
| `replay verify --json` | 与 `verify --json` 相同的诊断报告结构 |
| `init --json` | `ok`、`directory`、`fileCount`、`files`（字符串数组） |

两条使用约定：**JSON 只写 stdout**（错误提示仍去 stderr），所以 `vstg validate x --json > report.json` 得到的一定是合法 JSON；**退出码与 JSON 内容相互独立**，脚本必须两者都检查——`validate --json` 可能输出 `"valid": false` 并以 1 退出，也可能正常退出但 JSON 里带警告。

**初学者提示**：这就是「机器可读输出」的意义：任何 JSON 解析器都能可靠取出字段，不必用正则匹配人类文本。把「稳定标识」（退出码、错误码、JSON 键）与「给人看的消息」分开，是工具能被自动化复用的关键。

**小结 / Recap**：

- `src/main.cpp` 是单文件 CLI：帮助常量 → 通用解析器 → 小工具 → 每个命令一个 `commandXxx()` → `main()` 分发与异常兜底。
- 手写解析器用 `OptionSpec` 描述选项、`ParsedArgs` 装结果，支持别名、`--name=value`、重复选项与 `--` 结束符，非法用法抛 `Usage`。
- 所有失败都汇到 `main()` 的 `catch`，由 `exitCodeFor()` 把 7 种 `ErrorKind` 映射成 0–5；内容/产物问题则通过报告的 `ok()`/`valid()` 直接返回 1。
- 十个命令覆盖归档、校验、回放、着色器、项目生成与 CRC；`--json` 让 `list`/`verify`/`validate`/`replay`/`init` 可被脚本消费，且 JSON 只写 stdout。
- 读 `main.cpp` 的顺序：`main()` 与 `parseArguments()` → 一个简单命令（如 `crc32`）→ 最复杂的 `init`。


### 6.3 `src/content_validator.cpp` — 内容校验器

本章导读：这是工具链里最长的文件（2,949 行，接近全部源码的三分之一）。它把「内容 JSON 写得对不对」变成一份可以逐条阅读、也可以交给脚本处理的诊断清单。这一节先讲清架构——文档种类、诊断代码、三次收尾检查——再按文档家族把规则过一遍。

**文件地图**

| 文件 | 行数 | 作用 |
|---|---|---|
| `src/content_validator.cpp` | 2,949 | 内容校验的全部实现：单文档 schema、跨文件引用、孤儿文件、贴图引用、工程清单 |
| `include/vstg/toolchains/content_validator.hpp` | 97 | 对外接口（第 6.1 节已讲）：`ContentValidationOptions`、`ValidationReport`、`ContentValidator` |

#### 它解决什么问题

一个游戏的内容是一棵互相引用的 JSON 文档树：`game.json` 指向关卡和屏幕，关卡指向背景、弹幕、对话、Boss 角色，屏幕上的按钮又指向别的屏幕。这些引用写在字符串里，写错一个字符不会让程序立刻崩溃，只会让游戏在某个时刻找不到资源。校验器的工作是：在你打开游戏之前，把整棵树读一遍，先检查每个文档自身的类型与取值范围，再检查每一条引用是否指向真实存在的文档，最后提醒「没有任何东西引用它」的孤儿文件。

它的输出不是「成功/失败」两个值，而是一份 `ValidationReport`：里面可以同时有很多条诊断信息。这样你修一次就能看到全部问题，而不是修一个、跑一次、再修一个。只有在输入路径本身不可访问（不存在、不是文件也不是目录、目录读不了）时它才抛异常（`ErrorKind::Io`），因为那已经不属于内容问题了。

#### 关键内容：四层代码

文件从上到下可以分成四层，读的时候可以一层一层看：

1. **文档种类层**：`Kind` 枚举列出 18 个值（17 种文档 + `Unknown` 表示认不出来），`kindNoun()` 给出人类可读名词（例如 "danmaku pattern"），`categoryDirectory()` 给出它应该所在的目录（`characters`、`bullets/lasers`……）。三个辅助函数负责「根据目录名猜种类」（`kindFromDirectoryName`）、「根据 JSON 里的特征字段猜种类」（`inferKindFromJson`）、「根据文件路径猜种类」（`kindFromPath`），单文件校验就靠它们。
2. **校验状态层**：`ValidationState` 是整次校验的总账本，`Context` 是当前位置（文件路径 + JSON 指针），18 个 `read*` 系列函数是读取原语。
3. **规则层**：34 个 `validate*` 函数（8 个 v1 版、26 个 v2 版）。每个文档家族一个主函数，嵌套结构（弹幕发射器、UI 元素、故事节点）再拆小函数。
4. **收尾与入口层**：三个 `resolve*` 函数做跨文件检查，`loadAndValidateDocument`/`loadCategory`/`validateContentRoot`/`validateSingleFile` 负责遍历磁盘，最后是 `ValidationReport` 的两种渲染和 `ContentValidator::validate()` 入口。

`ValidationState` 里最重要的几个字段：

| 字段 | 类型 | 作用 |
|---|---|---|
| `report` | `ValidationReport *` | 诊断写到这里 |
| `docs` | `std::vector<DocRecord>` | 每个校验过的文档（种类、id、文件、文件名主干） |
| `ids` | `std::map<Kind, std::set<std::string>>` | 按种类收集到的所有 id |
| `firstFileForId` | `std::map<Kind, std::map<std::string, std::string>>` | 重复 id 报错时指出「第一次定义在哪」 |
| `referenced` | `std::map<Kind, std::set<std::string>>` | 被别的文档引用过的 id，用于孤儿检查 |
| `references` | `std::vector<PendingReference>` | 待解析的引用（可能接受多个目标种类） |
| `textureReferences` | `std::vector<TextureReference>` | 待检查的贴图名 |
| `gameLoaded` | `bool` | 是否在内容根里成功读到了 `game.json`（决定要不要做孤儿检查） |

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

这段声明的注释说明了 `std::vector<Kind> targets` 的存在理由：屏幕按钮的 `actionTarget` 既可以指向另一个屏幕，也可以指向一段故事，所以一条引用可能有多个合法目标。`context` 是给报错消息用的「谁在引用」，例如 `"boss phase"` 或 `field "fontId"`。

`Context` 的设计值得单独看一眼：它保存文件路径和一个 RFC 6901 JSON 指针（例如 `/events/3/tick` 表示 `events` 数组第 4 个元素的 `tick` 字段）。`child("events")` 给指针追加一段，`index(3)` 追加数组下标，`field("tick")` 直接拼字段名；路径段里如果出现 `~` 或 `/`，会分别转义成 `~0`/`~1`，否则指针本身会解析歧义。

```cpp
[[nodiscard]] Context child(const std::string &key) const
{
    return Context{state, file, pointer + "/" + escapePointerToken(key)};
}
```

#### 工作流程：从路径到报告的四步

```text
validate(path)
  ├─ 普通文件 → validateSingleFile()
  │     └─ kindFromPath() → loadAndValidateDocument() → 加一条"跨文件检查已跳过"的 info
  └─ 目录 → validateContentRoot()
        ├─ ① 判断是项目文件夹还是内容根
        │     有 game.json → 内容根
        │     只有 project.vstg.json → 校验清单，再按 contentRoot 找内容
        ├─ ② 逐个加载：game.json + 15 个类别目录
        │     loadAndValidateDocument(): BOM → UTF-8 → JSON → 种类 → 版本 → 规则
        ├─ ③ 三次收尾检查
        │     resolveReferences() → resolveOrphans() → resolveTextureReferences()
        └─ ④ 生成 ValidationReport（toText / toJson）
```

第一步的「项目文件夹 vs 内容根」值得解释：Designer 的项目目录根上有 `project.vstg.json`，真正的游戏内容在 `Content/`（或清单里 `contentRoot` 指定的子目录）；而一个裸内容根直接就是 `Content/` 目录本身。校验器先探测两个文件名再决定走哪条路。

第二步的加载顺序是固定的：先 `game.json`，再按 `characters`、`backgrounds`、`dialogue`、`danmaku`、`stages`、`screens`、`stories`、`fonts`、`audio`、`spellcards`、`config`、`bullets/shapes`、`bullets/motions`、`bullets/lasers`、`bullets/advanced` 的顺序逐类扫描。每个类别目录只读**直接子文件**里的 `.json`（不递归），文件名排序后逐个校验；不存在的类别目录直接跳过。

`loadAndValidateDocument` 是单文档流水线，它把「读文件 → 检查编码 → 解析 JSON → 判断种类 → 分派规则」串起来：

```cpp
std::size_t contentOffset = 0;
if (bytes.size() >= 3 && bytes[0] == 0xEF && bytes[1] == 0xBB && bytes[2] == 0xBF)
{
    contentOffset = 3; // Tolerate a UTF-8 BOM.
}
// …把 bytes 转成 text，确认是合法 UTF-8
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

注意它对 UTF-8 BOM（文件开头那 3 个字节 `EF BB BF`，Windows 记事本爱加）是容忍的，先跳过再交给 JSON 解析器；但其它编码（GBK、UTF-16）会得到一张明确的「不是合法 UTF-8」错误，而不是一堆莫名其妙的解析错。

#### 诊断代码：四个命名空间、34 个稳定代码

每条诊断有五个字段：`severity`（严重级别）、`code`（稳定代码）、`file`（文件）、`pointer`（JSON 指针）、`message`（给人看的说明）。**代码是给机器看的**：脚本应该匹配 `code`，不要匹配 `message`，因为消息文案随时可能改得更友好。`pointer` 把问题定位到字段级，编辑器可以据此跳转到具体输入框。

代码按「谁的问题」分成四组：

| 前缀 | 数量 | 含义 | 典型代码 |
|---|---|---|---|
| `schema.*` | 14 | 单个文档不符合 schema：缺字段、类型错、超范围、枚举不合法…… | `schema.missingField`、`schema.invalidType`、`schema.invalidRange`、`schema.invalidEnum`、`schema.invalidColor`、`schema.invalidArraySize`、`schema.invalidValue`、`schema.unknownEnumValue`、`schema.duplicateId`、`schema.inconsistentAim`、`schema.formatVersion`、`schema.idCharacters`、`schema.idLength`、`schema.emptyArray` |
| `content.*` | 17 | 文档之间、文件与目录之间的关系问题 | `content.missingReference`、`content.duplicateId`、`content.filenameMismatch`、`content.unreferencedFile`、`content.missingTexture`、`content.missingGameJson`、`content.invalidContentRoot`、`content.eventOrder`、`content.missingClearEvent`、`content.eventBeyondLength`、`content.unknownPath`、`content.unknownDropItem` 等 |
| `json.*` | 2 | 文件根本不是合法 JSON | `json.parseError`、`json.rootNotObject` |
| `io.*` | 1 | 读文件失败（权限、磁盘……） | `io.readFailed` |

完整清单和每个代码的含义在 `toolchain/README.md` 的「Validation rules and diagnostic codes」一节，本节的表格只挑最常用的。代码分类的逻辑比数量更重要：**`schema.*` 通常改一个文件就能修好，`content.*` 往往要跨文件确认，`json.*` 说明文件坏了，`io.*` 说明环境有问题。**

严重级别只有三档，和 `diagnostics.hpp` 里的 `Severity` 对应：`error` 一定让报告无效；`warning` 在普通模式下只是提醒，加 `--strict` 时才让报告无效；`info` 永远不影响结果。校验器在写规则时就决定了每条诊断的级别，比如「id 里有非 ASCII 字符」是 warning（还能用，但做文件名不稳妥），「引用了不存在的 id」是 error（游戏一定跑不对）。

#### 读取原语：18 个 `read*` 函数

所有 schema 检查都通过这些函数完成，它们就是这套校验的「类型系统」：每个函数先调用 `member()` 找字段（找不到且必填就报 `schema.missingField` 并返回空指针），再检查 JSON 类型，再检查取值范围，成功才写回输出参数。

| 函数 | 负责 | 对应代码 |
|---|---|---|
| `readString` | 字符串；可选要求非空 | `schema.invalidType` / `schema.invalidValue` |
| `readInteger` | 整数；可带最小/最大值；拒绝超 int64 的 unsigned | `schema.invalidRange` |
| `readNumber` | 浮点数；可带范围；拒绝 NaN/Inf | `schema.invalidRange` |
| `readBool` | 布尔 | `schema.invalidType` |
| `readObject` / `readArray` | 对象、数组；数组可要求最小长度 | `schema.invalidType` / `schema.invalidArraySize` |
| `readEnum` | 枚举；未知值默认报错，也可降级为 warning | `schema.invalidEnum` / `schema.unknownEnumValue` |
| `readColor` | 4 元 `[r,g,b,a]`，每项 `[0,1]` | `schema.invalidColor` |
| `readVec2` / `readOptionalVec2` | 2 元 `[x,y]` | `schema.invalidType` |
| `readRectField` | 4 元 `[x,y,w,h]`，也接受 `{x,y,w,h}` 对象 | `schema.invalidType` |
| `readLocalizedField` | 本地化文本：`{"en":"...", ...}` 对象或纯字符串（v1 兼容） | `schema.invalidType` |
| `checkContentRelativePath` | 内容内相对路径，必须通过 `validateSafeRelativePath()` | `schema.invalidValue` |

注意这些函数**不抛异常**：类型不对就记一条诊断、返回 `false`，调用方继续检查下一个字段。这样同一个文档里可以一次列出所有字段的问题。这是校验器代码看起来像「一串 if」的原因，也是它为什么能一次报告几十条问题。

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

上例是 `readInteger` 的范围检查：`rangeText()` 会把 `[1, 1000]`、`>= 0`、`<= 100` 这类边界翻译成人话，所以报错信息直接告诉你怎么改。范围值本身是「调用点写的」——`readInteger(context, root, "tickRate", tickRate, true, 1, 1000)` 里的 `1, 1000` 就是规则。

#### 规则大全：按文档家族分组

下面这张表是本节最实用的一张：左边是你大概会写错的东西，右边是校验器真正检查的点。注意**校验器没有一份数据驱动的 schema 表**——每条规则都写在对应家族的 `validate*` 函数里，字段名、范围、默认值都是手写的 C++ 调用。想加一个字段的检查，就是去对应函数里加一行 `readNumber(...)`。

| 文档家族（目录） | 主函数 | 必填与关键规则 |
|---|---|---|
| 游戏清单 `game.json` | `validateGameV2`（v1 用 `validateGame`） | `title`、`logicalWidth`/`logicalHeight`（1–16384）、`tickRate`（1–1000）；`splashScreen`/`titleScreen`/`story`/`startupStage`/`gameConfig` 引用；`characters[]`/`stages[]` 引用列表（重复引用 warning、空列表 warning）；`defaultLocale`/`locales` |
| 工程清单 `project.vstg.json` | `validateProjectManifestV2` | `formatVersion` 必须为 1（内容文档才是 2）；`projectId` 必填；`name` 本地化；可选 `contentRoot`/`sourceRoot`/`buildRoot`/`cacheRoot`/`enginePath`/`defaultLocale`/`gameManifest`/`buildPreset`；`vendoredEngine` 布尔；`locales` 字符串数组 |
| 角色 `characters/` | `validateCharacterV2`（v1：`validateCharacter`） | `name`、`role` 枚举（`player`/`boss`/`midboss`/`enemy`/`narrator`/`extra`）；`sprite`/`focusSprite` 贴图；`speed`/`focusSpeed`/`hitbox`/`lives`（0–99）/`bombs`；`portraits[]`（id、label、texture、frames、scale、offset、anchor）；`defaultFont` 字体引用、`nameColor` |
| 背景 `backgrounds/` | `validateBackgroundV2` | 本地化 `name`、`topColor`/`bottomColor`、`starCount`/`starSpeed`/`starColor`；`layers[]`（texture、scroll、repeat、alpha 0–1、tint、scale、offset） |
| 对话 `dialogue/` | `validateDialogueV2` | `lines[]` 至少 1 条；每行 `speaker`、`portrait` 贴图、`side`（`left`/`right`/`center`）、本地化 `text`、`duration`、`fontId`/`voiceId` 引用、`expression` |
| 弹幕 `danmaku/` | `validateDanmakuV2`（v1：`validateDanmaku`） | `emitters[]` 至少 1 个；发射器 `id` 在**本模式内**唯一（重复报 `schema.duplicateId`）；`type` 枚举（v1 是 `ring`/`fan`/`aimed`/`random`，v2 增加 `spiral`/`burst`/`laser`）；`aim` 枚举（v2 增加 `player_lead`/`fixed`/`random`）；`type: "aimed"` 时 aim 必须是玩家瞄准类，否则报 `schema.inconsistentAim`；`bullet` 子弹外观；`shapeId`/`motionId`/`laserId`/`advancedId` 引用 |
| 关卡 `stages/` | `validateStageV2`（v1：`validateStage`） | `background`/`music`/`bossMusic` 引用；`length`；`playerSpawn`；`storyScene`/`endingId`；`events[]` 必须存在；事件 `tick` 必须非降序（否则 `content.eventOrder` warning）、不得超出 `length`（`content.eventBeyondLength` warning）；事件类型 v1 四种（`wave`/`dialogue`/`boss`/`clear`），v2 增加 `music`/`effect`/`spellcard`/`wait`；整关没有 `clear` 事件时 warning |
| 子弹定义 `bullets/*/` | `validateBulletShapeV2`、`validateBulletMotionV2`、`validateLaserV2`、`validateAdvancedBulletV2` | 形状：`kind`（`texture`/`circle`/`ellipse`/`polygon`/`ring`/`star`/`capsule`）、`radius`/`outline`/`sides`（3–1024）/`innerRadius`/`points`/`generatorExpression`；运动：`kind` 加 `speedExpression`/`angleExpression`/`xExpression` 等公式字段与 `variables`；激光：`kind`、`width`/`length`、`warmupTicks`/`activeTicks`/`cooldownTicks`、`rotateSpeed`/`lengthSpeed`、`texture`、`motionId`；高级弹：`aim`/`spread`/`speed`/`accel`/`maxSpeed`/`angularVelocity`/`lifetime`、`splitShapeId`/`splitAtTick`/`splitCount` |
| 符卡 `spellcards/` | `validateSpellCardV2` | `characterId`/`patternId` 引用；`durationTicks`/`hp`/`bonus`；`effectKind` 枚举与 flash/shake/tint/slowdown/overlay 参数；`backgroundTexture` 贴图；`startSfx`/`declareVoice` 音频引用 |
| 屏幕 `screens/` | `validateScreenV2` → `validateUiElementV2` | `kind` 枚举（`splash`/`title`/`main_menu`/`stage_select`/`hud`/`pause`/`game_over`/`story`/`ending`/`custom`）；`background`/`music`/`ambience` 引用；`elements[]` 每个元素：`kind`（`label`/`button`/`image`/`bar`/`panel`/`spacer`）、`rect`、`rotation`、`color`/`textColor`、`fontId`、`fontSize`、`zOrder`、`action` 枚举、`actionTarget`（屏幕**或**故事）、`value` 0–1；`nextScreen` 引用、`fadeInTicks`/`fadeOutTicks` |
| 故事 `stories/` | `validateStoryV2` | `scenes[]` 至少 1 个；节点 `kind` 枚举（`line`/`choice`/`jump`/`end`/`ending`/`music_change`/`background_change`/`effect`/`wait`）；节点里的 `targetScene` 必须指向**同一个故事里**的场景（否则 error）；`endings[]` 的 `sceneId` 同样必须存在；`speakerId`/`fontId`/`voiceId`/`backgroundId`/`musicId`/`screenId` 引用 |
| 字体 `fonts/` | `validateFontV2` | `name`/`family`；`file` 是安全的内容相对路径；`pixelSize`（1–4096）、`weight`（1–1000）、`italic`/`pixelArt`、`lineHeight`、`letterSpacing`、`locales`/`usages` 数组、`fallbackId` 字体引用 |
| 音频 `audio/` | `validateAudioV2` | 本地化 `title`；`path` 安全相对路径；`category`（`music`/`sfx`/`ambience`/`voice`）；`volume` 0–1、`loop`、`fadeInTicks`/`fadeOutTicks`、`styleTags`、`loopStartTick`/`durationTicks` |
| 游戏配置 `config/` | `validateGameConfigV2` + `validateScreenLayoutV2` | 分辨率、`resolutionMode`（`letterbox`/`stretch`/`integer_scale`）、`resolutionPresets[]`、`vsync`/`frameRateLimit`/`integerScaling`、四路音量 0–1、`bgmStyles[]`（`trackId` 音频引用）、`keyBindings[]`（`primary`/`secondary` 扫描码）、`defaultDifficulty`（`Easy`/`Normal`/`Hard`/`Lunatic`）、屏幕/故事/关卡/字体引用；`layout` 块的 preset、playfield/sidebar 矩形（坐标 −8192–8192、宽高 0–8192）、`hudOverlayScreen` 屏幕引用；未知 preset 只 warning，缺 `layout` 也合法 |

（更多字段见 `toolchain/README.md`。）

两个细节：

- **`type: "aimed"` 的互相约束**。`aimed` 的意思是「朝玩家发射」，那 `aim` 字段就只能是 `player`（v1）或 `player`/`player_lead`（v2）；如果写了 `aimed` 却把 `aim` 设成 `none`，校验器报 `schema.inconsistentAim`。这种「两个字段必须互相匹配」的规则叫跨字段约束（cross-field constraint），比单字段类型检查更容易被漏掉。
- **关卡事件的时间轴**。校验器不执行游戏，但它维护 `previousTick`，逐个事件比较：tick 变小就 warning（事件顺序乱了），tick 超过 `length` 就 warning（永远不会触发），整关没有 `clear` 就 warning（游戏没有结束条件）。这些都不是 error，因为引擎可能仍然能跑；但它们几乎总是作者写错了。

#### 跨文件检查：三本账的收尾

所有文档加载完后，校验器执行三遍收尾：

1. **`resolveReferences()`**：把加载阶段登记的每条 `PendingReference` 拿去 `ids` 账本里查。查到了就把目标 id 记进 `referenced`（供孤儿检查用）；查不到就报 `content.missingReference`，消息里写清「是谁在引用谁、去哪找」。一条引用有多个目标种类时，任何一个种类包含该 id 就算通过。
2. **`resolveOrphans()`**：遍历所有文档，如果一个文档的 id 从来没被别人引用过，就报 `content.unreferencedFile` warning。有三种豁免：`game.json`（根）、`screens/` 里的屏幕（运行时按流程打开，不一定被静态引用）、工程清单；`id` 为空的文档也不参与。这个检查还受 `checkOrphanFiles` 选项控制——Designer 校验时把它关掉，因为编辑器里「刚建好还没被引用」的文档太常见。
3. **`resolveTextureReferences()`**：把所有贴图名和 `textures/` 目录里的图片文件主干（`bg_night.png` → `bg_night`）比对。但有个重要前提：**只有 `textures/` 里至少有一张图片时才检查**。刚脚手架生成的项目还没有美术资源，不应该因为贴图没画就被判一堆问题；如果一张图都没有，这个检查直接返回。

```cpp
for (const Kind target: reference.targets)
{
    const auto kindIt = state.ids.find(target);
    if (kindIt != state.ids.end() && kindIt->second.count(reference.id) != 0)
    {
        found = true;
        state.referenced[target].insert(reference.id);
    }
    // …拼出 "characters or stories" 这类可读的搜索位置说明
}
if (!found)
{
    state.add(Severity::Error, "content.missingReference", reference.file, reference.pointer,
              reference.context + " references " + kindNoun(primary) + " \"" + reference.id +
              "\" which does not exist in " + searched + "/");
}
```

引用检查有一个容易误解的点：**它只按 `id` 匹配，不按文件路径匹配。** 也就是说 `characters/player.json` 里写 `"id": "player"`，别处写 `"playerId": "player"` 才能对上；文件名和 id 不一致本身只是一条 `content.filenameMismatch` warning（方便人找文件），不影响引用。另外 id 只在「同一种文档」内唯一：一个角色和一个关卡可以同时叫 `stage_01`，互不冲突。

#### 工程清单、项目文件夹与 v1 迁移

**项目文件夹 vs 内容根。** `validateContentRoot()` 先看 `game.json` 在不在：在，就当内容根校验；不在但有 `project.vstg.json`，就当 Designer 项目文件夹处理——先校验工程清单（`formatVersion` 必须是 1），再读清单里的 `contentRoot` 字段找到内容目录。`contentRoot` 要经过 `validateSafeRelativePath()`，写成 `../../etc` 这种越界路径会报 `content.invalidContentRoot`，并回退到默认的 `Content/`。清单被解析了两遍：校验器已经报过 JSON 错误，读 `contentRoot` 时再解析一次、失败就静默回退——这样「清单坏了」和「内容照常检查」两件事互不阻塞。显示路径也会跟着变：项目文件夹模式下诊断里写 `Content/game.json`，裸内容根模式下写 `game.json`。

**v1 迁移支持。** 这套内容是渐进演进的：早期只有 6 种文档（游戏、角色、背景、对话、弹幕、关卡），后来才有屏幕、故事、字体、音频、子弹、符卡、配置。于是校验器保留了两套规则：`formatVersion` 是 1 的文档走历史版 `validateXxx`（当年发布的夹具至今仍然合法），是 2 的走 `validateXxxV2`；而只有 v2 才存在的文档种类，如果写了 1 会得到一条明确的 `schema.formatVersion` 错误（例如 `screen documents require "formatVersion": 2`）。v1 兼容还体现在一些宽容读法上：本地化文本允许直接写字符串（当作英文）、`config` 缺 `layout` 块时按默认布局处理、个别枚举式的字符串（例如 wave 的 `path`、config 的 layout `preset`）未知值降级为 warning 而不是 error——原则是「旧的合法内容不要因为工具链升级而突然变红」。

**重复 id 与文件名检查的作用域。** 注意两处检查都带 `fromContentRoot` 条件：只有内容根里的文档才参与「同类别重复 id 是 error」和「文件名主干 vs id 不一致是 warning」。工程清单本身单独加载时当然不该和内容文档抢 id。

#### 它和谁协作

- **向上**：`src/main.cpp` 的 `vstg validate` 子命令构造 `ContentValidationOptions`（`--strict` 控制 `strictWarnings`），调用 `ContentValidator::validate()`，把 `report.toJson()` 或 `report.toText()` 打到终端，用 `report.valid()` 决定退出码 0 还是 1。Designer 的 `designer/framework/validation/ValidationService.cpp` 在进程内调用同一个类（`strictWarnings=false`、`checkOrphanFiles=false`），把诊断转换成 UI 的 issue 列表——这就是「工具链被内嵌」的最直接例子。
- **向下**：读文件用 `file_util` 的 `readFileBytes`；路径安全用 `path_util` 的 `validateSafeRelativePath`；UTF-8 与大小写用 `string_util`；诊断结构与报告用 `diagnostics`；抛错用 `error`。JSON 解析与输出用第三方库 nlohmann/json。

#### 初学者提示

不要从第 1 行往下读。推荐顺序：① 看 `Kind`/`kindFromDirectoryName` 弄清「目录 ↔ 文档种类」；② 看 `ValidationState`/`Context` 与一个 `read*` 函数；③ 读 `validateCommon()`；④ 挑一个最短的家族（`validateCharacter` v1）和它的 v2 版对照；⑤ 读 `loadAndValidateDocument()` 的分派 switch；⑥ 最后读三个 `resolve*`。回头看那 2,949 行会发现它只是同一套「找字段、查类型、查范围、登记引用」的模式重复了 34 遍。另一个值得注意的点：这个文件**没有任何数据驱动的 schema 表**，规则即代码——所以它的可读性来自命名和分段，而不是配置。

**小结**

- `content_validator.cpp` 的架构是「加载 → 单文档规则 → 三遍收尾（引用、孤儿、贴图）→ 报告」，34 个校验函数按文档家族分工。
- 诊断代码分 `schema.*`（单文件 schema）、`content.*`（跨文件关系）、`json.*`（解析）、`io.*`（读取）四组共 34 个，severity 分 error/warning/info 三档；匹配脚本请用 code。
- 每个字段的检查都通过 18 个 `read*` 原语完成：类型、范围、枚举、颜色/向量/矩形、本地化文本、安全路径；规则是手写代码，不是 schema 表。
- 跨文件检查只按 id 匹配：缺失引用是 error，孤儿文件/文件名不一致/贴图缺失/事件顺序是 warning；贴图检查只在已有美术资源时生效。
- v1 文档保留历史规则，v2 文档走新规则；只有 v2 才有的文档类型必须声明 `formatVersion: 2`；纯字符串本地化文本、缺失 `layout` 等旧写法仍然接受。

### 6.4 `diagnostics.cpp` 与 `error.cpp` — 诊断与错误

本章导读：校验器、打包器、回放器都遵守同一套「报告」约定，而所有「程序没法继续」的失败都走同一套异常约定。这一节讲这两个小文件：一个负责把问题收集成可读也可机读的清单，一个负责给失败分类并映射到退出码。

**文件地图**

| 文件 | 行数 | 作用 |
|---|---|---|
| `src/diagnostics.cpp` | 125 | `DiagnosticReport` 的收集、计数、合并与 text/JSON 渲染 |
| `include/vstg/toolchains/diagnostics.hpp` | 83 | `Severity`、`Diagnostic`、`DiagnosticReport` 的声明 |
| `src/error.cpp` | 66 | `Error` 异常、`ErrorKind` 分类、名称与退出码映射、`fail()` |
| `include/vstg/toolchains/error.hpp` | 59 | 错误类型与异常类的声明 |

#### `src/diagnostics.cpp` — 一条诊断长什么样（125 行）

**它解决什么问题**：如果校验器发现 30 个问题却只能抛第一个异常，用户就得改一个跑一次。所以内容层面的问题一律「收集」：检查点一路往 `DiagnosticReport` 里追加，最后一次性打印。这个文件就是那个容器和它的两种输出格式。

**关键内容**：
- `severityName()` — `Severity::Info/Warning/Error` → `"info"/"warning"/"error"`，这是文本和 JSON 里出现的稳定字符串。
- `DiagnosticReport::add()` — 追加一条，五个参数原样搬进 `Diagnostic` 结构体。
- `DiagnosticReport::merge()` — 把另一个报告接在尾部；带 `filePrefix` 的重载会给每条诊断的文件路径加前缀，用于把「单文件报告」合并进「内容根报告」。库内部目前只用不带前缀的重载，带前缀的留给嵌入方。
- `errorCount()`/`warningCount()`/`infoCount()`/`ok(strictWarnings)` — 计数与判定；`ok(true)` 时 warning 也算失败。
- `toJson()` — 输出 `{"ok":bool,"errorCount":N,"warningCount":N,"infoCount":N,"diagnostics":[...]}`；用 `nlohmann::ordered_json` 保证字段顺序固定，脚本 diff 时更友好。
- `toText()` — 一行一条，格式为 `severity [code] file#pointer: message`，文件或指针为空时相应部分省略。

**工作流程**：调用方构造报告 → 各检查点 `add()` → 视需要 `merge()` → 用 `ok()` 判断成功与否 → 用 `toText()` 给人看 / `toJson()` 给机器看。`ok()` 不收 `Severity` 而是收布尔 `strictWarnings`，因为这是唯一影响成功判定的开关：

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

**它和谁协作**：`ValidationReport`（校验器）、`PackFile::verifyFile()`、`ReplayFile::verifyFile()` 都包含或返回 `DiagnosticReport`；`main.cpp` 用它实现 `--json`；Designer 把 `Diagnostic` 转成 UI 问题列表。

**初学者提示**：`Diagnostic` 只是普通结构体（五个 `std::string` 字段），没有虚函数、没有继承——C++ 里「值类型 + 容器」往往比复杂的类层次更好用。

#### `src/error.cpp` — 失败为什么分七类（66 行）

**它解决什么问题**：报告处理「用户的内容不对」，异常处理「程序没法继续」：文件读不了、格式坏到无法解析、参数不合法、找不到外部编译器、编译器失败、内部不变量被破坏。每种失败对应不同的修复动作，所以 `Error` 带一个 `ErrorKind` 类别，CLI 再把它映射成稳定的退出码。

**关键内容**：
- `ErrorKind` — `Io=0`、`Format=1`、`Validation=2`、`ExternalTool=3`、`Process=4`、`Usage=5`、`Internal=6`。
- `Error` — 继承 `std::runtime_error`，多存一个 `kind_`；手写了拷贝构造与拷贝赋值（要同时复制基类消息和 `kind_`），移动操作交给编译器默认生成。`what()` 直接来自基类保存的消息。
- `errorKindName()` — 稳定小写名（`"io"`、`"format"`、`"external-tool"`……）。
- `exitCodeFor()` — 把类别映射成 CLI 文档里的进程退出码。
- `fail()` — 一行式抛错：`fail(ErrorKind::Io, "...")`。

| `ErrorKind` | 名称 | 退出码 | 典型场景 |
|---|---|---|---|
| `Io` | `io` | 3 | 文件/目录不存在、读不了、写失败 |
| `Format` | `format` | 1 | 归档/回放头部坏了、路径不安全、超过格式上限 |
| `Validation` | `validation` | 1 | 内容校验不通过（CLI 通常用报告而不是抛这个） |
| `ExternalTool` | `external-tool` | 4 | 找不到 glslc/glslangValidator |
| `Process` | `process` | 5 | 外部编译器跑了但失败 |
| `Usage` | `usage` | 2 | 命令行参数或 API 参数不合法 |
| `Internal` | `internal` | 1 | 不变量被破坏（理论上不该发生） |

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

**它和谁协作**：`main.cpp` 在最外层 `catch (const Error &error)`，打印 `vstg: error: <what()>` 并用 `exitCodeFor(error.kind())` 返回退出码；`pack_file.cpp`/`replay_file.cpp`/`project_generator.cpp`/`content_validator.cpp` 抛 `Error`；`*_verifyFile()` 又把 `Error` 转成诊断，因为「验证一个坏文件」是正常业务而不是程序崩溃。Designer 的 `ValidationService` 也用 `catch (const std::exception &)` 兜底。

**初学者提示**：这是 C++ 异常的标准用法——自定义异常类型 + 错误类别枚举。记住两句话：`what()` 是给人看的消息（可能随时改），`kind()` 是给程序看的分类（稳定）。想在 CLI 里新增退出码，只需要改 `exitCodeFor()` 和 README 的表格，其它代码不用动。

**小结**

- `DiagnosticReport` 是内容问题的容器：add/merge/计数/`ok()`，输出为逐行文本或稳定字段顺序的 JSON。
- 一条诊断 = severity + 稳定 code + file + RFC 6901 pointer + message；脚本匹配 code，人看 message。
- `ErrorKind` 把程序失败分成 7 类，`exitCodeFor()` 映射为退出码 0–5；`Error` 继承 `std::runtime_error`，`what()` 给消息、`kind()` 给分类。
- 两条通道的分工：内容问题走报告（一次报全），程序问题走异常（尽早中止）。
- `verifyFile()` 把异常翻译成诊断，所以「验证」永远不会因为坏文件而崩溃。

### 6.5 通用工具 —— crc32 / file_util / path_util / string_util / bytes / process

本章导读：这一节讲 7 个「小零件」文件：CRC-32 校验、整文件读写、路径安全、字符串工具、小端序字节助手、外部进程启动。它们各自只有几十到两百多行，但整个工具链的正确性与安全性都建立在这些零件上。

**文件地图**

| 文件 | 行数 | 作用 |
|---|---|---|
| `src/crc32.cpp` | 51 | CRC-32/IEEE 校验和（查表法、可流式） |
| `src/file_util.cpp` | 133 | 读/写整个文件，写入是「临时文件 + 重命名」的原子替换 |
| `src/path_util.cpp` | 249 | 可移植相对路径校验、安全拼接、通配符匹配、目录扫描 |
| `src/string_util.cpp` | 169 | UTF-8 校验、大小写/裁剪、slug、C++ 标识符、十六进制、UTC 时间 |
| `src/detail/bytes.hpp` | 73 | 内部小端序读写助手（不安装） |
| `src/detail/process.hpp` | 31 | 子进程接口：`ProcessResult`、`runProcess()`、`describeCommand()` |
| `src/detail/process.cpp` | 225 | POSIX fork/exec 与 Windows CreateProcess 的实现，捕获合并输出 |

（对应的公共头文件 `include/vstg/toolchains/crc32.hpp`、`file_util.hpp`、`path_util.hpp`、`string_util.hpp` 在第 6.1 节已按接口讲过，这里重点看实现。）

#### 先补一课：字节、十六进制与小端序

多字节整数在磁盘上有两种排法：高位字节在前叫大端序（big-endian），低位字节在前叫小端序（little-endian）。本项目所有二进制格式都规定小端序。举例：SPIR-V 的魔数 `0x07230203` 写进文件是 `03 02 23 07`；`readU32()` 从这 4 个字节拼回来就是 `0x07230203`。十六进制每两位正好是一个字节，所以看二进制格式时用十六进制最方便。

#### `src/crc32.cpp` — CRC-32/IEEE（51 行）

**它解决什么问题**：文件在复制、下载、打包解包的过程中可能损坏一两个字节。CRC-32 用 4 个字节给任意长的数据算一个「指纹」：数据不变指纹不变，数据变了几乎一定变。归档的每条文件载荷、回放的整个输入区都带这个指纹，读回来重算并比对就能发现损坏。

**关键内容**：算法参数是多行式 `0xEDB88320`（IEEE 802.3，zlib/PNG 用的同一个）、初始值 `0xFFFFFFFF`、输出前异或 `0xFFFFFFFF`、输入输出按位反转（reflected）；这些细节藏在 `kPolynomial`/`kInitial` 常量和 `value()` 的收尾异或里，对使用者透明。`makeTable()` 在编译期（`constexpr`）生成 256 项查表；`update()` 流式喂数据：`state = table[(state ^ byte) & 0xFF] ^ (state >> 8)`；`value()` 返回最终值；`compute()` 一次性算完。两个可验证的测试值：空输入 `0x00000000`，`"123456789"` 是 `0xCBF43926`。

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

**工作流程**：构造（内部状态 `0xFFFFFFFF`）→ 多次 `update()` → `value()`。因为接口把「初始异或/最终异或」藏起来，调用方看到的 CRC 与常见工具（如 `zlib.crc32`）完全一致。

**它和谁协作**：`pack_file.cpp` 给每条载荷算 CRC 并写入索引；`replay_file.cpp` 给输入区算 `payloadCrc32`；`main.cpp` 的 `vstg crc32` 子命令直接调 `crc32()`；测试 `tests/test_crc32.cpp` 用标准测试向量盯住算法。

**初学者提示**：CRC 不是加密，只防意外损坏，不防篡改；查表法是经典的「空间换时间」。

#### `src/file_util.cpp` — 整文件读写与原子写入（133 行）

**它解决什么问题**：工具链的每个功能都在读 JSON 或写二进制产物。直接 `ofstream` 写有个风险：写到一半程序崩溃或断电，目标文件就变成半个坏文件。`writeFileBytes()` 用「先写临时文件、再重命名」保证目标文件要么是旧的完整版本、要么是新的完整版本，不会出现半成品。

**关键内容**：`readFileBytes()` 先 `file_size()` 拿长度（顺便检查是否超过 `size_t` 上限），再二进制打开、一次读进 `std::vector<std::uint8_t>`，最后检查 `gcount()` 是否短读、`bad()` 是否有错；任何失败都 `fail(ErrorKind::Io, ...)`。`writeFileBytes()` 递归创建父目录；用 `makeTemporaryPath()` 生成同目录下的唯一临时名（`<原名>.vstg-tmp-<pid>-<counter>`）；写入、`flush`、检查流状态；`std::filesystem::rename()` 覆盖目标。Windows 的 `rename` 不能覆盖已存在目标，所以失败时先删目标再重命名一次——这个分支是跨平台兼容的关键。`readTextFile()`/`writeTextFile()` 是纯文本重载；写文本不做换行转换（任何平台都写 UTF-8 原字节）。

```cpp
const std::filesystem::path temporary = makeTemporaryPath(path);
{
    std::ofstream stream(temporary, std::ios::binary | std::ios::trunc);
    // …写数据、flush、检查失败时删除临时文件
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

**工作流程**：读 = 查大小 → 开流 → 读满 → 验错；写 = 建父目录 → 写临时文件 → 重命名 →（Windows 失败时删除重试）。所有错误都带路径信息抛 `ErrorKind::Io`，方便 CLI 直接打印。

**它和谁协作**：几乎所有模块都用它：校验器读 JSON、打包器读写归档、回放器读写回放、着色器编译器写 `.spv` 和头文件、生成器写整个项目。临时文件命名用进程号 + 原子计数器，避免并发进程互相覆盖。

**初学者提示**：`std::error_code` 版本的 filesystem API（`file_size(path, ec)`、`rename(a, b, ec)`）不抛异常，失败通过 `ec` 返回；这个文件统一用它们再自己抛 `Error`，好处是错误消息可以带上业务上下文（"cannot read ..."）。

#### `src/path_util.cpp` — 可移植路径与通配符（249 行）

**它解决什么问题**：归档解包是典型的「路径穿越（path traversal）」风险点：如果归档里有一条 `../../.ssh/authorized_keys`，天真地 `root / entry.path` 拼接就会写到归档目录之外。`validateSafeRelativePath()` 就是那道理性检查：**它比 POSIX 允许的更严格**，目的是让「在 Linux 上打的包，在 Windows 上解也安全，反之亦然」。

**关键内容**：
- `toGenericString()` — 把 `std::filesystem::path` 转成用 `/` 分隔的字符串，诊断和 JSON 里统一用这种写法。
- `validateSafeRelativePath()` — 返回空串表示安全，否则返回人话原因。规则：非空；总长 ≤ 4095；不能是绝对路径（不以 `/` 开头）；不能以 `/` 结尾；不能有空段/`.`/`..` 段；每段 ≤ 255；不能是 Windows 保留设备名（`CON`/`PRN`/`AUX`/`NUL`/`COM1-9`/`LPT1-9`，比较时不区分大小写、忽略扩展名）；段内不能有 NUL/控制字符；不能有 Windows 禁用字符 `< > : " | ? *` 与反斜杠；段末不能是空格或点（Windows 会静默去掉它们）。
- `isSafeRelativePath()` — 上面函数的布尔版；`safeJoin(root, rel)` — 校验后拼接，不合法就抛 `ErrorKind::Format`；解包时每条路径都重新过这一关。
- `globMatch()` — 手写递归通配符匹配：`*` 不跨 `/`，`?` 匹配单个非 `/` 字符，`**` 可跨 `/`，`**/` 匹配零个或多个目录前缀；无转义、无字符类、区分大小写。
- `normalizeExcludePatterns()` / `isExcluded()` — 规整用户输入的排除模式（去空白、`\`→`/`、去掉 `./` 和开头的 `/`、尾部 `/` 变成 `/**`），没有 `/` 的模式还会拿文件名主干再匹配一次，所以 `--exclude "*.tmp"` 能匹配任意层级的 `.tmp`。
- `collectRegularFiles(root)` — 递归收集普通文件，**跳过符号链接**（保证包内容可复现、不会把链接目标带进去），按字节序排序。

```cpp
if (segment.empty()) { return "path contains an empty segment"; }
if (segment == "." || segment == "..") { return "path contains a '.' or '..' segment"; }
if (segment.size() > 255) { return "path segment is longer than 255 bytes"; }
if (isReservedWindowsName(segment)) { return "path segment uses a reserved Windows device name"; }
```

**工作流程**：路径安全 = 逐段（segment）扫描 → 先拦绝对路径/越界段 → 再拦字符与长度 → 最后拦跨平台陷阱。通配符匹配 = 递归函数 `matchGlob()`，遇到 `**` 时枚举所有可能的 `/` 边界回溯；`**/` 有单独的特化 `matchStarStarSlash()`。

**它和谁协作**：`pack_file.cpp` 用 `validateSafeRelativePath()` 检查打包条目、用 `collectRegularFiles()` 找文件、用 `isExcluded()` 过滤；`unpackTo()` 用 `safeJoin()` 防穿越；`content_validator.cpp` 用 `validateSafeRelativePath()` 检查 `contentRoot`、`audio.path`、`font.file`；`shader_compiler.cpp` 与 `file_util.cpp` 用 `toGenericString()` 拼错误消息。

**初学者提示**：安全相关代码的读法是「顺着最坏情况想」：如果这段路径来自攻击者，它能做什么？`..`、绝对路径、Windows 保留名、超长路径、NUL 字节都是真实攻击面。这个文件把「安全」写成了返回原因字符串的纯函数，既方便测试，也方便在不同地方复用同一套规则。

#### `src/string_util.cpp` — 字符串小工具（169 行）

**它解决什么问题**：JSON 必须是合法 UTF-8；文件名要能当 id；十六进制要统一小写；回放时间戳要 ISO-8601。这些零散需求集中在这一个文件，避免每个模块各写一份。

**关键内容**（小而密，用表格看）：

| 函数 | 作用 | 备注 |
|---|---|---|
| `isValidUtf8()` | 校验 UTF-8 合法性 | 拒绝过长编码（overlong）、UTF-16 代理区（surrogate）、> U+10FFFF、截断序列、把续字节当首字节 |
| `toLowerAscii()` / `trimAscii()` | ASCII 大小写、去空白 | 只动 ASCII 字节，不碰多字节字符 |
| `startsWith()` / `endsWith()` | 前后缀判断 | 用 `string_view::compare`，不分配内存 |
| `slugify()` | 显示名 → 文件名/ID 安全 slug | `"My First Game!"` → `"my_first_game"`，非 ASCII 字节折叠成单个分隔符，去掉首尾分隔符 |
| `sanitizeIdentifier()` | 任意文本 → 合法 C++ 标识符 | 非法字符换 `_`，数字开头补 `_`，空结果变 `"spv"`（着色器嵌入用） |
| `hex32()` / `hex64()` | 8/16 位小写十六进制 | 无 `0x` 前缀，JSON 里由调用方加 |
| `formatUtcTimestamp()` | Unix 秒 → `"2026-11-29T00:00:00Z"` | 用 `gmtime_r`/`gmtime_s`，失败返回空串 |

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

**工作流程**：UTF-8 校验逐字节推进：ASCII 直接过，多字节按首字节的高位模式确定续字节个数，再验续字节、过长编码、代理区、上限。`formatUtcTimestamp` 用平台线程安全版本（POSIX `gmtime_r`、Windows `gmtime_s`）避免共享静态缓冲区。

**它和谁协作**：`content_validator.cpp` 用 `isValidUtf8`/`toLowerAscii`；`pack_file.cpp` 用 `isValidUtf8`/`toLowerAscii`/`hex32`；`replay_file.cpp` 用 `isValidUtf8`/`hex32`/`hex64`/`formatUtcTimestamp`；`shader_compiler.cpp` 用 `toLowerAscii`/`trimAscii`/`sanitizeIdentifier`；`path_util.cpp` 用 `toLowerAscii`/`trimAscii`/`startsWith`。

**初学者提示**：`std::string_view` 是 C++17 的只读字符串引用，不拷贝、不拥有内存；这个文件大量使用它。

#### `src/detail/bytes.hpp` — 小端序读写的积木（73 行）

**它解决什么问题**：写二进制格式时如果直接 `reinterpret_cast` 结构体指针，会踩到对齐（alignment）、大小端、填充字节的坑。这个内部头文件只提供「往 `std::vector<uint8_t>` 追加一个整数的低字节」和「从字节数组读回整数」两种动作，一切都显式、可移植。

**关键内容**：`appendU16`/`appendU32`/`appendU64`/`appendI64`/`appendBytes` 负责写；`setU16` 原地改（目前没有调用点，是给「回头改字段」留的）；`readU16`/`readU32`/`readU64`/`readI64` 负责读。全部是 `inline` 函数，头文件注明「not installed，是内部细节」。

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

**工作流程**：写 = 从低位移到高位、每次取 8 位追加一个字节；读 = 反向移位拼装。`appendI64` 先转成无符号再写补码，`readI64` 读回时再转回有符号——补码表示让这一步不需要特殊处理。

**它和谁协作**：只有 `pack_file.cpp` 与 `replay_file.cpp` 引用它。想换内存布局（比如大端序）只改这一个文件，格式代码不受影响。

**初学者提示**：这个头文件是「显式序列化」的最佳入门例子：没有指针别名、没有字节序假设、没有对齐问题。学 C++ 的位移运算和 `static_cast` 时，可以拿它练手。

#### `src/detail/process.cpp` — 启动外部进程并捕获输出（225 行）

**它解决什么问题**：着色器编译器是外部程序（glslc/glslangValidator），工具链要启动它、把参数原样传过去、把它的报错收回来附在自己的错误消息里。如果用 `system("glslc ...")` 拼字符串，路径里有空格/引号就会破坏命令，还有命令注入风险。这个文件用「可执行文件 + 参数数组」直接调系统 API，不经 shell。

**关键内容**：
- `ProcessResult` — `exitCode` 与合并后的 `output`（stdout + stderr）；`process.hpp` 只暴露这个结构体和两个函数。
- `runProcess()` — POSIX 分支：`fork()`，子进程里把临时日志文件 `dup2` 到 stdout/stderr，`execvp()` 执行，失败 `_exit(127)`；父进程 `waitpid()` 等待（`EINTR` 时重试），用 `WIFEXITED`/`WEXITSTATUS` 或 `WIFSIGNALED`/`WTERMSIG` 得到退出码（被信号杀死记 `128 + 信号号`）。Windows 分支：创建可继承的日志文件句柄、`CreateProcessA` 并把句柄设为 stdout/stderr、`WaitForSingleObject(INFINITE)`、`GetExitCodeProcess`。
- `quoteWindowsArgument()` — 按 MSVCRT 规则给参数加引号：空参数变 `""`；含空格/制表/换行/引号的参数包引号；引号前的反斜杠要加倍，行尾反斜杠也要加倍。这是 Windows 命令行解析的历史包袱，注释写得很清楚。
- 临时日志文件：系统临时目录下 `vstg-process-<pid>-<counter>.log`，`LogFileGuard` 析构时删除（RAII：析构函数负责清理）。
- `describeCommand()` — 把命令拼成可读字符串（需要时加引号），只用于错误消息，不用于执行。
- 注意：**没有超时机制**。子进程会一直等下去，这在编译这种短任务里可以接受，但外部程序卡死时调用也会卡住。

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

**工作流程**：检查可执行路径非空 → 生成日志路径并挂上 RAII 清理 →（POSIX/Windows 各自）启动进程、重定向输出 → 等待结束 → 读回日志文本 → 返回退出码与输出。启动失败抛 `ErrorKind::Process`。

**它和谁协作**：唯一调用方是 `shader_compiler.cpp`。`process.hpp` 把两份平台代码藏在实现文件里。

**初学者提示**：这是「不用 shell 的进程启动」的教科书例子：参数数组、重定向、等待、退出码，一个不少。桌面平台特性（`fork`/`CreateProcess`）用 `#if defined(_WIN32)` 隔开，公共逻辑放在外面——阅读时先读 `#else`（POSIX）分支，再读 `#if`（Windows）分支。

**小结**

- CRC-32/IEEE 用查表法实现，参数与 zlib/PNG 一致；归档与回放都靠它发现损坏。
- `file_util` 的原子写入 = 临时文件 + 重命名，避免半个文件；`readFileBytes` 会校验短读。
- `path_util` 的 `validateSafeRelativePath()` 比 POSIX 更严格，是打包解包防路径穿越与跨平台安全的核心；`globMatch` 支持 `*`/`?`/`**`。
- `string_util` 提供 UTF-8 校验、slug、C++ 标识符清洗、十六进制与 ISO-8601 时间。
- `detail/bytes.hpp` 用显式移位实现小端序读写；`detail/process.cpp` 不用 shell 启动子进程并捕获合并输出，但**没有超时**。

### 6.6 `pack_file.cpp` — `.vstgpack` 归档格式

本章导读：打包器把整个内容目录压成一个 `.vstgpack` 文件，方便分发、校验和解包。这一节先画出 v1 的字节布局（固定头、对齐的载荷区、索引），再看 `pack_file.cpp` 怎么实现「确定性打包」与「全面校验」。

**文件地图**

| 文件 | 行数 | 作用 |
|---|---|---|
| `src/pack_file.cpp` | 408 | `.vstgpack` v1 的构建、序列化、解析、校验、解包、JSON 列表 |
| `include/vstg/toolchains/pack_file.hpp` | 148 | `PackFile` 类、`Entry`、`BuildOptions` 与常量（第 6.1 节讲过接口） |

#### `.vstgpack` v1 的字节布局

所有整数都是小端序。整个文件由三段组成：**28 字节固定头 → 载荷区 → 索引区**。

```text
偏移 0                                                              文件尾
┌──────────────────────┬──────────────────────────┬──────────────────────┐
│ 固定头（28 字节）     │ 载荷区（每条 4 字节对齐）  │ 索引区（indexSize）   │
└──────────────────────┴──────────────────────────┴──────────────────────┘
```

固定头逐字段：

| 偏移 | 大小 | 字段 | 值/含义 |
|---:|---:|---|---|
| 0 | 8 | `magic` | ASCII `VSTGPACK` |
| 8 | 2 | `version` | `1` |
| 10 | 2 | `entryCount` | 条目数（最多 65535） |
| 12 | 4 | `headerSize` | `28`（固定头总字节数） |
| 16 | 4 | `indexOffset` | 索引区起点（4 字节对齐、≥28、≤文件大小） |
| 20 | 4 | `indexSize` | 索引区字节数 |
| 24 | 4 | `reserved` | 必须为 0 |

载荷区从偏移 28 开始，每个条目的字节紧接前一个条目，**每条结束后补 0 到 4 的倍数**，因此下一段的绝对偏移总是 4 字节对齐。`indexOffset` 就是载荷区之后的第一个字节。索引区是连续的记录：

| 顺序 | 大小 | 字段 | 含义 |
|---|---:|---|---|
| 1 | 2 | `pathLength` | 路径字节数（不含结尾 NUL） |
| 2 | pathLength | `path` | UTF-8、`/` 分隔的内容相对路径 |
| 3 | 4 | `offset` | 该条目载荷的**绝对**偏移（不是相对载荷区） |
| 4 | 4 | `size` | 载荷字节数 |
| 5 | 4 | `crc32` | 载荷的 CRC-32/IEEE |

举例：两个文件 `a.json`（10 字节）和 `b.bin`（3 字节）。`a.json` 从 28 开始；它的载荷结束后补到 40，`b.bin` 从 40 开始；载荷区到 43，补到 44，所以 `indexOffset = 44`。索引里 `a.json` 记录 `offset=28, size=10`，`b.bin` 记录 `offset=40, size=3`。这就是「对齐填充」在字节层面的样子。固定头里存 `headerSize` 是给未来版本留余地；索引放末尾方便「先顺序写载荷、最后写索引」；`reserved` 和对齐规则让不同实现可以逐字节对比；CRC 让任何一位翻转都能被发现。

#### `src/pack_file.cpp` — 打包、解析与校验（408 行）

**它解决什么问题**：把内容目录变成一个单文件分发物，同时保证「同样的输入 → 完全相同的字节」和「可疑的输入 → 拒绝或报告而不是崩溃」。前者让构建可缓存、可复现；后者是安全底线。

**关键内容**：
- 常量：`kVersion=1`、`kHeaderSizeField=28`、`kFixedHeaderBytes=28`、`kMagic[8]`；`Entry` 是索引条目（path/offset/size/crc32）；`BuildOptions` 只有 `excludePatterns`。
- `buildFromDirectory()` — 扫描目录、过滤、校验路径、读文件、算 CRC，最后用 `serialize()` + `parse()` 走一遍自己的格式，保证返回对象的 offset/CRC 与磁盘写法一致（这同时是一次写入器自检）。
- `load()`/`parse()` — 读整文件再解析；`parse()` 做全部结构校验：文件太短、magic、版本、`headerSize`、`reserved`、`indexOffset` 对齐/越界、索引截断、路径空/UTF-8/不安全/重复、条目 offset 对齐/越界、索引尾部多余字节。
- `serialize()` — 算 offset 与 CRC、补 0、拼索引和头；条目数 > 65535、单文件或总大小超 4 GiB、索引过大都抛 `ErrorKind::Format`。
- `verifyFile()` — `load()` + `verify()`，把 `Error` 转成 `pack.io`/`pack.format` 诊断，其它异常转 `pack.internal`，所以它**永远不会因为坏文件而抛异常**。
- `verify()` — 逐条重算 CRC（`pack.crcMismatch` error），并提示「只有大小写不同的重复路径」（`pack.caseInsensitiveDuplicate` warning，因为 Windows/macOS 文件系统不区分大小写，解包会互相覆盖）。
- `unpackTo()` — 对每条路径重新 `safeJoin()` 再写文件（即使 `parse()` 查过，也算防御纵深），返回写出的文件数；`find()`/`contains()`/`entryBytes()`/`computeEntryCrc()` 是查询接口，`toJson()` 是 `vstg list --json` 的输出。

**工作流程**（打包）：`collectRegularFiles()` 排序收集 → 排除模式过滤 → 逐文件检查路径安全与长度 → `readFileBytes()` + `crc32()` → `serialize()` 生成字节 → `parse()` 回读自检 → 返回 `PackFile`；写盘 = `save()` 调 `writeFileBytes()` 原子写。读取/校验则是：`load()` 读整文件 → `parse()` 结构校验并把每条载荷复制进内存 → `verify()` 重算 CRC → `verifyFile()` 把一切翻译成诊断。

```cpp
// serialize() 里写载荷、算偏移与 CRC 的核心几行
const std::uint64_t offset = static_cast<std::uint64_t>(kFixedHeaderBytes) + payloadArea.size();
if (offset > std::numeric_limits<std::uint32_t>::max()) { /* ErrorKind::Format */ }
offsets[index] = static_cast<std::uint32_t>(offset);
crcs[index] = crc32(content.data(), content.size());
payloadArea.insert(payloadArea.end(), content.begin(), content.end());
while (payloadArea.size() % 4u != 0u) { payloadArea.push_back(0); }
```

```cpp
// parse() 读一条索引记录
const std::uint16_t pathLength = readU16(bytes.data() + position);
position += 2;
std::string path(reinterpret_cast<const char *>(bytes.data() + position), pathLength);
position += pathLength;
entry.offset = readU32(bytes.data() + position);
entry.size = readU32(bytes.data() + position + 4);
entry.crc32 = readU32(bytes.data() + position + 8);
position += 12;
```

**确定性**：入口排序（`collectRegularFiles` 用 `std::sort` 按字节序）、不含时间戳/用户名、填充全 0、CRC 只依赖内容。只要输入内容相同，产出的 `.vstgpack` 就逐字节相同——`tests/test_pack.cpp` 会对比两次打包的字节。

**它和谁协作**：`main.cpp` 的 `pack`/`unpack`/`list`/`verify` 四个命令；`crc32` 算校验和、`detail/bytes.hpp` 读写整数、`file_util` 读写文件、`path_util` 收文件与路径安全、`string_util` 的 UTF-8/hex/大小写。

**初学者提示**：读二进制格式代码的通用顺序是「先看注释里的布局图 → 找 serialize 写字段的顺序 → 对照 parse 读字段的顺序 → 再看边界检查」。`serialize()` 和 `parse()` 是同一份格式的正反两面，对照读最省力。

**小结**

- `.vstgpack` v1 = 28 字节固定头 + 4 字节对齐的载荷区 + 索引区；索引每条记录是「u16 路径长 + 路径 + u32 偏移/大小/CRC」，全部小端序。
- 打包结果是确定性的：路径排序、无时间戳、填充全零、CRC 只依赖载荷。
- `parse()` 负责结构安全（magic/版本/边界/对齐/路径安全/重复）；`verify()` 负责内容完整性（CRC 与大小写冲突）。
- `verifyFile()` 把异常翻译成诊断，CLI 因此永远可以「报告问题」而不是崩溃。
- 解包时再次校验路径，保持防御纵深。

### 6.7 `replay_file.cpp` — `.vstgreplay` 回放格式

本章导读：回放文件记录「玩家每一帧按了什么」，引擎按同样的输入重放，就能复现一局游戏。这一节先画出 v1 的 160 字节头与 8 字节输入记录，再看 `replay_file.cpp` 如何把「结构解析」和「语义校验」分开。

**文件地图**

| 文件 | 行数 | 作用 |
|---|---|---|
| `src/replay_file.cpp` | 543 | `.vstgreplay` v1 的解析、序列化、校验、输入统计、JSON 检视 |
| `include/vstg/toolchains/replay_file.hpp` | 187 | 常量、`Button`、`ReplayInput`、`ReplayHeader`、`ReplayInputStats`、`ReplayFile` |

#### `.vstgreplay` v1 的字节布局

所有整数都是小端序。文件 = **160 字节固定头 + 恰好 `frameCount` 条 8 字节输入记录**，没有任何尾部多余字节。

```text
┌──────────────────────────────────────────────┬───────────────────────────────┐
│ 固定头 160 字节                                │ 输入记录 frameCount × 8 字节    │
└──────────────────────────────────────────────┴───────────────────────────────┘
```

头部字段（`replay_file.cpp` 里每个偏移都有一个 `kHeaderOffset*` 常量）：

| 偏移 | 大小 | 字段 | 含义 |
|---:|---:|---|---|
| 0 | 8 | `magic` | ASCII `VSTGRPLY` |
| 8 | 2 | `version` | `1` |
| 10 | 2 | `headerSize` | `160` |
| 12 | 4 | `flags` | 位 0 = practice，位 1 = cleared，其余保留 |
| 16 | 8 | `createdUnixSeconds` | 创建时间（有符号 64 位，仅信息用途） |
| 24 | 8 | `seed` | PCG32 初始状态 |
| 32 | 4 | `tickRate` | 每秒逻辑帧数（正常 60） |
| 36 | 4 | `frameCount` | 输入记录条数 |
| 40 | 4 | `difficulty` | 0 Easy / 1 Normal / 2 Hard / 3 Lunatic |
| 44 | 4 | `stageIndex` | 关卡序号（从 0 开始） |
| 48 | 32 | `gameId` | UTF-8，NUL 填充 |
| 80 | 32 | `stageId` | UTF-8，NUL 填充 |
| 112 | 32 | `characterId` | UTF-8，NUL 填充 |
| 144 | 4 | `initialScore` | 初始分（信息用途） |
| 148 | 4 | `payloadCrc32` | 输入记录区的 CRC-32/IEEE |
| 152 | 8 | `reserved` | 必须为 0 |

一条输入记录 8 字节：`u32 buttons`、`i8 axisX`、`i8 axisY`、`u16 reserved`（必须为 0）。按键位共 11 个：`Up`=`1<<0`、`Down`=`1<<1`、`Left`=`1<<2`、`Right`=`1<<3`、`Shot`=`1<<4`、`Bomb`=`1<<5`、`Slow`=`1<<6`、`Pause`=`1<<7`、`Menu`=`1<<8`、`Ok`=`1<<9`、`Cancel`=`1<<10`。

**为什么这样设计**：头大小固定、id 用固定 32 字节槽位，任何版本的工具都能按固定偏移读头部，不需要「先读长度再跳」；`payloadCrc32` 只覆盖输入记录，重算指纹时不用重写头部；`reserved` 是留给未来扩展的安全带，现在必须为 0。

#### `src/replay_file.cpp` — 解析、校验与统计（543 行）

**它解决什么问题**：回放是二进制文件，既可能损坏，也可能来自旧版本或坏掉的写入器。工具链要干三件事：**读得出来**（`inspect` 显示头部和统计）、**验得出来**（`verify` 报告每一类问题）、**造得出来**（测试的 `create-fixture`，以及任何嵌入方构造回放）。它不负责模拟游戏——那是引擎的事。

**关键内容**：
- 常量：`kReplayVersion=1`、`kReplayHeaderSize=160`、`kReplayInputSize=8`、`kReplayButtonCount=11`、`kReplayMagic[8]`、`kReplayFlagPractice`/`kReplayFlagCleared`/`kReplayKnownFlags`。
- `buttonName()`/`difficultyName()` 枚举转显示名；`kAllButtons` 按位序排列供统计使用；`ReplayHeader`（整数 + 3 个 id 字符串）、`ReplayInput`（buttons/axisX/axisY/reserved）、`ReplayInputStats`（有输入帧数、各键按住帧数等）。
- 内部助手：`decodeFixedString()`（读到 NUL 为止）、`encodeFixedString()`（校验 ≤32、无内嵌 NUL、合法 UTF-8，再补 0）、`idFieldPaddingIsZero()`（NUL 之后必须全 0）、`idFieldName()`。
- `ReplayFile` 的 API：`load`/`parse`、`verifyFile`、`serialize`/`save`、`header`/`inputs`、`computedPayloadCrc32`/`payloadCrcMatches`、`knownFlags`、`inputStats`、`durationSeconds`、`verify`、`toJson`。
- 关键设计：`parse()` 只做**结构性**检查（magic/版本/headerSize/总长度），语义问题（保留位、flags、id、CRC、输入记录 reserved）留给 `verify()`——这样 `inspect` 遇到「头部能读但语义有问题」的文件仍能显示头部信息。`rawHeader_` 只在「从字节解析」时保存，所以 `verify()` 里那些原始文本层面的检查（保留字节、id 填充）只对解析出来的文件生效；写入器构造的对象在 `serialize()` 里保证这些不变量。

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

**工作流程（读）**：`load()` 读整文件 → `parse()` 验长度 ≥160、magic、版本、headerSize → 读头部字段 → 用 `frameCount` 算期望总大小，**必须精确相等**（多一个字节也报错）→ 逐条读 8 字节记录。`verify()` 再逐项检查：版本、flags 保留位、`tickRate`（0 是 error、>1000 是 warning）、`difficulty` ≤3、空回放 warning、头部保留 8 字节为 0、id 各字段（UTF-8/长度/非空/填充）、CRC 是否匹配、输入记录 reserved 位（最多逐条报 16 条 error，其余汇总成一条）。`toJson()` 把头部、统计、校验结果合成一个 JSON 文档。

```cpp
std::uint32_t ReplayFile::computedPayloadCrc32() const noexcept
{
    Crc32 crc;
    for (const ReplayInput &input: inputs_)
    {
        std::uint8_t buffer[kReplayInputSize];
        buffer[0] = static_cast<std::uint8_t>(input.buttons & 0xFFu);
        // …buttons 的其余 3 个字节（小端序）
        buffer[4] = static_cast<std::uint8_t>(input.axisX);
        buffer[5] = static_cast<std::uint8_t>(input.axisY);
        buffer[6] = 0;
        buffer[7] = 0;
        crc.update(buffer, sizeof(buffer));
    }
    return crc.value();
}
```

注意：CRC 是按「规范化后的 8 字节」算的——第 6、7 字节固定写 0，不用 `input.reserved` 的原值。因此 CRC 只反映「按键与轴」这些真正的游戏输入，保留位垃圾不会影响 CRC；反过来说，保留位非零要靠 `verify()` 的 `replay.reservedInput` 单独发现。

**工作流程（写）**：构造 `ReplayFile(header, inputs)` 时会强制修正 `version`、`frameCount`、`payloadCrc32`；`serialize()` 总是写版本 1、160 字节头、`frameCount = inputs().size()`、保留字节 0、重算 CRC，并校验 id 长度/编码、输入记录 reserved 必须为 0；`save()` 原子写盘。派生字段不接受用户覆盖，这样就不会写出自相矛盾的文件。

**它和谁协作**：`main.cpp` 的 `replay inspect`/`replay verify`/`replay create-fixture`；`crc32`（载荷 CRC）、`detail/bytes.hpp`（读写整数）、`file_util`（读写文件）、`string_util`（UTF-8、hex32/hex64、`formatUtcTimestamp`）。引擎里有对应的实现（`engine/src/replay/Replay.cpp`）按同一份格式读写；工具链这份是格式的检验者与检视器，不参与实际重放。

**初学者提示**：这个文件是「解析」与「校验」分层的好例子：`parse()` 只保证能安全读出结构，`verify()` 才做语义判断。为什么要分开？因为 `inspect` 想尽量显示信息（哪怕文件有语义问题），而 `verify` 要对「这文件能不能用」下结论。读代码时先把 `parse()` 的偏移表抄在纸上，再对着 `serialize()` 看写回顺序，最容易记住格式。

**小结**

- `.vstgreplay` v1 = 160 字节固定头 + 恰好 `frameCount`×8 字节输入记录，全部小端序。
- 头部包含 magic/版本/头大小/flags/创建时间/seed/tickRate/frameCount/difficulty/stageIndex/三个 32 字节 id/初始分/载荷 CRC/8 字节保留区。
- 输入记录 = `u32 buttons`（11 个键位）+ `i8 axisX` + `i8 axisY` + `u16 reserved`（必须 0）。
- 结构检查在 `parse()`，语义检查在 `verify()`；`verifyFile()` 把解析失败也变成诊断。
- CRC 只覆盖输入记录，且按「reserved 归零」的规范形式计算；写回时版本/帧数/CRC 等派生字段被强制修正。

### 6.8 `shader_compiler.cpp` — 把 GLSL 编译成 SPIR-V

本章导读：Vulkan 不认识 GLSL 源码，只认识 SPIR-V 二进制；把 `.vert`/`.frag`/`.comp` 翻译成 SPIR-V 需要一个外部编译器。这一节讲工具链如何找到它、安全地调用它、验证它的输出，以及如何把 SPIR-V 直接嵌进 C++ 头文件。

**文件地图**

| 文件 | 行数 | 作用 |
|---|---|---|
| `src/shader_compiler.cpp` | 312 | 编译器发现、调用、错误捕获、SPIR-V 校验、C++ 嵌入头生成 |
| `include/vstg/toolchains/shader_compiler.hpp` | 104 | `ShaderStage`、`ShaderCompileOptions`、`ShaderCompileResult`、`ShaderCompiler` |

#### `src/shader_compiler.cpp` — 发现、调用、验证、嵌入（312 行）

**它解决什么问题**：着色器编译是工具链里唯一启动外部进程的功能。手写 `glslc` 命令的痛点：编译器可能没装、可能装在 Vulkan SDK 里而不在 PATH、路径可能带空格、失败时要看编译器报错。这个文件把整套流程包成两步 API：`ShaderCompiler::detect()` 找编译器（不抛异常），`compile()` 编译（失败抛带类别和编译器输出的异常）。

**关键内容**：
- `ShaderStage` — `Vertex`/`Fragment`/`Compute`/`Unknown`；`shaderStageName()` 返回 `"vert"/"frag"/"comp"`；`shaderStageFromPath()` 按扩展名判断（大小写不敏感），其它扩展名是 `Unknown`，`compile()` 会报 `ErrorKind::Usage`。
- `ShaderCompileOptions` — `outputPath`（`.spv` 路径，可空）、`embedHeaderPath`（C++ 头文件路径，可空）、`embedName`（数组名，默认取源文件 stem）、`extraArguments`（原样传给编译器）。
- `ShaderCompileResult` — SPIR-V 字节、两个产物路径、嵌入标识符、用的编译器路径与名字。
- `ShaderCompiler` — 可指定可执行文件的构造函数、`detect()`、`locateExecutable()`、`available()`、`executablePath()`、`compilerName()`、`compile()`。
- 内部助手：`uniqueSuffix()`（临时目录名）、`compilerCandidateNames()`（Windows 带 `.exe`）、`stripQuotes()`、`findOnPath()`（自己分割 `PATH`/`;`，处理引号与空白）、`findInVulkanSdk()`（`$VULKAN_SDK/bin`）、`buildEmbedHeader()`、`TempDirectoryGuard`（RAII 删除临时目录）；`kSpirvMagic = 0x07230203`。

**工作流程（发现编译器）**：`locateExecutable()` 按固定顺序找：① 环境变量 `VSTG_SHADER_COMPILER` 指向的文件存在就用；② 在 `PATH` 里依次找 `glslc`、`glslangValidator`；③ 在 `$VULKAN_SDK/bin` 里找同样两个名字。找到就返回路径，找不到返回空路径——`detect()` 因此**不抛异常**，`available()` 返回 false，CLI 可以友好提示。

**工作流程（编译）**：检查可用性（否则 `ErrorKind::ExternalTool` 并附安装指引）→ 由扩展名确定阶段（否则 `Usage`）→ 检查源文件存在（`Io`）→ 至少要求一个输出（`Usage`）→ 建临时目录 → 按编译器类型组装参数 → `detail::runProcess()` 调用 → 退出码非 0 抛 `ErrorKind::Process`（消息包含命令和缩进后的编译器输出）→ 检查产物存在、魔数正确、长度 ≥20 且是 4 的倍数（否则 `Format`）→ 按需写 `.spv` 和/或嵌入头。两种编译器的参数不同：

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

嵌入头的样子（结构节选，省略中间字节）：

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

嵌入头的作用：引擎可以把 SPIR-V 数组直接编进可执行文件，运行时不需要读 `.spv` 文件。标识符由 `sanitizeIdentifier()` 清洗后放进 `vstg::embedded::shaders` 命名空间，每行 12 字节，末尾附一个 `…Size` 常量。

**关键设计取舍**：临时 `.spv` 总先写进私有临时目录，成功后才复制到用户指定路径——这样编译失败不会留下半个 `.spv`；临时目录用 RAII 守卫删除；**没有超时**（同 6.5 节），外部编译器卡住时调用会一直等；`extraArguments` 原样追加，给高级用户传 `-O`、`--target-env` 之类参数。

**它和谁协作**：`detail/process.cpp`（唯一执行外部程序的地方）、`file_util`（读 `.spv`、写 `.spv` 与头文件）、`string_util`（大小写、trim、`sanitizeIdentifier`）、`path_util`（`toGenericString`）、`error`（异常类别）。`main.cpp` 的 `vstg shader` 子命令是唯一调用者：`--output` 对应 `outputPath`，`--embed-header` 对应 `embedHeaderPath`，`--name` 对应 `embedName`；测试 `tests/test_shader.cpp` 用夹具验证编译与嵌入（没有编译器时跳过）。

**初学者提示**：这段代码展示了一个常见的工程边界：**「外部工具」是可信边界之外的东西**。所以要处理「找不到」（`ExternalTool`）、「跑了但失败」（`Process`）、「成功但输出不合法」（`Format`）三种情况，并且永远不要把命令拼成 shell 字符串。读的顺序建议：`shaderStageFromPath` → `locateExecutable` → `compile` 的参数组装 → `buildEmbedHeader`。

**小结**

- 着色器编译 = 发现外部编译器（`VSTG_SHADER_COMPILER` → `PATH` → `$VULKAN_SDK/bin`）+ 安全调用（参数数组、捕获合并输出）+ 验证输出（SPIR-V 魔数/长度）+ 可选嵌入（C++ 头文件数组）。
- `.vert/.frag/.comp` 映射到 Vertex/Fragment/Compute；glslc 与 glslangValidator 的参数风格不同，代码分别处理。
- 三类失败分别映射到 `ExternalTool`/`Process`/`Format`；错误消息包含命令行与编译器原始输出。
- 嵌入头把 SPIR-V 写成 `vstg::embedded::shaders` 命名空间里的 `inline constexpr unsigned char[]` 数组，适合编进引擎可执行文件。
- 已知取舍：没有超时；临时目录与中间 `.spv` 由 RAII 清理。


### 6.9 `project_generator.cpp`：把「模板」变成可构建的游戏工程

本章导读：这一节先看生成器的「总指挥」——它不亲自动手写任何一段具体文件内容，却决定了一个新工程叫什么名字、放在哪个目录、包含哪些文件、用哪份引擎，最后按什么顺序落盘。读完这一节，你会明白 `vstg init` 命令和 Designer 的「新建项目」背后到底发生了什么。

| 文件 | 行数 | 角色 |
|---|---|---|
| `src/project_generator.cpp` | 642 | 校验参数、决定工程身份、调度四个构建器、写盘、可选复制引擎（本节） |
| `src/detail/project_generator_detail.hpp` | 76 | 内部共享类型 `GeneratedFile` 与四个构建器声明（见 6.10 内部契约） |
| `src/detail/project_generator_content.cpp` | 1443 | 生成 schema-v2 内容 JSON（见 6.10 内容文档） |
| `src/detail/project_generator_source.cpp` | 1929 | 生成可直接编译的游戏 C++ 源码（见 6.10 生成的源码） |
| `src/detail/project_generator_build.cpp` | 755 | 生成 CMake、预设、脚本、README、`.gitignore`（见 6.10 构建系统） |
| `src/detail/project_generator_assets.cpp` | 502 | 用代码画出 PNG 贴图、合成 WAV 音乐（见 6.10 程序化资源） |
| `src/detail/bytes.hpp`、`src/detail/process.*` | 73 / 31 / 225 | 同目录的通用小工具，生成器并不调用它们（见 6.10 通用助手） |
| `src/project_scaffold.cpp` | 356 | 更早的极简内容脚手架，生成器的前身（6.11） |

#### `src/project_generator.cpp` — 生成流程总指挥（642 行）

**它解决什么问题**：一个新游戏工程要同时满足三种人的要求。Designer 要能打开它（根目录必须有 `project.vstg.json`）；CMake 要能独自构建它（要有 `CMakeLists.txt`、找到引擎、编译 `Source/` 里的游戏）；玩家要能直接运行它（要有内容、贴图、音乐）。如果让调用方自己拼这几十个文件，只要漏掉或写错一个字段，工程就会打不开或者构建失败。这个文件把「生成一个工程」收拢成两个函数入口：一个给 Designer 用（不抛异常），一个给命令行和测试用（抛异常、返回详细信息）。

**关键内容**：

- `generateProject(const ProjectGenerationOptions &)` — Designer 与 CLI 使用的非异常入口。它把选项结构体翻译成 `ProjectSpec`，调用 `ProjectGenerator::generate()`，再把成功/失败折叠进 `ProjectGenerationResult`；任何异常都在这里被接住。
- `ProjectGenerator::generate(const ProjectSpec &)` — 丰富的抛异常入口，直接转调匿名命名空间里的 `runGenerator()`，返回带路径与文件清单的 `ProjectOutput`。
- `runGenerator()` — 唯一的实现。它依次做：校验规格、决定工程身份、检查/创建目标目录、调度四个构建器产出所有文件内容、排序、检查总大小、逐个写盘、可选复制引擎。
- `validateSpec()` — 在动手写任何文件之前拦下非法输入：空名字、空目录、分辨率/`tickRate` 越界、语言列表为空或不含默认语言、非法的工程 id、未知模板名、未知布局预设。
- `prepareDirectory()` — 目标目录不存在就创建；存在但不是目录、或非空却没有 `force`，都报错。
- `ProjectGenerator::makeProjectId()` / `isValidProjectId()` — 生成/检查 UUID v4 文本。
- `ProjectGenerator::executableNameFor()` — 把任意工程名压成 CMake 可用的可执行文件名。
- `ProjectGenerator::recordedEnginePath()`、`normalizeEnginePath()` — 决定写进 `project.vstg.json` 的引擎路径。
- `ProjectGenerator::layoutPresetIds()` / `isKnownLayoutPreset()` / `layoutPresetGeometry()` — 五个布局预设的 id、合法性判断与几何数值。
- `parseProjectTemplate()` / `projectTemplateName()` — 「starter / default」「empty / minimal / blank」等别名与模板枚举的互转。
- `deriveGameId()`、`randomHex()`、`isIgnoredEngineEntry()`、`copyEngineTree()`、`makeExecutable()` — 身份派生、随机十六进制、复制引擎时忽略的目录清单、递归复制、给 `.sh` 加可执行位。
- `detail::isKnownLocale()`、`detail::escapeCppString()`、`detail::escapeCMakeString()`、`detail::escapeJsonString()` — 各目标语言（C++ 字符串、CMake 参数、JSON）的转义助手，实现在文件末尾。

**工作流程**：`runGenerator()` 是一条直线，可以拆成八步。

1. 校验规格（`validateSpec`）。
2. 决定身份：`projectId`（空则随机 UUID）、`gameId`（由名字 slug 化）、`executableName`（由 `gameId` 再加工）。
3. 解析引擎：要求复制引擎时，`engineSourceDir` 必须存在且确实是引擎源码树（有 `CMakeLists.txt` 和 `include/vstg`）；只记录路径时至少要求目录与 `CMakeLists.txt` 存在。
4. 准备目标目录。
5. 让四个构建器把「相对路径 + 文件内容」装进同一个 `staged` 数组。这一步只产生字符串，没有碰磁盘：

```cpp
std::vector<detail::GeneratedFile> staged;
detail::buildContentDocuments(spec, output.projectId, output.gameId, enginePathForManifest, staged);
detail::buildSourceFiles(spec, output.gameId, output.executableName, staged);
detail::buildBuildSystemFiles(spec, output.projectId, output.gameId, output.executableName,
                              enginePathForManifest, staged);
detail::buildAssetFiles(spec, output.gameId, staged);
```

6. 按相对路径排序，并累计总字节数检查是否超过 64 MiB 的安全上限（`kMaxGeneratedBytes`）。排序让输出与构建器调用顺序无关，同一个输入永远得到同样的写入顺序。
7. 逐个写盘。目标路径由「工程目录 / 相对路径」得到；`.sh` 文件额外加可执行权限（Windows 上跳过，因为脚本靠 `bash script.sh` 也能跑）：

```cpp
for (const detail::GeneratedFile &file: staged)
{
    const fs::path target = spec.directory / file.relativePath;
    writeTextFile(target, file.contents);
    if (endsWith(file.relativePath.generic_string(), ".sh")) { makeExecutable(target); }
    output.files.push_back(GeneratedProjectFile{target, file.relativePath.generic_string()});
}
```

8. 可选复制引擎到 `vendor/VulkanSTG_Engine`（先 `remove_all` 清掉旧副本，避免残留过期文件），并填好 `ProjectOutput` 的各个路径字段。

**它和谁协作**：上游有两个真实调用点。命令行在 `src/main.cpp` 的 `commandInit()` 里组装 `ProjectGenerationOptions` 后调用 `generateProject()`；Designer 在 `designer/framework/project/Project.cpp` 的 `Project::create()` 里用同样的函数创建工程，再自己打开它。测试 `tests/test_project_generator.cpp` 也直接调用这些 API（`tests/test_scaffold.cpp` 测的是 6.11 的脚手架）。下游是四个构建器（6.10）、`file_util.hpp` 的 `writeTextFile()`、`path_util.hpp` 的 `toGenericString()`/`endsWith()`、`string_util.hpp` 的 `trimAscii()`/`slugify()`/`toLowerAscii()`，以及 `error.hpp` 的 `fail()`。

**初学者提示**：建议从上到下读 `runGenerator()`，抓住「先决定身份 → 再收集字符串 → 最后一次性写盘」这条主线；然后单独读 `validateSpec()` 和 `generateProject()`，体会「抛异常的内部实现 + 接住异常的外壳」这种分层。

#### 两个入口：不抛异常与抛异常

这是本项目里很值得学习的一个 C++ 设计：同一套实现，包两个外壳，适配两种调用者。

| 对比项 | `generateProject(ProjectGenerationOptions)` | `ProjectGenerator::generate(ProjectSpec)` |
|---|---|---|
| 面向谁 | Designer 界面、`vstg init`、嵌入本库的程序 | 需要详细结果的 CLI/测试/高级调用方 |
| 失败方式 | 返回 `ok == false`，错误文本在 `error` | 抛出 `vstg::toolchains::Error`（`ErrorKind::Usage` 或 `ErrorKind::Io`） |
| 返回内容 | `ok`、`error`、`createdFiles` | `ProjectOutput`：id、gameId、可执行名、各根目录、`files` 清单 |
| 有多余选项 | `overwrite`、`vendorEngine`、`templateName`、`layoutPreset` | `force`、`id` 等更接近内部模型的字段 |
| 默认值差异 | `vendorEngine` 默认为 `true` | `vendorEngine` 默认为 `false` |

`generateProject()` 的全部工作就是「翻译 + 兜底」，核心只有几行：

```cpp
try
{
    ProjectSpec spec;
    spec.name = options.name;
    /* … 逐字段搬运 … */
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

注意它在失败时会清空 `createdFiles`。因为写盘是逐文件进行的，中途失败可能已经留下半棵树；把清单清空是提醒调用方「不要把这批文件当成一次干净的生成结果」，需要自己清理目录后重试。

#### 工程身份：projectId、gameId 与可执行文件名

生成器要同时维护三个「名字」，它们服务于不同系统：

1. `projectId`：工程清单里的稳定 UUID。调用方可以自己给，但必须是 1–128 个 ASCII 字母/数字/`_`/`.`/`-` 组成的合法文本（`isValidIdText` 检查），否则可以用 `makeProjectId()` 生成。
2. `gameId`：游戏清单 `Content/game.json` 的 `id`，由工程名派生：先 `slugify()`（只保留 ASCII 字母数字、统一小写、其余字符折叠成下划线，所以「My Game!」变成 `my_game`，纯中文名会得到空串），空则回退 `vstg_game`，太长就截到 64 个字符并清掉尾部标点。
3. `executableName`：CMake 目标名与最终二进制名，在 `gameId` 基础上再把长度截到 48、首字符必须是字母（否则前面补 `g_`），并避开 `test`、`install`、`package`、`all` 这类容易与 CMake 内置目标冲突的词。

UUID 的生成是标准的 RFC 4122 版本 4 格式，`random_device` 播种 `mt19937_64`，再按 8-4-4-4-12 的分组拼出十六进制文本，其中第三组以 `4` 开头、第四组首位是 `8/9/a/b` 之一：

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

配套的 `isValidProjectId()` 则严格检查「36 个字符、四个分隔符位置、其余全是十六进制、第 15 个字符是 `4`」。要留意的是：**生成时并不要求 id 一定是 UUID**（宽松的 `isValidIdText` 就够了），`isValidProjectId()` 是给「导入/检查外部 id」这种场景准备的公开助手，测试里也在用它。

#### 布局预设：让画面尺寸有据可依

生成出来的 `Content/config/default.json` 里有一个 `layout` 块，决定画布多大、战斗区（playfield）放在哪、右侧/底部 HUD 栏（sidebar）是否显示。这些数字来自同一个文件里的预设表，而不是随手写的：`layoutPresetIds()` 返回 `full_canvas`、`touhou_classic`、`touhou_wide`、`pc98_classic`、`custom` 五个 id，顺序就是 Designer 下拉框里的顺序；`isKnownLayoutPreset()` 负责合法性；`layoutPresetGeometry()` 返回具体几何，并把画布尺寸按「战斗区与 sidebar 的外接矩形」重新算一遍：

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

`LayoutPresetGeometry` 的成员顺序是「画布宽高、战斗区 x/y/宽/高、sidebar 是否可见、sidebar x/y/宽/高」。`custom` 和未知 id 都落到 `full_canvas` 风格的默认值（960×720、无 sidebar），保证在校验之前调用这个函数也不会拿到未初始化的数字。这些几何值与引擎 `vstg::data` 里的预设表一致，工具链在生成时无需链接引擎就能写出完整内容。

#### 引擎从哪来：记录路径与 vendoring

生成器不构建任何东西，但它要保证生成出来的工程「以后能构建」。引擎有三种来源，写进 `project.vstg.json` 的 `enginePath` 字段前先经过 `recordedEnginePath()`：

```cpp
std::string ProjectGenerator::recordedEnginePath(const ProjectSpec &spec)
{
    std::string path = normalizeEnginePath(spec.engineSourceDir);
    if (spec.vendorEngine) { return "vendor/VulkanSTG_Engine"; }
    return path;
}
```

- 不复制引擎：写入引擎源码树的绝对路径（先 `fs::absolute` 再 `weakly_canonical`，再用 `/` 分隔符，避免 Windows 反斜杠在 JSON 里惹麻烦）。
- 复制引擎（vendoring）：写入固定的相对路径 `vendor/VulkanSTG_Engine`，然后由 `copyEngineTree()` 递归复制。复制之前会先删掉已有副本；复制时跳过 `.git`、`build`、`CMakeFiles`、`cmake-build-*`、`out`、`.idea`、`__pycache__` 等 16 类目录/文件名（`isIgnoredEngineEntry`），并且只复制普通文件——符号链接和特殊文件不进来。这样生成出来的工程体积可控，也不会把上一台机器的构建缓存带进来。

生成的 `CMakeLists.txt` 会按「`-DVSTG_ENGINE_DIR` → 环境变量 `VSTG_ENGINE_DIR` → `cmake/ProjectDefaults.cmake` 记录值 → `vendor/VulkanSTG_Engine`」的顺序找引擎（细节见 6.10 的构建系统一节）。

#### 安全边界与错误处理

这个文件里有几处不起眼但很实际的防护：

- 大小上限：所有暂存内容累加超过 64 MiB 就报 `ErrorKind::Internal`。它防止意外的超大输入把磁盘写满，也提醒你「生成器只该生成源码和少量资源」。
- 不覆盖陌生人：目标目录非空且没有 `force`/`overwrite` 时直接拒绝，避免把已有工程冲掉；允许覆盖时也只是按相对路径覆盖同名文件，不删除目录里其他东西（vendored 引擎是例外，会整棵刷新）。
- 先校验后写盘：`validateSpec()`、引擎检查、目录检查全部发生在写第一个字节之前，所以参数错误不会留下半成品目录。
- 转义分语言：同一段用户文本要进 C++ 字面量、CMake 参数、JSON 三种目标。`escapeCppString()` 把非 ASCII 与不可打印字节写成八进制转义，保证 MSVC/GCC/Clang 的源码字符集差异不影响结果；`escapeCMakeString()` 把反斜杠换成正斜杠并转义引号。`escapeJsonString()` 在声明里说明是给「手写的 JSON 片段」用的，目前内容文档都交给 `nlohmann::json` 序列化，所以这个函数暂时没有调用点——读代码时不必费劲去找它的使用者。

**小结 / Recap**：

- `src/project_generator.cpp` 是生成器的调度中心，具体文件内容全部委托给 6.10 的四个构建器。
- 两个入口共用 `runGenerator()`：`generateProject()` 不抛异常、给界面用；`ProjectGenerator::generate()` 抛异常、返回详细结果。
- 生成前一次性完成参数、引擎、目录三类校验，之后才逐文件写盘，并按相对路径排序保证确定性。
- 工程有三个名字：UUID 形式的 `projectId`、slug 化的 `gameId`、CMake 友好的 `executableName`。
- 布局预设是一张镜像自引擎的几何表；引擎既可以记录绝对路径，也可以复制进 `vendor/VulkanSTG_Engine`。
- 生成内容有 64 MiB 上限，脚本会被加上可执行位，失败时不会把半成品清单当成成功结果。

### 6.10 `detail/project_generator_*`：四个构建器与共享契约

本章导读：6.9 的总指挥把「要写哪些文件」拆给了四个构建器，这一节逐个打开它们：一个负责内容文档，一个负责生成的游戏代码，一个负责构建系统与说明，一个负责贴图和音乐。它们共享同一个内部头文件，输出同一种「暂存文件」结构。本节最后还会看同目录里两个不属于生成器的通用小工具，弄清楚谁在真正调用它们。

| 文件 | 行数 | 角色 |
|---|---|---|
| `src/detail/project_generator_detail.hpp` | 76 | 内部契约：`GeneratedFile` 与四个构建器函数声明、共享转义助手（见内部契约小节） |
| `src/detail/project_generator_content.cpp` | 1443 | schema-v2 内容文档：清单、配置、关卡、故事、弹幕、界面、字体、音频（见内容文档小节） |
| `src/detail/project_generator_source.cpp` | 1929 | 生成的 `Source/` 游戏源码：`main.cpp`、`GameApp.*`、`GameInfo.hpp`、`HudStrings.hpp`（见生成的源码小节） |
| `src/detail/project_generator_build.cpp` | 755 | `CMakeLists.txt`、预设、`cmake/ProjectDefaults.cmake`、四个脚本、README、`.gitignore`（见构建系统小节） |
| `src/detail/project_generator_assets.cpp` | 502 | 程序化生成的 9 张 PNG 与 4 个 WAV（见程序化资源小节） |
| `src/detail/bytes.hpp`、`src/detail/process.hpp`、`src/detail/process.cpp` | 73 / 31 / 225 | 二进制小端序读写与子进程执行，供打包、回放、着色器编译器使用（见通用助手小节） |

#### `src/detail/project_generator_detail.hpp` — 生成器的内部契约（76 行）

**它解决什么问题**：四个 `.cpp` 都要往同一份文件清单里追加内容，也需要一致的转义函数。如果每个文件各自定义一遍，类型和语义迟早会漂移；但这些类型又完全不该出现在公共头文件里（用户不需要知道 `GeneratedFile`）。所以项目用一个 `src/detail/` 下的内部头文件承载它们，它被安装规则排除，也不会被任何 `include/vstg/toolchains/*.hpp` 包含。

**关键内容**：

- `struct GeneratedFile` — 一个「待写文件」：`relativePath`（相对工程根目录的路径）与 `contents`（`std::string`，按二进制安全对待，因为 PNG/WAV 也是它）。
- `buildContentDocuments()`、`buildSourceFiles()`、`buildBuildSystemFiles()`、`buildAssetFiles()` — 四个构建器的统一签名：除各自输入外，最后一个参数都是 `std::vector<GeneratedFile> &out`，向其中追加。
- `isKnownLocale()`、`escapeCppString()`、`escapeCMakeString()`、`escapeJsonString()` — 共享助手；实现放在 `src/project_generator.cpp` 末尾的 `detail` 命名空间里（6.9 已介绍）。

**工作流程**：这个头文件没有执行逻辑，它定义的是「生成器的内部协议」：谁能写文件、以什么形式交给总指挥。总指挥只认识 `GeneratedFile`，因此四个构建器可以独立修改、独立测试，互不影响。

```cpp
struct GeneratedFile
{
    std::filesystem::path relativePath;
    std::string contents;
};

void buildSourceFiles(const ProjectSpec &spec, const std::string &gameId,
                      const std::string &executableName, std::vector<GeneratedFile> &out);
```

**它和谁协作**：被五个生成器实现文件包含（`src/project_generator.cpp` 加四个 `project_generator_*.cpp`）；自身只依赖标准的 `<filesystem>`/`<string>`/`<vector>` 与公共头 `project_generator.hpp`（为了拿到 `ProjectSpec`）。注意它不包含引擎、Qt 或 nlohmann 的头文件，这让工具链的构建依赖保持最小。

**初学者提示**：这是「内部头文件（private header）」的典型用法——放在 `src/` 下、只被实现文件包含、不对外安装。对比一下 `include/vstg/toolchains/project_generator.hpp`，你能清楚看到「公开 API」和「内部实现细节」的边界。

#### 四个构建器的分工：同一棵树，四位作者

| 构建器 | 负责的文件 | starter 模板 | empty 模板 | 依赖的输入 |
|---|---|---|---|---|
| `buildContentDocuments()` | `project.vstg.json` + `Content/**.json` | 28 个 JSON 文档 | 7 个 JSON 文档 | `spec`、`projectId`、`gameId`、引擎路径 |
| `buildSourceFiles()` | `Source/` 下 5 个 C++ 文件 | 全部生成 | 全部生成（游戏代码与模板无关） | `spec`、`gameId`、`executableName` |
| `buildBuildSystemFiles()` | `CMakeLists.txt`、`CMakePresets.json`、`cmake/`、`scripts/`、`README.md`、`.gitignore` | 全部生成 | 全部生成（README 措辞不同） | 三个名字、`spec`、引擎路径 |
| `buildAssetFiles()` | `Content/textures/*.png`、`Content/audio/**/*.wav` | 9 张 PNG + 4 个 WAV + 资源说明 | 直接返回，不生成任何二进制文件 | `spec` 的模板名 |

为什么要拆成四个文件？因为这四个文件合计约 4,600 行，绝大多数是「长字符串常量 + 少量字符串拼接」。如果塞进一个文件，任何一次修改都要在巨大的字符串海洋里定位。拆开之后每个文件有单一主题：改 JSON 的只碰 content，改 CMake 的只碰 build，改 PNG 像素的只碰 assets。四个构建器都只往 `out` 追加，不读磁盘、不写磁盘，因此顺序无关、可以重复调用，也让 6.9 的排序步骤能保证确定性输出。

#### 一次 starter 生成出来的产物长什么样

理解四个构建器最直观的方式，是先看它们合作产出的目录树。starter 模板一次写出 56 个文件；仓库里 `../examples/StarterProject/` 保存了一份生成结果（Designer 示例工程），可以直接对照：

```text
my_game/
├── project.vstg.json                      工程清单（Designer 入口，v1）
├── CMakeLists.txt  CMakePresets.json      构建入口 + debug/release 预设
├── cmake/ProjectDefaults.cmake            生成时记录的引擎路径
├── scripts/build.sh  run.sh  build.bat  run.bat
├── README.md  .gitignore
├── Source/
│   ├── main.cpp                           入口：找内容、建窗口、跑 Application
│   ├── GameApp.hpp / GameApp.cpp          游戏流程与渲染
│   ├── GameInfo.hpp                       编译期元数据（名字、分辨率、tickRate）
│   └── HudStrings.hpp                     五语言侧边栏 HUD 标签
└── Content/
    ├── game.json  config/default.json     游戏清单 + 全部配置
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
    └── textures/*.png（9 张）+ README.md
```

数一下来源：内容是 28 个 JSON（含工程清单），源码 5 个，构建与说明 5 个（`CMakeLists.txt`、`CMakePresets.json`、`ProjectDefaults.cmake`、`README.md`、`.gitignore`），脚本 4 个，资源 14 个（9 PNG、1 个贴图说明、4 WAV），合计 56 个。empty 模板没有资源、没有示例内容，只保留引导到标题画面所需的部分，合计 21 个文件。

#### `src/detail/project_generator_content.cpp` — schema-v2 内容文档（1443 行）

**它解决什么问题**：引擎和 Designer 用同一套 JSON 数据模型描述游戏内容：游戏清单、配置、角色、背景、对话、弹幕图案、符卡、关卡、故事、界面、字体、音频……字段名、取值类型、跨文件引用都不能错，否则 Designer 打不开、`vstg validate` 报错、游戏跑不起来。这个文件就是「按引擎的内容模型，用 C++ 代码现场组装出整套合法 JSON」的工厂。它生成的是完整可玩的一小段垂直切片（vertical slice）：启动画面 → 标题 → 主菜单 → 故事序章 → 关卡（道中杂兵 + Boss + 符卡）→ 通关 → 结局。

**关键内容**：

- `kFormatVersion = 2`、`kProjectFormatVersion = 1`、`kEngineVersion = "2.0.0"` — 文档版本与目标引擎版本。
- `dumpJson()` / `addJson()` — 用 `nlohmann::ordered_json` 的 `dump(2)` 输出两空格缩进，并在末尾补换行；`addJson` 把结果追加进 `out`。
- `localized()` / `localizedName()` — 生成多语言 `LocalizedText` 对象：按 `spec.locales` 逐个填值，缺翻译的语言回退英文，并保证一定有 `en` 键。
- 值助手：`color()`（`[r,g,b,a]`）、`vec2()`（`[x,y]`）、`rect()`（`[x,y,w,h]`）、`layoutRect()`（`{x,y,width,height}` 对象）、`stringArray()`、`keyBinding()`、`uiElement()`（一个完整界面元素的所有字段）。
- 各文档的 `make*()` 函数：清单 3 个（工程清单、starter 游戏清单、empty 游戏清单）、界面 6 个加 empty 启动/标题 2 个、背景 2 个、角色与头像 3 个、对话 3 个、子弹形状/运动/激光/高级弹 4 个、弹幕图案与符卡 3 个、关卡 1 个、故事 1 个、字体 1 个、音频 1 个。
- `buildContentDocuments()` — 唯一公开入口，决定 starter/empty 两个模板各写哪些文档。

**工作流程**：整个文件遵循同一套约定（文件头注释写得很清楚）：字段名与引擎 `Types.hpp` 里的结构体成员完全一致（camelCase）；`LocalizedText` 是按语言代码索引的对象；`Color` 是四元数组、`Vec2` 是二元数组、`Rect` 是四元数组；枚举写成引擎 `k*Names` 表里的小写字符串；每份文档都有 `"formatVersion": 2`；跨文档 id 用普通字符串并且保持互相引用一致，让 `vstg validate --strict` 零错误零警告。

生成顺序是：先写工程清单 `project.vstg.json`，再判断模板。empty 模板只写「能打开、能启动到标题画面」所需的最小文档（游戏清单、配置、一张渐变星空背景、启动/标题两个界面、主字体）；starter 模板则依次写游戏清单、配置、背景、两个角色、两段对话、四种子弹文档、两个弹幕图案、一张符卡、六个界面、一个关卡、一份故事、主字体，最后是四条音频资源。所有多语言文本都经过 `localized()`：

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
        /* … zh-TW / ja / ko 同理 … */
        text[locale] = value;
    }
    if (!text.contains(std::string("en"))) { text["en"] = english; }
    return text;
}
```

生成结果就是你在 `../examples/StarterProject/` 里能直接看到的样子——它是 starter 模板产物在仓库里保存的一份示例。生成器随版本演进，示例的个别细节可能与该模板的最新版本略有差异；此外它的 `cmake/ProjectDefaults.cmake` 被改写成了相对路径，便于从仓库直接构建。例如 `Content/game.json` 的入口字段：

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

按主题分组，starter 模板写出的 28 个 JSON 文档如下（28 = 27 个 `Content/` 下的文档 + 根目录的工程清单）：

| 文档组 | 文件 | 生成函数 | 作用 |
|---|---|---|---|
| 工程与清单 | `project.vstg.json` | `makeProjectManifest()` | Designer 的入口；记录 id、名称、引擎路径、内容/源码目录 |
| 工程与清单 | `Content/game.json` | `makeGameManifest()` | 游戏清单与入口：启动/标题界面、故事、关卡、配置 id |
| 配置 | `Content/config/default.json` | `makeGameConfig()` | 分辨率、音量、键位、BGM 风格规则、布局、开局流程 |
| 背景 | `Content/backgrounds/bg_night.json` | `makeBackground()` | 渐变天空 + 星空参数 + 视差贴图层 |
| 角色 | `Content/characters/player.json`、`boss.json` | `makePlayerCharacter()`、`makeBossCharacter()` | 移动速度、判定点、火力、头像表情 |
| 对话 | `Content/dialogue/intro.json`、`boss_intro.json` | `makeIntroDialogue()`、`makeBossIntroDialogue()` | 关卡开场与 Boss 登场台词 |
| 子弹 | `Content/bullets/{shapes/bullet_orb,motions/drift_a,lasers/boss_laser,advanced/bullet_burst}.json` | `makeBulletShape()`、`makeBulletMotion()`、`makeBulletLaser()`、`makeAdvancedBullet()` | 弹形、运动表达式、旋转激光、分裂弹 |
| 弹幕 | `Content/danmaku/pattern_intro.json`、`pattern_boss.json` | `makePatternIntro()`、`makePatternBoss()` | 发射器（fan/aimed/ring/laser/spiral）与弹速 |
| 符卡 | `Content/spellcards/boss_spell.json` | `makeSpellCard()` | Boss 符卡的时长、血量、奖励分、闪烁/震动 |
| 界面 | `Content/screens/{splash,title,main_menu,hud,game_over,ending}.json` | `makeSplashScreen()` 等六个 | 启动、标题、菜单、HUD、失败、结局画面 |
| 关卡 | `Content/stages/stage_01.json` | `makeStage()` | 事件表：对话、三波杂兵、换曲、Boss 三阶段、通关 |
| 故事 | `Content/stories/main_story.json` | `makeStory()` | 序章/出发/终章三幕 + 结局定义 |
| 字体 | `Content/fonts/main_font.json` | `makeFont()` | 默认字体与用途列表 |
| 音频 | `Content/audio/{bgm_night,bgm_battle,bgm_boss,sfx_shot}.json` | `makeAudio()` | BGM/SFX 资源、音量、循环、风格标签 |

empty 模板换上另一套生成函数（`makeEmptyGameManifest()`、`makeEmptyBackground()`、`makeEmptySplashScreen()`、`makeEmptyTitleScreen()`）以及带 `empty = true` 参数的 `makeGameConfig()`，只写 7 个 JSON：`project.vstg.json`、`Content/game.json`、`Content/config/default.json`、`Content/backgrounds/bg_default.json`、`Content/screens/{splash,title}.json`、`Content/fonts/main_font.json`。

**它和谁协作**：被 6.9 的 `runGenerator()` 调用；内部用 `nlohmann::json` 构建文档、用 `String_util` 的辅助函数；输出的文档会被 Designer 的 `ContentDatabase` 读取，也会被生成的 C++ 游戏按 id 查找；贴图名与音频路径必须和 6.10 程序化资源部分生成的资产文件对应（例如背景引用 `bg_stars`，就要求 `Content/textures/bg_stars.png` 存在）。

**初学者提示**：先把 `makeGameManifest()` 和 `makeGameConfig()` 读一遍，理解「一份游戏配置包含哪些方面」；再读 `makeStage()` 的事件表和 `makeStory()` 的节点类型，你会看到「数据驱动（data-driven）」到底长什么样——游戏逻辑写在引擎里，具体内容全部由这些 JSON 描述。

#### `src/detail/project_generator_source.cpp` — 生成的游戏 C++ 代码（1929 行）

**它解决什么问题**：只给数据和 CMake 还不够，生成出来的工程要有一个真正能跑的程序：打开窗口、创建 Vulkan 渲染器、按固定步长跑模拟、按内容里的界面和关卡推进流程。这个文件把一整套 C++17 游戏代码作为字符串模板嵌进工具链，生成时原样写出。这样做有两个好处：工具链自身编译时不需要包含任何引擎或 Qt 头文件（保持零耦合、可单独构建）；生成出来的游戏只依赖引擎的公共头文件。

**关键内容**：

- `buildGameInfoHeader()` — 生成 `Source/GameInfo.hpp`：把工程名、gameId、可执行名、默认语言、逻辑分辨率、`tickRate` 写成 `constexpr` 常量。
- `buildHudStringsHeader()` — 生成 `Source/HudStrings.hpp`：五种语言的侧边栏 HUD 标签（最高分、得分、残机、符卡、火力、擦弹、难度）与四档难度名；非 ASCII 字符用八进制转义写出，避免 MSVC 源码字符集问题。
- `kMainSource` — 生成 `Source/main.cpp`：解析命令行（`--content`、`--locale`、`--smoke [ticks]`、`--help`），按多级顺序找内容根目录，预读一次配置算出画布尺寸，然后构造 `vstg::Application` 并运行。
- `kGameAppHeader` — 生成 `Source/GameApp.hpp`：`game::GameApp` 类声明，继承引擎的 `vstg::Game`，重写 `onStart`/`onFixedUpdate`/`onRender`/`onShutdown`；内部用 `Mode` 枚举（Splash、Title、Menu、Story、Stage、Paused、Result、Ending）表示流程状态。
- `kGameAppSource` — 生成 `Source/GameApp.cpp`：真正的一千多行游戏流程实现——界面切换、菜单、故事节点机、关卡会话、暂停/结算、全部渲染辅助、布局与侧边栏 HUD、音频。
- `buildSourceFiles()` — 依次把五个文件追加进 `out`。

生成出来的文件与职责：

| 生成文件 | 行数量级 | 职责 |
|---|---|---|
| `Source/main.cpp` | 约 170 | 入口：找内容根、预读布局、构造 `Application` 与 `GameApp`、异常兜底 |
| `Source/GameApp.hpp` | 约 210 | 游戏类声明：流程函数、每模式更新、渲染、输入、数据查找、音频、状态字段 |
| `Source/GameApp.cpp` | 约 1360 | 全部游戏逻辑与绘制 |
| `Source/GameInfo.hpp` | 约 15 | 编译期元数据常量 |
| `Source/HudStrings.hpp` | 约 105 | 多语言 HUD 标签与难度名 |

`GameApp` 的关键设计是「只做顺序调度，不做内容判断」。例如 `enterScreen()` 根据 `ScreenSpec::kind` 决定进入哪个 `Mode`，并把界面里的按钮收集成菜单项；`startStage()` 用配置与内容构造一次 `vstg::stg::GameSession`，之后每帧把输入交给 `session_->tick(input)`，再根据会话状态（`StageClear`/`GameOver`）切换模式：

```cpp
vstg::stg::SessionConfig config;
config.characterId = characterId();
config.stageId = id;
config.difficulty = config_ != nullptr ? config_->defaultDifficulty : vstg::data::Difficulty::Normal;
session_ = std::make_unique<vstg::stg::GameSession>(*content_, config);
session_->setHiScore(hiScore_);
mode_ = Mode::Stage;
```

`main.cpp` 解决一个很容易被忽略的问题：布局预设可能让画布比逻辑分辨率更宽（例如 `touhou_classic` 是 1280×720 画布 + 960×720 战斗区 + 320 像素侧栏）。窗口应该按画布尺寸创建，所以程序先临时加载一次内容库，读出 `GameConfig::layout` 并调用引擎的 `layoutMetrics()`：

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

这个预读失败了也不会让游戏启动失败——只是回退到清单里的逻辑分辨率并打印警告，`Application::run()` 会自己再加载一次内容。

`GameApp.cpp` 里最值得对照阅读的是固定步长回调：它先处理 `--smoke` 的自动退出，再累加模式计时，然后把（可能的合成）输入交给当前模式的处理函数，最后保存上一帧输入用于「按下的那一帧」检测。剧情部分则是一个小型状态机：按节点类型（对白、选择、跳转、换曲、换背景、等待、结束、结局）逐个消费，`flags` 集合支持「条件节点」与「设置旗标」。

**它和谁协作**：由 6.9 的 `runGenerator()` 调用；生成的 `main.cpp`/`GameApp.cpp` 被 6.10 构建系统部分生成的 `CMakeLists.txt` 编译；代码里引用的所有内容 id、音频 id、贴图名都来自 6.10 内容文档与程序化资源两部分的生成结果；运行时只接触引擎公共 API：`vstg::Application`、`vstg::Game`、`vstg::stg::GameSession`、`vstg::data::ContentDatabase`、`vstg::render::drawSession`、`vstg::render::drawStageBackground`、`vstg::audio::AudioEngine`（后者用 `VSTG_ENGINE_WITH_AUDIO` 宏包起来，引擎没开音频时游戏静音运行）。

**初学者提示**：先读入库示例 `../examples/StarterProject/Source/main.cpp` 与 `GameApp.hpp`（它们由同一套生成器较早版本产出并做了格式化），看到真实代码后再回来看模板，会容易得多。留意模板使用 `R"VSTGSRC(...)VSTGSRC"` 原始字符串字面量，因此字符串里的引号和反斜杠都不需要转义；只有 `GameInfo.hpp`、`HudStrings.hpp` 是拼接出来的，因为要把工程参数填进去。

#### `src/detail/project_generator_build.cpp` — 构建系统、脚本与说明（755 行）

**它解决什么问题**：生成的工程必须能在别人的机器上独立构建。这意味着四件事：找到引擎（可能来自命令行参数、环境变量、生成时记录的路径或仓库内的副本）；把 `Source/` 编译成可执行文件并链上引擎；提供「一条命令构建/运行」的脚本；用 README 说清楚这个工程是什么、怎么用、布局怎么调。这些文件里有大量和目标平台有关的细节（Windows 的 DLL 与图标、POSIX 的可执行权限），所以也被单独放在一个文件里。

**关键内容**：

- `kCMakeLists` — 整个 `CMakeLists.txt` 的原始字符串模板，`@PROJECT_NAME@` 与 `@EXECUTABLE_NAME@` 两个占位符在写出前由 `replaceAll()` 替换。
- `buildCMakePresets()` — 手写生成 `CMakePresets.json`（保持工具链不引入额外依赖）：`version 3`、最低 CMake 3.20、`debug`/`release` 两个配置预设（Ninja 生成器、`Builds/<preset>` 目录、`VSTG_ENGINE_DIR` 取自环境变量）与对应的构建预设。
- `buildProjectDefaults()` — 生成 `cmake/ProjectDefaults.cmake`，内容只有一行 `set(VSTG_PROJECT_ENGINE_DIR "...")`（或者空值加注释），记录生成时的引擎路径。
- `buildPosixBuildScript()` / `buildPosixRunScript()` / `buildWindowsBuildScript()` / `buildWindowsRunScript()` — 四个脚本；Windows 版用 CRLF 换行、`@echo off` 与 `%~dp0` 取脚本目录。
- `buildReadme()` — 根据 `ProjectSpec` 与模板生成整份 README：工程 id、gameId、语言列表、快速开始、手动构建、Designer 打开方式、内容清单、游戏流程、布局预设表、操作键位表、目录结构、已验证构建命令、故障排查。
- `kGitignore` — 忽略 `Builds/`、`Cache/`、`.vs/`、`.idea/`、`.vscode/`、`*.user`、`CMakeUserPresets.json`、`.DS_Store`。
- `buildBuildSystemFiles()` — 组装并追加这 9 个文件（`CMakeLists.txt`、`CMakePresets.json`、`cmake/ProjectDefaults.cmake`、四个脚本、`README.md`、`.gitignore`）。

**工作流程**：`CMakeLists.txt` 的核心是「引擎发现四步走」，这段注释与实现值得逐行读：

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

四步的顺序是：命令行 `-DVSTG_ENGINE_DIR` → 环境变量 → `cmake/ProjectDefaults.cmake` 记录值 → `vendor/VulkanSTG_Engine`。都找不到就 `FATAL_ERROR` 并打印三种解决办法。找到后：把引擎的测试/示例/安装规则默认关掉（`VSTG_BUILD_TESTS`、`VSTG_BUILD_EXAMPLES`、`VSTG_INSTALL`），`add_subdirectory` 引入引擎并要求它确实定义了 `vstg_engine` 目标；然后 `add_executable` 编译 `Source/main.cpp` 与 `Source/GameApp.cpp`，链接 `vstg_engine`，并通过 `target_compile_definitions` 把内容目录与工程文件路径编译进程序（这就是 `main.cpp` 里 `VSTG_GAME_CONTENT_DIR` 的来源）。之后还有几段平台相关处理：

- Windows：复制 `$<TARGET_RUNTIME_DLLS>` 以及 MinGW 的 `libstdc++-6.dll`、`libgcc_s_*.dll`、`libwinpthread-1.dll` 到可执行文件旁边，让玩家机器不用装运行时；如果 `Source/game_icon.ico` 存在，用资源编译器嵌入图标（MinGW 下单独把 `.rc` 编成 `.obj`，规避路径含空格的问题）。
- 所有平台：`package` 自定义目标把可执行文件、引擎运行库和 `Content/` 复制到 `<build>/dist/<exe>/`，不复制源码与对象文件。
- 输出的二进制名用 `OUTPUT_NAME` 固定为 `executableName`，统一落在 `<build>/bin/` 下，脚本据此检查产物是否存在。

四个脚本的职责很朴素但很可靠。`scripts/build.sh` 的骨架是：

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

关键约定是「失败要响」：没有 CMake、参数非法、最后没生成可执行文件，都会以非零状态退出，不会静默跳过；如果环境里设置了 `VSTG_ENGINE_DIR`，会自动作为 `-DVSTG_ENGINE_DIR=...` 传给 CMake；没装 Ninja 就退回 CMake 默认生成器并打印警告。`run.sh` 先调用 `build.sh`，再用 `exec` 运行二进制，多余的参数原样转交给游戏。

README 不是装饰品，它由 `spec` 里的真实数据生成：工程 id、gameId、语言列表、引擎路径、可执行名都会出现在里面；布局预设表列出了五个预设的画布/战斗区/sidebar；「已验证构建」一节给出与本工程配置匹配的 `cmake` 与 `--smoke` 命令；empty 模板还会改写「游戏流程」与内容清单，提醒创作者还没有示例关卡。

**它和谁协作**：被 6.9 的 `runGenerator()` 调用；使用 `detail::escapeCMakeString()`（写 `ProjectDefaults.cmake` 时）与 `replaceAll()`；消费 `executableName`、`projectId`、`gameId`、`enginePathForManifest`，其中最后者决定 `ProjectDefaults.cmake` 是否为空、README 里写什么构建命令。产物是生成工程唯一的构建入口，`scripts/*` 与 `CMakeLists.txt` 必须与 6.10 生成的 `Source/` 文件名严格对应（例如它编译的正是 `Source/main.cpp` 与 `Source/GameApp.cpp`）。

**初学者提示**：先读 `kCMakeLists` 顶部的注释块，它把引擎发现顺序和构建命令都列出来了；再读 `buildPosixBuildScript()`，对照真正的 `scripts/build.sh`（在 `../examples/StarterProject/scripts/` 里有一份），理解「shell 脚本负责把 CMake 包起来」。CMake 的 `add_subdirectory`、`target_link_libraries`、`$<TARGET_RUNTIME_DLLS>` 三个概念在这一个文件里都出现了。

#### `src/detail/project_generator_assets.cpp` — 用代码画贴图和合成音乐（502 行）

**它解决什么问题**：starter 模板的内容引用了 9 张 PNG 贴图和 4 个 WAV 音频。如果把这些二进制文件打包进工具链仓库，仓库会变重、还要处理许可证；如果干脆不生成，新工程第一次运行就会到处缺资源。这个文件的答案是「用代码现场画」：不依赖任何图像/音频库，手写 PNG 与 WAV 的文件格式，让每次生成都得到同样的、确定性的资源。

**关键内容**：

- PNG 编码：`appendBigEndian32()`、`appendLittleEndian16()`、`appendLittleEndian32()`、`appendPngChunk()`（长度 + 类型 + 数据 + CRC32，CRC 复用工具链自己的 `crc32()`）、`adler32()`（zlib 校验和）、`zlibStore()`（把原始像素包成「存储模式、不压缩」的 zlib 流）、`encodePng()`（写 `IHDR`/`IDAT`/`IEND` 三个块）。
- 绘制辅助：`Rgba` 结构体、`rgba()`（浮点颜色转 8 位并夹取）、`mix()`（线性混合）、`PaintFn`（`std::function<Rgba(float,float)>` 风格的「按归一化坐标取色」函数）、`paintPng()`（遍历每个像素调用 `PaintFn`，再编码成 PNG）、`length2()`、`transparent()`。
- 七个绘图函数：`paintPlayerShip(focused)`（64×64，含机翼与尾焰，`focused` 时加一圈判定环）、`paintBulletOrb()`（32×32，红白渐变球）、`paintPlayerBullet()`（24×24）、`paintEnemyFairy()`（48×48）、`paintBoss()`（96×96）、`paintStars()`（256×256 可平铺星空）、`paintPortrait(boss)`（192×256 立绘剪影：头、发、肩、长发丝）。
- WAV 合成：`encodeWav()`（44 字节 RIFF/WAVE/fmt/data 头 + 16 位单声道 PCM）、`noteFrequency()`（MIDI 音高转赫兹）、`synthesizeMusic()`（低音根音 + 琶音 + 高八度亮色 + 三角波铺底，指数包络，22050 Hz）、`synthesizeShot()`（0.09 秒从 1400 Hz 下滑的短促射击音）。
- `kTexturesReadme` — 写进 `Content/textures/README.md` 的说明，列出每个贴图名由哪个文件提供。
- `buildAssetFiles()` — 模板为 empty 时直接 `return`，因为 empty 的内容不引用任何贴图/音频；starter 时写出 9 张 PNG、一份 `Content/textures/README.md`，以及 4 个 WAV。

**工作流程**：PNG 的结构可以拆成「8 字节魔数 + 若干块（chunk）」。每个块是「4 字节长度 + 4 字节类型 + 数据 + 4 字节 CRC」，`IDAT` 里的数据是 zlib 流，zlib 流里是「每行一个 filter 字节 + RGBA 像素」的原始数据。生成器选择不压缩的存储模式，所以只需要实现 adler32 与 CRC32 两个校验和，不需要真正的 deflate 算法：

```cpp
std::string encodePng(int width, int height, const std::vector<std::uint8_t> &rgba)
{
    std::string raw;
    for (int y = 0; y < height; ++y)
    {
        raw.push_back(static_cast<char>(0)); // filter type: none
        /* … 追加本行 width*4 个 RGBA 字节 … */
    }
    std::string png("\x89PNG\r\n\x1a\n", 8);
    /* … 构造 IHDR：宽、高、位深 8、颜色类型 6=RGBA、压缩/过滤/交错=0 … */
    appendPngChunk(png, "IHDR", ihdr);
    appendPngChunk(png, "IDAT", zlibStore(raw));
    appendPngChunk(png, "IEND", {});
    return png;
}
```

音频同理：`encodeWav()` 把一串 `float` 样本夹取到 `[-1,1]` 再乘 32767 转成 16 位整数，按小端序追加到 `data` 块；`synthesizeMusic()` 用正弦波叠加出低音、琶音与铺底，样本数 = 采样率 × 秒数，全部在内存中算完。三首 BGM 分别是 92、150、168 BPM 的 4 秒循环，射击音是 0.09 秒；时长与音量都写死在 `buildAssetFiles()` 的调用参数里。

**它和谁协作**：被 6.9 的 `runGenerator()` 调用；使用 `crc32.hpp` 的 `crc32()`；产出的路径必须与内容文档引用的一致——`Content/textures/player_ship.png` 提供贴图名 `player_ship`（贴图名就是文件主名），`Content/audio/bgm/night_theme.wav` 对应音频文档里 `"path": "audio/bgm/night_theme.wav"`。生成后这些 PNG/WAV 会被引擎的贴图/音频加载器读取。

**初学者提示**：这是理解「文件格式只是字节排列」的绝佳例子。先读 `encodeWav()`（结构最短），再读 `encodePng()` 与 `appendPngChunk()`，最后看 `paintPlayerShip()` 如何用几个数学判断画出一艘飞船。注意到所有绘制函数都只依赖数学函数，所以输出完全确定、可以逐字节复现。

#### 同目录的通用助手：`src/detail/bytes.hpp` 与 `src/detail/process.*`

这三个文件与生成器同处 `src/detail/` 目录，也在本项目的代码范围内，但要先说清楚一件事：**生成器本身并不调用它们**。它们服务于工具链的其他命令，核对调用点可以确认：`bytes.hpp` 只被 `src/pack_file.cpp` 与 `src/replay_file.cpp` 包含；`process.hpp`/`process.cpp` 只被 `src/shader_compiler.cpp` 使用。放在这里一起说明，是因为它们与四个构建器共享同一个 `src/detail/` 目录和同一个库目标 `vstg_toolchains`。

| 文件 | 行数 | 是什么 | 实际调用者 |
|---|---|---|---|
| `src/detail/bytes.hpp` | 73 | 只含 `inline` 函数的小端序读写工具 | `src/pack_file.cpp`、`src/replay_file.cpp` |
| `src/detail/process.hpp` | 31 | 子进程执行接口（`ProcessResult`、`runProcess`、`describeCommand`） | `src/shader_compiler.cpp` |
| `src/detail/process.cpp` | 225 | 子进程执行的跨平台实现 | 由 `process.hpp` 的声明使用 |

**`bytes.hpp`**：一组内联函数，向 `std::vector<std::uint8_t>` 追加或从中读取小端序整数——`appendU16/appendU32/appendU64/appendI64`、`appendBytes`、`setU16`、`readU16/readU32/readU64/readI64`。每个函数都按位移逐字节写/读，所以无论宿主机是大端还是小端，产出的二进制格式都一致。打包文件（`.vstgpack`）与回放文件（`.vstgreplay`）的头部、索引、帧数据都靠它读写；生成器不产生任何需要这种自定义二进制格式的文件（它写 PNG/WAV 时自己处理字节序），所以不需要它。

**`process.hpp` / `process.cpp`**：一个「最小子进程运行器」。`runProcess(executable, arguments)` 用显式参数数组启动程序（不经过 shell），等待结束并返回 `ProcessResult{exitCode, output}`，其中 `output` 是 stdout 与 stderr 合并后的文本；启动失败抛 `ErrorKind::Process`。`describeCommand()` 把命令渲染成供报错/日志使用的字符串。实现上：POSIX 用 `fork` + `execvp`，子进程把 stdout/stderr 重定向到临时日志文件，父进程 `waitpid` 后读回文件并删除；正常退出取退出码，被信号杀死则记为 `128 + 信号值`。Windows 用 `CreateProcessA` + `CREATE_NO_WINDOW`，并实现 `quoteWindowsArgument()` 按 MSVCRT 规则给参数加引号，保证带空格、制表符、引号、尾部反斜杠的路径都不会被拆错。这些正是 `shader_compiler.cpp` 调用 `glslc` 编译 shader 时的需求——生成器只写文件、从不启动外部程序，因此完全用不到它。

**小结 / Recap**：

- 生成内容被拆成四个独立构建器，它们通过 `detail/project_generator_detail.hpp` 里的 `GeneratedFile` 约定，只往同一个 `std::vector` 追加「路径 + 内容」，不读写磁盘。
- `project_generator_content.cpp` 按引擎 schema v2 组装 28 个 JSON 文档（empty 模板 7 个），多语言文本统一走 `localized()`，跨文档 id 保持一致以便通过严格校验。
- `project_generator_source.cpp` 用原始字符串模板嵌入一套完整的 C++17 游戏：入口、游戏类、元数据、多语言 HUD 标签；游戏只依赖引擎公共头文件，所有内容 id 都从 JSON 里查。
- `project_generator_build.cpp` 生成四步发现引擎的 CMake、debug/release 预设、`ProjectDefaults.cmake`、两套平台的构建/运行脚本、README 与 `.gitignore`，并处理 Windows DLL、exe 图标与 `package` 目标。
- `project_generator_assets.cpp` 手写 PNG/WAV 编码器，用数学函数画出 9 张贴图、合成 4 段音频，保证每次生成结果一致、仓库里不需要存二进制素材。
- `bytes.hpp` 与 `process.*` 与生成器共享目录但服务于打包、回放与着色器编译器，生成器不调用它们。

### 6.11 `project_scaffold.cpp`：更早、更简单的脚手架

本章导读：在完整的工程生成器出现之前，工具链用 `ProjectScaffold` 生成一个「最小内容树」——只有内容文档，没有 C++ 源码、没有 CMake、没有二进制资源。这一节看它的实现，并把它与 6.9/6.10 的生成器放在一起对比，理解「脚手架（scaffold）」与「生成器（generator）」这两个词在这个项目里的区别。

| 文件 | 行数 | 角色 |
|---|---|---|
| `src/project_scaffold.cpp` | 356 | 极小内容树的创建流程：校验 id、准备目录、生成 8 个文件 |
| `include/vstg/toolchains/project_scaffold.hpp` | 75 | 公共 API：`ScaffoldOptions`、`ScaffoldResult`、`ProjectScaffold::create()` 两个重载 |

#### `src/project_scaffold.cpp` — 最小内容树脚手架（356 行）

**它解决什么问题**：这个类的目标只有一句话：给定一个目录和一个名字，写出一套**能通过 `vstg validate`、能打包成 `.vstgpack`** 的最小 v1 内容工程——`game.json`、一个角色、一张背景、一段对话、一个弹幕图案、一个关卡、一个贴图说明，外加一份 README。它不生成 C++ 代码，也不生成构建系统，所以「脚手架」的产物不能独立构建成游戏；它的价值在于给内容创作者一个合法、可校验、可继续编辑的起点。随着引擎内容模型升级到 schema v2 并引入完整生成器，它被保留下来仅用于 API 兼容，README 里也标注了「superseded by `init`」。

**关键内容**：

- `ScaffoldOptions`（公共头）— `name`、`gameId`（空则 `slugify(name)`）、五个文档 id（`characterId`、`backgroundId`、`dialogueId`、`patternId`、`stageId`）、逻辑分辨率、`tickRate`、`force`。
- `ScaffoldResult` — `directory`、`files`（按创建顺序的完整路径）、`gameId`。
- `ProjectScaffold::create(directory, options)` 与三参数的 `create(directory, name, force)` — 后一个只是构造默认选项再转调前者。
- 生成函数：`makeGame()`、`makeCharacter()`、`makeBackground()`、`makeDialogue()`、`makePattern()`、`makeStage()`、`makeContentReadme()`、`makeTexturesReadme()`；它们都返回 `nlohmann::ordered_json`，由 `dumpJson()` 序列化成两空格缩进的文本。
- 校验助手：`validateId()`（非空、不超过 64 字符、只允许 ASCII 字母数字与 `_`/`.`/`-`）、`validatePositive()`（数值必须大于零）。
- `ScaffoldFile` — 文件内的私有结构：`relativePath` 与 `contents`。

**工作流程**：

1. 校验工程名与目录非空，三个数值为正。
2. 决定 `gameId`：调用方给了就用，否则 `slugify(name)`，空则 `vstg_game`；然后校验五个文档 id。
3. 准备目录：不存在就创建；存在但不是目录报错；非空且没有 `force` 报错（`force` 的含义与生成器一致：允许写进非空目录）。
4. 用 `ordered_json` 在内存里构造八份内容，按固定顺序放进 `std::vector<ScaffoldFile>`：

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

5. 逐个用 `writeTextFile()` 写盘，把目标路径收集进 `ScaffoldResult::files` 返回。

内容本身是写死的示例：`game.json` 只有 `formatVersion`、`id`、`title`、逻辑分辨率、`tickRate`、角色与关卡数组；角色是一只基础机体（两发散射、3 条命、3 个炸弹（bombs）），背景是夜空渐变加一层星空滚动，对话一句「The night sky is full of bullets...」，弹幕是 12 发的扇形，关卡在 tick 60 触发对话、tick 120 生成 5 只妖精、tick 1700 通关。README 里还写好了后续命令：`vstg validate .`、`vstg pack ...`、`vstg list/verify/unpack`。

**它和谁协作**：使用 `nlohmann/json`、`error.hpp` 的 `fail()`、`file_util.hpp` 的 `writeTextFile()`、`path_util.hpp` 的 `toGenericString()`、`string_util.hpp` 的 `trimAscii()`/`slugify()`。真实调用点只有测试：`tests/test_scaffold.cpp` 验证「能创建可校验、可打包的树、拒绝非空目录、支持自定义 id、拒绝非法输入」，`tests/test_validator.cpp` 也用它造一个工程来测校验器。命令行 `vstg init` 已经改用完整生成器（`src/main.cpp` 里不再引用 `ProjectScaffold`），Designer 也没有调用它。

**初学者提示**：如果你想找「最短的、能读懂的主机端生成 JSON 代码」，这个文件比 1,443 行的内容构建器友好得多。读的时候注意三点：`ordered_json` 保证字段顺序固定；`force` 的语义只是「允许写进非空目录」，不会删除或清空已有文件；它与生成器的差别正是「内容版本 v1 对 v2」「只有内容树对完整可构建工程」。

#### 脚手架与完整生成器：该用哪个

| 对比项 | `ProjectScaffold`（6.11） | `ProjectGenerator`（6.9 / 6.10） |
|---|---|---|
| 内容格式版本 | v1（`formatVersion: 1`） | v2（`formatVersion: 2`，工程清单为 v1） |
| 生成文件数 | 8 个（6 个 JSON + 2 个 README） | starter 56 个；empty 21 个 |
| 是否含 C++ 源码 | 否 | 是（`Source/` 下 5 个文件） |
| 是否含构建系统 | 否 | 是（CMake、预设、四个脚本） |
| 是否有二进制资源 | 否（`textures/README.md` 只说明命名规则） | starter 有 9 PNG + 4 WAV |
| 多语言 | 否（字符串是单一语言） | 是（五语言 `LocalizedText`） |
| 屏幕布局 | 无 | 有（五个预设 + sidebar/HUD） |
| 引擎 | 不需要 | 记录路径或复制到 `vendor/` |
| 主要用途 | 给校验器/打包器造测试内容；旧 API 兼容 | 真正创建新游戏工程（CLI `vstg init`、Designer 新建项目） |
| 维护状态 | 保留但不再推荐 | 当前推荐路径 |

**小结 / Recap**：

- `project_scaffold.cpp` 用 356 行实现了一个「最小 v1 内容树」：6 个 JSON 文档加 2 个 README，写完即可被校验和打包。
- 它的 API 在 `include/vstg/toolchains/project_scaffold.hpp`：一组可定制的文档 id、分辨率、`tickRate` 与 `force`。
- 它只生成内容、不生成代码和构建系统，因此不能独立构建；这是它与完整生成器的根本区别。
- 它目前只被测试使用，CLI 的 `init` 与 Designer 都已改用 `ProjectGenerator`。
- 读它的价值在于「最小示例」：能看清生成 JSON、排序输出、目录检查这几件事最朴素的写法。


### 6.12 `tests`：用测试证明工具链的行为

本章导读：前面几节讲的是「功能怎么实现」，这一节换个角度：怎么证明这些实现真的按预期工作。`tests/` 里是一套自带的小型测试框架和 8 个测试可执行文件，它们用真实文件、真实字节和已知的 CRC 向量，把库的每个子系统从成功路径到失败路径都跑一遍。读完本节，你能看懂每一个测试文件保护的是什么行为，也能自己给工具链加一个新测试。

工具链没有引入 GoogleTest、Catch2 之类的测试框架，而是自己写了约 175 行（`test_harness.hpp` 111 行加 `test_harness.cpp` 64 行）的迷你框架。原因和它「只依赖 C++17 标准库」的设计一致：测试也要能离线、零依赖地构建。整套测试共 56 个用例，分布在下面 11 个文件里（另有 `tests/CMakeLists.txt` 负责把每个文件变成独立可执行文件，见 6.14.4）：

| 文件 | 行数 | 角色 |
|---|---|---|
| `tests/test_harness.hpp` | 111 | 测试框架：`VSTG_TEST` 注册宏、`CHECK_*` 断言宏 |
| `tests/test_harness.cpp` | 64 | 框架实现：失败异常、测试注册表、`main()` |
| `tests/test_util.hpp` | 90 | 测试共用工具：夹具路径 `fixturePath()`、临时目录 `TempDir` |
| `tests/test_crc32.cpp` | 48 | CRC-32 已知向量与增量计算（4 个用例） |
| `tests/test_util.cpp` | 130 | 路径安全、通配符、slug、十六进制等字符串/路径工具（8 个用例） |
| `tests/test_pack.cpp` | 297 | `.vstgpack` 归档的构建、布局、往返、损坏检测（6 个用例） |
| `tests/test_replay.cpp` | 271 | `.vstgreplay` 回放的头部布局、统计、校验（6 个用例） |
| `tests/test_validator.cpp` | 202 | 内容校验器的诊断码、严格模式、JSON 报告（10 个用例） |
| `tests/test_scaffold.cpp` | 142 | 旧版 `ProjectScaffold` 脚手架（5 个用例） |
| `tests/test_shader.cpp` | 120 | 着色器编译器发现、SPIR-V 编译与头文件嵌入（4 个用例） |
| `tests/test_project_generator.cpp` | 835 | 完整项目生成器的产物、内容、布局与集成构建（13 个用例） |

#### `tests/test_harness.hpp` — 111 行的最小测试框架

**它解决什么问题**：测试代码需要三样东西：一种「把测试函数登记进去」的方法、一组能在失败时报告「哪一行、期望什么、实际什么」的断言，以及一个统一的 `main()` 把所有测试跑一遍并返回退出码（退出码非 0，`ctest` 才知道这个可执行文件失败了）。引入第三方框架就要维护一份额外依赖；这个头文件用宏加模板，把三样东西都压缩到一百多行里。

**关键内容**：

- `TestFailure` — 继承 `std::exception` 的异常类，只保存一条消息字符串，`what()` 返回它。断言失败时抛出它，运行器捕获后就当作「本用例失败」。
- `TestCase` — 一个测试的最小记录：`name`（用例名字符串）和 `function`（无参数、无返回值的函数指针）。
- `registry()` — 返回一个函数内 `static std::vector<TestCase>` 的引用。所有测试都登记进这一个向量。用「函数内静态变量」而不是全局变量，可以避免不同翻译单元静态初始化顺序不确定的问题。
- `Registrar` — 它的构造函数把 `TestCase{name, function}` 追加进注册表。这样一个寄存器对象被定义出来，就等于完成了注册。
- `runAllTests()` — 遍历注册表，逐个调用测试函数并打印结果；全部通过返回 0，有失败返回 1。
- `failCheck()` — 把「文件:行号: 消息」拼好后抛 `TestFailure`，是 `CHECK_TRUE`/`CHECK_FALSE` 的实现基础。
- `checkEqual()`（模板）— `CHECK_EQ` 的实现：先用 `==` 比较，不相等就用 `std::ostringstream` 把两侧表达式和实际值写进失败消息。
- `checkThrows()`（模板）— `CHECK_THROWS_AS` 的实现：在 `try/catch` 里调用传入的 lambda，捕获到指定异常类型算通过；捕获到别的异常或根本没抛异常，都生成失败消息。
- 五个宏：`VSTG_TEST(name)`、`CHECK_TRUE`、`CHECK_FALSE`、`CHECK_EQ`、`CHECK_THROWS_AS`。注意没有更多断言宏，需要别的检查时就用这五者组合。

注册宏的真实样子：

```cpp
#define VSTG_TEST(name)                                                          \
    static void name();                                                          \
    static const ::vstg::test::Registrar vstg_test_registrar_##name(#name, name); \
    static void name()
```

它一次声明了三样东西：测试函数的前置声明、一个静态 `Registrar` 对象（`#name` 把标识符变成字符串）、以及测试函数的定义开头。所以写法是 `VSTG_TEST(crc32KnownVectors) { ... }`，函数体直接跟在宏后面，读者看起来就像一个普通函数。

`CHECK_EQ` 用模板实现，把「实际值」和「期望值」的原样表达式都记录进错误信息：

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

注意它要求两个类型都支持 `operator<<` 写入流、支持 `==` 比较。测试里出现的 `std::uint32_t`、`std::string`、`std::filesystem::path` 都满足；如果给自定义类型写测试，记得补上这两个运算符。

**工作流程**：

1. 程序启动，所有测试源文件里的静态 `Registrar` 对象依次构造，把用例登记进 `registry()`。
2. `main()`（在 `test_harness.cpp` 底部）调用 `runAllTests(argc, argv)`；目前参数被忽略。
3. 运行器对每个用例打印 `[ RUN      ]`，在 `try` 块中执行；通过打印 `[       OK ]` 并计数，失败打印 `[  FAILED  ]` 和失败消息，然后继续下一个用例。
4. 全部跑完后打印一行统计 `N passed, M failed, T total`，有失败则返回 1。
5. 返回 0 时 `ctest` 判定通过，返回 1 时 CTest 标记失败并保留输出。

**它和谁协作**：每个测试 `.cpp` 都 `#include "test_harness.hpp"`，并通过 `tests/CMakeLists.txt` 里的 `vstg_test_support` 静态库链到 `test_harness.cpp`，从而天生获得 `main()`。它不依赖工具链库的任何头文件，属于测试层的最底层。

**初学者提示**：这段代码是学习「宏 + 模板 + 静态初始化」三种 C++ 机制的绝佳样本。特别留意 `#name` 的字符串化（stringification）和 `##name` 的记号拼接（token pasting），它们是宏独有的两种操作。读的顺序：先看 `VSTG_TEST` 宏，再看 `Registrar`，最后看 `runAllTests`。

#### `tests/test_harness.cpp` — 框架的实现（64 行）

**它解决什么问题**：头文件里只声明了类和宏，真正让它们动起来的是这个文件：异常消息的保存、注册表的单例、注册动作、失败构造、运行循环和程序入口都在这里。

**关键内容**：

- `TestFailure::TestFailure` / `~TestFailure()` / `what()` — 保存并交还失败消息；`what()` 标注 `noexcept`。
- `registry()` — 函数内静态 `std::vector<TestCase>`；整个可执行文件里只有这一份。
- `Registrar::Registrar(const char*, void (*)())` — 一行 `push_back(TestCase{name, function})` 完成注册。
- `failCheck()` — 拼接文件名和行号后抛异常，函数标注 `[[noreturn]]`。
- `runAllTests()` — 主循环；用 `std::cout << std::flush` 保证失败前打印的进度能及时显示（崩溃或卡死时这是重要线索）。
- `main()` — `int main(int argc, char **argv) { return vstg::test::runAllTests(argc, argv); }`，这是每个测试可执行文件唯一的 `main`。

运行循环里最关键的一段：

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

**它和谁协作**：被 `vstg_test_support` 静态库编译，再由 `tests/CMakeLists.txt` 里的 `vstg_add_toolchains_test()` 链接进每个测试可执行文件。头文件与实现共享 `vstg::test` 命名空间。

**初学者提示**：这里能学到两件工程习惯。第一，`what()` 声明为 `noexcept` 是覆盖基类虚函数的要求——异常类的 `what()` 自己不能再抛异常。第二，捕获三个层次（自定义异常、`std::exception`、`...`）能把「测试失败」「代码意外抛异常」「非标准异常」区分开，让输出更有信息量。

#### `tests/test_util.hpp` — 夹具路径与临时目录（90 行）

**它解决什么问题**：文件系统的测试需要两类基础设施：一是**只读夹具（fixture）**的绝对路径——测试要读 `tests/fixtures/` 下的 JSON 和 GLSL，而程序的当前工作目录并不固定；二是**可写临时目录**——测试要生成归档、回放、项目树，绝不能污染源码目录，更要保证跑完自动清理。这个只有 90 行的头文件把两件事都解决，而且是 header-only 的，不增加链接依赖。

**关键内容**：

- `VSTG_TEST_FIXTURES_DIR` 检查 — 如果编译测试时没有由 CMake 传入这个宏，`#error` 直接让编译失败，避免测试悄悄读错目录。
- `fixturePath(relative)` — 把 `VSTG_TEST_FIXTURES_DIR` 与相对路径拼起来；空参数返回夹具根目录。
- `TempDir` — RAII（Resource Acquisition Is Initialization，资源获取即初始化）临时目录：
  - 构造函数用 `steady_clock` 的刻度数加一个 `std::atomic` 计数器拼出唯一名字，放在系统临时目录下；取不到临时目录则退回当前目录；创建失败抛 `std::runtime_error`。
  - 析构函数调用 `std::filesystem::remove_all()` 递归删除，并忽略错误。
  - 拷贝构造、拷贝赋值被 `= delete` 禁用，防止两个对象管理同一个目录。
  - `path()`、`file(relative)`、`write(relative, contents)`、`writeBytes(relative, bytes)` 四个方法，`write` 系列内部调用库的 `writeTextFile()`/`writeFileBytes()`。
- `listFiles(root)` — 调用库函数 `collectRegularFiles()` 收集文件，排序后返回 `/` 分隔的相对路径，方便直接和期望数组比较。

两个最有代表性的片段：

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

**工作流程**：测试开头 `TempDir temp;`，用 `temp.write("game.json", ...)` 造输入；需要真实文件路径时用 `temp.file("x.vstgpack")` 再传给库的保存函数；用例结束时析构函数自动清理。夹具只读，临时目录只写，两者互不干扰。

**它和谁协作**：被 `test_pack.cpp`、`test_replay.cpp`、`test_scaffold.cpp`、`test_shader.cpp`、`test_validator.cpp`、`test_project_generator.cpp` 六处使用。它依赖库公开的 `file_util.hpp`（读写文件）与 `path_util.hpp`（`collectRegularFiles`）。

**初学者提示**：这是 C++ 里 RAII 的标准示范——「资源在构造函数里获得，在析构函数里释放」，即使中途抛异常也不会泄漏。另外注意 `std::error_code` 版本的 `filesystem` API 不会抛异常，适合放在析构函数里。读的顺序：`TempDir` 的生命周期，再看 `fixturePath`，最后看 `listFiles`。

#### `tests/test_crc32.cpp` — 用「标准答案」检验校验和（48 行）

**它解决什么问题**：CRC-32 是打包和回放格式里用来发现损坏的校验和。它的算法有一处写错，生成的文件就会和其他实现（引擎、脚本、旧版本工具）不兼容，而这种错误肉眼几乎看不出来。测试的办法是用业界公开的「已知答案」：对固定的输入串，标准 CRC-32/IEEE 应该得到固定的值。

**关键内容**：4 个用例，全部围绕 `vstg::toolchains::crc32()` 自由函数和 `Crc32` 类：

- `crc32KnownVectors` — 空指针加长度 0 得 `0x00000000`；字符串 `"123456789"` 得 `0xCBF43926`（CRC-32 最著名的标准测试向量）；`"The quick brown fox jumps over the lazy dog"` 得 `0x414FA339`；`Crc32::compute("a", 1)` 得 `0xE8B7BE43`、`"abc"` 得 `0x352441C2`。
- `crc32IncrementalMatchesOneShot` — 把同一段文本分 10、20、剩余长度三次 `update()`，结果必须等于一次性算完，验证流式接口正确；`reset()` 后回到 0。
- `crc32ZeroLengthUpdateIsNoOp` — 连续两次 `update(nullptr, 0)` 不改变结果，验证空输入是安全的。
- `crc32AllByteValues` — 对 0x00 到 0xFF 共 256 个字节的序列，校验值应为 `0x29058C73`，覆盖查表的所有分支。

```cpp
VSTG_TEST(crc32KnownVectors)
{
    CHECK_EQ(crc32(nullptr, 0), std::uint32_t(0x00000000u));
    const std::string nine = "123456789";
    CHECK_EQ(crc32(nine.data(), nine.size()), std::uint32_t(0xCBF43926u));
    ...
}
```

**它和谁协作**：被 `src/crc32.cpp` 的实现保护。`test_pack.cpp` 与 `test_replay.cpp` 也直接用 `crc32()` 手算期望值，所以这套向量同时是那两个格式测试的基石。

**初学者提示**：注意 `std::uint32_t(...)` 显式构造——`CHECK_EQ` 要比较两个类型一致或可比较的值，而 `0x...u` 的字面量类型、`crc32()` 返回类型在编译器眼里未必完全一样，显式写出来最稳。

#### `tests/test_util.cpp` — 通用工具的行为清单（130 行）

**它解决什么问题**：`path_util`、`string_util` 里的函数看起来都「短得不用测」，但它们决定安全边界：路径穿越（path traversal）、Windows 保留名、非法 UTF-8、通配符匹配这些细节只要漏一个，打包/解包就可能被恶意归档利用。这个文件把每个函数写成「一组输入 → 一组期望输出」的清单。

**关键内容**：8 个用例：

- `utf8Validation` — `isValidUtf8()` 接受空串、纯 ASCII、`café`（两字节序列）、日文（三字节）、emoji（四字节）；拒绝非法首字节 `0xFF`、被截断的 `\xC3`、过长编码（overlong）`\xC0\xAF`、UTF-16 代理项（surrogate）`\xED\xA0\x80`。
- `pathSafety` — `isSafeRelativePath()` 接受 `game.json`、`characters/player.json`、带空格的 `textures/bg sky.png`、UTF-8 文件名；拒绝空串、`../evil`、`a/../../evil`、绝对路径 `/absolute`、盘符 `C:/windows`、空段 `a//b`、当前目录段 `a/./b`、目录结尾 `a/`、反斜杠 `a\b`、Windows 设备保留名 `con` 与 `dir/LPT1.txt`、结尾点/空格、`?` 通配字符、控制字符。最后两行顺带测 `validateSafeRelativePath()` 返回错误消息（不安全时非空、安全时为空）。
- `globMatching` — `globMatch()`：`*.json` 不跨目录、`**/*.json` 同时匹配根目录和子目录、`**` 匹配任意深度、`a/**`、`?` 只匹配单字符且不匹配斜杠、`data/*/x.bin` 只匹配一层。
- `excludePatterns` — `normalizeExcludePatterns()` 处理前后空格、反斜杠、`./` 前缀并丢弃空项；`isExcluded()` 验证 `*.md`、`raw/**`、`*.tmp` 的匹配语义。
- `slugAndIdentifiers` — `slugify("My First Game!")` → `my_first_game`、`"already_slug-2"` → `already_slug_2`、`"!!!"` → 空串；`sanitizeIdentifier("triangle.vert")` → `triangle_vert`、`"1abc"` → `_1abc`、空串 → `spv`、`"a-b c"` → `a_b_c`。
- `hexAndTimestamp` — `hex32(0xDEADBEEF)` → `"deadbeef"`；`hex64()` 输出 16 位小写十六进制；`formatUtcTimestamp(0)` → `"1970-01-01T00:00:00Z"`、`1700000000` → `"2023-11-14T22:13:20Z"`。
- `safeJoinBehaviour` — `safeJoin(root, "a/b.txt")` 正常拼接；`safeJoin(root, "../escape")` 和 `"C:/absolute"` 必须抛 `Error`。
- `trimAndCaseHelpers` — `trimAscii()` 去掉空白与控制字符、`toLowerAscii()`、`startsWith()`/`endsWith()` 的前缀/后缀语义。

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

**它和谁协作**：保护 `src/path_util.cpp` 与 `src/string_util.cpp`。这些函数又被 `pack_file.cpp`（拒绝不安全路径）、`project_generator.cpp`（可执行文件名、slug）、`main.cpp`（十六进制输出）调用，所以这里的任何回归都会在别处暴露。

**初学者提示**：注意测试的写法——把「合法输入」和「非法输入」分两段排列，先读一段就能记住 API 的契约。`CHECK_FALSE(isSafeRelativePath("con"))` 这类用例是安全类代码的典型：**列出你拒绝什么，比列出你接受什么更重要**。

#### `tests/test_pack.cpp` — 归档格式的正面与反面（297 行）

**它解决什么问题**：`.vstgpack` 是一个二进制归档（头部 28 字节、索引、4 字节对齐的负载）。代码写出来的归档必须：条目排序确定（同样的目录两次打包字节一致）、布局符合格式规范、能原样解包、损坏能被发现、恶意或畸形归档被拒绝而不是崩溃。这个文件把这些要求逐条变成测试。

**关键内容**：文件开头有一个匿名命名空间，里面是测试专用工具：

- `putU16()`/`putU32()` — 按小端序把整数追加到字节向量。
- `setU32()`/`u16At()`/`u32At()` — 在指定偏移写入或读取整数，用来直接检查二进制布局。
- `RawFile` — `{path, data}` 结构的原始文件列表。
- `makeManualPack(files)` — **手工构造**一个结构合法的归档。测试有些畸形变体（坏索引偏移、重复路径、路径穿越）是正常的写入函数拒绝产生的，所以必须自己拼字节。
- `hasDiagnostic(report, code)` — 在 `DiagnosticReport` 里查找某个诊断码，后面两个格式测试都复用。

6 个用例：

1. `packBuildSortedFilteredAndAligned` — 造一个混合目录（`game.json`、`nested/data.bin` 256 字节、`nested/note.tmp`、`doc/readme.md`、`empty.txt`），用 `excludePatterns = {"*.tmp", "*.md"}` 打包。检查：条目数 3、路径按字典序、空文件也在、CRC 与 `computeEntryCrc` 一致、`contains()`/`find()`/`entryBytes()` 正确；再逐字节检查头部魔数 `VSTGPACK`、版本 1、文件数 3、头大小 28、索引偏移 4 字节对齐、索引大小等于 `Σ(2 + path.size() + 12)`、每个负载偏移 4 字节对齐。
2. `packRoundTripIsDeterministicAndVerifies` — 同一目录打包两次，`serialize()` 必须逐字节相同；`save()` 后 `load()`，条目、CRC、字节全部一致；对象 `verify()` 与静态 `verifyFile()` 都通过；`unpackTo()` 解出 3 个文件且内容一致；`toJson()` 含 `"entryCount": 3`。
3. `packEmptyDirectoryProducesMinimalPack` — 空目录产出的归档大小恰好等于头大小（28 字节），保存、加载、验证、解包都正常。
4. `packCorruptionDetectedByVerify` — 保存后把负载区第一个字节 `^= 0xFF`；结构仍然可解析，但 `computeEntryCrc` 与记录的 CRC 不符，`verifyFile()` 报告 `pack.crcMismatch`，对象 `verify()` 也失败。
5. `packRejectsMalformedArchives` — 用一个 lambda `expectFormatFailure` 批量验证畸形归档都会得到 `pack.format`：坏魔数、版本 2、头大小改成 16、保留字段非 0、索引偏移越界、只保留 10 字节的截断文件、路径穿越 `../evil.txt`、重复路径 `same.txt`；其中路径穿越和重复路径还要让 `PackFile::load()` 抛 `Error`。
6. `packMissingDirectoryThrowsIo` — 对不存在的目录打包，捕获 `Error` 并检查 `error.kind() == ErrorKind::Io`。

一个能体现「手工构造」用法的片段：

```cpp
const std::vector<std::uint8_t> traversal = makeManualPack({{"../evil.txt", {'x'}}});
expectFormatFailure(traversal, "traversal.vstgpack");
CHECK_THROWS_AS(PackFile::load(temp.file("traversal.vstgpack")), Error);
```

**它和谁协作**：保护 `src/pack_file.cpp`，并间接验证 `path_util.cpp`（路径安全）、`file_util.cpp`（读写）、`crc32.cpp`（校验和）、`diagnostics.cpp`（报告）。`test_scaffold.cpp` 和 `test_project_generator.cpp` 会把「先脚手架/生成、再打包、再验证」串成端到端流程。

**初学者提示**：这是学习「二进制格式测试」的最好样本。它示范了两种互补的验证方式：**白盒检查偏移**（u16At/u32At 直接读字节）与**黑盒检查行为**（save/load/verify/unpack 的返回值）。读的时候先看 `makeManualPack()` 如何按格式拼出 28 字节头，再回来看每个畸形变体改了哪几个字节，就能把格式规范记得很牢。

#### `tests/test_replay.cpp` — 回放格式的头部、统计与校验（271 行）

**它解决什么问题**：`.vstgreplay` 是一份「按键录制」：160 字节的头部（魔数 `VSTGRPLY`、版本、头部大小、标志、时间戳、随机种子、tick 率、帧数、难度、关卡序号、三个 32 字节 id、初始分数、负载 CRC）加每帧 8 字节的输入记录。引擎回放依赖它「逐字节可复现」；工具链要能检查它是否被篡改或截断。这个文件既验证格式布局，也验证解析后的语义检查。

**关键内容**：常量 `kHeader = 160` 与若干读取/写入辅助函数；`manualPayloadCrc()` 按「4 字节小端按键位掩码 + axisX + axisY + 2 字节保留」手工算 CRC；`makeSampleReplay()` 造一份带模数的样本（练习/通关标志、时间戳 1234567890、种子 `0xDEADBEEFCAFEBABE`、60 tick、难度 3、第 2 关，4 帧输入，其中两帧有按键、两帧有摇杆轴）。

6 个用例：

1. `replayRoundTripAndHeaderLayout` — 序列化大小 = 160 + 4 × 8；检查字节偏移：8 版本、10 头部大小 160、12 标志、32 tick 率、36 帧数、40 难度、44 关卡序号、148 负载 CRC、152/156 两个保留半字为 0；保存后加载，所有头部字段与输入记录一一还原；`payloadCrcMatches()`、`verify()` 通过；`serialize()` 与原始字节相同；`toJson()` 含 `"valid": true` 和 `"frameCount": 4`。
2. `replayInputStatisticsAndDuration` — `inputStats()`：2 帧有按键、2 帧有轴、3 帧有输入、同时按下最多 2 个键；Shot（第 4 位）出现 2 帧、Left（第 2 位）1 帧；`durationSeconds()` = 4/60。再用 30 tick、60 帧验证 2.0 秒；`difficultyName(0)` → `Easy`、`(3)` → `Lunatic`、`(9)` → `Unknown`；`buttonName(Button::Shot)` → `Shot`。
3. `replayEmptyIsValidWithWarning` — 没有输入帧的回放大小恰好 160 字节；`verify()` 通过（`ok(false)`），但报告里有一条 `replay.empty` 警告；时长为 0。
4. `replayRejectsStructuralDamage` — 坏魔数、版本 2、头部大小 64、末尾多一个字节、截断、只有 20 字节的过短文件：`load()` 抛 `Error`，`verifyFile()` 报告 `replay.format`。
5. `replayVerifyDetectsSemanticProblems` — 这一组专门测「结构合法但内容可疑」：保留头部字节非 0 → `replay.reservedHeader`；输入记录保留字节非 0 → `replay.reservedInput`；未知标志位 0x4 → `replay.flagsReserved`；难度 9 → `replay.difficulty`；tick 率 0 → `replay.tickRate`；负载 CRC 被改 → 载入后 `payloadCrcMatches()` 为假，`verifyFile()` 报 `replay.crcMismatch`；三个 id 全空只产生 `replay.emptyId` 警告，回放仍然有效。
6. `replayWriterValidatesFields` — 写入端也做检查：33 个字符的 `gameId` 超长、`stageId` 含内嵌 NUL、输入记录 `reserved = 1`，`serialize()` 都必须抛 `Error`，防止写出别人读不了的文件。

```cpp
CHECK_EQ(u32At(bytes, 148), manualPayloadCrc(replay.inputs()));
CHECK_EQ(u32At(bytes, 152), std::uint32_t(0)); // reserved low half
CHECK_EQ(u32At(bytes, 156), std::uint32_t(0)); // reserved high half
```

**它和谁协作**：保护 `src/replay_file.cpp`；与 `test_pack.cpp` 共享「手工二进制」的思路与 `hasDiagnostic()` 模式。回放的语义定义由引擎的 `src/replay` 消费，工具链这里只负责格式与检查。

**初学者提示**：注意「警告也算失败吗」这个问题——`DiagnosticReport::ok(false)` 与 `ok(true)` 的区别来自 `strictWarnings` 参数；空回放、空 id 是**警告**，默认不判失败，严格模式下才判失败。这是整个项目「错误 vs 警告」诊断模型的缩影，读 6.3 的校验器时会再次遇到。

#### `tests/test_validator.cpp` — 内容校验器的诊断码（202 行）

**它解决什么问题**：`ContentValidator` 是整个工具链最复杂的组件之一（6.3 会详细讲），它把内容 JSON 从语法树变成「哪些字段错了、哪个引用断了」的诊断列表。这个测试文件的作用是**锁定诊断码（diagnostic code）**：错误码是 CLI、Designer 面板和 CI 脚本共同依赖的稳定接口，一旦改名或漏报，下游全部失效。

**关键内容**：顶部三个小工具——`hasCode()` 查找某诊断码是否存在、`countCode()` 统计出现次数、`hasCodeSeverity()` 同时匹配码与严重级别，它们遍历的都是 `report.diagnostics.diagnostics()`。10 个用例：

1. `validContentRootPasses` — 校验 `fixtures/valid_content` 整个内容根：有效、0 错误、0 警告、`filesChecked == 6`，文本报告里含 `summary: valid`。
2. `validSingleFilePassesWithCrossCheckNote` — 单独校验 `valid_content/characters/player.json`：有效，并且带一条 **Info** 级别的 `content.crossFileChecksSkipped` 提示（单文件模式没法做跨文件引用检查）。
3. `invalidSingleFilesReportExpectedCodes` — 用一个 `{文件, 期望诊断码}` 表逐个校验 7 个单文件夹具（详见 6.13），每个都必须无效且包含指定码。
4. `invalidContentRootDetectsReferencesAndDuplicates` — 校验 `fixtures/invalid_content`：至少 4 条 `content.missingReference`，同时出现 `content.duplicateId`、`schema.duplicateId`（弹幕发射器重复 id）、`content.unreferencedFile`。
5. `strictModePromotesWarnings` — 同一棵 `warnings_content` 树，宽松模式有效且至少有 1 条 `content.unreferencedFile` 警告；`strictWarnings = true` 后 `valid()` 变假，但 `errorCount()` 仍是 0（警告没有升级成错误，只是让 `valid()` 判假），文本报告里出现 `[strict]` 标记。
6. `missingGameJsonIsReported` — 空的临时目录报告 `content.missingGameJson`。
7. `missingInputThrowsIo` — 对不存在的路径校验时抛 `Error`，且 `kind() == ErrorKind::Io`（「输入不存在」是 IO 问题，不是内容问题）。
8. `jsonReportHasMachineReadableShape` — 有效树 `toJson()` 含 `"valid": true`、`"filesChecked": 6`、`"issues": []`、`"errorCount": 0`；无效树含 `"valid": false`、`"issues": [`。
9. `textureReferencesAreWarnedWhenArtExists` — 先用 `ProjectScaffold` 造一个工程，再在 `textures/player_ship.png` 写一个假 PNG 文件头；此时工程里有美术资源，引用了不存在的贴图（`player_ship_focus` 等）就要报 `content.missingTexture` 警告；严格模式下变无效。
10. `invalidJsonAndUtf8AreReported` — 语法坏 JSON 报 `json.parseError`、非 UTF-8 报 `content.invalidUtf8`、JSON 根不是对象报 `json.rootNotObject`。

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

**它和谁协作**：保护 `src/content_validator.cpp`；夹具取自 6.13 的 `valid_content`、`invalid`、`invalid_content`、`warnings_content` 四个目录；第 9 个用例还调用 `project_scaffold.hpp` 造工程。v2 内容文档（schema v2、屏幕布局）的校验由 `test_project_generator.cpp` 的 `validatorLayoutSchemas` 覆盖，两者合起来才是完整覆盖。

**初学者提示**：读这个文件时把重点放在「测试和诊断码的对应表」上——每个用例其实都在问「这棵坏内容树应该得到哪几条诊断」。这种「先定错误码、再写测试」的顺序，在真实项目里比「先写实现、测试随机补」可靠得多。

#### `tests/test_scaffold.cpp` — 旧版脚手架的行为契约（142 行）

**它解决什么问题**：`ProjectScaffold`（6.11）是生成器的前身，只生成 6 个 JSON 加 2 个 README。它仍被测试和「造测试内容」的路径使用，所以行为要锁住：产出哪 8 个文件、内容能否通过校验、非空目录怎么处理、能不能自定义 id、能不能打包再解包。

**关键内容**：5 个用例：

1. `scaffoldCreatesValidProjectTree` — `ProjectScaffold::create(project, "Test Game")` 返回的 `gameId` 是 `test_game`，写了 8 个文件且路径与期望数组完全一致（`README.md`、`backgrounds/bg_main.json`、`characters/player.json`、`danmaku/pattern_basic.json`、`dialogue/intro.json`、`game.json`、`stages/stage1.json`、`textures/README.md`）；`game.json` 含 `"id": "test_game"`、`"title": "Test Game"`；校验器判有效、0 错误、检查 6 个文件；严格模式也有效。
2. `scaffoldRefusesNonEmptyDirectoryWithoutForce` — 第二次创建同一个目录抛 `Error`，`kind() == ErrorKind::Usage`；传 `force = true` 后成功，`gameId` 变为 `second_name` 且新内容通过校验（旧文件保留，新文件覆盖）。
3. `scaffoldPacksAndUnpacksCleanly` — 排除 `*.md` 后打包得 6 个条目，`README.md` 与 `textures/README.md` 不在其中；保存、验证、解包到新目录，解包后的 6 个文件路径与归档条目完全一致，且解包树仍能通过校验。
4. `scaffoldSupportsCustomIds` — 用 `ScaffoldOptions` 定制素材 id（`hero`、`bg_custom`、`talk`、`shots`、`level_one`），检查 `game.json` 的角色数组、`stages/level_one.json` 里的 `background`/`pattern`/`dialogue` 引用都换成了新 id，整棵树仍有效。
5. `scaffoldRejectsInvalidInput` — 空名字、非法的 `gameId`（`not/a/valid/id`）都抛 `Error`。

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

**它和谁协作**：保护 `src/project_scaffold.cpp`；同时把校验器（`content_validator.hpp`）和打包器（`pack_file.hpp`）串成「生成 → 校验 → 打包 → 解包 → 再校验」的端到端流程，是工具链各子系统协同工作的最小闭环。

**初学者提示**：注意 `listFiles()` 返回的路径是相对路径、排序过的，所以可以直接和 `std::vector<std::string>` 用 `==` 比较——这是测试里「断言整个目录内容」的常用技巧。另外 `ErrorKind::Usage` 表示「调用方给错了参数」，与 `Io`（文件系统失败）区分开，这是错误分类在测试里的直接体现。

#### `tests/test_shader.cpp` — 调用外部编译器，并能优雅跳过（120 行）

**它解决什么问题**：`ShaderCompiler`（6.8）不是自己编译 GLSL，而是发现并调用系统里的 `glslc` 或 `glslangValidator`。这意味着测试环境可能根本没有编译器。测试必须做到两点：有编译器时做真编译，没编译器时**跳过但不算失败**——否则 CI 或新机器上整套测试会无故变红。

**关键内容**：4 个用例：

1. `shaderStageDetection` — 纯函数测试，不需要编译器：`.vert`/`.frag`/`.comp` 映射到对应 `ShaderStage`，扩展名大小写不敏感（`.FRAG` 也识别），`.glsl` 是 `Unknown`；`shaderStageName()` 输出 `vert`/`frag`/`comp`。
2. `shaderCompilesToSpirvAndEmbedsHeader` — 先 `ShaderCompiler::detect()`；`available()` 为假时打印 `SKIP` 说明并 `return`（该用例视为通过）。有编译器时：把 `fixtures/shaders/triangle.vert` 编译到临时目录，检查 SPIR-V 长度大于 20、是 4 的倍数、前 4 个字节是 SPIR-V 魔数（`03 02 23 07`，小端即 `0x07230203`），写出的 `.spv` 与返回字节一致；再以「嵌入头文件」模式编译，检查生成的头文件含 `#pragma once`、`inline constexpr unsigned char triangle_vert[]`、`triangle_vertSize = sizeof(...)` 和首字节；最后不指定 `embedName`，验证默认标识符取自文件名主干 `triangle`。
3. `shaderCompilerFailuresAreReported` — 编译故意写坏的 `fixtures/shaders/broken.vert`：必须抛 `Error` 且 `kind() == ErrorKind::Process`，并且失败后不留下 `.spv` 文件（编译失败不能产出半成品）。
4. `shaderUsageErrors` — 既不指定 `outputPath` 也不指定 `embedHeaderPath` 时，属于 API 用法错误，抛 `ErrorKind::Usage`。

跳过分支的写法值得记住：

```cpp
const ShaderCompiler compiler = ShaderCompiler::detect();
if (!compiler.available())
{
    std::cout << "  SKIP: no glslc/glslangValidator found (set PATH, VULKAN_SDK or "
            "VSTG_SHADER_COMPILER to enable this test)\n";
    return;
}
```

**它和谁协作**：保护 `src/shader_compiler.cpp` 和 `src/detail/process.cpp`（真正启动子进程的代码）；夹具来自 6.13 的 `shaders/` 目录。跳过策略和 `test_project_generator.cpp` 的「没引擎目录就跳过」是同一个工程思路。

**初学者提示**：`SKIP` 的处理方式在 C++ 测试里没有标准答案——这里选择「打印一句然后正常返回」，让用例通过。要保证「真的没编译器」和「编译器存在但行为不对」不会混淆，所以打印的信息必须写清楚原因和如何启用。读这个文件时顺便看 6.8：`detect()` 会检查 `PATH`、`VULKAN_SDK` 和 `VSTG_SHADER_COMPILER` 三处。

#### `tests/test_project_generator.cpp` — 835 行的集成式测试（13 个用例）

**它解决什么问题**：`ProjectGenerator`（6.9）生成的是「一个能构建、能运行、能被 Designer 打开的游戏工程」，它的正确性没法用单个函数的断言来描述。这个文件用一个真实的临时工程做「验收测试」：生成出来必须包含哪些文件、每个 JSON 必须能过严格校验、同样的输入必须逐字节确定、定制参数必须生效、坏参数必须被拒绝，此外还有一组**可选的**集成测试真正调用 CMake 构建并运行生成出来的游戏。

**关键内容**：文件开头是匿名命名空间里的工具——`kEngineDir` 由编译宏 `VSTG_TEST_ENGINE_DIR` 提供（没配置时 `kHasEngineDir = false`）、`kTestProjectId` 固定 UUID、`fileExists()`、`jsonFiles()`（收集 `project.vstg.json` 与 `Content/` 下的 JSON，排除 `CMakePresets.json`）、`hasCode()`/`countCode()`、`runCommand()`（`std::system()` 重定向输出到日志文件，POSIX 上用 `WIFEXITED`/`WEXITSTATUS` 取退出码）、`writeMinimalContentRoot()` 与 `minimalConfig()`（手写最小 schema-v2 内容根，专测屏幕布局校验规则）、`makeSpec()`（默认 spec：`Test Game`、固定 UUID、不 vendor 引擎、有引擎目录时填入）。

13 个用例可以分成 7 组：

| 组 | 用例 | 验证什么 |
|---|---|---|
| 产物完整 | `generatorCreatesCompleteProjectTree` | 输出字段、文件数 ≥ 40、54 个必需文件逐一存在且非空、PNG/WAV 魔数、`project.vstg.json` 字段、`game.json` v2 多语言、`config/default.json` 布局块、CMake/脚本/README 里的构建接线、`Source/GameApp.cpp` 使用的引擎 API |
| 内容有效 | `generatorContentValidatesStrictly` | 至少 28 个 JSON；项目文件夹、内容根、逐文件三种校验全部严格通过且 0 警告；打包后再验证也通过 |
| 空模板 | `generatorCreatesEmptyProjectTree` | `empty` 模板保留 21 个构建/清单文件、不含示例玩法文档；`game.json` 无 `characters`、`startupStage` 为空；严格校验 0 警告 |
| 确定性与定制 | `generatorIsDeterministic`、`generatorRespectsCustomization` | 两次生成逐文件字节相同；自定义语言（`en`/`ja`，默认 `ja`）、1280 宽、`pc98_classic` 预设都写进内容 |
| 拒绝坏输入 | `generatorRejectsInvalidSpecs` | 空名字、非法 locale、默认 locale 不在列表、未知模板、非法 UUID、非空目录（`force` 后成功）都抛 `Error` |
| Designer API | `designerApiNeverThrows`、`designerApiVendorsEngine` | 不抛异常的 `generateProject()`：成功、重复目录返回 `ok=false` 且 error 含 `not empty`、`overwrite` 后成功、非法输入只返回错误；vendor 模式把引擎复制进 `vendor/VulkanSTG_Engine` 并写入清单 |
| 身份与布局 | `generatorIdentityHelpers`、`generatorLayoutPresets`、`validatorLayoutSchemas` | UUID 生成/校验、可执行文件名派生、模板名解析；5 个布局预设的配置块与几何数值、5 个预设都严格有效、未知预设降级为警告；布局 schema 的 range/type/color/reference 规则 |
| 集成（默认跳过） | `generatedProjectConfiguresBuildsAndRunsLayouts` | 真正 CMake 配置 + 构建生成的工程，再跑 `--smoke 900` 校验运行时布局 |

`generatorCreatesCompleteProjectTree` 的核心是「逐项点名」：它维护一个 54 项的 `required` 路径列表（从 `.gitignore`、`CMakeLists.txt` 到 `Content/textures/README.md`），逐个 `CHECK_TRUE(fileExists(...))`，再抽查二进制魔数（PNG 的 `89 50`、WAV 的 `RIFF`）和文本内容：

```cpp
for (const std::string &relative: required)
{
    if (!fileExists(project / relative)) { std::cout << "missing generated file: " << relative << "\n"; }
    CHECK_TRUE(fileExists(project / relative));
    CHECK_TRUE(readFileBytes(project / relative).size() > 0);
}
```

**「生成项目」的集成测试到底验证什么**：最后那个用例是整套测试里唯一会调用外部工具的，逻辑分三步：

1. **前置条件**：没有 `VSTG_TEST_ENGINE_DIR` 就跳过；环境变量 `VSTG_TOOLCHAINS_RUN_INTEGRATION` 不是 `1` 也跳过（因为构建和运行耗时且需要 GUI 会话——生成的游戏要创建 Vulkan 窗口）。两个检查都打印原因后 `return`。
2. **配置与构建**：用 `cmake -S <project> -B <build> -G Ninja -DCMAKE_BUILD_TYPE=Debug -DVSTG_ENGINE_DIR=<engine> -DVSTG_BUILD_AUDIO=OFF` 配置，再 `cmake --build`；失败时打印日志内容并断言失败。
3. **运行并断言布局**：执行生成的可执行文件 `--smoke 900`（跑 900 tick 后自动退出），从日志里断言出现 `preset 'touhou_classic'`、`canvas 1280x720`、`stage 'stage_01' started`；然后把布局换成 `full_canvas` 重新生成（`force = true`）、重新构建、再跑一次，期望 `canvas 960x720`。

```cpp
const std::string configure = "cmake -S \"" + project.generic_string() + "\" -B \"" +
                              buildDirectory.generic_string() +
                              "\" -G Ninja -DCMAKE_BUILD_TYPE=Debug -DVSTG_ENGINE_DIR=\"" +
                              engineDir + "\" -DVSTG_BUILD_AUDIO=OFF";
```

**它和谁协作**：保护 `src/project_generator.cpp` 与 `src/detail/project_generator_*` 四个构建器；调用了校验器、打包器、文件工具、路径工具、字符串工具；引擎目录由 `tests/CMakeLists.txt` 自动探测（`../../engine`）或手工指定。它也是 6.13 夹具之外唯一「自己造内容」的测试。

**初学者提示**：这个文件示范了「集成测试」与「单元测试」的分工：前面 12 个用例用断言检查产物，最后 1 个用真实构建检查「产物真的可用」。注意所有临时文件都写在 `TempDir` 里、日志重定向到临时目录，跑完自动清理。读的顺序：先看匿名命名空间的辅助函数，再看 `generatorCreatesCompleteProjectTree`，最后看集成用例的跳过条件和命令拼接。

**小结 / Recap**：

- 测试层由 175 行的迷你框架 `test_harness.hpp`/`.cpp` 支撑，用 `VSTG_TEST` 宏自动注册、`CHECK_*` 宏抛异常报告失败，`main()` 统一跑完全部用例并返回 0/1 给 CTest。
- `test_util.hpp` 提供只读夹具路径 `fixturePath()` 和 RAII 临时目录 `TempDir`；所有写文件的测试都在临时目录里做，跑完自动删除。
- 8 个测试可执行文件共 56 个用例，按子系统划分：CRC 向量、路径/字符串工具、归档格式、回放格式、内容校验、脚手架、着色器编译、项目生成器。
- 测试风格有三种：已知答案（CRC）、手工二进制（pack/replay）、端到端闭环（生成 → 校验 → 打包 → 解包）；项目生成器测试还包含一个默认跳过的真实构建集成用例。
- 依赖外部工具或引擎的测试用「打印原因后返回」或环境变量开关跳过，保证任何机器上 `ctest` 都不会因环境缺失而误报失败。

### 6.13 `tests/fixtures`：五类测试夹具

本章导读：上一节的测试反复出现 `fixturePath("valid_content")` 这样的路径——夹具（fixture）就是「提前准备好的输入数据」。这一节解释 `tests/fixtures/` 下五个目录各自的用途，并把每个 JSON、每个 GLSL 文件逐一说明。理解夹具之后，再回头看测试用例，你会发现大部分测试只是「拿夹具喂给被测函数，断言诊断结果」。

夹具目录的布局如下（共 26 个文件）：

| 目录 | 文件数 | 用途 | 谁在用 |
|---|---|---|---|
| `valid_content/` | 6 | 一棵内容完整、引用正确、零警告的 v1 内容树 | `test_validator.cpp` 的成功路径 |
| `invalid/` | 7 | 7 个「单文档里只有一处错」的 JSON，测单文件校验 | `test_validator.cpp` 的诊断码表 |
| `invalid_content/` | 6 | 一棵「文档本身合法、但相互引用/重复 id 出问题」的内容树 | `test_validator.cpp` 的跨文件检查 |
| `warnings_content/` | 5 | 合法但有警告（未被引用的背景）的内容树 | `test_validator.cpp` 的严格模式 |
| `shaders/` | 2 | 一个正确、一个故意写坏的 GLSL 顶点着色器 | `test_shader.cpp` |

这些文件通过编译宏接入测试：`tests/CMakeLists.txt` 用 `file(TO_CMAKE_PATH ...)` 把 `tests/fixtures` 的绝对路径规范成 CMake 风格，再以 `VSTG_TEST_FIXTURES_DIR="..."` 的宏定义传给每个测试目标；`test_util.hpp` 的 `fixturePath()` 拼出最终路径。夹具是**只读**的——测试需要写文件时一律用 `TempDir`，不修改夹具目录。

#### `valid_content/` — 校验器的「标准正确答案」

这一棵树以 `game.json` 为根，引用了角色和关卡，关卡又引用背景、对话和弹幕，形成一张完整的引用图。`test_validator.cpp` 断言它「0 错误、0 警告、检查 6 个文件」。六个文件：

| 文件 | 内容要点 | 演示什么 |
|---|---|---|
| `valid_content/game.json` | `formatVersion: 1`、`id: vstg_fixture`、标题、960×720、`tickRate: 60`、`characters: ["player"]`、`stages: ["stage1"]` | 内容根的入口文档；它引用了谁，校验器就顺着查谁 |
| `valid_content/backgrounds/bg_forest.json` | 上下渐变颜色 `topColor`/`bottomColor`，`stars` 星空块（数量 90、速度 18、颜色），一层 `layers`（贴图 `bg_trees`、滚动 `[0.0, 0.15]`、`repeat`、`alpha`、`tint`） | 背景文档的完整字段：颜色、粒子、视差层 |
| `valid_content/characters/player.json` | 玩家机体：`sprite`/`focusSprite`、`speed`/`focusSpeed`、`hitbox`、`lives`/`bombs`、`shot`（伤害、冷却、流数、散射角、速度、颜色）、`bomb`（持续、半径） | 角色文档的必填字段全集 |
| `valid_content/danmaku/pattern_basic.json` | 一个 `ring` 型发射器：`startTick`、`duration`、`interval`、`count`、`angle`、`spread`、`speed`、三种 jitter、`accel`/`maxSpeed`/`angularVelocity`、`aim`、`spinPerWave`、`origin`、内嵌 `bullet` 块 | 弹幕模式文档：发射器 + 子弹两个层次 |
| `valid_content/dialogue/intro.json` | 两行对话：说话人、立绘、`side`（`left`/`right`）、文本、每行 `duration` | 对话文档与枚举值 `left`/`right` |
| `valid_content/stages/stage1.json` | 背景 `bg_forest`、长度 1800、出生点 `[480, 640]`，事件表：tick 60 触发对话 `intro`、tick 120 生成 5 只妖精（`pattern_basic`、`dropItem: point`）、tick 1700 通关 | 关卡文档与事件时间表；跨文件引用最密集的文档 |

#### `invalid/` — 每个文件只错一处

这 7 个文件都只当作**单个文档**校验（不是内容根），每个文件针对一种校验规则。`test_validator.cpp` 的 `invalidSingleFilesReportExpectedCodes` 用一张「文件 → 期望诊断码」表把它们全部跑一遍：

| 文件 | 故意写错的地方 | 期望诊断码 |
|---|---|---|
| `invalid/bad_format_version.json` | `formatVersion` 写成 `3`（只支持 2，并兼容读取 1） | `schema.formatVersion` |
| `invalid/missing_id.json` | 角色文档缺少 `id` 字段 | `schema.missingField` |
| `invalid/bad_color.json` | 背景 `topColor` 第一个分量 `2.0` 超出 0–1 | `schema.invalidColor` |
| `invalid/bad_enum.json` | 对话 `side` 写成不存在的 `center` | `schema.invalidEnum` |
| `invalid/negative_tick.json` | 弹幕发射器 `startTick` 为 `-5` | `schema.invalidRange` |
| `invalid/zero_count.json` | 发射器 `count` 为 `0`（必须 ≥ 1） | `schema.invalidRange` |
| `invalid/bad_type.json` | 角色 `speed` 写成字符串 `"fast"`，而它应是数字 | `schema.invalidType` |

这组夹具是「诊断码即接口」的体现：文件本身小到一眼能看出错在哪，测试断言的是**稳定的错误码**而不是人类可读消息，所以改文案不会弄坏测试。

#### `invalid_content/` — 单看都合法、放一起就出错

这 6 个文件组成一棵故意「对不上」的内容树，`test_validator.cpp` 的 `invalidContentRootDetectsReferencesAndDuplicates` 断言它至少产生 4 条 `content.missingReference`，另外还有重复 id 与孤立文件：

| 文件 | 内容 | 在树里制造的问题 |
|---|---|---|
| `invalid_content/game.json` | id `bad_game`，但 `characters: ["ghost"]`、`stages: ["stage1"]` | 引用了不存在的角色 `ghost` → `content.missingReference` |
| `invalid_content/characters/reimu.json` | 合法的角色文档，id 为 `reimu` | 没被 `game.json` 引用 → `content.unreferencedFile` |
| `invalid_content/characters/duplicate.json` | 又一份角色文档，id **也是** `reimu` | 同一类别内 id 重复 → `content.duplicateId` |
| `invalid_content/backgrounds/bg_forest.json` | 合法的背景文档 | 没有任何关卡引用它 → `content.unreferencedFile` |
| `invalid_content/danmaku/dup_emitter.json` | 一个弹幕模式里两个发射器都用 `same-id` | 单个文档内部的发射器 id 重复 → `schema.duplicateId` |
| `invalid_content/stages/stage1.json` | 关卡引用 `missing_bg`、`missing_dialogue`、`missing_pattern` | 三条缺失引用，加上 `game.json` 的一条，凑满 ≥ 4 条 `content.missingReference` |

注意 `invalid_content/danmaku/dup_emitter.json` 是 60 行、`invalid_content/stages/stage1.json` 是 38 行——它们本身结构完整，只是引用名字写错，这样测试才能区分「schema 错」和「跨文件引用错」。

#### `warnings_content/` — 合法但值得提醒

这棵树只用来测「警告」这个中间级别。5 个文件：`warnings_content/game.json`（id `warn_fixture`，引用角色 `player` 与关卡 `stage1`）、`warnings_content/characters/player.json`（被引用的合法角色）、`warnings_content/stages/stage1.json`（背景 `bg_main`，1200 长度，只有一个 tick 1100 的 `clear` 事件）、`warnings_content/backgrounds/bg_main.json`（被关卡引用的背景）、`warnings_content/backgrounds/bg_unused.json`（**没有任何文档引用**它）。于是校验结果是：宽松模式有效、至少有 1 条 `content.unreferencedFile` 警告；加上 `strictWarnings = true` 后 `valid()` 变假、`errorCount()` 仍为 0。这组夹具专门验证「警告不阻断构建、严格模式才阻断」的语义。

#### `shaders/` — 一个能编、一个必定编不过

两个 GLSL 顶点着色器文件，分别验证 `test_shader.cpp` 的成功与失败路径：

| 文件 | 内容 | 用途 |
|---|---|---|
| `shaders/triangle.vert` | 10 行合法 GLSL 450 顶点着色器：两个输入属性（位置、颜色）、一个输出颜色，把输入位置转成裁剪空间坐标 | 真实编译成 SPIR-V，检查魔数、4 字节对齐、嵌入头文件的字节数组 |
| `shaders/broken.vert` | 故意写坏的 GLSL：函数体里放一句语法错误的文字 | 触发编译器返回非 0 退出码，测试断言 `ErrorKind::Process` 且不留下 `.spv` |

`triangle.vert` 全文（这 10 行是着色器编译器测试唯一依赖的输入）：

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

**它和谁协作**：夹具本身没有代码，但它们是 6.12 六个测试文件的输入合同：夹具里某个字段改名，对应测试立刻失败。夹具的路径配置在 `tests/CMakeLists.txt`（`VSTG_TEST_FIXTURES_DIR`），读取入口在 `tests/test_util.hpp`（`fixturePath()`），校验对象是 `src/content_validator.cpp`。

**初学者提示**：写测试时先写夹具、再写断言，是很好的习惯——夹具把「一个合法的世界长什么样」写清楚了，测试只需要描述「哪里被破坏、应该报什么」。另外留意五个目录中 `invalid/` 与 `invalid_content/` 的区别：前者测单文件 schema，后者测整棵树的关系。

**小结 / Recap**：

- `tests/fixtures/` 共 26 个文件、分五类：valid_content（成功样例）、invalid（单文档单错误）、invalid_content（跨文件错误）、warnings_content（警告样例）、shaders（编译成功/失败）。
- 每个 invalid 单文件夹具对应一个稳定的诊断码，测试断言诊断码而非消息文本。
- 跨文件问题（缺失引用、重复 id、孤立文件）只能在内容根级别发现，这就是 `invalid_content/` 存在的理由。
- 夹具是只读输入；测试的写操作全部落在 `TempDir` 临时目录。
- `triangle.vert` 与 `broken.vert` 一正一反，覆盖了着色器编译器的成功路径与失败路径。

### 6.14 构建系统与 CMake 包配置

本章导读：这一节回答「代码怎么变成库、库怎么给别人用」。工具链的构建系统只有 4 个文件、加起来 334 行：顶层 `CMakeLists.txt`（241 行）负责版本、目标、安装与导出，`tests/CMakeLists.txt`（65 行）把每个测试源文件变成独立可执行文件并注册到 CTest，`cmake/version.hpp.in`（23 行）是「版本号只写一处」的模板，`cmake/vstg_toolchainsConfig.cmake.in`（5 行）是安装后 `find_package()` 能找到本库的钥匙。读懂这 334 行，你就掌握了本项目对外发布的全过程。

| 文件 | 行数 | 角色 |
|---|---|---|
| `CMakeLists.txt` | 241 | 顶层构建脚本：版本、选项、库目标、CLI 目标、测试开关、安装/导出 |
| `tests/CMakeLists.txt` | 65 | 测试构建：测试支撑库、`vstg_add_toolchains_test()` 函数、8 个测试与 2 个 CLI 冒烟测试 |
| `cmake/version.hpp.in` | 23 | 版本头文件模板，由 `configure_file()` 生成 `version.hpp` |
| `cmake/vstg_toolchainsConfig.cmake.in` | 5 | 安装后的 CMake 包配置模板，加载 `vstg::toolchains` 目标 |

#### `CMakeLists.txt` — 从版本号到安装包（241 行）

**它解决什么问题**：一个 C++ 库要同时扮演三个角色：可独立构建的项目（开发者 `cmake -S . -B build`）、可由 `add_subdirectory()` 嵌入的子项目（Designer 就是这么用它的）、可安装后由 `find_package()` 消费的 CMake 包。这三种角色对目标、选项、安装规则的要求不同，全部由这一个文件协调。

**关键内容**：按文件里的注释分段读：

1. **版本（第 1 段）**：整份仓库只在 `set(VSTG_TOOLCHAINS_VERSION_STRING "Release 26.12.100")` 写一次版本。接着用正则 `"[0-9]+\\.[0-9]+(\\.[0-9]+)?"` 抽出数字部分 `26.12.100`，抽不到就 `message(FATAL_ERROR ...)`。数字版本喂给 `project(vstg_toolchains VERSION ... DESCRIPTION ... LANGUAGES CXX)`，于是 `PROJECT_VERSION_MAJOR/MINOR/PATCH` 自动可用；完整字符串留给生成的 `version.hpp`（`vstg version` 打印的就是它）。
2. **版本变量**：把 `PROJECT_VERSION` 系列赋给 `VSTG_TOOLCHAINS_VERSION*`，它们正是 `configure_file()` 要替换的占位符。若是被 `add_subdirectory()` 嵌入，还会用 `set(VSTG_TOOLCHAIN_VERSION "${VSTG_TOOLCHAINS_VERSION_STRING}" PARENT_SCOPE)`（注意这里是单数 `TOOLCHAIN`）向父作用域报告版本，Designer 的「关于」对话框显示它。
3. **语言设置**：`CMAKE_CXX_STANDARD 17`、`CMAKE_CXX_STANDARD_REQUIRED ON`、`CMAKE_CXX_EXTENSIONS OFF`（不允许编译器扩展，保证可移植）；`CMAKE_POSITION_INDEPENDENT_CODE ON`（便于做进共享库）；未设置时给 Debug 产物加 `d` 后缀（`CMAKE_DEBUG_POSTFIX`）。
4. **选项**：4 个 `option()` 加一组「子项目默认值」处理（详见下表）。
5. **生成版本头**：`configure_file(cmake/version.hpp.in -> ${PROJECT_BINARY_DIR}/generated/vstg/toolchains/version.hpp @ONLY)`。
6. **警告策略**：函数 `vstg_toolchains_enable_warnings(target)`：MSVC 下 `/W4`、其它编译器 `-Wall -Wextra -Wpedantic`；选项 `VSTG_TOOLCHAINS_WARNINGS_AS_ERRORS` 为真时分别加 `/WX` 或 `-Werror`。所有第一方目标都调用它，编译选项不用逐目标抄一遍。
7. **库目标** `vstg_toolchains`：17 个 `.cpp` 源文件列表；别名 `vstg::toolchains`；`cxx_std_17` 作为 `PUBLIC` 编译特性；include 目录分三类（`BUILD_INTERFACE` 的 `include/` 与生成头目录、`INSTALL_INTERFACE` 的安装 include）；`third_party/` 与 `src/` 是 `PRIVATE` 目录（使用者看不到 nlohmann/json）；定义 `VSTG_TOOLCHAINS_BUILDING_LIBRARY`；Windows 上补 `NOMINMAX`、`WIN32_LEAN_AND_MEAN`、`_CRT_SECURE_NO_WARNINGS`；`BUILD_SHARED_LIBS` 为真时 `PUBLIC` 定义 `VSTG_TOOLCHAINS_SHARED`；最后设置 `OUTPUT_NAME`、`EXPORT_NAME "toolchains"`（决定了导出后叫 `vstg::toolchains`）、`VERSION` 与 `SOVERSION`（Linux/macOS 的共享库主版本号）。
8. **CLI 目标** `vstg`：只有 `src/main.cpp` 一个源文件，`PRIVATE` 链接 `vstg::toolchains`。
9. **测试开关**：`VSTG_TOOLCHAINS_BUILD_TESTS` 为真时 `enable_testing()` + `add_subdirectory(tests)`。
10. **安装/导出**：安装库目标（`EXPORT vstg_toolchainsTargets`）、可选安装 CLI、安装 `include/` 下所有 `*.hpp` 与生成的 `version.hpp`、把 `LICENSE` 与 `README.md` 装到文档目录；`install(EXPORT ... NAMESPACE vstg::)` 写出 `vstg_toolchainsTargets.cmake`；`configure_package_config_file()` 生成 `vstg_toolchainsConfig.cmake`；`write_basic_package_version_file(... COMPATIBILITY SameMajorVersion)` 生成版本兼容文件；最后 `export(EXPORT ...)` 再写一份到构建目录，让「未安装的构建树」也能被 `find_package` 找到。
11. **汇总信息**：顶层构建时打印版本与四个开关的当前值。

版本与选项部分的核心写法：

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

安装与导出的关键四行：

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

**四个选项的实际含义**（与 README 的表格一致）：

| 选项 | 默认值 | 作用 |
|---|---|---|
| `VSTG_TOOLCHAINS_BUILD_CLI` | 顶层 `ON` | 是否构建 `vstg` 命令行程序 |
| `VSTG_TOOLCHAINS_BUILD_TESTS` | 顶层 `ON` | 是否构建并注册测试套件 |
| `VSTG_TOOLCHAINS_INSTALL` | `ON` | 是否生成安装规则与 CMake 包文件 |
| `VSTG_TOOLCHAINS_WARNINGS_AS_ERRORS` | `OFF` | 是否把警告当错误（`-Werror` / `/WX`） |

被 `add_subdirectory()` 嵌入时，文件会强制把 CLI 与测试关掉（Designer 的做法是显式 `set(... FORCE)` 覆盖）：`VSTG_TOOLCHAINS_BUILD_TESTS OFF`，而 CLI 由另一个子项目选项 `VSTG_TOOLCHAINS_SUBPROJECT_CLI` 控制、默认也为 `OFF`。这样 Designer 构建时只得到库，不会因为工具链的测试或 CLI 拖慢主构建。

**构建产物与目标一览**：

| CMake 目标 | 类型 | 说明 |
|---|---|---|
| `vstg_toolchains` | 静态库（或 `BUILD_SHARED_LIBS=ON` 时动态库） | 工具链全部实现 |
| `vstg::toolchains` | 别名目标 | 供链接的稳定名字，导出后仍是这个名字 |
| `vstg` | 可执行文件 | 命令行程序，`VSTG_TOOLCHAINS_BUILD_CLI` 控制 |
| `vstg_test_support` | 静态库 | 测试框架（`test_harness.cpp`），见 `tests/CMakeLists.txt` |
| `vstg_test_<name>` | 8 个可执行文件 | 每个测试源文件一个 |
| `vstg_toolchainsTargets` | 导出集合 | 安装后被 `find_package` 加载 |

**它和谁协作**：`configure_file()` 消费 `cmake/version.hpp.in`；`add_subdirectory(tests)` 引入 `tests/CMakeLists.txt`；`configure_package_config_file()` 消费 `cmake/vstg_toolchainsConfig.cmake.in`；安装规则安装 `LICENSE` 与 `README.md`。它被仓库根的 `CMakeLists.txt` 以 `add_subdirectory(toolchain EXCLUDE_FROM_ALL)` 嵌入 Designer 构建。

**初学者提示**：读 CMake 文件的最大障碍是「变量在哪个作用域」。请特别留意三个细节：`PROJECT_IS_TOP_LEVEL` 区分「独立构建」和「被嵌入」；`PARENT_SCOPE` 是子目录向父目录传变量的唯一方式；`INSTALL_INTERFACE` 与 `BUILD_INTERFACE` 是同一目标在「构建时」和「安装后」两套不同的 include 路径。

#### `cmake/version.hpp.in` — 版本号的唯一来源（23 行）

**它解决什么问题**：C++ 代码想读版本号，但版本号写在 `CMakeLists.txt` 里，编译期无法直接拿到。CMake 的标准办法是「模板 + 配置」：写一个带 `@占位符@` 的头文件模板，`configure_file()` 时用 CMake 变量替换，生成到头文件搜索路径里。这样改版本只需改 `CMakeLists.txt` 一行，程序里、包配置里、`cmake --install` 后的目录里全部同步。

**关键内容**：文件同时以两种方式暴露版本——宏（给预处理）和 `inline constexpr` 常量（给正常 C++ 代码）：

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

宏里的 `@VSTG_TOOLCHAINS_VERSION@` 来自 `PROJECT_VERSION`（即 `26.12.100`），字符串则保留 `Release 26.12.100` 原文；`versionString` 就是 `src/main.cpp` 里 `vstg version` 打印的内容。头文件带 `#ifndef` 守卫并注明「Generated by CMake, do not edit」。

**它和谁协作**：由顶层 `CMakeLists.txt` 的 `configure_file()` 生成，安装时随其它头文件一起装到 `<prefix>/include/vstg/toolchains/version.hpp`；`src/main.cpp` 使用 `versionString`，「关于」类输出使用版本数字。

**初学者提示**：`@ONLY` 参数表示「只替换 `@VAR@`，不替换 `${VAR}`」，避免模板里恰好出现的 `${...}` 被误替换。另外注意这里用的是 `inline constexpr`（C++17 的 inline 变量），它让「头文件里定义全局常量」不再违反单一定义规则（ODR）。

#### `cmake/vstg_toolchainsConfig.cmake.in` — 安装包的 5 行钥匙（5 行）

**它解决什么问题**：安装后的库要能被别的项目用 `find_package(vstg_toolchains CONFIG REQUIRED)` 找到。CMake 的「配置模式（CONFIG mode）」规定：包目录里必须有一个 `<包名>Config.cmake` 文件，它负责加载目标定义。这个模板就是那个文件的原材料。

**关键内容**：整个文件只有 5 行，每一行都有明确职责：

```cmake
@PACKAGE_INIT@

include("${CMAKE_CURRENT_LIST_DIR}/vstg_toolchainsTargets.cmake")

check_required_components(vstg_toolchains)
```

- `@PACKAGE_INIT@` — 由 `configure_package_config_file()` 替换成一段标准样板，负责计算安装前缀、设置 `PACKAGE_PREFIX_DIR`，并定义 `set_and_check()` 等辅助宏。
- `include("${CMAKE_CURRENT_LIST_DIR}/vstg_toolchainsTargets.cmake")` — 加载 `install(EXPORT ...)` 生成的目标文件；`CMAKE_CURRENT_LIST_DIR` 让文件不管被安装到哪个前缀都能找到同目录的 targets 文件。
- `check_required_components(vstg_toolchains)` — 检查调用 `find_package(vstg_toolchains COMPONENTS ...)` 时传入的组件是否都存在；本包没有组件，所以这一行主要是标准收尾。

**它和谁协作**：由顶层 `CMakeLists.txt` 的 `configure_package_config_file()` 处理后安装到 `<prefix>/lib/cmake/vstg_toolchains/`，同目录还有 `vstg_toolchainsTargets.cmake`（导出目标）和 `vstg_toolchainsConfigVersion.cmake`（版本兼容检查，`SameMajorVersion`：主版本相同即可接受）。使用者只需两步：

```cmake
find_package(vstg_toolchains CONFIG REQUIRED)
target_link_libraries(my_tool PRIVATE vstg::toolchains)
```

**初学者提示**：`find_package` 有两种模式——模块模式（找 `FindXXX.cmake`）与配置模式（找 `XXXConfig.cmake`）。本项目只支持配置模式，所以调用时应写明 `CONFIG`。`vstg::` 前缀来自导出时的 `NAMESPACE vstg::` 加目标的 `EXPORT_NAME "toolchains"`，这也是为什么链接名不是 `vstg_toolchains`。

#### `tests/CMakeLists.txt` — 把每个测试变成 CTest 用例（65 行）

**它解决什么问题**：测试源文件本身没有 `main()`（`main()` 在 `test_harness.cpp` 里），每个测试还需要知道自己夹具目录的绝对路径。这个文件把两件事自动化：先建一个共享的测试支撑库，再用函数批量创建测试可执行文件并注册给 CTest。

**关键内容**：

- `add_library(vstg_test_support STATIC test_harness.cpp)` — 测试框架编成静态库，`PUBLIC` 链接 `vstg::toolchains`、`PUBLIC` 包含 `tests/` 目录（这样测试能 `#include "test_harness.hpp"` 与 `"test_util.hpp"`），并单独启用 `-Wall -Wextra -Wpedantic`（或 MSVC `/W4`）。它不随库安装，只是构建内部的支撑目标。
- `file(TO_CMAKE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/fixtures" VSTG_TEST_FIXTURES_DIR)` — 把夹具路径转换成 CMake 规范形式（Windows 上把反斜杠转正斜杠）。
- `function(vstg_add_toolchains_test name)` — 一次做五件事：`add_executable(vstg_test_${name} test_${name}.cpp)`；链接 `vstg_test_support`；启用 C++17 与告警；用 `target_compile_definitions(... "VSTG_TEST_FIXTURES_DIR=\"${VSTG_TEST_FIXTURES_DIR}\"")` 把夹具路径传进源码；`add_test(NAME vstg_test_${name} COMMAND vstg_test_${name})` 并设置 `TIMEOUT 180`（秒）。
- 8 次调用注册 8 个测试：`crc32`、`util`、`pack`、`replay`、`validator`、`scaffold`、`shader`、`project_generator`，对应测试源文件 `test_<name>.cpp`、生成目标 `vstg_test_<name>`、CTest 名称 `vstg_test_<name>`。
- 引擎目录探测：`set(VSTG_TEST_ENGINE_DIR "" CACHE PATH ...)` 允许手工指定；若为空且 `../../engine/CMakeLists.txt` 存在（即 Designer 仓库里的引擎子模块），自动取绝对路径；随后给 `vstg_test_project_generator` 定义 `VSTG_TEST_ENGINE_DIR="..."`，让 `designerApiVendorsEngine` 等用例有引擎可复制。
- CLI 冒烟测试：如果存在 `vstg` 目标，注册 `vstg_cli_version`（执行 `vstg version`）与 `vstg_cli_help_init`（执行 `vstg help init`），超时 60 秒。这两个是最便宜的整体健康检查：可执行文件能启动、帮助系统没坏。

函数的关键几行：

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

**工作流程**：顶层 `enable_testing()` + `add_subdirectory(tests)` 之后，每个测试是一个独立进程；运行 `ctest --test-dir build --output-on-failure` 时，CTest 按名称逐个执行、收集退出码（测试框架返回 0/1）、超过 180 秒判失败、失败时打印该测试的完整输出。`ctest -R pack` 可以只跑名字里含 `pack` 的测试。

**它和谁协作**：依赖顶层 `CMakeLists.txt` 的测试开关与 `vstg` 目标；被 `test_util.hpp` 里的 `VSTG_TEST_FIXTURES_DIR` 使用；与 `test_project_generator.cpp` 的 `VSTG_TEST_ENGINE_DIR` 编译宏配合。它一共定义 8 个 `vstg_test_*` 目标（承载 56 个用例）加 2 个 CLI 冒烟测试，共 10 个 CTest 条目。

**初学者提示**：`add_test` 注册的只是「名字 + 命令行」，不做任何依赖分析；测试之间相互独立是这里的刻意设计（每个测试自己造数据），因此可以并行、可以单独跑。另外注意 `TIMEOUT 180` 是为 `project_generator` 里可选的 CMake 构建留的余量。

**小结 / Recap**：

- 版本号只在 `CMakeLists.txt` 里写一次（当前为 `Release 26.12.100`），数字部分决定 `project(VERSION)` 与 SOVERSION，完整字符串经 `cmake/version.hpp.in` 生成到头文件，`vstg version` 打印它。
- 顶层 `CMakeLists.txt` 用一个 `option()` 控制 CLI、测试、安装、警告即错误；目标有库 `vstg_toolchains`（别名 `vstg::toolchains`）、CLI `vstg`、测试支撑库与 8 个测试。
- C++17、无编译器扩展、默认静态库、可选共享库；警告策略集中在 `vstg_toolchains_enable_warnings()` 函数里。
- 安装会生成三件套 `vstg_toolchainsConfig.cmake` / `ConfigVersion.cmake` / `Targets.cmake`，使用者 `find_package(vstg_toolchains CONFIG REQUIRED)` 后链接 `vstg::toolchains`；5 行的 `Config.cmake.in` 就是入口。
- `tests/CMakeLists.txt` 用 `vstg_add_toolchains_test()` 批量创建测试目标、传入夹具路径、用 CTest 注册并设 180 秒超时，另外还有 2 个 CLI 冒烟测试。

### 6.15 第三方库与仓库辅助文件

本章导读：工具链的口号是「除 C++17 标准库外零依赖」，但零依赖不等于不用任何第三方代码——它把唯一需要的一个库**以源码形式内置**（vendored）。这一节说明内置的 `nlohmann/json` 是什么、为什么这样引入、许可证如何，并顺带认识几个不属于代码但影响构建与发布的仓库文件。

这一节涉及的文件：

| 文件 | 规模 | 角色 |
|---|---|---|
| `third_party/README.md` | 27 行 | 第三方依赖的来源、版本、许可证与升级步骤说明 |
| `third_party/nlohmann/json.hpp` | 单头文件约 1 MB | 内置的 JSON 解析/生成库（3.11.3） |
| `third_party/nlohmann/LICENSE.MIT` | 约 1 KB | nlohmann/json 自己的 MIT 许可证文本 |
| `.gitignore` | 40 行 | 工具链仓库的忽略规则（构建产物、二进制归档、编辑器文件） |
| `LICENSE` | 21 行 | 本仓库的 MIT 许可证 |
| `README.md` | 940 行 | 仓库说明文档：构建、CLI、格式规范、诊断码、测试与发布流程 |

#### `third_party/nlohmann/json.hpp` 与 `third_party/README.md` — 内置的 JSON 库

**它解决什么问题**：工具链处理的所有内容都是 JSON（`game.json`、`project.vstg.json`、回放/打包报告），需要解析、遍历、按稳定顺序生成 JSON 文本。C++ 标准库没有 JSON 支持；如果要求用户先装一个 JSON 库，就违背了「克隆下来就能构建、能离线构建」的目标。于是项目把 nlohmann/json 的**单头文件版本**放进仓库，随源码一起分发。

**关键内容**：

- `third_party/nlohmann/json.hpp` — 著名的 C++ JSON 库 nlohmann/json，当前内置版本 **3.11.3**。它是「单头文件（single-header）」库：整个库只有一个 `.hpp`，没有别的源文件、没有传递依赖，所以内置成本极低。文件头部的注释和 `NLOHMANN_JSON_VERSION_MAJOR/MINOR/PATCH` 宏标明了版本号。库提供 `nlohmann::json` 与 `nlohmann::ordered_json`（后者按插入顺序保留键顺序），支持解析、序列化、类 STL 的访问方式。
- `third_party/nlohmann/LICENSE.MIT` — 该库自己的 MIT 许可证原文。**MIT 是非常宽松的许可证**：允许使用、修改、再分发，甚至用于闭源商业项目，唯一要求是保留版权与许可声明。所以随源码内置、随本项目一起分发是合规的。
- `third_party/README.md` — 一页说明：只依赖 nlohmann/json 一个第三方库；版本 3.11.3；许可证 MIT；**为什么内置**（工具必须离线构建、不依赖系统包，单头文件无传递依赖）；以及「如何升级」的四步流程——下载新版本的 `json.hpp`、替换 `LICENSE.MIT`、更新本文件里的版本号、重新构建并跑完整测试套件、再用 `vstg validate` 验证夹具。

**它怎么被使用**：顶层 `CMakeLists.txt` 把 `third_party/` 作为**私有 include 目录**：

```cmake
target_include_directories(vstg_toolchains
        ...
        PRIVATE
        "${CMAKE_CURRENT_SOURCE_DIR}/third_party"
        "${CMAKE_CURRENT_SOURCE_DIR}/src")
```

`PRIVATE` 是关键：它意味着编译库时代码能 `#include <nlohmann/json.hpp>`，但**这个头文件不会出现在安装后的公共头文件里**，链接 `vstg::toolchains` 的使用者既不需要它、也看不到它。实际使用它的第一方代码是：`src/content_validator.cpp`（解析内容 JSON）、`src/project_scaffold.cpp` 与 `src/detail/project_generator_content.cpp`（生成 JSON 内容）、`src/main.cpp`（`--json` 输出模式与报告打印）。用 `ordered_json` 而不是普通 `json`，是为了让生成文件的键顺序稳定——6.12 的确定性测试（两次生成逐字节相同）依赖这一点。

**为什么内置而不是用包管理器**：`third_party/README.md` 给出的理由是「离线（offline）构建」与「不要求系统包」。对一个要嵌进 Designer、又被用户直接克隆构建的工具链来说，少一个外部依赖就少一类「我这里编不过」的问题；代价是仓库里多了一个约 1 MB 的头文件。

**初学者提示**：单头文件库（header-only）是 C++ 生态常见形态：没有二进制、没有链接步骤，`#include` 进来即可。读它的调用代码时，重点看 `nlohmann::ordered_json` 的用法而非库内部实现——第三方库的内部不需要逐行读懂。

#### 仓库辅助文件 — `.gitignore`、`LICENSE` 与 `README.md`

这些文件不是代码，但决定了「什么该提交、代码以什么许可证发布、使用者怎么上手」。

- **`.gitignore`（40 行）** — 按类别分组：构建目录（`build/`、`build-*/`、`cmake-build-*/`、`out/`、`bin/`、`lib/`、`install/`）；CMake/IDE 生成物（`CMakeCache.txt`、`CMakeFiles/`、`CTestTestfile.cmake`、`Testing/`、`compile_commands.json`、`.cache/`、`.clangd/`、`.idea/`、`.vscode/`）；**二进制产物**（`*.vstgpack`、`*.vstgreplay`、`*.vstgreplay.json`、`*.spv`、`*.spv.hpp`、生成的着色器嵌入头 `*_spv.hpp`、`triangle_vert.hpp`）；着色器编译缓存（`vstg-shader-*/`、`vstg-process-*.log`、`*.tmp`）以及操作系统垃圾文件（`.DS_Store`、`Thumbs.db`）。这条规则的意图很明确：**源码与文档提交，构建产物和二进制归档一律不进仓库**——由此可推断测试为什么必须写临时目录（6.12、6.13 反复强调）。
- **`LICENSE`（21 行）** — 本仓库采用 MIT 许可证。请注意当前文件仍是 MIT 模板：版权行写的是 `Copyright (c) [year] [fullname]`，年份与作者还是占位符。这不影响 MIT 条款本身，但如果要正式发布，应把占位符替换成真实的年份与版权人。顶层 `CMakeLists.txt` 的安装规则会把 `LICENSE` 与 `README.md` 一起装到文档目录（`CMAKE_INSTALL_DOCDIR`），所以它会随安装包分发。
- **`README.md`（940 行）** — 仓库唯一的完整文档：项目简介、特性、环境要求、构建与测试命令、构建选项表、跨平台说明、安装与 `find_package` 用法、库用法示例、项目生成器与布局预设、CLI 十个命令的参考、退出码、内容 schema、`.vstgpack`/`.vstgreplay` 格式实现说明、校验规则与**诊断码总表**、测试覆盖表、仓库布局、维护与发布指南。它是写本文档时最主要的事实来源之一；源码里的注释与它保持一致。

另外说明一个与构建环境有关的事实：工具链目录在 Designer 仓库里是一个 **git submodule（子模块）**。`toolchain/.git` 不是目录，而是一个 34 字节的文本文件，内容是 `gitdir: ../.git/modules/toolchain`，指向父仓库 `.git/modules/` 下的真实 git 目录；父仓库的 `.gitmodules` 记录了子模块路径与上游地址，并声明分支为 `main`。这解释了为什么 Designer 的顶层构建可以用 `add_subdirectory(toolchain)` 把工具链当作普通子目录嵌入，而工具链自身又保留独立仓库的身份。

**它和谁协作**：`.gitignore` 与 6.12 的临时目录策略互相印证；`LICENSE` 被顶层 `CMakeLists.txt` 的安装规则引用；`README.md` 与 `third_party/README.md` 一起构成文档链（前者面向使用者，后者面向维护者）。`nlohmann/json` 被校验器、脚手架、生成器与 CLI 使用，但不出现在任何公共头文件里。

**初学者提示**：看一个开源项目时，先看 `.gitignore` 能判断「哪些是生成物」，先看 `LICENSE` 能判断「能不能用、怎么用」，先看 `third_party/README.md` 能判断「依赖怎么来的、怎么升级」。这三份文件加起来不到 10 分钟阅读量，却能省掉很多后端麻烦。

**小结 / Recap**：

- 工具链唯一的第三方依赖是内置的 nlohmann/json 3.11.3：单头文件、MIT 许可证、无传递依赖，随源码分发以支持离线构建。
- 它只被第一方实现使用（校验、生成、CLI JSON 输出），CMake 里是 `PRIVATE` include 目录，不进入安装的公共头文件。
- `third_party/README.md` 记录了版本、来源、许可证和升级步骤；升级要考虑键顺序（`ordered_json`）对确定性输出的影响。
- `.gitignore` 规定构建产物、二进制归档、编译出的 SPIR-V 与生成头文件不入库；`LICENSE` 是 MIT（版权占位符尚未填写）；`README.md` 是仓库的权威文档。
- `toolchain/.git` 是 submodule 的 gitlink 文件，工具链既是独立仓库、又是 Designer 的子模块，这正是它能被 `add_subdirectory()` 嵌入的原因。

### 6.16 第六章小结

本章导读：第六章从「代码详解」的角度把工具链拆完了一遍。这一节不再介绍新文件，而是把 6.1 到 6.15 的知识串成一张地图，给出重点回顾与后续阅读建议，作为进入第七章（端到端流程串讲）之前的检查点。

**本章知识地图**：

| 小节 | 主题 | 核心收获 |
|---|---|---|
| 6.1 | `include/vstg/toolchains` 13 个公共头文件 | 库的对外合同：错误、诊断、工具、格式、校验、生成器；`VSTG_TOOLCHAINS_API` 导出宏 |
| 6.2 | `src/main.cpp` | CLI 骨架：帮助文本、手写选项解析、命令分发表、`--json` 输出、退出码映射 |
| 6.3 | `src/content_validator.cpp` | 校验架构与诊断码：schema 检查 + 跨文件检查，v2 文档与布局规则 |
| 6.4 | `src/diagnostics.cpp`、`src/error.cpp` | 诊断模型（Info/Warning/Error）与错误分类（ErrorKind → 退出码） |
| 6.5 | `crc32/file_util/path_util/string_util/bytes/process` | 通用工具：校验和、原子读写、路径安全、UTF-8/slug、子进程 |
| 6.6 | `src/pack_file.cpp` | `.vstgpack` v1：头/索引/负载、确定性排序、校验与解包 |
| 6.7 | `src/replay_file.cpp` | `.vstgreplay` v1：160 字节头 + 8 字节输入记录、统计与语义校验 |
| 6.8 | `src/shader_compiler.cpp` | 发现并调用 glslc/glslangValidator、SPIR-V 嵌入头文件 |
| 6.9 | `src/project_generator.cpp` | 生成器总指挥：spec 校验、两个入口、vendoring、布局预设 |
| 6.10 | `src/detail/project_generator_*` | 四类构建器：内容 JSON、生成的 C++ 源码、CMake/脚本、程序化贴图与音频 |
| 6.11 | `src/project_scaffold.cpp` | 旧版最小脚手架：8 个文件的 v1 内容树 |
| 6.12 | `tests/*.cpp`、`tests/*.hpp` | 迷你测试框架、56 个用例、按子系统组织的 8 个测试可执行文件 |
| 6.13 | `tests/fixtures/**` | 五类夹具：成功、单文件错误、跨文件错误、警告、着色器 |
| 6.14 | `CMakeLists.txt`、`tests/CMakeLists.txt`、`cmake/*.in` | 构建、安装、导出与 CMake 包配置 |
| 6.15 | `third_party/`、`.gitignore`、`LICENSE`、`README.md` | 唯一的第三方依赖 nlohmann/json 与仓库辅助文件 |

**值得记住的八件事**：

1. **错误分两类**：内容问题返回 `DiagnosticReport`/`ValidationReport`（一次跑完、逐条报告），操作失败抛 `Error`（携带 `ErrorKind`，CLI 映射成退出码）。测试也按这两类分别断言。
2. **二进制格式都验证两遍**：打包与回放都先校验结构（魔数、版本、大小、偏移），再校验内容（CRC、保留字段、枚举取值）；测试用「手工拼字节」制造坏结构，这是最有效的格式测试方法。
3. **确定性是一等要求**：打包条目排序、JSON 用 `ordered_json`、生成器两次输出逐字节一致，都是为了让归档可复现、构建可缓存。
4. **安全边界在路径上**：`isSafeRelativePath()`/`safeJoin()` 拒绝穿越、绝对路径、Windows 保留名与非法 UTF-8，解包时重新校验每条路径，防止恶意归档。
5. **生成项目是「一个能构建的世界」**：starter 模板产出 50 多个文件，内容严格校验后还能被打包；集成测试真正调用 CMake 构建并跑 `--smoke 900`，默认跳过以保护普通开发环境。
6. **测试不依赖外部工具**：着色器测试没有编译器就打印原因并跳过；项目生成器测试没有引擎目录就跳过 vendoring 与集成构建；保证任何机器上 `ctest` 都能跑完。
7. **版本号一处维护**：`CMakeLists.txt` 的 `VSTG_TOOLCHAINS_VERSION_STRING` → `project(VERSION)` → `version.hpp` → `vstg version`，安装包版本也同源。
8. **库的边界很清楚**：公共头文件只依赖 C++17 标准库；nlohmann/json 是 `PRIVATE` 依赖；导出目标是 `vstg::toolchains`，安装后 `find_package(vstg_toolchains CONFIG REQUIRED)` 即可使用。

**接下来怎么读**：如果你按顺序读，第六章已经结束——第七章会从「Designer 里点新建项目」「命令行 `vstg init`」「校验 → 构建 → 打包」「回放检查」「着色器嵌入」「生成项目自己如何构建」六条线索，把本章分散的模块串成完整流程。如果准备自己动手改代码，建议先做 8.3 的练习：给校验器加一条新规则（需要同时改 `content_validator.cpp`、补一个 `invalid/` 夹具、在 `test_validator.cpp` 加断言），这条路径会把本章的校验器、夹具、测试框架三个知识点连起来。

**小结 / Recap**：

- 第六章共 16 节，覆盖工具链的 13 个公共头文件、全部 `src/` 实现、测试与夹具、构建系统和第三方依赖。
- 读完后应该能回答：内容校验的诊断码从哪来、`.vstgpack`/`.vstgreplay` 的布局是什么、项目生成器产出什么、测试怎么跑、库怎么装给别人用。
- 最值得复用的工程模式：诊断报告与异常分离、确定性输出、路径安全、可跳过的环境依赖测试、版本号单一来源。
- 下一章进入端到端流程；再往后是学习路线（第八章）、FAQ（第九章）与术语表（第十章）。


## 7. 端到端流程串讲

本章导读：第 6 章按文件讲代码，这一章按“用户要做的一件事”把文件串起来。七个流程覆盖了工具链的全部能力：Designer 新建项目、命令行生成项目、校验→构建→打包、回放、着色器、生成项目的自构建，以及在 CI 里把整套命令串起来。读完这一章，你应该能准确说出每个流程里“谁调谁、产物是什么、失败会怎样”。

### 7.1 流程一：Designer 里“文件 → 新建项目”

这是绝大多数创作者第一次接触工具链的地方，也是“库被内嵌”的最直接体现。新建项目与校验这两步不启动任何子进程，全部发生在 Designer 进程内；构建是另一回事（见第 7 步）。

1. **收集输入。** 用户在“新建项目”对话框里填写项目名、父目录、模板（starter / empty）、逻辑分辨率、是否把引擎复制进项目等。对话框返回后，`designer/app/DesignerApplication.cpp` 的 `newProject()` 读出这些值、填进 `ProjectCreationOptions`，再交给项目的 `Project::create()`。
2. **转成工具链的选项结构。** `designer/framework/project/Project.cpp` 里构造一个 `vstg::toolchains::ProjectGenerationOptions`：`directory`、`name`、`templateName`、`engineSourceDir`、`vendorEngine`、`locales`、`logicalWidth`、`logicalHeight`，`overwrite` 固定为 false（新建项目不覆盖已有目录）。
3. **调用非抛出入口。** `Project::create()` 调用 `vstg::toolchains::generateProject(options)`，拿到 `ProjectGenerationResult`。这个入口的约定是“永不抛异常”：文件系统错误或 spec 校验失败都会变成 `result.ok == false` 加 `result.error` 文本，界面据此弹提示。
4. **生成项目。** 生成器内部做的事和命令行完全一样：校验 spec、确定项目身份（UUID、game id、可执行名）、写清单与内容、写源码与构建文件、写素材、可选复制引擎，最后返回写出的文件列表。
5. **打开项目。** 成功之后 `Project::open(directory)` 读取 `<项目>/project.vstg.json`，用引擎的数据层把清单解析成 `vstg::data::ProjectManifest`。找不到清单文件时，界面会明确提示“这不是一个 VulkanSTG 项目”。
6. **之后的校验是另一个入口。** 用户点“校验”时，`ValidationService::validateProject()` 构造 `ContentValidationOptions`（`strictWarnings = false`、`checkTextureReferences = true`、`checkOrphanFiles = false`），在进程内跑一次 `ContentValidator`，再把工具链的 `Diagnostic`（严重级别、代码、文件、消息）转换成界面自己的问题列表。
7. **构建由 Designer 自己驱动。** 构建按钮走的是 `BuildRunner`，它用 Qt 的 `QProcess` 调系统 `cmake`，而不是调用 `vstg` CLI。工具链在这里的职责到“生成一个能构建的项目”为止。

```text
用户输入 ──> NewProjectDialog ──> Project::create()
                                      │ ProjectGenerationOptions
                                      ▼
                             generateProject()（库，进程内，不抛异常）
                                      │ 项目目录 + 文件列表
                                      ▼
                             Project::open() ──> 读 project.vstg.json
                                      │
           ┌──────────────────────────┴──────────────────────────┐
           ▼                                                     ▼
  ValidationService::validateProject()                    BuildRunner（cmake）
  ContentValidator → Diagnostic → UI 问题列表              QProcess 构建游戏
```

这个流程说明了一件事：**Designer 不是通过命令行调用工具链的**。它链接同一个库，因此在编辑器里看到的校验规则、错误代码、生成结果，和命令行执行的是同一套代码。

### 7.2 流程二：命令行 `vstg init` 从零生成项目

同一个生成器，从命令行走一遍是“看得见”的版本，适合理解生成结果的结构。

```sh
vstg init my_game --name "My Game" --engine ../VulkanSTG_Engine
```

1. `main()` 把 `init` 分派给 `commandInit()`；参数解析器要求恰好一个位置参数（目标目录）和必填的 `--name`，并解析 `--engine`、`--vendor` / `--no-vendor`、`--template`、`--layout` 等选项。
2. 如果没有 `--engine` 但环境变量里有 `VSTG_ENGINE_DIR`，就把它当作引擎路径；给了引擎路径又没有显式 `--no-vendor` 时，默认 vendoring。
3. 选项被填进 `ProjectGenerationOptions`，然后调用同一个 `generateProject()`，并对失败结果抛 `ErrorKind::Usage`（退出码 2）。
4. 成功后默认打印“创建了多少文件 + 文件清单 + 下一步命令”；加 `--json` 时输出机器可读摘要（`ok`、`directory`、`fileCount`、`files`）。
5. 生成完的项目目录大致是：

```text
my_game/
├── project.vstg.json          项目清单：Designer 的入口
├── Content/                   内容（schema v2 JSON + 贴图 + 音频）
│   ├── game.json              游戏清单（入口画面、剧情、关卡、配置的引用）
│   ├── config/default.json    按键、BGM 规则、分辨率、画面布局
│   ├── stages/ characters/ backgrounds/ danmaku/ dialogue/ …
│   └── textures/ audio/       二进制素材
├── Source/                    C++17 游戏源码（main.cpp、GameApp.*、GameInfo.hpp 等）
├── CMakeLists.txt             引擎查找 + 游戏可执行目标
├── CMakePresets.json          debug / release 预设
├── cmake/ProjectDefaults.cmake  记录生成时的引擎路径
├── scripts/build.sh|build.bat    自构建入口（失败会大声退出）
├── scripts/run.sh|run.bat        先构建再运行
├── README.md  .gitignore
└── vendor/VulkanSTG_Engine/  可选的引擎副本（vendorEngine = true 时存在）
```

6. 生成器的两个入口（`generateProject` 与 `ProjectGenerator::generate`）返回的信息略有不同：前者只回 `ok`/`error`/`createdFiles`，适合界面；后者回一个 `ProjectOutput`，包含 `projectId`、`gameId`、`executableName`、`contentRoot`、`sourceRoot`、`vendoredEnginePath` 和排序后的文件列表，适合 CLI 和测试。

命令行生成的下一步通常就是校验和构建：

```sh
vstg validate my_game --strict
cd my_game && ./scripts/build.sh && ./scripts/run.sh
```

### 7.3 流程三：校验 → 构建 → 打包

这是内容从“编辑中”走向“可发布”的主线。

**第一步：校验。** 有两个入口，结果同源：

- 编辑器内：`ValidationService` 在进程内调用 `ContentValidator`，用户点一下就能看到问题列表；
- 命令行：`vstg validate <项目目录|内容目录|单个 JSON>`，适合 CI 和批量检查。

校验做三类事：单文档的 schema 检查（字段、类型、范围、枚举、颜色/向量/矩形形状）、同目录内的一致性（重复 id、文件名与 id 不一致、事件顺序、缺失清关事件）、跨文件引用（`game.json` 引用的画面/剧情/关卡/配置/角色是否存在，关卡引用的背景/音频/对话/弹幕/符卡是否存在，画面引用的下一画面/动作目标是否存在，故事引用的场景/结局/画面是否存在，以及 `shapeId`/`motionId`/`fontId` 这类作者引用）。`--strict` 会把“可疑但可能有意”的警告也当作失败。

**第二步：构建。** 注意：工具链**不构建游戏**，它只生成项目。构建发生在生成项目的目录里：

```sh
cd my_game
./scripts/build.sh            # 内部调用 CMake/Ninja，产物在 Builds/debug/bin/
# 或手动：
cmake -S . -B Builds/debug -G Ninja -DCMAKE_BUILD_TYPE=Debug \
      -DVSTG_ENGINE_DIR=/path/to/VulkanSTG_Engine
cmake --build Builds/debug
```

构建过程里工具链已经不在场了；失败信息来自 CMake、编译器和引擎。这也意味着校验通过不等于构建通过——校验只保证内容符合 schema 和引用规则，C++ 代码的错误由编译器发现。

**第三步：打包。** 内容分发用 `.vstgpack`：

```sh
vstg pack my_game/Content -o build/content.vstgpack --exclude "*.md"
vstg verify build/content.vstgpack
vstg unpack build/content.vstgpack -o build/unpacked
```

`pack` 是确定性的（排序、对齐、清零填充、无时间戳），所以同一个内容目录在任何机器上打出来的包逐字节相同，可以放心用哈希做发布核对；`verify` 会对 magic、版本、索引边界、路径安全、重复路径和每条 CRC 全部检查；`unpack` 在写盘前再次校验路径，防止恶意归档写到目录外面。Designer 界面里目前只提供打包入口提示，实际打包由 `vstg` 命令行完成（见 `docs/OPERATION_MANUAL.md` 的说明）。

### 7.4 流程四：回放的检查、验证与创建

回放（replay）记录的是“玩家每一帧按了什么”，格式是 `.vstgreplay` v1：160 字节固定头 + 每帧 8 字节的输入记录。工具链不做游戏模拟，只做三件事：

- **`inspect`：解码并显示。** 打印版本、头部大小、flags、创建时间、PCG32 seed、tickRate、帧数、时长、难度、关卡序号、game/stage/character id、初始分、载荷 CRC 是否匹配，以及每个按键被按住的帧数统计。即使文件语义上有问题，只要结构上还能读头部，`inspect` 也会把内容显示出来再报告错误——这对“玩家发来一个坏回放”的排查很有用。
- **`verify`：纯校验。** 检查 magic、版本、headerSize、tickRate 合法性、`frameCount * 8 + 160` 是否等于文件大小、保留头字节是否全 0、每条记录的保留位是否全 0、flags 是否只用了已知位、id 是否 UTF-8/NUL 填充/长度合规、载荷 CRC 是否正确。有效返回 0，无效返回 1。
- **`create-fixture`：造一个确定性的合成回放。** 给定帧数、seed、tickRate、难度、场景（`idle` 无输入 / `mixed` 确定性按键 / `cleared` 额外置清关旗标）和内容 id，生成一个合法回放。测试和工具开发不需要提交二进制回放文件，用命令现场生成即可。

```sh
vstg replay inspect run.vstgreplay
vstg replay verify run.vstgreplay --json
vstg replay create-fixture -o build/demo.vstgreplay --frames 900 --scenario cleared
```

和引擎的关系：引擎的 `engine/src/replay/Replay.cpp` 也实现同一份 160 字节布局，负责实际录制和播放；工具链的 `ReplayFile` 负责检查、报告和造测试数据。两边必须保持一致，这也是维护指南强调“格式变更要先加测试、不能悄悄改 v1 布局”的原因。

### 7.5 流程五：着色器编译与嵌入

游戏要画东西就需要着色器。Vulkan 要的是 SPIR-V 字节码，而作者写的是 GLSL 文本，所以中间必须有一步“编译 + 嵌入”。工具链提供 `vstg shader` 完成这一步：

1. **找编译器。** 顺序是：环境变量 `VSTG_SHADER_COMPILER`（直接给可执行路径）→ `PATH` 上的 `glslc` → `PATH` 上的 `glslangValidator` → `$VULKAN_SDK/bin` 下的同名程序。找不到就抛 `ErrorKind::ExternalTool`，命令行退出码 4，并给出“装什么、放哪里”的提示。
2. **确定阶段。** 按扩展名判断：`.vert` 顶点、`.frag` 片元、`.comp` 计算；其它扩展名报用法错误。
3. **编译。** 用显式参数数组启动子进程（POSIX 的 `fork`/`execvp`，Windows 的 `CreateProcess`），捕获合并后的输出。编译器失败时抛 `ErrorKind::Process`，退出码 5，错误消息里带编译器自己的输出。
4. **体检。** 读回 SPIR-V，检查 magic 是否为 `0x07230203`、长度是否 ≥ 20 且为 4 的倍数，不满足就当作编译失败。
5. **输出。** 按需写 `.spv` 文件；按需生成 C++ 嵌入头（`inline constexpr unsigned char <名字>[]` 加 `<名字>Size`，放在 `vstg::embedded::shaders` 命名空间里），这样游戏可以把 SPIR-V 直接编进可执行文件，运行时不必读文件。

```sh
vstg shader shaders/triangle.vert \
    -o build/triangle.vert.spv \
    --embed-header build/triangle_vert.hpp --name triangle_vert
```

引擎仓库里也有一套自己的着色器嵌入流程（`engine/tools/embed_shaders.py`，把 SPIR-V 生成为已提交的 C++ 数组，使引擎构建不依赖 glslc）；`vstg shader` 是同一类需求的 C++ 通用实现，面向工具、CI 和自定义项目。

### 7.6 流程六：生成项目如何自己构建起来

这是“项目生成”能力的最终验收：把生成目录交给一台只装了编译器、CMake 和引擎源码的机器，它应该能自己构建并运行。

1. **进入项目目录，执行脚本。** `scripts/build.sh`（Windows 是 `build.bat`）先检查 `cmake` 是否存在；存在 Ninja 时用 `cmake --preset debug|release`，否则退回默认生成器并显式指定构建目录与 `CMAKE_BUILD_TYPE`。脚本最后检查可执行文件是否真的产出，没有就报错退出——它“失败要大声”，不隐藏问题。
2. **CMake 查找引擎。** 生成项目的 `CMakeLists.txt` 按四步查找引擎源码树：`-DVSTG_ENGINE_DIR=<路径>`（优先）→ 环境变量 `VSTG_ENGINE_DIR` → `cmake/ProjectDefaults.cmake` 里记录的路径 → `<项目>/vendor/VulkanSTG_Engine`。都找不到就 `FATAL_ERROR`，并在消息里列出四种解法。
3. **把引擎作为子目录加入。** `add_subdirectory(<engine>)` 之前，项目会把引擎的测试套件、示例和安装规则默认关掉（对应 `VSTG_BUILD_TESTS`、`VSTG_BUILD_EXAMPLES`、`VSTG_INSTALL` 这几个缓存开关）——游戏构建不该顺带构建引擎测试和 demo。
4. **构建游戏目标。** 生成的可执行目标（例如 `starter_project`）编译 `Source/main.cpp` 和 `Source/GameApp.cpp`，链接引擎目标 `vstg_engine`，并把内容目录和项目清单路径作为编译定义传进去；产物输出到 `Builds/<preset>/bin/`。
5. **运行时解析内容根。** 生成游戏的 `main()` 按顺序找 `Content/`：`--content` 参数 → 环境变量 `VSTG_CONTENT_DIR` → 编译期写入的内容目录 → 可执行文件旁边的 `Content` → 当前目录的 `Content`。找到后先预加载一遍内容数据库，只为读取 `GameConfig.layout` 来决定窗口/画布尺寸，再启动 `vstg::Application`。
6. **无人值守运行。** 加上 `--smoke <ticks>` 后，游戏只跑固定数量的逻辑帧就干净退出，不需要键盘输入，也不要求人盯着窗口——这让 CI 和截图自动化变得可能。注意这一步仍然需要能创建 Vulkan 窗口的图形会话；测试里的“生成项目端到端构建 + 运行”因此是可选开启的。
7. **工具链在此退场。** 构建、链接、运行、录制回放全部由 CMake、引擎和生成出来的代码完成。工具链的产物是“一棵正确的源码树”，不是运行时依赖。

### 7.7 流程七：在 CI 脚本里把工具链串起来

工具链被设计成“适合脚本调用”：退出码稳定、`--json` 输出稳定、不联网、不需要 GUI。一个典型的持续集成（CI）脚本会把前面六条流程里能自动化的部分串起来：

```sh
#!/usr/bin/env bash
set -euo pipefail
# 假定在 Designer 仓库根目录运行，BUILD / WORK / ENGINE 由 CI 环境提供

# 1. 构建工具链并跑测试（失败会直接退出）
cmake -S toolchain -B "$BUILD" -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build "$BUILD"
ctest --test-dir "$BUILD" --output-on-failure

# 2. 生成项目并严格校验内容
"$BUILD/vstg" init "$WORK/game" --name "CI Game" --no-vendor --engine "$ENGINE"
"$BUILD/vstg" validate "$WORK/game" --strict --json > "$WORK/validation.json"

# 3. 打包、验证、生成用于工具链自测的回放
"$BUILD/vstg" pack "$WORK/game/Content" -o "$WORK/content.vstgpack"
"$BUILD/vstg" verify "$WORK/content.vstgpack" --json > "$WORK/pack-report.json"
"$BUILD/vstg" replay create-fixture -o "$WORK/smoke.vstgreplay" --frames 600
"$BUILD/vstg" replay verify "$WORK/smoke.vstgreplay"
```

这段脚本能成立，靠的是几个设计约定：`set -e` 依赖退出码合同（校验失败是 1，参数错误是 2，I/O 是 3，外部工具是 4/5）；`--json` 把报告留给后续步骤解析；所有命令都不访问网络、不需要窗口。CI 里通常还要多做两件事：把生成的项目真正构建一次（需要引擎源码和 C++ 编译器），以及在装有 Vulkan SDK 的机器上跑 `vstg shader`（没有编译器时该命令返回 4，可以据此选择跳过）。

### 7.8 内容的一生：一张总图

```text
  作者在 Designer 里编辑
        │  保存
        ▼
  Content/*.json + textures/ audio/  ──►  vstg validate（schema + 跨引用）
        │                                        │ 通过
        │                                        ▼
        │                              vstg pack → content.vstgpack
        │                                        │ vstg verify
        ▼                                        ▼
  vstg init 生成的项目  ──►  scripts/build.sh 分发/归档（解包后仍是 Content/ 目录）
        │  CMake + engine
        ▼
  游戏可执行文件  ──►  运行（引擎播放/记录 .vstgreplay）
        │                                   │
        │                                   ▼
        │                          vstg replay inspect / verify
        ▼
  着色器：GLSL ── vstg shader ──► SPIR-V / 嵌入头 ──► 编进游戏
```

**本章小结**

- Designer 新建项目 = 进程内调用 `generateProject()`；命令行 `vstg init` 是同一个生成器的可见版本。
- 校验有两个入口（编辑器内、命令行），共享同一套规则与诊断代码；构建和打包是内容发布主线的上下游。
- 回放模块只做“检查、验证、造测试数据”，真正重放由引擎负责；两边共享同一份 v1 布局。
- 着色器流程 = 发现外部编译器 → 子进程编译 → SPIR-V 体检 → 写 `.spv`/嵌入头。
- 生成项目的自构建链路是“脚本 → CMake → 引擎 → 游戏”，工具链只负责把这条链需要的文件全部写对。
- 在 CI 里可以直接串联“构建工具链 → 跑测试 → 生成 → 校验 → 打包/验证 → 回放检查”，一切都靠退出码与 `--json` 报告沟通。

## 8. 学习路线与动手练习

本章导读：读代码和写代码是两种能力。这一章给出一条按周推进的路线，配一组可以立刻动手、有明确预期结果的练习。练习不需要完整的 Designer 或引擎，只靠工具链仓库本身就能完成大部分。

### 8.1 四周学习路线

| 周 | 目标 | 建议阅读 | 配套练习 |
|---|---|---|---|
| 第 1 周 | 能构建、能跑测试、会用 CLI | 第 2 章、第 4 章、第 3.2 节 | 练习 1、2、3 |
| 第 2 周 | 看懂一个完整子系统（归档或回放） | 第 6 章对应小节、第 3.4 节 | 练习 5、6、7 |
| 第 3 周 | 看懂内容校验与诊断模型 | 第 5.4 节、第 6 章校验部分 | 练习 4、10 |
| 第 4 周 | 看懂项目生成器与自构建 | 第 6 章生成器部分、第 7.2、7.6 节 | 练习 3、8、9、11 |

每周不需要读完全部内容：第一周以“跑起来”为准，第二周挑一条业务线读通即可，第三、四周再看体量大的文件。

### 8.2 建议的阅读顺序

如果按文件读，推荐这个顺序（对应第 6 章的编号）：

1. `crc32.hpp` / `crc32.cpp`（最短，理解二进制工具的风格）；
2. `diagnostics.hpp` / `diagnostics.cpp`（理解“报告式”结果）；
3. `pack_file.hpp` / `pack_file.cpp`（第一条完整的“格式 + 编解码 + 校验”业务线）；
4. `replay_file.hpp` / `replay_file.cpp`（第二套格式，换一种布局练习）；
5. `shader_compiler.hpp` / `shader_compiler.cpp` + `detail/process.cpp`（理解外部进程）；
6. `content_validator.hpp` / `content_validator.cpp`（最大文件，按文档类型分块读）；
7. `project_generator.hpp` / `project_generator.cpp` + `detail/project_generator_*.cpp`（生成器）；
8. `main.cpp`（最后读，把库和 CLI 接起来）。

### 8.3 动手练习

**练习 1：构建并跑通测试。** 按 2.2 节构建，运行 `ctest --test-dir <构建目录> --output-on-failure`，确认 10 个测试全部通过（没有着色器编译器时 `vstg_test_shader` 会跳过而不是失败）。

**练习 2：生成并校验一个项目。** 执行 `vstg init /tmp/my_game --name "My Game"`，观察输出；再执行 `vstg validate /tmp/my_game --strict`。预期：校验通过并打印 `summary: valid (...)`。然后用 `find /tmp/my_game -type f | wc -l` 数一数生成的文件。

**练习 3：比较两种模板。** 分别用 `--template starter` 和 `--template empty` 生成两个项目，对比 `Content/` 下的目录与文档数量、`Source/` 是否相同、`README.md` 的差异。思考：为什么 empty 模板仍要生成 `game.json`、`config/default.json`、启动画面和字体？

**练习 4：制造一个错误并读诊断。** 把 `tests/fixtures/invalid/bad_color.json` 复制进一个项目的 `Content/` 下，再跑 `vstg validate`。预期：看到类似 `error [schema.invalidColor] ...` 的诊断，退出码 1。再用 `--json` 看 `issues` 数组里的 `code`、`file`、`pointer` 字段。

**练习 5：打包往返。** 对同一个内容目录执行 `vstg pack`，把输出重命名后再打一次，用 `cmp` 比较两个包是否逐字节相同（预期相同，因为打包是确定性的）。然后 `vstg unpack` 到新目录，用 `diff -r` 对比原目录和新目录。

**练习 6：破坏归档。** 复制一个 `.vstgpack`，用十六进制编辑器或一小段脚本把中间某个字节改掉，再跑 `vstg verify`。预期：退出码 1，报告里出现 CRC 相关错误。思考：如果只改文件末尾的填充字节，会发生什么？

**练习 7：回放三连。** 用 `vstg replay create-fixture` 分别生成 `--scenario idle`、`mixed`、`cleared` 三个回放；用 `vstg replay inspect` 对比按键统计的差异；用 `vstg replay verify --json` 观察 flags 和 CRC 字段。

**练习 8：着色器。** 如果你的机器有 `glslc`，编译 `tests/fixtures/shaders/triangle.vert` 并生成嵌入头，打开头文件确认 `inline constexpr unsigned char` 数组的形状。如果没有编译器，运行命令观察退出码 4 和提示文本，也算完成。

**练习 9：把工具链当成库用。** 新建一个最小 CMake 项目，`find_package(vstg_toolchains CONFIG REQUIRED)` 后链接 `vstg::toolchains`，写 `main.cpp` 调用 `crc32()` 和一个 `PackFile` 相关函数。这个练习能让你体会“公共头文件不含第三方依赖”的好处。

**练习 10：从诊断代码反查规则。** 挑一个诊断代码（例如 `content.missingTexture` 或 `schema.inconsistentAim`），在 `src/content_validator.cpp` 里搜索这个字符串，找到触发它的检查逻辑，再写一个最小 JSON 让这条规则报错。预期：你写的 JSON 产生的诊断代码与源码中的字符串完全一致。

**练习 11（进阶）：修改生成器的输出。** 在 `src/detail/project_generator_build.cpp` 里找到生成 README 或脚本的代码，改一句模板文字，重新构建工具链、重新 `vstg init`，确认改动出现在生成的项目里。注意：这是理解“模板代码也是代码”的最快方式。

**练习 12（进阶）：加一条校验规则。** 参照仓库 README 的维护指南：在 `content_validator.cpp` 加一条检查，在 `tests/fixtures/` 加一个正例和一个反例，然后在 `tests/test_validator.cpp` 断言具体的诊断代码。完成后跑测试，确认新规则被覆盖。

### 8.4 自查清单

读完这本书后，试着不看资料回答下面八个问题；能答出六个以上，说明你已经掌握了工具链的主干：

- 工具链构建出哪两个目标？分别给谁用？
- 为什么 Designer 要在进程内调用库，而不是调用 CLI？
- `DiagnosticReport` 和 `Error` 分别用在什么场景？
- `.vstgpack` 的固定头有多少字节？包含哪些字段？
- `.vstgreplay` 的一帧输入记录有多大？载荷 CRC 覆盖哪些字节？
- `vstg validate` 的三类输入分别会做哪些检查？
- 生成项目查找引擎的四条路径是什么？
- 退出码 0–5 各自代表什么？

**本章小结**

- 学习路线按“能跑 → 读通一条业务线 → 理解校验与诊断 → 理解生成器”四步推进最省力。
- 阅读顺序建议从最短的 `crc32` 开始，以 `main.cpp` 收尾，把库与 CLI 接起来。
- 12 个练习从运行命令到修改生成器、添加校验规则，难度递进；大部分不依赖引擎和 GPU。
- 自查清单覆盖了工具链的核心概念，适合作为复习提纲。

## 9. 常见问题 FAQ

本章导读：下面按主题收集了初学者最常卡住的问题。答案尽量短，需要细节的地方会指回前面的章节。

### 9.1 构建与环境

**问：CMake 配置阶段报版本错误怎么办？**
工具链的 `CMakeLists.txt` 要求 CMake 3.21 及以上；生成的项目要求 3.20 及以上。升级 CMake（例如 Homebrew 的 `brew upgrade cmake`）或换用更新的安装包。

**问：没有 `glslc`，测试会失败吗？**
不会。`vstg_test_shader` 在找不到编译器时会打印提示并跳过；只有显式运行 `vstg shader` 才会返回退出码 4。

**问：Windows 上 `ctest` 报找不到测试？**
多配置生成器要加 `-C Release`（或你构建的配置）：`ctest --test-dir build -C Release --output-on-failure`。

### 9.2 命令与项目

**问：`vstg validate` 报 `content.missingGameJson`（does not contain game.json），但我明明传了目录。**
它把这个目录当成了内容根，而内容根必须有 `game.json`。如果你传的是项目根目录，请确认目录里有 `project.vstg.json`；如果两个都没有，工具链无法判断这是什么。

**问：生成的项目构建时报“找不到 VulkanSTG_Engine”。**
生成项目的 CMake 支持四种引擎来源：`-DVSTG_ENGINE_DIR=`、环境变量 `VSTG_ENGINE_DIR`、`cmake/ProjectDefaults.cmake` 记录的路径、`vendor/VulkanSTG_Engine`。最省事的做法是重新生成并加 `--engine <路径>`（默认会 vendoring），或者构建时显式传 `-DVSTG_ENGINE_DIR`。

**问：Designer 里校验通过，命令行 `--strict` 却失败？**
Designer 默认不把警告当失败（`strictWarnings = false`），并且关闭了“未引用文档”检查（`checkOrphanFiles = false`）；`--strict` 则把警告升级为失败。两者的错误规则是同一套，只是开关不同。

**问：`vstg pack` 能只打包一部分文件吗？**
可以，用可重复的 `--exclude <glob>`，例如 `--exclude "*.md" --exclude "raw/**"`。不含 `/` 的模式也会匹配文件名，所以 `--exclude "*.tmp"` 能排除所有层级里的临时文件。

### 9.3 格式与兼容性

**问：现在的内容是 schema v2，旧项目怎么办？**
工具链读取 v2 的逻辑是 v1 的超集：v1 文档按历史规则继续接受，旧项目不会突然失效。新文档应写 `"formatVersion": 2`。

**问：`.vstgpack` 能直接被引擎加载吗？**
当前用途是分发和归档：先用 `vstg unpack` 解成 `Content/` 目录，游戏从目录读取内容。它不是引擎的运行时装包格式。

**问：`vstg replay verify` 报 CRC mismatch，但文件能用别的工具打开？**
CRC 覆盖的是输入记录区（不含头部）。只要任何一帧的字节被改写，CRC 就对不上；“别的工具能打开”通常只说明它没校验 CRC。

**问：为什么打包结果里没有时间戳？**
为了确定性：相同输入必须得到逐字节相同的输出。时间戳、随机数、本地化格式都会破坏这一点，所以格式刻意不存。

### 9.4 作为库使用与扩展

**问：我照着旧文档写 `find_package(vstg_toolchains 2.0 CONFIG REQUIRED)`，为什么找不到？**
当前包版本来自 `VSTG_TOOLCHAINS_VERSION_STRING`（`Release 26.12.100`，数字部分 26.12.100），兼容策略是 `SameMajorVersion`，所以请求 `2.0` 匹配不到。去掉版本、或写成 `26` 即可。

**问：能只安装 CLI、不要库和头文件吗？**
安装规则会把 CLI、库、公共头文件和 CMake 包配置一起装。如果只需要命令行，也可以只把 `vstg` 可执行文件复制走；但要给别人做二次开发，就需要完整的安装。

**问：可以修改生成器的输出模板吗？**
可以，模板代码在 `src/detail/project_generator_*.cpp` 里。改完要重新构建并跑项目生成器测试，因为测试会断言生成树的完整性和确定性。

**问：给工具链加自己的校验规则，需要动哪些文件？**
校验规则在 `src/content_validator.cpp`；同时要在 `tests/fixtures/` 加正例/反例，并在 `tests/test_validator.cpp` 断言诊断代码。仓库 README 的维护指南把这条写成固定流程。

**问：为什么工具链没有 `vstg build` 命令？**
因为“构建游戏”需要 C++ 编译器、CMake 和引擎源码，而工具链刻意不链接引擎、不依赖 Qt/Vulkan。构建由生成项目的 CMake 完成（Designer 里则是 `BuildRunner` 调用系统 `cmake`）；工具链负责把构建所需的文件全部生成正确，并负责构建前后的校验与打包。

**问：工具链的公共 API 稳定吗？**
`project_generator.hpp` 的公共 API 是 Designer 在进程内依赖的契约，维护指南明确要求保持稳定；新增能力优先加选项和重载，而不是改已有签名。

**本章小结**

- 构建类问题集中在 CMake 版本、多配置 `-C` 参数和可选的 GLSL 编译器上。
- 项目类问题大多与“输入路径类型”和“引擎查找顺序”有关。
- 格式类问题的核心是：v1 兼容、pack 是分发格式、CRC 覆盖范围、确定性。
- 作为库使用时注意包的版本号（26.x）与公共 API 的稳定性约定。
- “为什么没有 build 命令”这类问题回到边界：工具链生成项目，构建由 CMake 与引擎完成。

## 10. 术语表

本章导读：下表按主题收录本书出现的术语，中文解释尽量避开循环定义。读代码时遇到不认识的词，可以回来查。

| 术语 | 解释 |
|---|---|
| 工具链（toolchain） | 本项目：`vstg_toolchains` 库 + `vstg` 命令行程序的总称 |
| CLI | 命令行界面（command-line interface），即 `vstg` 可执行文件 |
| 公共头文件 | `include/vstg/toolchains/` 下随安装分发的头文件，是对外契约 |
| CMake 目标（target） | CMake 的构建单位，分库目标和可执行目标；本项目有 `vstg_toolchains`、`vstg` 等 |
| 别名目标（alias） | 同一目标的第二个名字，例如 `vstg::toolchains` 指向 `vstg_toolchains` |
| 包导出 / `find_package` | 把库的目标信息安装成 CMake 能识别的包，供别的项目用 `find_package` 查找 |
| 生成器表达式 | CMake 里 `$<BUILD_INTERFACE:...>` 这类“按上下文取值”的写法 |
| 诊断（diagnostic） | 校验/验证产生的一条问题记录：级别、代码、文件、JSON 指针、消息 |
| 严重级别（severity） | `info`（不影响结果）、`warning`（strict 下失败）、`error`（总是失败） |
| 诊断代码 | 稳定的机器可读标识，例如 `schema.invalidType`；脚本应匹配它 |
| JSON 指针 | RFC 6901 的定位写法，如 `/stages/0/events/2/tick`，指出文档中的位置 |
| schema | 内容的字段/类型/取值规范；本项目指内容文档的 schema v2 |
| `formatVersion` | 每份内容文档的格式版本字段，当前 v2；v1 仍可读 |
| 项目清单（manifest） | `project.vstg.json`，Designer 打开项目的入口，格式版本 v1 |
| 内容根（content root） | 含 `game.json` 的目录，游戏从这里加载内容 |
| 本地化文本（LocalizedText） | “语言 → 文本”的 JSON 对象，如 `{"en": "...", "ja": "..."}` |
| 回退（fallback） | 当前语言缺文本时退回英文或首个已填写语言 |
| 校验（validation） | 按 schema 与跨文件规则检查内容；工具链的主要功能之一 |
| 归档 / 打包（pack） | 把内容目录压成 `.vstgpack` 单文件；本项目的 pack 格式 v1 |
| magic（魔数） | 文件开头的固定字节，如 `VSTGPACK`、`VSTGRPLY`，用于识别格式 |
| 小端序（little-endian） | 多字节整数低位在前；本项目所有二进制整数都是小端序 |
| 对齐（alignment） | 让数据从特定倍数偏移开始；pack 载荷按 4 字节对齐并补零 |
| CRC-32 | IEEE 802.3 校验和，多项式 `0xEDB88320`；归档与回放都用它检测损坏 |
| 确定性（determinism） | 相同输入得到逐字节相同的输出；打包、生成项目都保证这一点 |
| 路径穿越（traversal） | `../` 这类逃出目标目录的路径；解包和校验都会拒绝 |
| 子进程（subprocess） | 由本程序启动的另一个程序；`vstg shader` 用它调用 glslc |
| argv | 命令行参数数组；本项目用“显式 argv、无 shell”的方式启动子进程 |
| 退出码（exit code） | 进程结束时返回给调用者的整数；本工具定义 0–5 |
| 回放（replay） | 记录每帧输入的 `.vstgreplay` v1 文件；工具链检查，引擎播放 |
| 头部（header） | 二进制文件的固定元数据区；pack 28 字节，replay 160 字节 |
| 载荷（payload） | 头部之后的实际数据；pack 的条目内容、replay 的输入记录 |
| seed | 回放里的 PCG32 随机种子，决定模拟中的随机序列 |
| tick / tickRate | tick 是一次逻辑步；tickRate 是每秒逻辑步数（默认 60） |
| 脚手架（scaffold） | 旧版 `ProjectScaffold` 生成的最小内容树；已被生成器取代 |
| 引擎 vendoring | 把引擎源码复制进生成项目的 `vendor/`，使项目不依赖外部引擎路径 |
| 自构建项目 | 带齐 CMake、脚本、源码和内容、能独立构建的生成项目 |
| CMake 预设（preset） | `CMakePresets.json` 里命名的配置/构建组合，如 debug、release |
| 编译定义（compile definition） | 传给编译器的 `-D` 宏；生成项目用它写入内容目录等路径 |
| GLSL | OpenGL 着色语言；作者写的着色器源码，需要编译成 SPIR-V |
| SPIR-V | Vulkan 使用的着色器字节码格式；工具链的 `vstg shader` 负责把 GLSL 编译成它 |
| 构建树（build tree） | 存放构建产物的目录；CLI、库、生成的版本头和测试都在里面 |
| 持续集成（CI） | 自动构建与测试的流水线；工具链的退出码与 JSON 输出就是为它设计的 |

**本章小结**

- 术语表按“构建 → 内容 → 格式 → 运行时”的顺序排列，便于按需查找。
- 最容易混淆的是“诊断报告 vs 异常”“pack 是分发格式而引擎读目录”“v1 兼容而新文档写 v2”三组概念。
- 记住三个数字：pack 固定头 28 字节、replay 固定头 160 字节、回放每帧记录 8 字节。

## 附录 A 全文件索引

下表把工具链的所有代码文件索引到它们在正文中的小节，方便按文件学习或查找。行数来自撰写本文时的统计，仅用于估计阅读量。

| 小节 | 文件 | 行数 |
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
