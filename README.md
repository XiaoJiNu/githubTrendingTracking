# GitHub Trending 每日追踪

每天自动抓取 [GitHub Trending](https://github.com/trending) Top 20，一句话速览 + 分类索引，帮你 1 分钟掌握当日流行仓库。

## 快速入口

- 📅 每日日报：[`daily/`](./daily) （按日期命名，如 `daily/2026-10-15.md`）
- 🗂 分类索引：[`categories.md`](./categories.md) （按用途归类，找工具直接查这里）

<!-- LATEST:START -->
### 最新一期 · 2026-12-28

- [Thysrael/Horizon](https://github.com/Thysrael/Horizon) — 📡 Your personal AI news radar. Less noise, more signal. | 用 AI 构建你专属的新闻雷达
- [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) — Agent skills that turn a request into 2D game art: characters, moves, maps, and now whole games you can play in the browser.
- [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) — Give your AI agent eyes to see the entire internet. Read & search Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu — one CLI, zero API fees.
- [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills) — Claude skills for LinkedIn. 12 Claude Code and Codex skills that write human-sounding LinkedIn posts, craft comments that get noticed, analyze your feed, and build a publishing cadence, all from your terminal. Content engineering by Creative Content Crafts. MIT.
- [google/or-tools](https://github.com/google/or-tools) — Google's Operations Research tools:
- [opendatalab/MinerU](https://github.com/opendatalab/MinerU) — Transforms complex documents like PDFs and Office docs into LLM-ready markdown/JSON for your Agentic workflows.
- [google-gemini/demolab](https://github.com/google-gemini/demolab) — Skills, prompts, and scripts used to build and reproduce Gemini model demos
- [openai/whisper](https://github.com/openai/whisper) — Robust Speech Recognition via Large-Scale Weak Supervision
- [yushui2022/Moltskin-Browser](https://github.com/yushui2022/Moltskin-Browser) — Open-source anti-detect fingerprint browser built on patched Chromium — isolated profiles, proxies & local runtime for AI agents (Claude, GPT/Codex, Antigravity & MCP).
- [HeyPuter/everything](https://github.com/HeyPuter/everything) — We're rebuilding and open-sourcing the world’s software from scratch.

> 完整 Top 13 见 [当日日报](daily/2026-12-28.md)，分类索引见 [categories.md](categories.md)。
<!-- LATEST:END -->

## 内容设计（为什么这样组织）

| 设计 | 目的 |
| --- | --- |
| 每日只取 Top 20 | 控制信息量，避免阅读负担 |
| 每个仓库一句话简介 | 快速判断是否值得深入了解 |
| 按类别分组展示 | 同类项目可横向对比 |
| 分类索引去重（只保留最近上榜） | 索引不随时间膨胀，永远是「能用的清单」 |
| 原始数据存 `data/repos.json` | 便于后续做周报/趋势分析 |

## 分类说明

固定 9 个类别，规则自动归类：

🤖 AI / 机器学习 · 🛠 开发工具 · 🌐 Web 开发 · ⚙️ 系统 / 底层 · 📊 数据 / 爬虫 · 🔒 安全 · 📱 移动开发 · 📚 学习资源 · 📦 其他（兜底）

## 自动化

GitHub Actions 每天北京时间约 9:00（UTC 01:00）自动运行：

1. 抓取 GitHub Trending；
2. 生成当日日报 `daily/YYYY-MM-DD.md`；
3. 更新分类索引与本 README 的「最新一期」区块；
4. 有变化则自动提交，Watch 本仓库即可收到更新通知。

也可在 Actions 页面手动触发 **Daily Trending Update** 立即更新。
