# GitHub Trending 每日追踪

每天自动抓取 [GitHub Trending](https://github.com/trending) Top 20，一句话速览 + 分类索引，帮你 1 分钟掌握当日流行仓库。

## 快速入口

- 📅 每日日报：[`daily/`](./daily) （按日期命名，如 `daily/2026-10-15.md`）
- 🗂 分类索引：[`categories.md`](./categories.md) （按用途归类，找工具直接查这里）

<!-- LATEST:START -->
### 最新一期 · 2026-12-18

- [openai/plugins](https://github.com/openai/plugins) — OpenAI Plugins
- [mattpocock/skills](https://github.com/mattpocock/skills) — Skills for Real Engineers. Straight from my .agents directory.
- [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) — from vibe coding to agentic engineering - practice makes claude perfect
- [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) — Skills for the Gemini API, SDK and model/agent interactions
- [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams) — A fast, native Microsoft Teams chat client.
- [gofiber/fiber](https://github.com/gofiber/fiber) — ⚡️ Express inspired web framework written in Go
- [commaai/openpilot](https://github.com/commaai/openpilot) — openpilot is an operating system for robotics. Currently, it upgrades the driver assistance system on 300+ supported cars.
- [aquasecurity/trivy](https://github.com/aquasecurity/trivy) — Find vulnerabilities, misconfigurations, secrets, SBOM in containers, Kubernetes, code repositories, clouds and more
- [Zaneris/passenger](https://github.com/Zaneris/passenger) — A free, open-source IDE for C# and .NET on Windows, macOS and Linux: step back debugging, Hot Reload, a CPU and memory profiler, database tools, live XAML previews, Godot games, Aspire and containers, and tools your AI coding agent can use.
- [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) — Autonomous Hacking Agent for Red Team

> 完整 Top 11 见 [当日日报](daily/2026-12-18.md)，分类索引见 [categories.md](categories.md)。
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
