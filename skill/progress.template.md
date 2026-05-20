# 学习进度档案

> **动态文件**。Agent 在 study/mock/debrief 时增量更新，**永远不要覆盖**。
> 格式：每行一个考点。状态符号见下。
> 字段：`[状态] DayN-序号 | 考点名 | 自评 X/5 | Mock 验证 Y/5 | 最近一次：YYYY-MM-DD | 备注`
>
> 状态符号：
> - ⬜ 未开始
> - 🔄 学习中（已学但未自评 / 自评 ≤ 3）
> - ⚠️ 薄弱（与 weak-points.md 同步，需要补强）
> - ✅ 已掌握（自评 ≥ 4 且 Mock 验证 ≥ 4）

## 当前焦点

**今日**：Day 0（未开始）
**今日考点**：—
**最近自评**：—
**目标面试日**：（未设定，可告诉 Agent："目标面试日是 YYYY-MM-DD"）

## 考点全量列表（按 30 天大纲展开）

### Week 1 · Agent 架构核心
- ⬜ Day1-1 | 意图识别体系（定义/冷启动/评测） | 自评 -/5 | Mock -/5 | — |
- ⬜ Day1-2 | Slot Filling 槽位填充 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day2-1 | Query 改写（纠错/补全/重写） | 自评 -/5 | Mock -/5 | — |
- ⬜ Day2-2 | 多轮上下文承接 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day3-1 | 上下文压缩与截断（滑窗/摘要/LLMLingua） | 自评 -/5 | Mock -/5 | — |
- ⬜ Day3-2 | Progressive Disclosure / Just-in-Time Context Injection | 自评 -/5 | Mock -/5 | — |
- ⬜ Day4-1 | 短期 vs 长期记忆架构 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day4-2 | 主流方案：MemGPT / Mem0 / Letta / Zep | 自评 -/5 | Mock -/5 | — |
- ⬜ Day5-1 | Tool Selection 工具描述设计 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day5-2 | 工具数量爆炸的召回策略 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day6-1 | ReAct 框架 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day6-2 | Plan-and-Solve / Tree of Thoughts | 自评 -/5 | Mock -/5 | — |
- ⬜ Day6-3 | 反思 / 计划修正 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day7-1 | MCP 协议深入 | 自评 -/5 | Mock -/5 | — |

### Week 2 · 大模型策略产品核心
- ⬜ Day8-1 | 离线 eval vs 在线 AB | 自评 -/5 | Mock -/5 | — |
- ⬜ Day8-2 | LLM-as-Judge | 自评 -/5 | Mock -/5 | — |
- ⬜ Day8-3 | 人工标注体系 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day9-1 | Badcase 归因方法论 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day10-1 | 数据飞轮 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day10-2 | 标注体系治理 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day11-1 | RAG 召回（向量/BM25/混合） | 自评 -/5 | Mock -/5 | — |
- ⬜ Day11-2 | RAG 排序 / Reranker | 自评 -/5 | Mock -/5 | — |
- ⬜ Day11-3 | RAG 引用与归因 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day11-4 | RAG 评测 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day12-1 | 幻觉根因与缓解 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day13-1 | SFT | 自评 -/5 | Mock -/5 | — |
- ⬜ Day13-2 | RLHF | 自评 -/5 | Mock -/5 | — |
- ⬜ Day13-3 | DPO | 自评 -/5 | Mock -/5 | — |
- ⬜ Day13-4 | Constitutional AI / RLAIF | 自评 -/5 | Mock -/5 | — |
- ⬜ Day14-1 | 指标体系：满意度 / 采纳率 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day14-2 | 指标体系：留存 / Token 经济性 / 首字时延 | 自评 -/5 | Mock -/5 | — |

### Week 3 · 多 Agent + 工程权衡
- ⬜ Day15-1 | Supervisor 编排 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day15-2 | Hierarchical 编排 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day15-3 | Swarm / 黑板模式 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day16-1 | 长任务 / 异步任务 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day16-2 | 错误恢复与重试 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day17-1 | 小模型路由 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day17-2 | KV Cache / 缓存策略 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day17-3 | Prompt 压缩 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day18-1 | 流式输出 / 首字时延 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day18-2 | 等待态用户体验设计 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day19-1 | Prompt Injection | 自评 -/5 | Mock -/5 | — |
- ⬜ Day19-2 | 越狱与拒答策略 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day19-3 | 数据泄漏与权限隔离 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day20-1 | 低代码 Agent 平台产品设计 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day21-1 | Trace-level Evaluation | 自评 -/5 | Mock -/5 | — |
- ⬜ Day21-2 | 端到端任务完成率 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day21-3 | 人工评测流程 | 自评 -/5 | Mock -/5 | — |

### Week 4 · 数据科学补强 + 商业化
- ⬜ Day22-1 | AB 测试基础（功效/样本量/多重比较） | 自评 -/5 | Mock -/5 | — |
- ⬜ Day22-2 | GhostAds 增量测试 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day23-1 | Uplift Model（S/T/X-Learner） | 自评 -/5 | Mock -/5 | — |
- ⬜ Day23-2 | 因果推断基础 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day24-1 | DID 双重差分 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day24-2 | PSM 倾向得分匹配 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day24-3 | IV 工具变量 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day25-1 | 流量价值模型与归因 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day26-1 | vLLM / 推理优化 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day26-2 | KV Cache 原理 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day26-3 | 量化（INT8 / INT4） | 自评 -/5 | Mock -/5 | — |
- ⬜ Day27-1 | 行业最新动态（Cursor / Devin / Manus） | 自评 -/5 | Mock -/5 | — |
- ⬜ Day28-1 | 终面架构题模拟 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day28-2 | 终面业务题模拟 | 自评 -/5 | Mock -/5 | — |
- ⬜ Day28-3 | 终面价值观题模拟 | 自评 -/5 | Mock -/5 | — |

## 学习日志（倒序，最新在前）

_（暂无。第一次 /study 完成后由 Agent 追加。）_

---

## Agent 更新规则（必读）

1. **学习模式结尾**：问"今天这些考点自评 1-5 分？" → 用 Edit 工具更新对应行的"自评" + 把 YYYY-MM-DD 写到"最近一次"；并在底部学习日志追加一行。
2. **状态机**：
   - 自评首次写入 → 状态从 ⬜ 改为 🔄
   - 自评 ≤3 → 状态改为 ⚠️ + 同步写 `weak-points.md`
   - 自评 ≥4 且 Mock ≥4 → 状态改为 ✅
3. **Mock 答对**：更新对应考点的 Mock 字段。
4. **Debrief 暴露薄弱**：状态改为 ⚠️，Mock 字段降分。
5. **"当前焦点"区块**：每次学习开头/结尾刷新"今日"、"今日考点"、"最近自评"。
6. **永远用 Edit 工具增量改**，不要 Write 覆盖整个文件。
