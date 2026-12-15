# 学习记录：C# 程序如何运行

- 日期：2026-12-15
- 对应阶段 / 课程 / 里程碑：阶段 0 第一课；阶段 1 第 1 节共用实验；FS-00
- 对应提交或代码路径：本机练习目录 `E:\CodexData\learning\FirstRunLab\FirstRun`（未提交 GitHub）
- 知识笔记：[NOTES/PHASE-00-LESSON-01-PROGRAM-EXECUTION.md](../NOTES/PHASE-00-LESSON-01-PROGRAM-EXECUTION.md)

## 本次目标

弄清修改 C# 源代码后，程序运行的究竟是哪一版；理解 SDK、构建产物和 Runtime 的基本分工。

## 实际学习内容

- 检查 Windows、.NET SDK、Runtime、Git 和 E 盘开发目录。
- 创建并运行最小控制台项目 `FirstRun`。
- 对比修改源代码前后，不重新构建与重新构建的运行结果。
- 注入语法错误，观察构建失败后旧程序集仍可能运行的现象。
- 解释 SDK 与 Runtime 的职责。

## 关键概念（学习者自己的理解）

学习者说明：没有重新把最新代码编译成程序集，程序就可能仍使用旧逻辑；先执行 `dotnet build` 生成新程序集，再执行 `dotnet run --no-build` 运行刚生成的程序集。

学习者进一步说明：没有 .NET SDK 的电脑不能使用标准 SDK 工具链编译 `Program.cs`；若有兼容 Runtime，可以运行已构建的 DLL。

经纠正后，明确 `dotnet build` 主要生成包含 IL 的程序集，并非直接把整个程序编译成 CPU 机器码；运行时的 JIT 会将 IL 编译为本机机器码。

## 编码 / 实验

- 操作：
  1. 在 E 盘创建 `FirstRunLab/FirstRun` 控制台项目。
  2. 构建并运行初始代码。
  3. 将输出从 `Hello, World!` 修改为 `Hello, FastSearch!`，先运行 `dotnet run --no-build`，再构建并运行。
  4. 删除输出语句的右括号和分号，执行构建，再运行旧产物。
  5. 修复代码并重新构建、运行。
- 预期：不构建时继续使用旧程序集；重新构建后使用新代码；构建失败时旧产物可能仍可运行。
- 实际结果：
  - 初始运行：`Hello, World!`。
  - 修改后不构建：仍为 `Hello, World!`。
  - 重新构建后：`Hello, FastSearch!`。
  - 故意制造语法错误：构建失败，报告 `CS1026` 和 `CS1002`。
  - 构建失败后执行 `dotnet run --no-build`：仍输出旧产物中的 `Hello, FastSearch!`。
  - 修复后构建成功：0 警告、0 错误；运行输出 `Hello, FastSearch!`。
- 测试证据：本次对话中的 PowerShell 命令与完整输出。

## 独立完成情况

- 独立完成：环境检查命令、创建项目、执行构建和运行、编辑源代码、制造并修复语法错误、报告实验结果。
- 最高提示程度：局部代码 / 逐步操作指引；实验步骤和命令由 AI 明确给出。
- AI 提供的部分：解释源代码到程序集再到运行时的流程；给出项目创建命令、实验步骤和错误注入代码；纠正 IL、CLR、JIT 的概念。
- 尚未独立验证：不看提示设计并完成新的构建/运行变式；独立解释 IL、CLR、JIT；使用 IDE 断点调试。

## 代码审查、排错与取舍

- 最小反例与复现步骤：成功构建新输出后，修改源代码并制造语法错误；新构建失败后执行 `dotnet run --no-build`。
- 第一次偏离预期的位置及原因：最初认为不直接运行源代码文件就不会有输出；后来理解运行的是已构建的 DLL。
- 修复前后同一输入的结果：语法错误时构建失败但旧 DLL 输出仍为 `Hello, FastSearch!`；修复并重新构建后，同一运行命令输出新构建结果。
- 其他可行方案、选择理由与局限：日常开发使用默认 `dotnet run` 可先构建再运行；本次使用 `--no-build` 是为了隔离并验证旧产物风险。
- 需要下次换题复测的地方：用变量名拼写错误定位编译器报错；用断点观察程序执行；无提示解释 SDK 与 Runtime 的区别。

## 环境记录

- Windows 10 Home China，22H2，Build 19045。
- .NET SDK：8.0.422。
- Runtime：Microsoft.NETCore.App 8.0.18 / 8.0.28；Microsoft.AspNetCore.App 8.0.28；Microsoft.WindowsDesktop.App 8.0.18 / 8.0.28。
- Git 命令可正常使用。
- E 盘存在；TEMP / TMP 指向 `E:\CodexData\temp`；NuGet global-packages 指向 `E:\CodexData\package-cache\nuget`。
- `DOTNET_CLI_HOME` 检查时未设置；之后是否执行临时设置命令未确认。
- 长期环境风险：Windows 10 Home 与 .NET 8 均已结束常规支持；本课继续使用现有环境完成入门实验，后续需单独评估受支持的 Windows / .NET 组合。

## 掌握矩阵变化

| 能力 | 原等级 | 新等级 | 证据 |
|---|---:|---:|---|
| C# 程序运行机制 | 未评估 | 2 - 理解中 | 完成引导式构建、旧产物、构建失败实验，并能解释 SDK / Runtime；尚未无提示独立复测 |

## 遗留问题

- 尚未检查 IDE 名称与版本。
- 尚未完成断点调试和 Git 工作流练习。
- 尚未独立说明 IL、CLR、JIT 的完整关系。
- FastSearch 尚无实现代码；本次仅完成学习实验。

## 下一次唯一优先任务

阶段 0 后续练习：在 FirstRun 中制造变量名拼写错误，读取第一条编译错误，定位文件和行号并修复；随后确认 IDE 后练习断点与单步执行。
