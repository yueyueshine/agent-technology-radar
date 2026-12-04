# Agent Technology Radar — 周报 — 2026-12-04

> 生态注意力视角。环 = 生态注意力的成熟度，不是「该不该用」。

窗口 336h · 输入 157 signal · 未归类 85 / 157（54.1%）

## 环的移动

对比基线：2026-12-03T07:21:52.004Z

- model-capability：沉寂 → 已确立（动量 +0.27，源 10）
- inference-and-cost：已确立 → 试用中（动量 +0.50，源 3）
- product-and-business：已确立 → 试用中（动量 +0.67，源 4）
- safety-and-governance：试用中 → 待观察（动量 +1.00，源 2）

## 扇区全貌

### 已确立（adopt）

#### model-capability —— 模型能力与发布

10 个独立源 · 33 个事件（近 21 / 远 12）· 动量 +0.27

覆盖广（10 个独立源）、动量温和为正（+0.27）—— 生态已收敛且仍在缓升。

- **Release v0.72.0** — github:gemini-cli · https://github.com/google-gemini/gemini-cli/releases/tag/v0.72.0
- **Deep Dive on Grok Bot 1.0 — Lauren Tan & Matt Palmer, SpaceXSI** — rss:latent-space · https://latent.space/p/deep_dive_on_grok_bot_1_0_lauren_tan_matt_palmer_spacexsi/
- **SDK TypeScript Release v0.1.45** — github:qwen-code · https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.45
- **Welcome Qwen 4: Cutting-edge intelligence on-device** — rss:huggingface-blog · https://huggingface.co/blog/qwen4
- **NVIDIA’s Gilad Shainer: The Network Connects Racks of Servers Into ‘One Computer’** — rss:nvidia-blog · https://blogs.nvidia.com/blog/gtc-washington-dc-gilad-shainer/
- 还有 28 条

#### eval-and-benchmark —— 评测与基准

4 个独立源 · 4 个事件（近 2 / 远 2）· 动量 +0.00

覆盖广（4 个独立源）、动量持平 —— 生态已收敛，处于稳定期。

- **Voice Code Bench joins the Open ASR Leaderboard** — rss:huggingface-blog · https://huggingface.co/blog/voice-code-bench
- **How Canva Competes in the AI Era: Models, Evals & MCP** — rss:latent-space · https://latent.space/p/canva/
- **Import AI 482: Huawei kernel benchmarks; airborne drone detection; and a national lab’s AI science benchmark** — rss:import-ai · https://jack-clark.net/2026/11/23/import-ai-482-huawei-kernel-benchmarks-airborne-drone-detection-and-a-national-labs-ai-science-benchmark/
- **Lessons from 12 Evals: Where They Break and What to Measure Instead** — rss:eugene-yan · https://eugeneyan.com/writing/public-evals

### 试用中（trial）

#### tool-and-protocol —— 工具与协议

4 个独立源 · 4 个事件（近 3 / 远 1）· 动量 +0.50

覆盖达标（4 个独立源）且动量急升（+0.50）—— 共识形成前的活跃试验期。

- **CodeQL 2.27.5/6 improves precision and updates bundled JDK** — rss:github-copilot-changelog · https://blog.github.com/changelog/2026-12-04-codeql-2-27-5-6-improves-precision-and-updates-bundled-jdk/
- **langchain-openai==1.8.6** — github:langchain · https://github.com/langchain-ai/langchain/releases/tag/langchain-openai%3D%3D1.8.6
- **v2.1.335** — github:anthropic-claude-code · https://github.com/anthropics/claude-code/releases/tag/v2.1.335
- **datasette-mcp 0.4** — rss:simon-willison · https://simonwillison.net/2026/Nov/27/datasette-mcp/

#### inference-and-cost —— 推理与成本

3 个独立源 · 4 个事件（近 3 / 远 1）· 动量 +0.50

覆盖达标（3 个独立源）且动量急升（+0.50）—— 共识形成前的活跃试验期。

- **FastFrames: Video Generation at Interactive Latency** — rss:apple-ml · https://machinelearning.apple.com/research/fastframes-video-generation
- **NVIDIA Expands Its Genesis Mission Work With New Fusion Technology to Advance Discovery of New Energy Sources** — rss:nvidia-blog · https://blogs.nvidia.com/blog/genesis-mission-fusion-research/
- **NVIDIA Strengthens US Quantum Leadership With Groq 3 LPX Breakthrough in Quantum Error Correction** — rss:nvidia-blog · https://blogs.nvidia.com/blog/us-quantum-groq-3-lpx-error-correction/
- **Hill-climbing Inkling 2 Mini inference on one RTX PRO 6000** — rss:huggingface-blog · https://huggingface.co/blog/inkling-2-mini-inference-hillclimb

#### dev-tooling —— 开发者工具与实践

7 个独立源 · 13 个事件（近 11 / 远 2）· 动量 +0.69

覆盖达标（7 个独立源）且动量急升（+0.69）—— 共识形成前的活跃试验期。

- **0.174.0** — github:openai-codex · https://github.com/openai/codex/releases/tag/rust-v0.174.0
- **GitHub Copilot server-to-server authentication is now generally available** — rss:github-copilot-changelog · https://blog.github.com/changelog/2026-12-03-github-copilot-server-to-server-authentication-is-now-generally-available/
- **Pull request Overview updates for comments and reviews** — rss:github-copilot-changelog · https://blog.github.com/changelog/2026-12-03-pull-request-overview-page-improvements-nov-16-30-public-preview/
- **Copilot code review: Dependency vulnerability and license compliance scans** — rss:github-copilot-changelog · https://blog.github.com/changelog/2026-12-03-copilot-code-review-dependency-scans/
- **v2.1.336** — github:anthropic-claude-code · https://github.com/anthropics/claude-code/releases/tag/v2.1.336
- 还有 8 条

#### product-and-business —— 产品与商业

4 个独立源 · 6 个事件（近 5 / 远 1）· 动量 +0.67

覆盖达标（4 个独立源）且动量急升（+0.67）—— 共识形成前的活跃试验期。

- **[AINews] Bots drive Cognition to $78B, Baseten at $30B — Bots are Hot!** — rss:latent-space · https://latent.space/p/ainews-bots-drive-cognition-to-78b-baseten-at-30b-bots-are-hot/
- **Amazon Ergo 1.1T Architecture Notes** — rss:sebastian-raschka · https://sebastianraschka.com/blog/2026/amazon-ergo-1-1t-architecture-notes.html
- **OpenAI and Salesforce expand partnership to bring Salesforce workflows to ChatGPT and dots** — rss:openai-news · https://openai.com/index/expanding-our-salesforce-partnership
- **NVIDIA and AWS Bring Vera Rubin to General Availability on Amazon EC2, Advancing Agentic and Physical AI** — rss:nvidia-blog · https://blogs.nvidia.com/blog/aws-vera-rubin-general-availability-amazon-ec2-agentic-physical-ai/
- **OpenAI and AWS expand partnership at re:Invent** — rss:openai-news · https://openai.com/index/openai-aws-reinvent-2026
- 还有 1 条

### 待观察（assess）

#### safety-and-governance —— 安全与治理

2 个独立源 · 5 个事件（近 5 / 远 0）· 动量 +1.00

有升势（+1.00）但独立源偏少（仅 2 个）—— 只够放进观察位。

- **Intuit and OpenAI build NightFalcon to secure complex workflows** — rss:openai-news · https://openai.com/business/customer-stories/intuit
- **How we measure alignment** — rss:openai-news · https://openai.com/index/how-we-measure-alignment
- **[AINews] Amazon Ergo 1.1T-A55B: new US Open Weights Leader... beating Thinky?** — rss:latent-space · https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/
- **Smart Biz iT builds a cyber coach for small businesses with dots** — rss:openai-news · https://openai.com/business/customer-stories/smart-biz-it-dots
- **People must remain in control of the future** — rss:openai-news · https://openai.com/index/people-must-remain-in-control-of-the-future

### 沉寂（hold）

#### agent-framework —— Agent 框架与编排

1 个独立源 · 1 个事件（近 0 / 远 1）· 动量 -1.00

动量转负（-1.00，1 个源）—— 注意力在退。

- **Swarms, Flocks, Gangs: How to build, train, and evaluate multi-agent systems** — rss:huggingface-blog · https://huggingface.co/blog/training-swarms

#### context-and-memory —— 上下文与记忆

0 个独立源 · 0 个事件（近 0 / 远 0）· 动量 n/a

窗口内无任何活动。


## 健康指标

未归类 85 / 157（54.1%）

---

<!-- digest v1 · radar v1 · taxonomy v1 · generated 2026-12-04T14:51:14.000Z · src 2026-12-04T14:51:14.152Z -->

*Generated through the Follow Builders skill: https://github.com/yueyueshine/agent-technology-radar*
