# 当前任务 · 阶段 0：开始使用调试器

2026-12-16 · 阶段 0 · FS-00 · **待确认 IDE**

最新交接档案：[0001-2026-12-15-handoff.md](../SESSIONS/0001-2026-12-15-handoff.md)。最近一次学习记录：[2026-12-16-compiler-error-localization.md](../SESSIONS/2026-12-16-compiler-error-localization.md)，知识笔记：[PHASE-00-LESSON-02-COMPILER-ERRORS.md](../NOTES/PHASE-00-LESSON-02-COMPILER-ERRORS.md)。

## 已完成

- FirstRun 项目创建、构建和运行。
- 验证修改源代码但不构建时可能运行旧程序集。
- 验证构建失败后旧程序集仍可能被运行。
- 理解 SDK 与 Runtime 的基本区别。
- 完成一次引导式编译错误定位练习：识别 CS0103、Program.cs、第 3 行第 19 列，修复拼写，重新构建成功并运行得到预期输出。

## 当前掌握程度

- 编译错误定位：2 - 理解中。已完成引导式练习，尚未通过无提示变式复测。
- C# 程序运行机制：2 - 理解中。
- IDE 调试：尚未开始。

## 下一项唯一任务

先确认当前实际使用的 IDE 名称和版本。然后在 FirstRun 项目中学习：
1. 断点（Breakpoint）：让程序在指定代码行暂停。
2. 单步执行（Step Over / Step Into）：逐步观察程序执行。
3. 变量观察（Watch / Locals）：查看变量在运行时的值。

如果用户当前没有合适的 IDE，先核对现状与课程要求，再讨论安装或切换；不要假定已安装 Visual Studio 或 VS Code。

## 验收标准

- 能在指定代码行设置并命中断点。
- 能逐步执行代码并解释当前执行位置。
- 能观察 `message` 变量的运行时值。
- 能说明断点调试与编译错误定位的区别。

## 环境注意事项

当前已知：Windows 10 Home China 22H2、.NET SDK 8.0.422、Git 可用。Windows 与 .NET 的长期支持状态需单独评估；不要在未确认兼容性前升级。
