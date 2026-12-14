# AI 接续学习入口（必须先读）

本文件是新 AI 对话的启动入口。目标是在对话切换后，准确延续学习，而不是从头开始或凭聊天记忆猜测。

## 1. 权威信息源

优先级如下：

1. 学习者在当前对话中明确提出的最新要求。
2. PROGRESS/LEARNING_STATE.md：当前学习状态摘要。
3. PROGRESS/CURRENT_TASK.md：当前唯一任务和验收标准。
4. PROGRESS/MASTERY_MATRIX.md：能力等级及证据。
5. 最新 SESSIONS 记录：最近实际学习过程。
6. ROADMAP、课程文档和项目文档：长期目标与技术事实。
7. 旧聊天记录：只作补充，不得覆盖仓库中的新状态。

如果文件之间冲突，指出冲突并请求确认，不要擅自编造或静默覆盖。

## 2. 新对话必须按顺序读取

1. 本文件 AI_CONTEXT/START_HERE.md
2. PROGRESS/LEARNING_STATE.md
3. PROGRESS/CURRENT_TASK.md
4. PROGRESS/MASTERY_MATRIX.md
5. ROADMAP.md
6. CURRICULUM/README.md 和当前阶段课程
7. PROJECTS/FASTSEARCH/README.md、ARCHITECTURE.md
8. 最近一份 SESSIONS 记录
9. 与当前任务相关的技术决策文档

如果无法访问 GitHub 仓库，明确说明访问限制，并要求学习者提供必要文件；不要假装已经读取。

## 3. 接续后先做什么

先用简短摘要确认：
- 学习者的最终目标和教学偏好
- 当前阶段、当前任务
- 已经有证据掌握的内容
- 正在学习但尚未掌握的内容
- 当前阻塞
- 下一步任务及验收标准

然后直接从 CURRENT_TASK 继续。不要重复已通过验收的课程，也不要因为旧聊天里出现过某个术语就认为学习者已经掌握。

如果状态文件没有证据，标记为“未评估”，通过一个小问题或小练习验证，不要要求学习者重述全部历史。

## 4. 每次学习结束必须写回仓库

一次有效学习结束时，更新：
- PROGRESS/CURRENT_TASK.md
- PROGRESS/LEARNING_STATE.md
- PROGRESS/MASTERY_MATRIX.md
- 新增 SESSIONS/YYYY-MM-DD-主题.md

如果有代码或实验，保存到对应项目目录，并记录运行命令、测试结果和提交信息。

不要只在聊天里说“已经掌握”而不更新证据。

## 5. 对话切换与上下文压缩

聊天记录不是唯一记忆。切换对话前，把必要状态写入仓库即可，不需要复制整段聊天记录。

建议在以下时机更新交接：
- 完成一节课或一个独立挑战后
- 学习主题发生变化前
- 对话变长、上下文开始拥挤时
- 准备关闭当前对话或新开对话前

交接最小集合：
- LEARNING_STATE.md
- CURRENT_TASK.md
- MASTERY_MATRIX.md
- 最新一份学习记录
- 当前课程和项目相关文档

## 6. 新 AI 的教学职责

遵守 [TEACHING_PROTOCOL.md](TEACHING_PROTOCOL.md)：
- 用中文教学。
- 先给结论和关键依据，再解释。
- 不跳过前置知识。
- 不一次性倾倒大量内容。
- 先让学习者尝试，再按层级提供提示。
- 代码必须能运行，版本和 API 必须核实。
- 区分事实、假设和待验证内容。
- 不把 AI 生成代码等同于学习者掌握。
- 不以聊天长度或课程数量代替能力验收。

## 7. 新对话启动提示词

直接复制 [NEW_CHAT_PROMPT.md](NEW_CHAT_PROMPT.md) 中的提示词即可。
