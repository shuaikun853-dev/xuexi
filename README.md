# 从 C# 入门到独立交付 Windows 软件

用一个真正能用的文件搜索工具 **FastSearch**，练习把需求拆成代码，自己找错，比较方案，最后交付并维护软件。主线使用 C#、.NET 和 WPF。

**[从当前任务继续](PROGRESS/CURRENT_TASK.md)** · [学习状态](PROGRESS/LEARNING_STATE.md) · [能力与证据](PROGRESS/MASTERY_MATRIX.md) · [给 AI 导师的接续说明](AI_CONTEXT/START_HERE.md)

## 学习路径

| 阶段 | 要解决的问题 | 练习成果 |
|---|---|---|
| [0](CURRICULUM/PHASE-00-Environment.md) → [1](CURRICULUM/PHASE-01-CSharp-Basics.md) | 一个程序如何运行，怎样判断结果对不对？ | 从空项目写出目录扫描器，修复一个漏计问题 |
| [2](CURRICULUM/PHASE-02-Search.md) → [3](CURRICULUM/PHASE-03-Algorithms.md) → [4](CURRICULUM/PHASE-04-Concurrency.md) | 文件多了，怎样搜得准、搜得快？ | 搜索原型、索引对比和可取消的并发扫描 |
| [5](CURRICULUM/PHASE-05-SQL.md) → [6](CURRICULUM/PHASE-06-Architecture.md) → [7](CURRICULUM/PHASE-07-Windows.md) | 程序重启或更新中断后，数据还可信吗？ | SQLite 索引、恢复流程和变更核对 |
| [8](CURRICULUM/PHASE-08-WPF.md) → [9](CURRICULUM/PHASE-09-HTTP.md) → [10](CURRICULUM/PHASE-10-Delivery.md) | 怎样交付一个别人也能使用的工具？ | WPF 桌面版、本地查询接口实验、发布与回滚记录 |
| [11](CURRICULUM/PHASE-11-Performance.md) → [12](CURRICULUM/PHASE-12-AI.md) | 怎样证明一次优化或一次模型替换真的有用？ | 性能对照报告、自然语言搜索评测 |

[完整路线与取舍](ROADMAP.md) · [分阶段课程](CURRICULUM/README.md) · [项目里程碑](PROJECTS/FASTSEARCH/README.md) · [架构演进](PROJECTS/FASTSEARCH/ARCHITECTURE.md) · [技术决策](DECISIONS/0002-LEARNING-PATH.md)

## 怎么学

先写下预期结果，亲手完成一个最小功能，再找反例验证它。每个阶段都练习独立编写和调试、审查他人或 AI 写的代码、解释自己的设计选择。

不设固定课时。卡住时按[教学协议](AI_CONTEXT/TEACHING_PROTOCOL.md)逐级获取提示。看过完整答案的题，换个条件再独立验证。课程写好了、代码能跑了，都不能单独证明已经掌握。

## 记录与接续

- 学到哪一步看[学习状态](PROGRESS/LEARNING_STATE.md)，下一次只做[当前任务](PROGRESS/CURRENT_TASK.md)里的一件事。
- 实际练习后，按[记录模板](SESSIONS/TEMPLATE.md)保存预期、实测、使用过的提示及代码或测试证据，更新任务、状态和能力等级。资料整理单独记录，不计入学习成果。
- 换对话时使用[接续提示词](AI_CONTEXT/NEW_CHAT_PROMPT.md)。练习采用虚构或脱敏数据，公开记录不放个人路径、业务文件、密钥或真实日志。
