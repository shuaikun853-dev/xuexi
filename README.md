# 学习项目：从编程基础到独立构建高性能软件

这是长期个人技术学习仓库。目标不是堆课程或刷视频，而是通过持续学习、编码、实验和复盘，逐步具备独立设计、开发、测试、优化和交付软件的能力。

## 总目标

以 Windows 文件搜索软件 **FastSearch** 为长期主线项目，学习并实践：

- C#、.NET、WPF
- 编程基础、数据结构与算法
- 文件系统、操作系统与 Windows API
- 内存管理、并发、异步和性能分析
- 软件架构、测试、调试、工程化和发布
- 后续按实际需要扩展 Rust、C++、数据库等技术

**核心原则：先理解，再实现；先测量，再优化；以独立完成能力作为验收标准。**

## 当前状态

- 学习路线：已建立
- 主线技术：C# + .NET + WPF
- 主线项目：FastSearch
- 当前阶段：第一阶段，C# 编程基础
- 当前进度：正式课程尚未开始，基础能力待实际测评
- 下一步：第一课，理解 C# 程序从源代码到运行的过程，并检查开发环境

## 从哪里开始

| 目标 | 文档 |
|---|---|
| 查看完整学习路线 | [ROADMAP.md](ROADMAP.md) |
| 查看课程目录 | [CURRICULUM/README.md](CURRICULUM/README.md) |
| 开始第一阶段 | [CURRICULUM/PHASE-01-CSharp-Basics.md](CURRICULUM/PHASE-01-CSharp-Basics.md) |
| 了解 FastSearch | [PROJECTS/FASTSEARCH/README.md](PROJECTS/FASTSEARCH/README.md) |
| 查看当前学习任务 | [PROGRESS/CURRENT_TASK.md](PROGRESS/CURRENT_TASK.md) |
| 查看真实学习进度 | [PROGRESS/LEARNING_STATE.md](PROGRESS/LEARNING_STATE.md) |
| 查看能力掌握矩阵 | [PROGRESS/MASTERY_MATRIX.md](PROGRESS/MASTERY_MATRIX.md) |
| 让新 AI 接续教学 | [AI_CONTEXT/START_HERE.md](AI_CONTEXT/START_HERE.md) |

## 仓库结构

~~~text
.
├── README.md
├── ROADMAP.md
├── DECISIONS/
│   └── 0001-TECH-STACK.md
├── CURRICULUM/
│   ├── README.md
│   └── PHASE-01-CSharp-Basics.md
├── PROJECTS/
│   └── FASTSEARCH/
│       ├── README.md
│       └── ARCHITECTURE.md
├── PROGRESS/
│   ├── CURRENT_TASK.md
│   ├── LEARNING_STATE.md
│   └── MASTERY_MATRIX.md
├── SESSIONS/
│   ├── README.md
│   └── TEMPLATE.md
├── AI_CONTEXT/
│   ├── START_HERE.md
│   ├── TEACHING_PROTOCOL.md
│   └── NEW_CHAT_PROMPT.md
└── TOOLS/
    └── ENVIRONMENT.md
~~~

## 学习档案的可信度规则

- 已完成：必须有代码、实验、测试、讲解或其他可检查证据。
- 已掌握：必须能独立解释并完成对应挑战，不能因为看过讲解就标记为掌握。
- 待巩固：做过但不稳定，或需要提示才能完成。
- 未评估：尚未实际验证，不猜测水平。
- 每次学习结束，更新当前任务、学习状态、掌握矩阵，并新增一份学习记录。
- 新对话以仓库中的最新学习状态为准；聊天记录只作为补充，不作为唯一事实来源。

## 学习节奏

不设置强制每日时长和打卡要求。按知识掌握情况推进，一个阶段没有通过验收，就继续练习，不为了赶进度跳过基础。

## AI 接续入口

任何新 AI 对话都应先阅读 [AI_CONTEXT/START_HERE.md](AI_CONTEXT/START_HERE.md)，再按照其中的读取顺序加载进度和当前任务。不要要求学习者重新讲述已经写入仓库的信息。
