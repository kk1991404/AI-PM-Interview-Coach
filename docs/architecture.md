# Architecture · 系统设计

## 数据流图

```
                ┌─────────────────────────────────────┐
                │   Claude Code (主对话)              │
                │                                     │
                │   /setup  /study  /mock  /live      │
                │   /debrief  /progress  /recap       │
                └────────────┬────────────────────────┘
                             │
              加载 skill + commands
                             │
                             ▼
        ┌────────────────────────────────────────┐
        │  ~/.claude/skills/interview-coach/     │
        │                                        │
        │  SKILL.md         （主指令）          │
        │  knowledge-base.md（考点矩阵 + 大纲）  │
        │  profile.md       ★ 用户私人数据      │
        │  weak-points.md   ★ 动态薄弱档        │
        │  progress.md      ★ 动态进度档        │
        │  .env             （推送 key，可选）   │
        │  .study-style     （视觉风格 preset）  │
        │  review.html      （累积复习材料）     │
        └────────┬───────────────────────────────┘
                 │
       Edit 增量更新 ★ 文件
                 │
                 ▼
        ┌────────────────────────────────────────┐
        │  ~/.local/bin/  (脚本层)               │
        │                                        │
        │  coach-statusline → Claude Code 状态栏 │
        │  coach-notify     → Server酱 → 微信    │
        │  coach-daily-push → launchd 每日 9 点  │
        │  dict             → macOS 听写         │
        │  prog             → 终端进度查看 CLI    │
        └────────┬───────────────────────────────┘
                 │
                 ▼
        ┌────────────────────────────────────────┐
        │  ~/Library/LaunchAgents/               │
        │  com.coach-daily.plist (每日 9:00)     │
        └────────────────────────────────────────┘
```

## 4 个核心文件作用

| 文件 | 性质 | 作用 | 谁更新 |
|---|---|---|---|
| `SKILL.md` | 静态 | Agent 主指令：四种模式 + 工作原则 + 流程 | 用户手动改 |
| `knowledge-base.md` | 静态 | 考点矩阵 / 30 天大纲 / 题库种子 / 模板 | 用户手动改 |
| `profile.md` | 半动态 | 候选人画像 + 项目锚点 `{P1}`~`{P6}` | /setup 写一次，之后偶尔改 |
| `progress.md` | 全动态 | 60+ 考点的状态机 + 学习日志 | Agent 每次 study/mock/debrief 增量改 |
| `weak-points.md` | 全动态 | 薄弱点 + 出现次数 + 最近表现 | Agent debrief / mock 时增量改 |

## Agent 调用关系

### Study 模式（最复杂）

```
主对话 Agent
  │
  ├─► 读 progress.md + weak-points.md → 选考点
  │
  ├─► 派后台子 agent #1 (general-purpose)
  │     └─► 读 frontend-slides skill + profile + knowledge-base
  │         生成学习卡 HTML → 写 $TMPDIR/coach-study-*.html
  │         open 浏览器
  │         coach-notify 推微信
  │
  ├─► 出速答题 → 调用 ~/.local/bin/dict (Bash 工具)
  │     用户口述 → Agent 判分
  │
  ├─► 深入讨论（如果用户提问）
  │     Agent 用 Edit 工具增量更新 progress.md
  │     （状态 ⬜→🔄、备注「提前覆盖」）
  │
  ├─► 出整合题 → dict 听写 → 判分
  │
  ├─► 收自评 → Edit 工具更新 progress.md
  │     （自评 ≤3 → 同步写 weak-points.md）
  │
  └─► 派后台子 agent #2 (general-purpose)
        └─► 读 progress + weak-points + knowledge-base
            生成累积复习思维导图 → 写 ~/.claude/skills/interview-coach/review.html
            open 浏览器
            coach-notify 推微信
```

### Live 模式（最快）

```
用户口述问题 (macOS 听写或 dict)
  │
  ▼
主对话 Agent (硬约束 5-8 秒输出)
  │
  ▼
固定模板输出：题目理解 / 大纲 3 层 / 必带项目 / 易踩坑 / 加分话术
```

不调子 agent，不调 Edit 工具，纯响应模式。

### Debrief 模式

```
用户粘录音转写 / 口述回忆
  │
  ▼
主对话 Agent
  ├─► 抽问题 → 逐题复盘
  ├─► 整体打分 → 薄弱归类
  └─► Edit 工具更新 weak-points.md + progress.md
        （已有考点出现次数 +1 / 新考点追加 / 权重重算）
```

## 关键设计原则

1. **静态 vs 动态分离**：`SKILL.md` / `knowledge-base.md` 是静态指令，可以放进 git；`profile.md` / `progress.md` / `weak-points.md` / `.env` / `review.html` 是动态用户数据，进 `.gitignore`。
2. **Edit 工具增量改**：所有动态档永远用 Edit，不用 Write。避免 LLM 失误覆盖大段历史。
3. **后台子 agent 异步生成**：学习卡 + 复习材料 HTML 生成耗时 60-90 秒，必须异步。子 agent 完成后用 coach-notify 推微信，主对话不阻塞。
4. **听写优先于打字**：所有需要用户输入答案的场景（速答题 / 整合题），主动调 `dict` 触发 macOS 听写，逼用户用「面试时的口语状态」回答。
5. **降级容忍**：`.env` 不存在 → coach-notify 静默退出。`progress.md` 不存在 → statusline 提示跑 /setup。每一层都允许"半装"。
6. **零依赖前端**：学习卡 / 复习材料用纯 HTML + CSS（无 JS / 无 CDN），保证离线可用、可书签。

## 扩展点

- **新模式**：在 `SKILL.md` 加「模式 E：...」+ 在 `commands/` 加对应 `.md`
- **新通知渠道**：改 `bin/coach-notify` 的 curl 调用（见 customization.md）
- **新岗位档**：在 `knowledge-base.md`「一、考点矩阵」加「档位 N」+ 调整大纲
- **新输入源（如 LinkedIn 简历）**：扩展 `commands/setup.md` 步骤 4
