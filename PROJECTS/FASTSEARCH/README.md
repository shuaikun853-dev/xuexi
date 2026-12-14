# FastSearch：Windows 本地文件搜索软件

## 项目定位

FastSearch 是贯穿整个学习路线的长期实践项目。目标是开发一个响应快、结果可靠、资源使用可控的 Windows 本地文件名搜索工具，逐步学习 Everything 类工具背后的技术。

第一阶段只做目录扫描器。产品性能用有代表性的数据集和可复现实验验证。

## 第一版范围

包含：
- 指定目录的文件发现
- 文件路径、名称和扩展名记录
- 基于文件名的查询
- 搜索结果输出
- 基础统计和错误处理
- 可重复的正确性测试与性能测量

第一版暂不包含：
- 文件内容全文检索
- 云同步和网络服务
- 跨平台 UI
- 复杂权限提升机制
- 未经验证的原始卷访问
- 复杂数据库和分布式组件

## 里程碑

编号沿用初版，按下表的学习顺序推进。完成 FS-03 即有第一版命令行搜索。后续实验逐步扩展，接口服务和模型都不影响本地基本搜索。

| 里程碑 | 对应课程 | 交付物 | 状态 |
|---|---|---|---|
| FS-00 | [阶段 0](../../CURRICULUM/PHASE-00-Environment.md) | 环境检查、最小程序与可复现的练习提交 | 未开始 |
| FS-01 | [阶段 1](../../CURRICULUM/PHASE-01-CSharp-Basics.md) | 单目录扫描器、统计结果和边界测试 | 未开始 |
| FS-02 | [阶段 2](../../CURRICULUM/PHASE-02-Search.md) | 文件记录模型与内存索引 | 未开始 |
| FS-03 | [阶段 2](../../CURRICULUM/PHASE-02-Search.md) | 查询约定、搜索原型和正确性测试 | 未开始 |
| FS-04 | [阶段 3](../../CURRICULUM/PHASE-03-Algorithms.md) | 两种索引、性能基线与选择依据 | 未开始 |
| FS-05 | [阶段 4](../../CURRICULUM/PHASE-04-Concurrency.md) | 并发索引、资源控制和中断测试 | 未开始 |
| FS-DB | [阶段 5](../../CURRICULUM/PHASE-05-SQL.md) | SQLite 持久化、SQL 分析与恢复实验 | 未开始 |
| FS-ARCH | [阶段 6](../../CURRICULUM/PHASE-06-Architecture.md) | 可替换存储、任务状态图和恢复演练 | 未开始 |
| FS-06 | [阶段 7](../../CURRICULUM/PHASE-07-Windows.md) | 变更跟踪与全量核对 | 未开始 |
| FS-07 | [阶段 7](../../CURRICULUM/PHASE-07-Windows.md) | NTFS、MFT 与 USN Journal 技术实验（选修） | 未开始 |
| FS-08 | [阶段 8](../../CURRICULUM/PHASE-08-WPF.md) | WPF 窗口、响应性和交互测试 | 未开始 |
| FS-API | [阶段 9](../../CURRICULUM/PHASE-09-HTTP.md) | 本机只读查询接口与客户端实验 | 未开始 |
| FS-09 | [阶段 10](../../CURRICULUM/PHASE-10-Delivery.md) | 自动化测试、打包发布与回滚 | 未开始 |
| FS-PERF | [阶段 11](../../CURRICULUM/PHASE-11-Performance.md) | 性能对照、回归检查和优化取舍 | 未开始 |
| FS-AI | [阶段 12](../../CURRICULUM/PHASE-12-AI.md) | 自然语言查询、规则基线和模型评测 | 未开始 |

## 项目规则

- 先保证结果正确，再追求速度。
- 每次性能对比必须固定数据集、机器条件和测试方法。
- 不把单次最好成绩当作稳定性能。
- 不忽略权限、路径、文件删除、文件重命名和卷变化。
- 保持 UI 与搜索算法分离，让核心逻辑可独立测试。
- 所有重要技术决策记录在项目文档或 DECISIONS 中。

## 当前状态

项目处于规划阶段，尚无实现代码。下一步见[当前学习任务](../../PROGRESS/CURRENT_TASK.md)。完成对应验证后再更新里程碑，课程文档本身不计入实现。
