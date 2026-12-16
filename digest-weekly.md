# Agent Technology Radar — 周报 — 2026-12-16

> 生态注意力视角。环 = 生态注意力的成熟度，不是「该不该用」。

窗口 336h · 输入 195 signal · 未归类 100 / 195（51.3%）

## 环的移动

对比基线：2026-12-15T01:44:28.552Z

- context-and-memory：试用中 → 已确立（动量 +0.00，源 4）
- inference-and-cost：沉寂 → 已确立（动量 +0.00，源 4）
- safety-and-governance：已确立 → 沉寂（动量 -0.14，源 4）

## 扇区全貌

### 已确立（adopt）

#### model-capability —— 模型能力与发布

14 个独立源 · 34 个事件（近 21 / 远 13）· 动量 +0.24

覆盖广（14 个独立源）、动量温和为正（+0.24）—— 生态已收敛且仍在缓升。

- **Release v0.30.3** — github:qwen-code · https://github.com/QwenLM/qwen-code/releases/tag/v0.30.3
- **How Gemini 4 is helping scientists accelerate their research** — rss:google-deepmind · https://deepmind.google/blog/how-gemini-4-is-helping-scientists-accelerate-their-research/
- **Introducing GPT‑6.3 Astra** — rss:openai-news · https://openai.com/index/introducing-gpt-6-3-astra
- **0.178.0** — github:openai-codex · https://github.com/openai/codex/releases/tag/rust-v0.178.0
- **Gemini Decision 2: A frontier decision model** — rss:google-deepmind · https://deepmind.google/blog/gemini-decision-2-a-frontier-decision-model/
- 还有 29 条

#### context-and-memory —— 上下文与记忆

4 个独立源 · 4 个事件（近 2 / 远 2）· 动量 +0.00

覆盖广（4 个独立源）、动量持平 —— 生态已收敛，处于稳定期。

- **Updated LLM Memory Calculator** — rss:sebastian-raschka · https://sebastianraschka.com/blog/2026/updated-llm-memory-calculator.html
- **v2.8.0** — github:mcp-servers · https://github.com/modelcontextprotocol/servers/releases/tag/v2.8.0
- **AI Agents Need Persistent Awareness, Not Just External Memory** — rss:apple-ml · https://machinelearning.apple.com/research/persistent-awareness-external-memory
- **Can Your Agent's Memory Find the Answer? Introducing recall-eval** — rss:huggingface-blog · https://huggingface.co/blog/recall-eval

#### inference-and-cost —— 推理与成本

4 个独立源 · 6 个事件（近 3 / 远 3）· 动量 +0.00

覆盖广（4 个独立源）、动量持平 —— 生态已收敛，处于稳定期。

- **We Have HR Departments. How About Cybersecurity Departments?** — rss:sebastian-raschka · https://sebastianraschka.com/blog/2026/cybersecurity-and-open-weight-llms.html
- **QVAC TranscribePsy2: More Accurate Multilingual Speech Recognition, from Phone to GPU** — rss:huggingface-blog · https://huggingface.co/blog/qvac/transcribepsy2
- **Knack: Sample-Efficient On-the-Job Learning for Fixed-Option and Ranking Tasks** — rss:apple-ml · https://machinelearning.apple.com/research/knack-sample-efficient-learning
- **Rubrics as Privileged Information for Open-Ended Generation** — rss:apple-ml · https://machinelearning.apple.com/research/rubrics-privileged-information
- **NeurIPS 2026 Preview: alphaXiv’s Top 100 Papers of 2026** — rss:latent-space · https://latent.space/p/neurips_2026_preview_alphaxiv_s_top_100_papers_of_2026/
- 还有 1 条

#### eval-and-benchmark —— 评测与基准

5 个独立源 · 6 个事件（近 4 / 远 2）· 动量 +0.33

覆盖广（5 个独立源）、动量温和为正（+0.33）—— 生态已收敛且仍在缓升。

- **How Harbor Became the Standard for AI Agent Evals — Alex Shaw, Manifest** — rss:latent-space · https://latent.space/p/harbor/
- **v2.1.347** — github:anthropic-claude-code · https://github.com/anthropics/claude-code/releases/tag/v2.1.347
- **NeurIPS 2026 Keynote - Evals: The Rest of the Iceberg and Horizons to Explore** — rss:eugene-yan · https://eugeneyan.com/speaking/neurips-2026
- **ASTRA-bench: Evaluating Tool-Use Agent Reasoning and Action Planning with Personal User Context** — rss:apple-ml · https://machinelearning.apple.com/research/astra-bench
- **Import AI 484: Semi-autonomous AI research; Google’s cell LLM; and a love letter for an AI** — rss:import-ai · https://jack-clark.net/2026/12/07/import-ai-484-semi-autonomous-ai-research-googles-cell-llm-and-a-love-letter-for-an-ai/
- 还有 1 条

### 试用中（trial）

#### dev-tooling —— 开发者工具与实践

7 个独立源 · 26 个事件（近 21 / 远 5）· 动量 +0.62

覆盖达标（7 个独立源）且动量急升（+0.62）—— 共识形成前的活跃试验期。

- **GitHub Copilot models deprecated on December 14, 2026** — rss:github-copilot-changelog · https://blog.github.com/changelog/2026-12-15-github-copilot-models-deprecated-on-december-14-2026/
- **Kimi K3.1 Pro is now available in GitHub Copilot** — rss:github-copilot-changelog · https://blog.github.com/changelog/2026-12-15-kimi-k3-1-pro-is-now-available-in-github-copilot/
- **SDK TypeScript Release v0.1.55** — github:qwen-code · https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.55
- **v2.1.348** — github:anthropic-claude-code · https://github.com/anthropics/claude-code/releases/tag/v2.1.348
- **Pull request artifacts are now in public preview** — rss:github-copilot-changelog · https://blog.github.com/changelog/2026-12-15-pull-request-artifacts-public-preview/
- 还有 21 条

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


#### product-and-business —— 产品与商业

4 个独立源 · 5 个事件（近 2 / 远 3）· 动量 -0.20

动量转负（-0.20，4 个源）—— 注意力在退。

- **GitHub Enterprise Cloud with data residency in India and Brazil is generally available** — rss:github-copilot-changelog · https://blog.github.com/changelog/2026-12-15-github-enterprise-cloud-with-data-residency-in-brazil-is-generally-available/
- **[AINews] Nano Banana 3: Editability is All You Need** — rss:latent-space · https://latent.space/p/ainews-nano-banana-3-editability-is-all-you-need/
- **RSI's human factors** — rss:interconnects · https://www.interconnects.ai/p/rsis-human-factors
- **[AINews] Bots drive Cognition to $78B, Baseten at $30B — Bots are Hot!** — rss:latent-space · https://latent.space/p/ainews-bots-drive-cognition-to-78b-baseten-at-30b-bots-are-hot/
- **Amazon Ergo 1.1T Architecture Notes** — rss:sebastian-raschka · https://sebastianraschka.com/blog/2026/amazon-ergo-1-1t-architecture-notes.html

#### safety-and-governance —— 安全与治理

4 个独立源 · 7 个事件（近 3 / 远 4）· 动量 -0.14

动量转负（-0.14，4 个源）—— 注意力在退。

- **Dynamic Weird Machine Programming** — rss:openai-news · https://openai.com/index/dynamic-weird-machine-programming
- **Quoting Claude Model 4** — rss:simon-willison · https://simonwillison.net/2026/Dec/10/claude-model-4/
- **We’re co-designing an AI research assistant for policymakers.** — rss:google-ai · https://blog.google/innovation-and-ai/models-and-research/google-research/policy-compass-south-africa-ai-research/
- **Quoting Anthropic** — rss:simon-willison · https://simonwillison.net/2026/Dec/8/anthropic/
- **Perplexity Computer Runs on NVIDIA Accelerated Computing, Speeding Productivity at NVIDIA** — rss:nvidia-blog · https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/
- 还有 2 条

## 健康指标

未归类 100 / 195（51.3%）

---

<!-- digest v1 · radar v1 · taxonomy v1 · generated 2026-12-16T02:20:12.000Z · src 2026-12-16T02:20:12.766Z -->

*Generated through the Follow Builders skill: https://github.com/yueyueshine/agent-technology-radar*
