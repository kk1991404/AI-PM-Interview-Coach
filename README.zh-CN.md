# AI PM Interview Coach

[English](README.md) · **中文**

> 一个跑在 Claude Code 里的私人 AI 产品经理面试教练。学习 / Mock / 实战陪面 / 复盘 一站式，按你自己的简历项目锚点出题、按行业标准术语纠偏。

![screenshot](docs/img/dashboard.png)

## Why

市面上多数面试教练只会泛泛而谈，本项目专为**AI 产品 / Agent / MAAS / 大模型策略**方向求职者打造，具备：

- **项目锚点出题**：解析你的简历，把每个考点和你的真实项目对齐
- **资深面试官风格 Mock**：追问 2-4 轮、击穿假大空、不安慰不圆场
- **实战陪面**：副屏开着，面试官提问后口述给 Agent，5-8 秒给结构化大纲
- **复盘 + 薄弱档**：录音转写或口述回忆，自动归类薄弱点、动态更新进度
- **学习卡 slides 风格**：基于 frontend-slides 体系生成可视化学习材料
- **微信推送（可选）**：通过 Server酱 把每日推荐 / 学习卡就绪通知推到微信
- **思维导图复盘**：累积已学考点、薄弱点、本周推荐生成一张可书签的 HTML

## Features

| 模式 | 触发 | 用途 |
|---|---|---|
| 学习模式 | `/study` | 按 30 天大纲推进，每日 2 个考点 + 速答 + 整合 + 自评 |
| Mock 模式 | `/mock` | 资深面试官风格深挖追问 + 单题复盘 + 汇总打分 |
| 实战陪面 | `/live` | 副屏待命，5-8 秒输出大纲帮你应战 |
| 面试复盘 | `/debrief` | 粘录音转写 / 口述回忆 → 逐题复盘 + 写薄弱档 |
| 进度仪表盘 | `/progress` | 总览 + 本周聚焦 + Top 3 薄弱 + 下一步推荐 |
| 累积复习 | `/recap` | 打开累积思维导图 HTML（每次 study 结束自动更新） |

## Quick Start（3 步）

```bash
# 1. clone
git clone https://github.com/<your-fork>/ai-pm-interview-coach.git
cd ai-pm-interview-coach

# 2. install（拷贝 skill/commands/bin 到 ~/.claude 和 ~/.local/bin）
bash install.sh

# 3. 在 Claude Code 里跑 /setup 完成首次引导（5 分钟）
```

详细上手见 [docs/quickstart.md](docs/quickstart.md)。

## Dependencies

- **必需**：macOS、[Claude Code](https://claude.com/claude-code)、`jq`、`curl`
- **可选**：[Server酱](https://sct.ftqq.com/)（微信推送）、`sox` + `whisper-cpp`（高质量录音转写）
- **听写**：macOS Sonoma 内置听写（双击 Control 触发）

## 项目结构

```
ai-pm-interview-coach/
├── skill/              # 面试教练核心 skill（SKILL.md + 知识库 + 模板）
├── commands/           # /setup /study /mock /live /debrief /progress /recap
├── bin/                # coach-notify / coach-daily-push / coach-statusline / dict / prog
├── launchd/            # 每日推送的 launchd plist 模板
├── docs/               # quickstart / customization / architecture
├── install.sh          # 一键安装
└── uninstall.sh        # 卸载（保留你的 progress / weak-points / profile）
```

## 自定义

- 修改 30 天大纲 / 加考点 / 换通知渠道（如 PushPlus）：见 [docs/customization.md](docs/customization.md)
- 系统架构 + 数据流图：见 [docs/architecture.md](docs/architecture.md)

## License

MIT — 见 [LICENSE](LICENSE)。

## 贡献

欢迎 PR：新岗位画像、更多考点、其他推送渠道、Linux 适配等。
