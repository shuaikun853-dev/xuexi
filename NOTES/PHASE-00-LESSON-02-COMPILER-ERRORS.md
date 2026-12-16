# 知识笔记：编译错误定位与名称解析

- 日期：2026-12-16
- 阶段：阶段 0 · FS-00
- 练习项目：`E:\CodexData\learning\FirstRunLab\FirstRun`

## 1. 编译器错误信息的组成

示例形式：

```text
Program.cs(3,19): error CS0103: The name 'mesage' does not exist in the current context
```

- `Program.cs`：错误所在文件。
- `3`：行号。
- `19`：列号。
- `error`：诊断级别。
- `CS0103`：编译器诊断代码。
- 后面的消息说明具体诊断原因。

## 2. CS0103：名称不存在

本次练习的基线代码：

```csharp
string message = "Hello, FastSearch!";

Console.WriteLine(message);
```

将第三行的变量名故意拼错后，编译器报告 CS0103。原因不是“变量没有赋值”，而是使用的名称与已声明名称不一致，当前上下文无法解析这个名称。

C# 标识符区分大小写（case-sensitive），因此 `message`、`Message`、`MESSAGE` 是不同名称。

相关但不同的错误：CS0165 表示使用了尚未明确赋值的局部变量（Use of unassigned local variable）。本次只学习了概念区别，没有单独实验 CS0165。

## 3. 本次实际结果

- 学习者识别错误代码：CS0103。
- 学习者定位文件：Program.cs。
- 学习者定位位置：第 3 行，第 19 列。
- 学习者判断出变量名称拼写不一致，并自行修复。
- 重新构建结果：成功，0 个警告，0 个错误。
- 运行结果：`Hello, FastSearch!`。

## 4. 学习者当前掌握情况

学习者能从编译器输出提取错误代码、文件、行号和列号，识别名称拼写不一致，并修复后成功构建和运行。本次是 AI 给出实验框架、学习者自行读取错误和定位修复的引导式练习，因此记录为 **2 - 理解中**，不视为完全独立排错能力。

## 5. 下一步

确认 IDE 名称和版本后，开始学习断点（Breakpoint）、单步执行（Step Debugging）和变量观察（Watch）。编译错误定位后续安排无提示变式复测。
