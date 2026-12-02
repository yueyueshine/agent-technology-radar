# Agent Technology Radar — 周报 — 2026-12-02

> 生态注意力视角。环 = 生态注意力的成熟度，不是「该不该用」。

窗口 336h · 输入 150 signal · 未归类 85 / 150（56.7%）

## 环的移动

对比基线：2026-11-30T19:13:47.313Z

- tool-and-protocol：试用中 → 待观察（动量 +1.00，源 2）
- inference-and-cost：沉寂 → 已确立（动量 +0.00，源 3）
- dev-tooling：沉寂 → 已确立（动量 +0.29，源 7）
- safety-and-governance：沉寂 → 试用中（动量 +0.60，源 3）

## 扇区全貌

### 已确立（adopt）

#### inference-and-cost —— 推理与成本

3 个独立源 · 4 个事件（近 2 / 远 2）· 动量 +0.00

覆盖广（3 个独立源）、动量持平 —— 生态已收敛，处于稳定期。

- **NVIDIA Expands Its Genesis Mission Work With New Fusion Technology to Advance Discovery of New Energy Sources** — rss:nvidia-blog · https://blogs.nvidia.com/blog/genesis-mission-fusion-research/
- **NVIDIA Strengthens US Quantum Leadership With Groq 3 LPX Breakthrough in Quantum Error Correction** — rss:nvidia-blog · https://blogs.nvidia.com/blog/us-quantum-groq-3-lpx-error-correction/
- **Hill-climbing Inkling 2 Mini inference on one RTX PRO 6000** — rss:huggingface-blog · https://huggingface.co/blog/inkling-2-mini-inference-hillclimb
- **Combatting adversarial distillation** — rss:openai-news · https://openai.com/index/combatting-adversarial-distillation

#### dev-tooling —— 开发者工具与实践

7 个独立源 · 14 个事件（近 9 / 远 5）· 动量 +0.29

覆盖广（7 个独立源）、动量温和为正（+0.29）—— 生态已收敛且仍在缓升。

- **0.173.0** — github:openai-codex · https://github.com/openai/codex/releases/tag/rust-v0.173.0
- **Targeted organization model rules are closing down** — rss:github-copilot-changelog · https://blog.github.com/changelog/2026-12-01-deprecation-of-org-model-targeting-rules-preview/
- **The GitHub command palette, rebuilt** — rss:github-copilot-changelog · https://blog.github.com/changelog/2026-12-01-a-rebuilt-command-palette-is-now-generally-available/
- **v2.1.333** — github:anthropic-claude-code · https://github.com/anthropics/claude-code/releases/tag/v2.1.333
- **Automation and more in GitHub Copilot for JetBrains** — rss:github-copilot-changelog · https://blog.github.com/changelog/2026-11-30-automation-and-more-in-github-copilot-for-jetbrains/
- 还有 9 条

### 试用中（trial）

#### safety-and-governance —— 安全与治理

3 个独立源 · 5 个事件（近 4 / 远 1）· 动量 +0.60

覆盖达标（3 个独立源）且动量急升（+0.60）—— 共识形成前的活跃试验期。

- **[AINews] Amazon Ergo 1.1T-A55B: new US Open Weights Leader... beating Thinky?** — rss:latent-space · https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/
- **Deprecating redirect URI fragments for OAuth and GitHub Apps** — rss:github-copilot-changelog · https://blog.github.com/changelog/2026-11-30-deprecating-redirect-uri-fragments-for-oauth-and-github-apps/
- **Smart Biz iT builds a cyber coach for small businesses with dots** — rss:openai-news · https://openai.com/business/customer-stories/smart-biz-it-dots
- **People must remain in control of the future** — rss:openai-news · https://openai.com/index/people-must-remain-in-control-of-the-future
- **Managing frontier AI risk: From training to deployment** — rss:openai-news · https://openai.com/index/managing-frontier-ai-risk

### 待观察（assess）

#### agent-framework —— Agent 框架与编排

1 个独立源 · 1 个事件（近 1 / 远 0）· 动量 +1.00

有升势（+1.00）但独立源偏少（仅 1 个）—— 只够放进观察位。

- **Swarms, Flocks, Gangs: How to build, train, and evaluate multi-agent systems** — rss:huggingface-blog · https://huggingface.co/blog/training-swarms

#### tool-and-protocol —— 工具与协议

2 个独立源 · 2 个事件（近 2 / 远 0）· 动量 +1.00

有升势（+1.00）但独立源偏少（仅 2 个）—— 只够放进观察位。

- **v2.6.0** — github:mcp-servers · https://github.com/modelcontextprotocol/servers/releases/tag/v2.6.0
- **datasette-mcp 0.4** — rss:simon-willison · https://simonwillison.net/2026/Nov/27/datasette-mcp/

### 沉寂（hold）

#### model-capability —— 模型能力与发布

10 个独立源 · 29 个事件（近 13 / 远 16）· 动量 -0.10

动量转负（-0.10，10 个源）—— 注意力在退。

- **Release v0.29.2** — github:qwen-code · https://github.com/QwenLM/qwen-code/releases/tag/v0.29.2
- **How Gemini 4 Put Google DeepMind Back at the Frontier — Melvin Johnson & Omar Sanseviero** — rss:latent-space · https://latent.space/p/how_gemini_4_put_google_deepmind_back_at_the_frontier_melvin_johnson_omar_sanseviero/
- **Quoting Josh Dunsterville** — rss:simon-willison · https://simonwillison.net/2026/Dec/1/josh-dunsterville/
- **NVIDIA GeoNeMo Helps Developers Build Agents to Speed Geospatial Intelligence from Earth to Orbit** — rss:nvidia-blog · https://blogs.nvidia.com/blog/geonemo-open-toolkit/
- **Claude Opus 4.8 (fast) deprecated on November 30, 2026** — rss:github-copilot-changelog · https://blog.github.com/changelog/2026-11-30-claude-opus-4-8-fast-deprecated-on-november-30-2026/
- 还有 24 条

#### context-and-memory —— 上下文与记忆

0 个独立源 · 0 个事件（近 0 / 远 0）· 动量 n/a

窗口内无任何活动。


#### product-and-business —— 产品与商业

4 个独立源 · 7 个事件（近 3 / 远 4）· 动量 -0.14

动量转负（-0.14，4 个源）—— 注意力在退。

- **Upcoming GitHub platform limits protect the customer experience** — rss:github-copilot-changelog · https://blog.github.com/changelog/2026-12-01-upcoming-github-platform-updates-to-protect-the-customer-experience/
- **NVIDIA and AWS Bring Vera Rubin to General Availability on Amazon EC2, Advancing Agentic and Physical AI** — rss:nvidia-blog · https://blogs.nvidia.com/blog/aws-vera-rubin-general-availability-amazon-ec2-agentic-physical-ai/
- **OpenAI and AWS expand partnership at re:Invent** — rss:openai-news · https://openai.com/index/openai-aws-reinvent-2026
- **[AINews] Jensen Is Back! and OpenAI Shows Its Pretraining Curve, joined by Microsoft** — rss:latent-space · https://latent.space/p/ainews-jensen-is-back-and-openai-shows-its-pretraining-curve-joined-by-microsoft/
- **[AINews] Anthropic successfully completes largest IPO in history, valued at $1.5T** — rss:latent-space · https://latent.space/p/ainews-anthropic-successfully-completes-largest-ipo-in-history-valued-at-1-5t/
- 还有 2 条

#### eval-and-benchmark —— 评测与基准

3 个独立源 · 3 个事件（近 1 / 远 2）· 动量 -0.33

动量转负（-0.33，3 个源）—— 注意力在退。

- **How Canva Competes in the AI Era: Models, Evals & MCP** — rss:latent-space · https://latent.space/p/canva/
- **Import AI 482: Huawei kernel benchmarks; airborne drone detection; and a national lab’s AI science benchmark** — rss:import-ai · https://jack-clark.net/2026/11/23/import-ai-482-huawei-kernel-benchmarks-airborne-drone-detection-and-a-national-labs-ai-science-benchmark/
- **Lessons from 12 Evals: Where They Break and What to Measure Instead** — rss:eugene-yan · https://eugeneyan.com/writing/public-evals

## 健康指标

未归类 85 / 150（56.7%）

---

<!-- digest v1 · radar v1 · taxonomy v1 · generated 2026-12-02T02:30:43.000Z · src 2026-12-02T02:30:43.453Z -->

*Generated through the Follow Builders skill: https://github.com/yueyueshine/agent-technology-radar*
