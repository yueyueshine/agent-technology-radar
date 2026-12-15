# Agent Technology Radar — 周报 — 2026-12-15

> 生态注意力视角。环 = 生态注意力的成熟度，不是「该不该用」。

窗口 336h · 输入 197 signal · 未归类 100 / 197（50.8%）

## 环的移动

对比基线：2026-12-13T21:37:18.365Z

- inference-and-cost：已确立 → 沉寂（动量 -0.14，源 4）
- safety-and-governance：沉寂 → 已确立（动量 +0.25，源 6）

## 扇区全貌

### 已确立（adopt）

#### model-capability —— 模型能力与发布

13 个独立源 · 35 个事件（近 21 / 远 14）· 动量 +0.20

覆盖广（13 个独立源）、动量温和为正（+0.20）—— 生态已收敛且仍在缓升。

- **Release v0.29.10** — github:qwen-code · https://github.com/QwenLM/qwen-code/releases/tag/v0.29.10
- **Introducing GPT‑6.3 Astra** — rss:openai-news · https://openai.com/index/introducing-gpt-6-3-astra
- **Latest open artifacts (#26): New DeepSeek Today!, Thinking Machines on top, and finally getting Qwen 4 amid open-models’ regulatory uncertainty** — rss:interconnects · https://www.interconnects.ai/p/latest-open-artifacts-26-new-deepseek
- **GPT-6.3 Astra is a beast at video creation and 3D modeling** — rss:simon-willison · https://simonwillison.net/2026/Dec/13/astra-is-a-beast/
- **Qwen Code Desktop v0.30.0** — github:qwen-code · https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.30.0
- 还有 30 条

#### safety-and-governance —— 安全与治理

6 个独立源 · 8 个事件（近 5 / 远 3）· 动量 +0.25

覆盖广（6 个独立源）、动量温和为正（+0.25）—— 生态已收敛且仍在缓升。

- **Package firewall now supports Python packages** — rss:github-copilot-changelog · https://blog.github.com/changelog/2026-12-14-package-firewall-now-supports-pypi-packages/
- **Quoting Claude Model 4** — rss:simon-willison · https://simonwillison.net/2026/Dec/10/claude-model-4/
- **We’re co-designing an AI research assistant for policymakers.** — rss:google-ai · https://blog.google/innovation-and-ai/models-and-research/google-research/policy-compass-south-africa-ai-research/
- **Quoting Anthropic** — rss:simon-willison · https://simonwillison.net/2026/Dec/8/anthropic/
- **Perplexity Computer Runs on NVIDIA Accelerated Computing, Speeding Productivity at NVIDIA** — rss:nvidia-blog · https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/
- 还有 3 条

#### eval-and-benchmark —— 评测与基准

6 个独立源 · 6 个事件（近 3 / 远 3）· 动量 +0.00

覆盖广（6 个独立源）、动量持平 —— 生态已收敛，处于稳定期。

- **v2.1.347** — github:anthropic-claude-code · https://github.com/anthropics/claude-code/releases/tag/v2.1.347
- **NeurIPS 2026 Keynote - Evals: The Rest of the Iceberg and Horizons to Explore** — rss:eugene-yan · https://eugeneyan.com/speaking/neurips-2026
- **ASTRA-bench: Evaluating Tool-Use Agent Reasoning and Action Planning with Personal User Context** — rss:apple-ml · https://machinelearning.apple.com/research/astra-bench
- **Import AI 484: Semi-autonomous AI research; Google’s cell LLM; and a love letter for an AI** — rss:import-ai · https://jack-clark.net/2026/12/07/import-ai-484-semi-autonomous-ai-research-googles-cell-llm-and-a-love-letter-for-an-ai/
- **Inside Artificial Analysis v5: How the AI Leaderboard Got Rebuilt** — rss:latent-space · https://latent.space/p/inside_artificial_analysis_v5_how_the_ai_leaderboard_got_rebuilt/
- 还有 1 条

### 试用中（trial）

#### context-and-memory —— 上下文与记忆

4 个独立源 · 4 个事件（近 4 / 远 0）· 动量 +1.00

覆盖达标（4 个独立源）且动量急升（+1.00）—— 共识形成前的活跃试验期。

- **Updated LLM Memory Calculator** — rss:sebastian-raschka · https://sebastianraschka.com/blog/2026/updated-llm-memory-calculator.html
- **v2.8.0** — github:mcp-servers · https://github.com/modelcontextprotocol/servers/releases/tag/v2.8.0
- **AI Agents Need Persistent Awareness, Not Just External Memory** — rss:apple-ml · https://machinelearning.apple.com/research/persistent-awareness-external-memory
- **Can Your Agent's Memory Find the Answer? Introducing recall-eval** — rss:huggingface-blog · https://huggingface.co/blog/recall-eval

#### dev-tooling —— 开发者工具与实践

7 个独立源 · 24 个事件（近 20 / 远 4）· 动量 +0.67

覆盖达标（7 个独立源）且动量急升（+0.67）—— 共识形成前的活跃试验期。

- **How teams across MIXI build software with Codex** — rss:openai-news · https://openai.com/business/customer-stories/mixi-codex
- **At CodeRabbit, a designer turns ideas into software with Codex** — rss:openai-news · https://openai.com/business/customer-stories/coderabbit-design-production-codex
- **Ollive AI keeps agents in check with the Decisions API and Codex** — rss:openai-news · https://openai.com/business/customer-stories/ollive-ai-decisions-api
- **shot-scraper video, to help agents make videos of their work (Datasette Advent Day 13)** — rss:simon-willison · https://simonwillison.net/2026/Dec/13/shot-scraper-video/
- **SDK TypeScript Release v0.1.52** — github:qwen-code · https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.52
- 还有 19 条

### 待观察（assess）

#### agent-framework —— Agent 框架与编排

2 个独立源 · 2 个事件（近 2 / 远 0）· 动量 +1.00

有升势（+1.00）但独立源偏少（仅 2 个）—— 只够放进观察位。

- **langchain-mistralai==1.2.1** — github:langchain · https://github.com/langchain-ai/langchain/releases/tag/langchain-mistralai%3D%3D1.2.1
- **Swarms, Solos, Messageboards, and Artifactory: When does it help to let a swarm talk?** — rss:huggingface-blog · https://huggingface.co/blog/training-swarms-part-2

### 沉寂（hold）

#### tool-and-protocol —— 工具与协议

0 个独立源 · 0 个事件（近 0 / 远 0）· 动量 n/a

窗口内无任何活动。


#### inference-and-cost —— 推理与成本

4 个独立源 · 7 个事件（近 3 / 远 4）· 动量 -0.14

动量转负（-0.14，4 个源）—— 注意力在退。

- **Programmatic Inference: Compiling Requests into Self-Verifying Programs** — rss:huggingface-blog · https://huggingface.co/blog/ibm-research/programmatic-inference
- **QVAC TranscribePsy2: More Accurate Multilingual Speech Recognition, from Phone to GPU** — rss:huggingface-blog · https://huggingface.co/blog/qvac/transcribepsy2
- **Knack: Sample-Efficient On-the-Job Learning for Fixed-Option and Ranking Tasks** — rss:apple-ml · https://machinelearning.apple.com/research/knack-sample-efficient-learning
- **Rubrics as Privileged Information for Open-Ended Generation** — rss:apple-ml · https://machinelearning.apple.com/research/rubrics-privileged-information
- **NeurIPS 2026 Preview: alphaXiv’s Top 100 Papers of 2026** — rss:latent-space · https://latent.space/p/neurips_2026_preview_alphaxiv_s_top_100_papers_of_2026/
- 还有 2 条

#### product-and-business —— 产品与商业

6 个独立源 · 8 个事件（近 2 / 远 6）· 动量 -0.50

动量转负（-0.50，6 个源）—— 注意力在退。

- **Issue artifacts are now generally available** — rss:github-copilot-changelog · https://blog.github.com/changelog/2026-12-10-issue-artifacts-ga/
- **[AINews] Nano Banana 3: Editability is All You Need** — rss:latent-space · https://latent.space/p/ainews-nano-banana-3-editability-is-all-you-need/
- **RSI's human factors** — rss:interconnects · https://www.interconnects.ai/p/rsis-human-factors
- **[AINews] Bots drive Cognition to $78B, Baseten at $30B — Bots are Hot!** — rss:latent-space · https://latent.space/p/ainews-bots-drive-cognition-to-78b-baseten-at-30b-bots-are-hot/
- **Amazon Ergo 1.1T Architecture Notes** — rss:sebastian-raschka · https://sebastianraschka.com/blog/2026/amazon-ergo-1-1t-architecture-notes.html
- 还有 3 条

## 健康指标

未归类 100 / 197（50.8%）

---

<!-- digest v1 · radar v1 · taxonomy v1 · generated 2026-12-15T01:44:28.000Z · src 2026-12-15T01:44:28.552Z -->

*Generated through the Follow Builders skill: https://github.com/yueyueshine/agent-technology-radar*
