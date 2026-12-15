# 知识笔记：C# 程序如何运行

- 日期：2026-12-15
- 对应阶段：阶段 0 / 阶段 1 衔接
- 对应课程：阶段 0 第一课《代码改了，为什么输出没变？》
- 项目实验：`FirstRunLab/FirstRun`

## 1. 核心流程

```text
Program.cs（C# 源代码）
    |
    | .NET SDK 调用 C# 编译器
    v
FirstRun.dll（程序集，包含 IL 和元数据）
    |
    | .NET Runtime / CLR 加载与执行
    v
JIT 将需要执行的 IL 编译为本机机器码
    |
    v
CPU 执行
```

- **源代码（Source Code）**：开发者编写和修改的 C# 文件，例如 `Program.cs`。
- **程序集（Assembly）**：编译生成的 .NET 文件，例如 `FirstRun.dll`；其中包含 IL（Intermediate Language，中间语言）和元数据。
- **SDK（Software Development Kit）**：提供项目创建、编译、构建等开发工具，包含 .NET CLI 和 C# 编译器等工具链。
- **Runtime（运行时）**：提供运行已构建 .NET 程序所需的环境。
- **CLR（Common Language Runtime）**：负责托管程序的加载、执行及运行时服务。
- **JIT（Just-In-Time Compilation，即时编译）**：将 IL 编译为当前机器可执行的本机机器码。

## 2. 常用命令

| 命令 | 含义 |
|---|---|
| `dotnet new console -n FirstRun` | 创建控制台项目 |
| `dotnet build` | 构建项目，通常先执行依赖还原，再编译 |
| `dotnet run` | 默认先构建，再运行项目 |
| `dotnet run --no-build` | 跳过构建，运行已有构建产物 |

## 3. 本次关键实验

项目目录：`E:\CodexData\learning\FirstRunLab\FirstRun`

1. 初始源代码输出 `Hello, World!`，构建成功，运行得到 `Hello, World!`。
2. 将 `Program.cs` 修改为输出 `Hello, FastSearch!`，不重新构建而执行 `dotnet run --no-build`，仍输出 `Hello, World!`。
3. 执行 `dotnet build` 后再运行，输出变为 `Hello, FastSearch!`。
4. 故意删除语句的右括号和分号，构建失败，出现 `CS1026`（应输入 `)`）和 `CS1002`（应输入 `;`）。
5. 构建失败后执行 `dotnet run --no-build`，仍输出上一次成功构建的 `Hello, FastSearch!`。
6. 修复源代码并重新构建，构建成功（0 警告、0 错误），运行仍输出 `Hello, FastSearch!`。

## 4. 必须记住的边界

- 修改 `.cs` 源文件不会自动更新已有 DLL。
- `dotnet run --no-build` 不会重新编译；若旧构建产物仍存在且运行条件满足，可能运行旧逻辑。
- 构建失败不等于旧 DLL 一定可运行；旧产物可能不存在、损坏、目标框架不兼容或缺少依赖。
- `dotnet run` 默认会先构建；不要把它与 `dotnet run --no-build` 混为一谈。
- 生产发布必须验证本次构建成功，并确保部署产物来自本次构建；不能因为旧程序还能启动就认为新版本已成功。
- SDK 缺失时，通常不能使用标准 `dotnet build` 工具链重新构建；若目标 Runtime 兼容且依赖齐全，仍可运行已构建的框架依赖型程序。

## 5. 学习者当前理解

学习者能够解释：SDK 负责将最新源代码构建为程序集；Runtime 负责运行已经构建好的程序。最初曾把“没有直接运行源代码文件”误解为“不会有任何输出”，经流程讲解和实验后已修正。

当前对程序运行机制评为 **2 - 理解中**：能够解释主要概念并完成引导式实验；尚未通过无提示的独立变式练习，也尚未独立解释 IL、CLR、JIT 的完整分工。

## 6. 下一步

进入阶段 0 后续练习：故意制造变量名拼写错误，阅读第一条编译错误，定位文件与行号并修复；随后根据实际 IDE 练习断点和单步调试。
