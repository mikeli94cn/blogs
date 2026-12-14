As of late 2026, Chinese open-weight LLMs have closed the gap with mid-tier Western proprietary models (like GPT-5.6 and GPT-6.1 Sol) while remaining slightly behind the absolute frontier (like Claude Opus 5.5 and Claude Fable 5.2). However, they dominate the global market in cost-efficiency, often delivering comparable agentic and coding performance for a fraction of the price.

Notably, several of the bleeding-edge models you mentioned—specifically GLM 5.4 and MiniMax M4—are currently API-only or gated while undergoing safety hardening, with their immediate predecessors serving as the active open-weight flagships.

### 1. The Real Benchmark Standing

On independent aggregators like Artificial Analysis and BenchLM, the top Chinese open-weight models trade blows with each other depending on the workload:

* **Overall Intelligence & Reasoning:** Kimi K3.1 Pro (2.8T MoE) currently holds the crown among open-weight releases. It scores 47 on Artificial Analysis's v5.0.2 index, 67.2% on Terminal-Bench 4.0, and 37.3% on HLE-Diamond, making it the strongest choice for complex, multi-step agentic workflows.
* **Software Engineering & Coding:** Tencent Hy4 leads this cohort on pure coding benchmarks like FrontierCode 2.0 (31.4%), edging out DeepSeek V4.1 Flash (28.5%) and Kimi K3.1 Pro (25.5%). Meanwhile, MiniMax M4 (newly rolled out on API plans) has surged to rank 3rd overall in code quality across global evaluations.
* **The Frontier Gap:** While Chinese models match or beat older US flagships, a measurable ceiling remains against top US closed models. On comparable composite indices, top Chinese open-weight models cluster in the mid-to-high 40s, trailing proprietary leaders like Claude Opus 5.5 (58) and GPT-6.1 Sol (52).

### 2. Model-by-Model Reality Check

| Model | Lab | Open-Weight Status | Architecture / Scale | Key Strengths & Real-World Caveats |
| --- | --- | --- | --- | --- |
| DeepSeek V4.1 (Flash) | DeepSeek | Yes (MIT) | 552B total / 8B–16B active | Unbeatable price-to-performance ($0.15/$0.60 off-peak). Punches far above its active parameter weight in coding (28.5% FrontierCode), though V4 Pro (1.6T) remains the heavier reasoning sibling. |
| Kimi K3.1 Pro | Moonshot AI | Yes (Custom) | 2.8T MoE (1M+ context) | The strongest open-weight generalist and agent orchestrator. High output pricing ($10/1M tokens) and massive hardware requirements make it expensive to run. |
| GLM 5.4 (GLM 5.3 open) | Z.ai (Zhipu) | Not Yet (5.3 is open) | ~750B Loop Transformer | Uses a unique multipass loop architecture that excels at deep debugging with fewer output tokens. Caveat: Max-thinking settings are notoriously slow, sometimes taking over 10 minutes for a single thought pass. |
| MiniMax M4 (M3.1 open) | MiniMax | API / Plan Only (M3.1 is open) | MoE (1M context) | M4 delivers elite code generation, while the open-weight M3.1 Flash (428B/23B) excels at cheap automation tasks (72.5% AutomationBench). M4 currently suffers from tight rate limits on consumer plans. |
| Tencent Hy4 | Tencent | Preview Open (Full pending) | MoE (1M context) | A sleeper hit for developers. Ranks #2 overall on the Artificial Analysis index (35) behind Kimi K3.1 Pro and leads all Chinese open models in FrontierCode 2.0 at a very aggressive price ($0.83/$2.50). |

### 3. Practical Takeaways for Builders

* **Token Efficiency Matters:** Raw per-token prices can be misleading because reasoning-heavy models generate massive hidden thinking chains. Models like DeepSeek V4.1 Flash keep actual per-task costs around $0.27—roughly 10x to 20x cheaper per completed task than Western frontier APIs.
* Self-Hosting Reality: "Open-weight" in late 2026 rarely means runnable on consumer hardware. With total parameter counts ranging from 552B (DeepSeek V4.1 Flash) to 2.8T (Kimi K3.1 Pro), running these flagship models locally requires multi-GPU server nodes (such as 8x H200s or multi-node clusters).
* **Licensing Splits:** Only DeepSeek (MIT) and select Qwen releases (Apache 2.0) offer truly permissive commercial open-source licenses. Moonshot (Kimi), Z.ai (GLM), and MiniMax attach custom community licenses that restrict redistribution or competing cloud hosting.

---

Beyond the five models you named, Alibaba (Qwen), Xiaomi (MiMo), StepFun (Step), and Baidu (ERNIE) form the other half of China's open-weight ecosystem. Together, these nine labs account for roughly 60% of global token traffic on major open-model routers, with each lab specializing in a distinct deployment tier rather than competing solely on massive parameter counts.

## The Missing Heavyweights: Where They Stand

* Alibaba Qwen (Qwen4-35B-A3B & Qwen3.8-Max): Qwen remains the backbone of local and enterprise deployment. While its flagship Qwen4-Max is proprietary (API-only), Alibaba just released Qwen4-35B-A3B (Apache 2.0)—a compact 35B MoE model (3B active) with a 20.5B n-gram table that runs smoothly on a single 24GB GPU or MacBook while beating much larger models in agentic automation. For heavy server workloads, Qwen 3.8-Max (2.4T MoE) remains a top multilingual and enterprise generalist.
* Xiaomi (MiMo-V2.6-Pro): Xiaomi has quietly become a top-tier open-weight contender. MiMo-V2.6-Pro (1.02T total / 42B active, MIT license) trades blows with DeepSeek V4.1 Flash and Step 5 Preview on composite reasoning leaderboards while offering ultra-aggressive API pricing ($0.435 input / $0.87 output).
* **StepFun (Step 5 Preview):** Known for native multimodal and agentic efficiency, Step 5 Preview (600B total / 27B active, 1M context) ranks near the top of Chinese open-weight models. However, it carries the restrictive StepFun Model License 1.0, which imposes strict hardware OEM and large-scale MaaS revenue gates.
* **Baidu (ERNIE 5.5 Flash Preview):** Baidu pivoted aggressively to open source with ERNIE 5.5 Flash Preview (280B total / 14B active, Apache 2.0). It uses Heavily Compressed Attention to slash memory overhead at 1M context lengths and features specialized training for 3D modeling (Blender/CAD) and game engines (Unreal/Unity).
* ByteDance (Doubao / Dola Seed 2.0): Notably absent from the open-weight race. Despite dominating consumer traffic in China via Doubao (380M+ MAU), ByteDance keeps its flagship Seed 2.0 models strictly closed-source.

## Full Landscape Comparison (Late 2026)

| Model | Lab | Open-Weight Status & License | Total / Active Params | Real-World Niche & Trade-Offs |
| --- | --- | --- | --- | --- |
| Kimi K3.1 Pro | Moonshot AI | Open (Custom) | 2.8T / ~104B | Highest overall intelligence & complex agent swarms. Expensive to host and call ($10/1M out). |
| DeepSeek V4.1 Flash | DeepSeek | Open (MIT) | 552B / 8B–16B | Best overall value. Leads open-weight leaderboards on cost-adjusted coding & reasoning. |
| Tencent Hy4 | Tencent | Open Preview (Apache 2.0) | MoE (1M ctx) | Top pure coder among open releases. Strong financial analysis and low API cost ($2.50/1M out). |
| Qwen4-35B-A3B (Qwen 3.8-Max) | Alibaba | Open (Apache 2.0) (Max: Custom) | 35B / 3B (+20B n-gram) | King of local/consumer hardware. Native multimodal (text/image/video) that runs on 24GB VRAM. |
| MiMo-V2.6-Pro | Xiaomi | Open (MIT) | 1.02T / 42B | Under-the-radar powerhouse. Matches top flagships in reasoning with permissive MIT terms. |
| Step 5 Preview | StepFun | Open (Restrictive Custom) | 600B / 27B | Strong multimodal agent, but verbose thinking chains inflate actual per-task costs. |
| ERNIE 5.5 Flash | Baidu | Open (Apache 2.0) | 280B / 14B | Long-context & 3D/game dev specialist. Ultra-low KV-cache memory footprint at 1M tokens. |
| GLM 5.4 (GLM 5.3 open) | Z.ai | 5.4 API-only (5.3 Open, Custom) | ~753B / ~40B | Deep debugging & software engineering. Loop architecture is thorough but slow on max-thinking. |
| MiniMax M4 (M3.1 Flash open) | MiniMax | M4 API-only (M3.1 Open, Custom) | 428B / 23B (M3.1) | High-volume automation. M3.1 Flash is one of the cheapest models per completed task ($0.27). |

## Key Strategic Takeaways

* **The "Two-Tier" Reality:** You no longer have to choose between massive data-center models and weak local models. For single-GPU or edge deployment, Qwen4-35B-A3B is the clear standard. For multi-GPU server clusters or API routing, DeepSeek V4.1 Flash and MiMo-V2.6-Pro offer the best blend of frontier capability and permissive MIT licensing.
* **Watch the Fine Print on "Open":** While DeepSeek, Xiaomi (MiMo), Baidu (ERNIE 5.5), and Alibaba's smaller Qwen models use clean MIT or Apache 2.0 licenses, labs like StepFun, Moonshot (Kimi), and Z.ai (GLM) increasingly use custom commercial gates that restrict hosting for third parties or embedding in hardware devices.
