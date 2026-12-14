# 开发环境检查与准备

## 原则

先检查已有环境，再决定是否安装。不要为了课程重复安装工具，也不要在没有确认操作系统版本前锁定不兼容的 SDK。

## 练习目录

开始动手前先确认完整路径。项目放在 E 盘的独立学习目录，按本机存储约定使用 E 盘临时目录和依赖缓存。若进行本地 .NET 练习，先核对本次终端的临时目录、NuGet 缓存和 .NET CLI 工作目录指向 E 盘。

## 目标环境

- 操作系统：Windows 10 / Windows 11，实际版本待检查
- 主语言：C#
- SDK：受支持的 .NET LTS 版本
- IDE：优先 Visual Studio Community；也可使用 VS Code + C# Dev Kit
- 版本管理：Git
- 终端：PowerShell

## 首次检查命令

在 PowerShell 中依次运行：

~~~powershell
winver
dotnet --info
dotnet --list-sdks
dotnet --list-runtimes
git --version
~~~

如果某个命令提示找不到，不代表必须立即安装；先记录缺少的组件。

## IDE 选择

- 如果需要完整 WPF 设计和调试体验，优先评估 Visual Studio Community，并确认安装 .NET 桌面开发工作负载。
- 如果已经熟悉 VS Code，也可以先用 C# Dev Kit 编写控制台程序。
- 第一课只需要能创建、构建和运行控制台项目，不需要先安装所有未来工具。

## 第一课环境验收

- 能运行 dotnet --info。
- 能确认安装的 SDK 版本。
- 能创建一个控制台项目。
- 能执行 dotnet build。
- 能执行 dotnet run。

## 环境记录

第一次环境检查后记录实际版本、工具名称和项目相对路径。个人安装路径与完整系统输出仅留本地。
