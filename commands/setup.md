---
description: 首次使用引导 — 5 分钟完成简历解析、项目锚定、推送配置、学习风格选择
---

# Interview Coach · 首次引导 Setup

读取以下文件了解系统设计：

@$HOME/.claude/skills/interview-coach/SKILL.md
@$HOME/.claude/skills/interview-coach/knowledge-base.md

然后**严格按以下 11 步引导用户完成首次配置**。每一步做完后给一句话总结让用户确认，再进下一步。**不要并行，不要跳步**。

---

## 步骤 1 · 欢迎 + 环境检查

输出：
> 欢迎使用 AI PM Interview Coach。这是一次性 5 分钟引导，之后所有 study/mock/live 都基于这次配置跑。

用 `Bash` 跑：
```bash
echo "--- 环境检查 ---"
sw_vers 2>/dev/null | grep -E 'ProductName|ProductVersion' || echo "(非 macOS)"
command -v jq && echo "✓ jq" || echo "✗ jq (brew install jq)"
command -v curl && echo "✓ curl" || echo "✗ curl"
command -v open && echo "✓ open" || echo "✗ open (macOS only)"
```

如果缺 jq，提示 `brew install jq` 但不阻断（推送脚本会用到）。

提示用户：「macOS 听写权限：稍后 /study 时会自动用 dict 触发听写。如果还没开过听写，可以现在跑 `dict setup` 一次性配置。」

---

## 步骤 2 · 目标岗位选择

问：
> 你的求职方向是？
> 1. 大模型策略产品（字节豆包 / 通义 / Kimi / 智谱方向）
> 2. MAAS Agent（Coze / Dify / 百炼 / 元器方向）
> 3. 业务+AI（业务线 AI 落地）
> 4. 混合（多方向并行投递）

记下选择，用于后续 profile.md 的「求职方向」区块。

---

## 步骤 3 · 目标面试日期（可选）

问：
> 有目标面试日吗？格式 YYYY-MM-DD。不知道就回 skip。

记下日期或 skip，待会儿写进 progress.md 的「目标面试日」字段。

---

## 步骤 4 · 简历输入

问：
> 怎么给我你的简历？
> A. 直接粘贴简历文本到对话（推荐 · 最快）
> B. 我把 PDF 放到 `~/.claude/skills/interview-coach/uploads/resume.pdf`，你用 PDF skill 解析

**选 A**：用户粘贴 → 直接进步骤 5。
**选 B**：让用户先放文件，然后用 `anthropic-skills:pdf` skill 读取 `~/.claude/skills/interview-coach/uploads/resume.pdf`。读不到提示用户检查路径。

---

## 步骤 5 · 简历解析 → 写 profile.md

基于简历内容，**用 Edit 工具更新** `~/.claude/skills/interview-coach/profile.md`（已由 install.sh 从 profile.template.md 拷贝过去）：

1. 填「基本信息」（姓名 / 年限 / 当前定位 / 教育 / 英文 / 认证）
2. 「求职方向」用步骤 2 的选择
3. 「项目关键词索引」：从简历提取 3-6 个项目，**自动编号** `{P1}`/`{P2}`...（最相关的标 ⭐ 核心项目）
   - 每个项目：公司 · 项目名 · 时间段 · 团队规模（可省） · 3-5 个关键动作 + 量化结果
   - **强制保留所有数字**（GMV / ROI / +X% / 人数等 — 这些是面试硬通货）
4. 「已识别的面试软肋」：基于简历推断（如：术语映射差 / DS 细节生疏 / 大模型术语储备不足 等）
5. 「候选人独有优势」：基于简历推断 2-3 条稀缺组合

写完后展示一份摘要给用户：「{P1}=X / {P2}=Y / ... 软肋 N 条 / 优势 M 条 — 哪里要修改？回 ok 通过 / 直接说改什么」

---

## 步骤 6 · 项目锚定

问：
> 上面 N 个项目，哪 3-4 个作为 Mock 主力？（这些项目会在每道题里被反复用，建议选最相关 + 数据最硬 + 故事最完整的）

用户选完，**用 Edit 工具**在 profile.md「重点锚定项目」区块写入选中的编号。

---

## 步骤 7 · Server酱配置（可选）

问：
> 要开微信推送吗？（学习卡就绪 / 每日推荐会推到你微信）
> - 有 Server酱 SendKey → 直接贴过来
> - 还没有 → 去 https://sct.ftqq.com/ 用微信扫码注册，复制 SendKey 回来
> - 不要 → 回 skip（之后随时可以加，跑脚本会自动降级）

如果给了 key：用 `Write` 写到 `~/.claude/skills/interview-coach/.env`，内容：
```
SCT_SENDKEY=<用户给的 key>
```

跑一次测试推送：
```bash
~/.local/bin/coach-notify "🎉 配置成功" "面试教练已就绪，明天 9 点开始每日推送"
```

如果跳过：明确告诉用户「推送已跳过 — coach-notify 检测不到 .env 会静默退出，不影响其他功能」。

---

## 步骤 8 · 学习卡视觉风格

问：
> 选一个学习卡视觉风格（之后所有 /study 生成的卡片都用它，可以随时改）：
> 1. Notebook Tabs（笔记本式 / 浅色 / 适合长时阅读 · 推荐）
> 2. Paper & Ink（极简纸感 / 浅色）
> 3. Dark Botanical（深色高级 / 适合晚上）
> 4. Swiss Modern（瑞士风 / 信息密度高）
> 5. Bold Signal（深色大字 / 戏剧感强）

用 `Write` 写到 `~/.claude/skills/interview-coach/.study-style`：
```
PRESET=<用户选的名字>
```

---

## 步骤 9 · 初始化 progress.md

progress.md 已由 install.sh 拷贝（来自 progress.template.md）。**用 Edit 工具**做以下个性化：

1. 「目标面试日」字段填步骤 3 的日期（或保留"未设定"）
2. 根据步骤 2 的目标岗位，把对应 Week 的考点放到「当前焦点」区块的下一步推荐里
   - 选「大模型策略」→ 推荐 Week 2 起步（Day 8-10）
   - 选「MAAS Agent」→ 推荐 Week 1 起步（Day 1-2）— 默认
   - 选「业务+AI」→ 推荐 Week 4 + Week 2 混合
   - 选「混合」→ Week 1 起步

---

## 步骤 10 · 启动每日推送（可选）

如果用户配了 Server酱（步骤 7 没 skip），提示：
> 想开每天 9 点的微信推送吗？跑这条：
> ```bash
> launchctl load ~/Library/LaunchAgents/com.coach-daily.plist
> ```
> 验证：`launchctl list | grep coach-daily`
> 关掉：`launchctl unload ~/Library/LaunchAgents/com.coach-daily.plist`

跑这条 install.sh 已经把 plist 放好了（替换过 `{{HOME}}`），用户自己决定是否 load。

---

## 步骤 11 · 完成

输出：
> ✅ 配置完成。从今天开始：
> - 跑 `/study` 开始第一天学习（按你目标岗位推荐了起点）
> - 跑 `/mock` 直接进 Mock 面试（默认 MAAS Agent 档）
> - 跑 `/progress` 看进度仪表盘
> - 面试当天跑 `/live`，面试结束跑 `/debrief`
>
> 状态栏会显示「今日进度 + 当前考点 + 自评 + 薄弱数」，不需要刷 progress 文件。

---

## 注意事项（你这个 agent 必读）

- **每一步做完都要让用户确认**，再进下一步。不要一口气全跑完。
- **profile.md 是用户专属信息**，写入前一定要先展示摘要让用户校对。
- **不要往 .env 里写假的 SCT_SENDKEY**。用户跳过就是跳过。
- 11 步不能跳。如果用户中途想退出，告诉他「下次跑 /setup 会从头开始 — 但 profile.md 已经写过的内容会保留（你用 Edit 不是 Write）」。
