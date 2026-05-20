# AI PM Interview Coach

**English** · [中文](README.zh-CN.md)

> A personal AI Product Manager interview coach that runs inside Claude Code. Study, mock, live-assist, and debrief in one place — questions anchored to your real resume projects, feedback aligned with industry-standard terminology.

![screenshot](docs/img/dashboard.png)

## Why

Most interview prep tools give generic advice. This one is purpose-built for candidates targeting **AI Product / Agent / MaaS / LLM Strategy PM** roles, with capabilities you won't find elsewhere:

- **Project-anchored questions**: parses your resume so every concept ties back to a real project you've shipped
- **Senior-interviewer Mock mode**: 2–4 rounds of follow-up drilling, calls out hand-waving, no consoling
- **Live interview assist**: keep it open on a second screen; dictate the interviewer's question and get a structured 3-layer outline in 5–8 seconds
- **Debrief + weak-point tracking**: paste a transcript or speak your recall — it auto-categorizes weaknesses and updates your progress
- **Slides-style study cards**: visually rich learning material via the `frontend-slides` skill (Mermaid mind-map, terminology cards, project anchors)
- **WeChat push (optional)**: daily study recommendations and "card ready" notifications via Server酱
- **Recap mind-map**: a cumulative bookmark-able HTML — all learned topics, weak points, and tomorrow's recommendation in one page

## Features

| Mode | Trigger | What it does |
|---|---|---|
| Study | `/study` | Walk the 30-day syllabus, 1–2 topics/day + speed quiz + integration question + self-rating |
| Mock | `/mock` | Senior-interviewer-style drilling, per-question debrief + final scorecard |
| Live | `/live` | On standby on your second screen; outputs a 3-layer outline in 5–8 seconds |
| Debrief | `/debrief` | Paste recording transcript or recall verbally → per-question review + weak-point sync |
| Progress | `/progress` | Dashboard: overview + weekly focus + Top 3 weak points + next-step recommendation |
| Recap | `/recap` | Open the cumulative review HTML (mind-map + learned + weak; auto-refreshed each session) |

## Quick Start (3 steps)

```bash
# 1. Clone
git clone https://github.com/<your-fork>/ai-pm-interview-coach.git
cd ai-pm-interview-coach

# 2. Install (copies skill/commands/bin to ~/.claude and ~/.local/bin)
bash install.sh

# 3. In Claude Code, run /setup for first-time onboarding (~5 minutes)
```

See [docs/quickstart.md](docs/quickstart.md) for the full walkthrough.

## Dependencies

- **Required**: macOS, [Claude Code](https://claude.com/claude-code), `jq`, `curl`
- **Optional**: [Server酱](https://sct.ftqq.com/) (WeChat push), `sox` + `whisper-cpp` (higher-quality recording transcription)
- **Dictation**: macOS Sonoma built-in dictation (double-tap Control)

## Project Layout

```
ai-pm-interview-coach/
├── skill/              # Core skill — SKILL.md, knowledge base, templates
├── commands/           # /setup /study /mock /live /debrief /progress /recap
├── bin/                # coach-notify / coach-daily-push / coach-statusline / dict / prog
├── launchd/            # Daily push launchd plist template
├── docs/               # quickstart / customization / architecture
├── install.sh          # One-shot installer
└── uninstall.sh        # Uninstaller (preserves your progress / weak-points / profile)
```

## How It Works

1. `/setup` parses your resume (pasted text or PDF) into `profile.md` — extracts projects as `{P1}…{Pn}`, asks for target role & timeline
2. `/study` picks today's topic (weak-priority > syllabus order), spawns a background agent to generate a slides-style HTML study card anchored to your projects
3. After viewing the card, you answer a speed quiz (voice-dictated) — graded on whether you hit the right terminology + cite a real project anchor
4. `/mock` drills you with industry-standard follow-up questions; weak points auto-sync to `weak-points.md`
5. `/recap` regenerates a cumulative HTML mind-map you can bookmark and re-open anytime

## Customization

- Edit the 30-day syllabus, add new topics, swap notification channel (PushPlus etc.): see [docs/customization.md](docs/customization.md)
- System architecture + data flow: see [docs/architecture.md](docs/architecture.md)

## License

MIT — see [LICENSE](LICENSE).

## Contributing

PRs welcome: new role profiles, additional concept entries, alternative push channels, Linux compatibility, etc.
