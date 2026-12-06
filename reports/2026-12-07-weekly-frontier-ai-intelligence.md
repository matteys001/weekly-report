# Weekly Frontier AI Intelligence | 2026-12-07

| Field | Value |
|---|---|
| Report generated | Monday 2026-12-07, ~05:30 IST |
| Research period | Mon 2026-11-30 → Sun 2026-12-06 (IST) |
| Final source verification | 2026-12-07 ~05:20 IST |
| New models discovered | 21 (incl. 1 partner preview, 3 research releases) |
| Model updates identified | 7 |
| Architecture developments | 7 |
| Research papers reviewed | 14 |
| Infrastructure developments | 11 |
| Voice & multilingual developments | 11 |
| Run type | Primary (Claude Code scheduled run), first run: research database initialised this week |

> **Source-confidence notice (read first).** This run's sandbox network policy blocked direct fetches of most primary hosts (huggingface.co, arxiv.org, aws.amazon.com, aboutamazon.com, mistral.ai, fish.audio and others). Only github.com could be fetched directly. Facts below therefore come from (a) GitHub release pages fetched directly (**high confidence**), and (b) dated search-engine results, which point to primary URLs where available (**medium confidence**). Items reported by only one secondary outlet are marked **[single-source]**. Numbers are **vendor-reported** unless marked *independent*. Every primary URL is listed so you can check it yourself. **Action for next run:** allow those hosts in the environment's network policy.

---

## Section 1 — Executive Intelligence Brief

### Ten most important developments
1. **Amazon Ergo (Dec 1)**: Amazon's first open-weight frontier model. It is a 1.1T-total / 55B-active MoE with 1M context, priced at **$1 / $3 per M tokens** on Bedrock. Aimed at agentic coding. The license has a clause that applies to providers earning more than $20M in model revenue, and there is no AWS IP indemnity on the downloaded weights. Artificial Analysis Index: 38 *(independent)*.
2. **Qwen4-35B-A3B (Dec 4)**: the first open-weight Qwen4. Apache-2.0 MoE (~35B total / ~3B active) with ~1M context, taking text, image and video in. A 3-bit GGUF runs in ~18 GB RAM, and Ollama, transformers and SGLang supported it on day one. **This is the week's strongest local-AI candidate.**
3. **MiniMax M4 (Dec 3)**: a 2.74T / 66B-active multimodal MoE with 1M context, priced at $0.80 / $3.10. Vendor-reported OSWorld v2.1 is 80.0. It was trained and served on Huawei Ascend 950DT, which makes it a marker of Chinese frontier training on non-NVIDIA silicon. Weights are promised "within weeks".
4. **Gemini 4 Live + Live Translate (Dec 2)**: native speech-to-speech with ~0.39 s to first audio (>3× faster than Gemini 3.8 Live) and a configurable thinking level. Live Translate covers 70+ languages.
5. **Gemini 4 Carbon/Argon API prices doubled on Dec 1**, from $2/$10 to **$4/$20** per M tokens, as the introductory rate ended *(aggregators; check Google's pricing page)*. Gemini 3.8 and 3.6 Flash reportedly double on Jan 1, 2027.
6. **AWS Trainium3SR (limited preview) and Trainium4 roadmap (2H 2027)**: Trainium3SR is an SRAM-heavy chip for the decode stage, while Trainium3 handles prefill (prefill/decode disaggregation). It is AWS's answer to Groq and Cerebras.
7. **SGLang v1.0.0 (Dec 4)**: the first stable major release, with breaking changes. It requires CUDA 13, rejects settings it cannot honour instead of silently adjusting them, adds Paged Experts offloading, and ships a new sgl-router.
8. **Microsoft MAI-Transcribe-2.5 (Dec 3, preview)**: ASR in 65 languages at **$0.10 per audio hour** (promotional). Vendor FLEURS WER is 4.5%; Artificial Analysis reports ~1.95% WER *(independent, secondhand)*.
9. **Salesforce SOV-Omni-1-Mini (Dec 3)**: an Apache-2.0, 31.4B **speech-to-action** model (speech encoder + Gemma 4 31B) that turns spoken requests directly into tool calls. English only.
10. **ARC Prize 2026 results (Dec 4)**: on ARC-AGI-3, Tufa Labs won with 72.56%. Fields Model scored ~91.25% on ARC-AGI-2 *(independent)*.

### At a glance by track
- **Major releases:** Ergo, Qwen4-35B-A3B, MiniMax M4, Gemini 4 Live, MedGemma 2, CellGemma, FLUX 3.1, Molmo 3, MolmoWeb 2.
- **Architecture:** BFL **FLUNG 8B**, a non-autoregressive flow-matching language model (research). Prefill/decode silicon disaggregation (Trainium3SR). A paper argues ordinary LLMs already reason in latent space (arXiv 2612.02425). Domain-conditioned expert pruning for MoE.
- **Infrastructure:** SGLang 1.0, Ray 2.61 (auth on by default), transformers 5.25/5.26 (kernels on by default), NVIDIA Vera Rubin at a claimed >1,000 racks/month, and neocloud H100 prices **rising**.
- **Voice:** Gemini 4 Live, MAI-Transcribe-2.5, Voxtral Transcribe 3 ($0.004/min), Fish Audio S3 Pro (#1 on AA pronunciation robustness), SOV-Omni-1-Mini.
- **Multilingual / Indic:** **Gnani Evon v3.5** covers 30 Indian languages plus English, including romanised text and Hinglish, with 148 ms time to first token. It is a hybrid Mamba-Transformer MoE on Nemotron, API-only and hosted in India. Cars24 announced Hindi/Hinglish STT and TTS models. Mistral's multimodal embedder covers 100+ languages.
- **SLM / local:** Qwen4-35B-A3B (3B active), MedGemma 2 E4B, CellGemma E4B, Molmo 3 4B/8B, DR-Tulu2-4B (a 4B deep-research agent), Mistral Multimodal Embed 1.2B.

### Three strategic implications
1. **The open-weight frontier now comes from a hyperscaler.** Ergo is open-weight and costs $1/$3 per M tokens on Bedrock, so open MoE models can compete on price with proprietary mid-tier models. Before Ergo replaces anything in production, the license and cross-Region-only serving need legal and data-residency review.
2. **API prices are going up, not down.** The Gemini 4 price doubling, the scheduled Flash increases and higher neocloud GPU rates break the "costs only fall" assumption. Budget for model-routing and portability layers, such as Bedrock Gateway, OpenRouter or a self-built router, and keep a self-hostable fallback like Qwen4 or Ergo.
3. **Voice agents are moving to native speech-to-action.** Gemini 4 Live adds thinking levels, SOV-Omni maps speech directly to tool calls, and Qwen-Audio-3.1-Live runs full-duplex with background agents. The ASR → LLM → TTS pipeline is being replaced, and Indic voice (Gnani) is following the same path.

---

## Section 2 — Frontier Model Release Tracker

### 2.1 Mandatory primary model table (new releases in window)

| Model | Developer | Release Date | Max Context Window | Best For |
|---|---|---|---|---|
| Amazon Ergo | Amazon (FMR) | 2026-12-01 | 1M tokens | Agentic coding, low-cost frontier-class text on Bedrock or self-hosted |
| Qwen4-35B-A3B | Alibaba Qwen | 2026-12-04 (Dec 3 UTC-) | ~1M tokens (vendor) | Local / edge multimodal assistant, coding, long-doc RAG |
| MiniMax M4 | MiniMax | 2026-12-03 | 1M tokens | Computer-use and terminal agents, multimodal |
| Gemini 4 Live / Live Translate | Google | 2026-12-02 | Not officially disclosed (~128K per aggregators) | Real-time voice agents, speech translation |
| MedGemma 2 (26B-A4B-it, E4B-it) | Google | 2026-12-01/03 | Not publicly verified | Clinical VLM, tool-calling medical agents, on-device |
| CellGemma (cellgemma-e4b) | Google DeepMind | 2026-12-01 | Not disclosed | Virtual cell-perturbation screening (research) |
| Mistral Multimodal Embed 1B ("Clipstral") | Mistral AI | ~2026-11-30/12-01 | Not disclosed | Multilingual image/video/text retrieval |
| Voxtral Transcribe 3 / Realtime 3 (Small, Mini) | Mistral AI | 2026-12-01 *(one directory says Oct 20)* | Audio; limit not verified | Low-cost multilingual ASR, EU languages |
| Unlimited-SVG | Baidu | 2026-12-01 | Not disclosed | Image → editable SVG |
| MolmoWeb 2 (4B/9B/27B) | Ai2 | 2026-12-02 | Not disclosed | Open visual web agents |
| Molmo 3 (4B/8B) | Ai2 | 2026-12-03 [single-source] | Not disclosed | Open VLM with 3D, depth and segmentation |
| DR-Tulu2-4B | Ai2 | ~2026-12-01 | Not disclosed | Cheap open deep-research agent |
| MAI-Transcribe-2.5 | Microsoft AI | 2026-12-03 (preview) | ~1 h audio in <6 s | Enterprise ASR at low price |
| SOV-Omni-1-Mini | Salesforce AI Research | 2026-12-03 | ~32K (secondary) | Speech-to-tool-call agents (English) |
| FLUX 3.1 Image | Black Forest Labs | 2026-12-03 | N/A (image) | 4K image generation and editing |
| FLUNG 8B | Black Forest Labs | ~2026-12-03 (research) | Not disclosed | Research: non-autoregressive language modelling |
| Mistral Crash Dynamics (29M/358M/1.5B) | Mistral AI | 2026-12-03 (partner preview) | N/A | Physics/crash-simulation surrogate |
| Fish Audio S3 Pro / Transcribe Stream 2 | Fish Audio | 2026-12-02 | N/A | Multilingual TTS / streaming STT |
| Gnani Evon v3.5 | Gnani.ai | 2026-12-03/04 | Not disclosed | Indic voice-call agents, Hinglish |
| OpenThai2.1 ASR Streaming / Edge | iApp | 2026-12-02 / 12-05 | N/A | Thai ASR, CPU edge |

### 2.2 Updates, previews and announcements (not new models)

| Item | Type | Date | What changed |
|---|---|---|---|
| GLM-5.4 (Z.ai) | API availability | Dec 2–3 | Launched Nov 23 (pre-window). The API reportedly opened Dec 2 at GLM-5.3 prices and went live on Mistral Cloud Dec 3. Architecture is a "Loop Transformer" with 1M context and vision; no weights. |
| StepFun Step 5 | Preview → GA | Nov 30 / Dec 1 | 600B / 27B-active MoE with 1M context, text/image/video input. AA Index 40 *(independent)*. |
| NVIDIA Nemotron 4 (Ultra/Super/Lightning) | Announcement | Dec 1 (GTC DC) | Not released. Super is due early 2027. Nemotron 3.5 Decision 8B is due around Dec 15. |
| Nemotron 3.5 Embed/Rerank tech report | Technical report | Dec 1 | Report only; weights came out Oct 21. |
| Gemini 4 Carbon / Argon | Pricing change | Dec 1 | Prices doubled (see Section 11). |
| Qwen-Audio-3.1-Live | Hosted service | ~Nov 23–30 (borderline) | Full-duplex voice with background agents. |
| ByteDance Seed Audio 1.5 | Update | Dec 4 [single-source, thin] | Details not verified. |
| GPT-5 / GPT-5 mini / nano / o3 | Deprecation | Retire Dec 11 | Databricks release notes confirm the Dec 11 date for GPT-5 and GPT-5 mini. **Migrate now if you depend on these.** |

**Checked with no new model found:** OpenAI (feature updates only), Anthropic (latest models dated Nov 9), xAI (a Grok 4.8 teaser points to ~Dec 9), DeepSeek (a "Dec 3" tracker entry turned out to be the Oct 17 Flash), Meta, Microsoft Phi, Cohere, IBM Granite, AI21, Databricks, Tencent, Moonshot (a "K3.1 Pro Abliterated" entry is a community derivative), Stability, 01.AI, Huawei Pangu.

### 2.3 Frontier model detail

| Model | Params (total / active) | Architecture | License | Modalities | Price (per M tokens, in/out) | Key benchmarks | Sources |
|---|---|---|---|---|---|---|---|
| Amazon Ergo | 1.1T / 55B | MoE (expert count not disclosed) | Amazon Ergo Open-Weights License (clause for >$20M model revenue) | Text → text | $1 / $3 (Global); $1.10 / $3.30 (US); cached $0.03 | Vendor: DeepSWE 74.2, Terminal-Bench 4.0 46.2. Independent: AA Index 38 | [aboutamazon](https://www.aboutamazon.com/amazon-ergo) · [HF](https://huggingface.co/Amazon-FMR/Ergo) · [beri.net](https://www.beri.net/article/amazon-ergo-open-weight-model-1-1t-moe-bedrock-pricing-license-20m-clause-cross-region-only-benchmarks-vs-kimi-k3-1-opus-5-5) |
| MiniMax M4 | 2.74T / 66B | Multimodal MoE | Not yet published (weights "within weeks") | Multimodal | $0.80 / $3.10 | Vendor: OSWorld v2.1 80.0, Terminal Bench 4.1 56.6. Independent: Vals Index 61.65% (15th of 45) | [minimax.io/blog/m4](https://www.minimax.io/blog/m4) |
| Qwen4-35B-A3B | ~35B / ~3B (HF blog: 3.8B active) | Natively multimodal MoE | Apache 2.0 | Text/image/video → text | $0.06 / $0.36 (API) | Vendor: beats Qwen3.8-27B. Independent: AA Index 25 | [VentureBeat](https://venturebeat.com/technology/qwen4-35b-a3b-stuns-a-small-fast-cheap-apache-2-0-open-weights-model-that-can-run-locally-on-standard-laptops) · [HF](https://huggingface.co/Qwen/Qwen4-35B-A3B) |
| Gemini 4 Live | Not disclosed | Native audio | Proprietary | Audio/video/text ↔ audio/text | Unverified (aggregators: unchanged from 3.8 Live) | Vendor: Tau Voice v2 79.6% (from 65.1%) | [Google blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/) · [AI Studio docs](https://aistudio.google.com/docs/models/gemini-4-live) |

---

## Section 3 — Hugging Face Intelligence

*huggingface.co was blocked in this sandbox. This list comes from a trending digest dated Dec 5 ([GitHub](https://github.com/datnguyenquy94/news-radar/issues/1291)) plus vendor announcements.*

**New this week (first release in window):**
- `Qwen/Qwen4-35B-A3B`, plus community GGUF quants (Unsloth). 3-bit ≈ 18 GB RAM. Supported by Ollama v0.40.21, transformers v5.26, SGLang 1.0 and llama.cpp (qwen4exp CUDA fusions).
- `Amazon-FMR/Ergo`, in MXFP4 (626 GB), MXFP8 (1.17 TB) and BF16 (2.22 TB) builds. MXFP4 needs roughly 8×H200-class memory. Day-0 support in transformers v5.25.
- `google/cellgemma-e4b` (Apache 2.0); `google/medgemma-2-26B-A4B-it` and `google/medgemma-2-E4B-it`.
- `mistralai/Mistral-Multimodal-Embed-1B` (Apache 2.0, 1024-dim).
- `baidu/Unlimited-SVG` (MIT, 3.34B / 0.5B-active MoE).
- `allenai/Molmo3-4B` and `allenai/Molmo3-8B`; MolmoWeb 2 (4B/9B/27B, Apache 2.0).
- `black-forest-labs/flung-8b` (CC BY-NC 4.0 per secondary coverage).
- `iapp/OpenThai2.1-ASR-Streaming-20261202` and `-Edge-20261205` (33M-parameter CPU ASR).

**Trending but NOT new (do not treat as releases):** Lightricks/LTX-2.5 (Aug 11), Qwen/Qwen3.8-27B, thinkingmachines/Inkling-2-Mini (~Nov 21), higurashi-ai/Haru-4B (Nov 12, full-duplex speech, Apache 2.0), facebook/sam-3d-body-dinov3 (Nov 2025).

**Caution:** uncensored or abliterated derivatives of Qwen4 and Kimi K3.1 are trending. They are not suitable for enterprise use.

---

## Section 4 — Architecture & Emerging Paradigms

| Track | What changed this week | Maturity |
|---|---|---|
| **LCM (Large Concept Models / latent reasoning)** | No new Large Concept Model release. *Characterizing Latent Reasoning Dynamics in LLMs* ([arXiv 2612.02425](https://arxiv.org/abs/2612.02425), Dec 1) trains a VAE on the KV cache. It finds reasoning trajectories that descend into "error basins", which suggests standard LLMs already reason partly in latent space. Pre-window reference: *Dynamic Large Concept Models* (arXiv 2512.24617). *"LCM" here means Large Concept Model (sentence-level concept representations), not Latent Consistency Model.* | Research-stage |
| **Non-autoregressive LMs** | **BFL FLUNG 8B** is a flow-matching language model (~7.9B, ~1T training tokens) from an image-generation lab. It generates text by iteratively refining it, not token by token, which could lower latency for long outputs. Quality relative to autoregressive 8B models is unverified. | Research-stage |
| **LAM / VLA / computer-use** | SOV-Omni-1-Mini maps speech straight to tool calls; it is a true input-to-action mapping, but text/tool-call output only. MolmoWeb 2 is an open visual web agent trained with RL on live websites; vendor-reported Online-Mind2Web 75.3%. VLA papers: AlignVLA ([2612.01027](https://arxiv.org/abs/2612.01027)) and Consecutive Action Chunks ([2612.01298](https://arxiv.org/abs/2612.01298)). MiniMax M4 reports OSWorld v2.1 80.0 (vendor). *SOV-Omni and MolmoWeb are LLM/VLM backbones trained for actions; they are not new action-native architectures.* | Emerging |
| **MoE** | Very large sparse models: Ergo (1.1T/55B, ~5% active), MiniMax M4 (2.74T/66B, ~2.4%), Step 5 (600B/27B). Small ones: Qwen4-35B-A3B (~9%), Unlimited-SVG (3.34B/0.5B), MedGemma 2 26B-A4B. Serving: SGLang 1.0 adds **Paged Experts offloading**; transformers 5.25 **deprecates tensor parallelism on MoE**, so use expert parallelism. Paper: *Laying Off Experts* ([2612.01722](https://arxiv.org/abs/2612.01722)) shows that removing 25% of experts, chosen by domain, raises in-domain perplexity by only 7–15%, versus ~52% for random pruning. That suggests room to compress MoE models for specific domains. | Production-capable |
| **VLM** | Qwen4 takes image and video natively. Molmo 3 adds 3D, depth, surface normals and native segmentation. MedGemma 2 is a clinical VLM. Unlimited-SVG pairs a DeepSeek-OCR encoder with an MoE decoder. | Production-capable |
| **MLM / encoders** | No new encoder-only (ModernBERT-class) release found. Mistral Multimodal Embed and the Nemotron 3.5 Embed/Rerank report (weights pre-window) continue the shift from BERT-style encoders to LLM-derived embedders. | Widely adopted (classic); evolving |
| **SLM** | Strongest per unit of compute this week: Qwen4-35B-A3B, then MedGemma 2 E4B and Molmo 3 4B. DR-Tulu2-4B scores within 0.9 points of Qwen3.5-397B on deep-research benchmarks (vendor). | Production-capable |
| **SAM / segmentation** | No new official Meta SAM. Independent SAM 3 derivatives: Dr. SAM3 ([2612.06248](https://arxiv.org/abs/2612.06248)), text-prompted 3D CT/MRI segmentation with no fine-tuning; and cross-domain few-shot segmentation via SAM3 prompt-space distillation ([2612.03468](https://arxiv.org/abs/2612.03468)). Molmo 3 adds VLM-native segmentation. | Production-capable (SAM 3); derivatives research-stage |
| **Inference hardware** | Trainium3SR splits prefill and decode across different chips (preview). NVIDIA claims >1,000 Vera Rubin racks per month. | Emerging |

**Total vs active parameters, in brief.** Total parameters set the memory and storage footprint: every expert has to be resident or offloadable. Active parameters set the compute per token and the decode speed. For example, Ergo needs a multi-GPU node just to hold its weights, but each token costs roughly what a 55B dense model costs. Qwen4-35B-A3B fits in laptop RAM when quantized and decodes like a ~3B model.

### SLM / local table

| Model | Size class | Quantized size | Context | License | Runtimes | Best use |
|---|---|---|---|---|---|---|
| Qwen4-35B-A3B | 14–32B+ (3B active) | ~18 GB at 3-bit GGUF | ~1M (vendor) | Apache 2.0 | Ollama, llama.cpp, transformers, SGLang | Local coding / multimodal assistant |
| MedGemma 2 E4B-it | 3–8B effective | Not verified | Not verified | HAI-DEF terms (likely) | transformers | On-device clinical assistant |
| Molmo 3 4B / 8B | 3–8B | Not verified | Not disclosed | Apache 2.0 (4B card); some data research-only | transformers v5.26 | Visual grounding, depth, segmentation |
| MolmoWeb 2 4B/9B | 3–14B | Not verified | Not disclosed | Apache 2.0 | — | Local browser agents |
| DR-Tulu2-4B | 3–8B | Not verified | Not disclosed | Open (Ai2) | — | Private deep-research agent |
| Mistral Multimodal Embed | 1–3B | — | — | Apache 2.0 | — | Multilingual multimodal RAG |
| Unlimited-SVG | 3–8B (0.5B active) | — | — | MIT | — | Diagram / logo vectorisation |

---

## Section 5 — Voice & Audio Intelligence

| Model | Developer | Release Date | Context / Audio Limit | Best For | Languages | Latency | Open weights | Price | Benchmark |
|---|---|---|---|---|---|---|---|---|---|
| Gemini 4 Live | Google | 2026-12-02 | Not disclosed | Real-time voice agents with reasoning | Live Translate 70+ | ~0.39 s to first audio (vendor) | No | Unverified | Tau Voice v2 79.6% (vendor) |
| MAI-Transcribe-2.5 | Microsoft | 2026-12-03 (preview) | 1 h audio transcribed in <6 s | Batch enterprise ASR | 65 | — | No | $0.10/audio-hour (promo) | FLEURS 4.5% (vendor); AA-WER 1.95% (independent, secondhand) |
| Voxtral Transcribe 3 Small / Mini | Mistral | 2026-12-01 | Not verified | Low-cost ASR | 53 | Realtime variants exist | Not disclosed | $0.004 / $0.0035 per min | FLEURS 4.0% (vendor) |
| SOV-Omni-1-Mini | Salesforce | 2026-12-03 | ~32K tokens, 16 kHz | Speech → tool calls | English | Turn-based | Yes (Apache 2.0) | Self-host | τ-Voice 2.0 44.9%, Big Bench Audio 97.0 (vendor) |
| Fish Audio S3 Pro | Fish Audio | 2026-12-02 | — | Multilingual TTS | 68 | 102 ms median TTFA (80 ms low-latency mode) | No | $15 / M UTF-8 bytes | AA Pronunciation Robustness 95.8%, #1 |
| Fish Transcribe Stream 2 | Fish Audio | 2026-12-02 | Streaming | Real-time STT with turn detection | Not disclosed | Streaming | No | $0.12/session-hour → $0.26 from Jan 1 | 89% spelled-email capture (vendor) |
| Qwen-Audio-3.1-Live | Alibaba | ~Nov 23–30 (borderline) | — | Full-duplex voice with background agents | Not disclosed | Not disclosed | No | $0.000710/s (Singapore) | FDB-V3 58.0 (vendor) |
| Gradium TTS (Dec 2026 default) | Gradium | ~Dec 1–2 (unverified) | — | Natural English TTS | EN (others not verified) | — | No | — | UTMOS 4.54, tied #1 on Cekura benchmark (Nov 21 beta) |

Sources: [SiliconANGLE Gemini 4 Live](https://siliconangle.com/2026/12/02/googles-gemini-4-live-and-gemini-4-live-translate-models-are-much-faster-and-smarter/) · [Azure catalog MAI-Transcribe-2.5](https://ai.azure.com/catalog/models/MAI-Transcribe-2.5) · [Mistral Voxtral 3](https://mistral.ai/news/voxtral-transcribe-3-tech-deep-dive/) · [SiliconANGLE SOV-Omni](https://siliconangle.com/2026/12/03/salesforce-open-weight-ai-model-that-turns-spoken-requests-into-actions/) · [Fish S3 Pro](https://fish.audio/blog/fish-audio-s3-pro/) · [Fish Transcribe 2](https://fish.audio/blog/fish-audio-transcribe-2/) · [MarkTechPost Qwen-Audio-3.1-Live](https://www.marktechpost.com/2026/12/02/alibaba-qwen-audio-3-1-live-full-duplex-speech-model/) · [Gradium](https://gradium.ai/blog/new-tts-model-dec-2026)

**Analysis:** Cheap batch ASR is now very cheap. MAI-Transcribe-2.5 costs $0.10 per audio hour versus $0.24 per hour for Voxtral Small. The competition has moved to **streaming turn-taking, tool calling while speaking, and reasoning inside the voice loop**. None of this week's major voice releases states Hindi or Indic quality separately. Test them yourself before assuming Indian-English or Hinglish quality.

**Checked with nothing new found:** OpenAI realtime, ElevenLabs, Deepgram, AssemblyAI, Cartesia, Kyutai, Sesame, Hume, NVIDIA Parakeet/Canary, Meta, Microsoft VibeVoice.

---

## Section 6 — Multilingual & Indian-Language AI

| Model | Developer | Date | Languages | Architecture | Availability | Evidence |
|---|---|---|---|---|---|---|
| **Gnani Evon v3.5** | Gnani.ai | 2026-12-03/04 | 30 Indian languages + English; native script and romanised; Hinglish | 31.6B hybrid Mamba-Transformer MoE built on NVIDIA Nemotron, 1.2T tokens of continued pre-training | API (`gnani-evon-3.5`), hosted in India; proprietary. Previous v3.3 is open (Apache 2.0, [HF](https://huggingface.co/gnani/gnani-evon-v3.3-30b-a3b)) | 148 ms TTFT; IndicSafe 88.4% (vendor). [CXOToday](https://cxotoday.com/media-coverage/gnani-ai-launches-gnani-evon-3-5-an-indic-first-language-model-for-indias-voice-calling-and-agentic-workflows/) |
| Cars24 / Deployment Inc: EchoFlex (STT), Atom, Molecule, Quarks (TTS) | Cars24 | ~Nov 30 / Dec 1 | Hindi, Hinglish; Atom covers 11 Indian languages | EchoFlex is fine-tuned from Voxtral; Quarks runs on device | Not disclosed | EchoFlex WER 31% vs 58% for the base model on 199 calls (vendor; small sample). [Inc42](https://inc42.com/buzz/cars24-eyes-enterprise-ai-revenue-with-launch-of-six-specialised/) |
| Mistral Multimodal Embed | Mistral | ~Dec 1 | 100+ (XM3600 covers 36) | 1.24B embedder | Apache 2.0 | XM3600 R@1 59.7% (vendor) |
| Gemini 4 Live Translate | Google | Dec 2 | 70+ | Speech-to-speech | API | Indic subset not itemised |

**Recent context (pre-window):** Chariot-1 from the IndiaAI Mission (Nov 26) is an 11B/4B-active MoE plus TTS covering English and 10 Indian languages ([DD India](https://ddindia.co.in/2026/11/indiaai-mission-supported-chariot-1-foundation-models-launched-to-boost-indigenous-ai-capabilities/)). Sarvam upgraded its 105B model (~Nov 23). Soket EKA-1 (Nov 3).

**Cross-lingual retrieval pattern (query in Hindi → retrieve English → answer in Hinglish):** Candidates to test are Mistral Multimodal Embed or the Nemotron 3.5 Embed retrievers, with Qwen4-35B-A3B or Gnani Evon v3.5 as the generator. **No in-window independent Indic benchmark (IndicGenBench, IndicQA, FLORES) results were found for any new model.** All Indic claims are vendor claims.

**Checked with nothing new found:** Sarvam, Krutrim, BharatGen, AI4Bharat, CoRover/BharatGPT, Soket, Google/Microsoft Indic.

---

## Section 7 — Coding & Agentic AI

| Model | Coding evidence | Fit |
|---|---|---|
| Amazon Ergo | Vendor: DeepSWE 74.2, FrontierSWE v2 31.5, Terminal-Bench 4.0 46.2 | Autonomous agents and large repos via Bedrock. OpenAI-compatible routers (OpenRouter, Bedrock Gateway) can feed Aider, OpenCode, Continue or Cursor |
| MiniMax M4 | Vendor: Terminal Bench 4.1 56.6, OSWorld v2.1 80.0 | Terminal and computer-use agents; cheap API |
| Qwen4-35B-A3B | Secondary: DeepSWE v1.1 61.8 | **Local coding** in VS Code via Ollama / Continue / OpenCode; small tasks to mid-size repos |
| Kimi K3.1 Pro (pre-window model) | Now #1 on the Terminal-Bench base board at 59.7 (self-reported, Dec 5 snapshot) | Strongest open agentic coder on that board; already in SGLang 1.0 |
| DR-Tulu2-4B / DR-Anything | Deep-research agent trained with RL in a simulated search environment. Training search cost **$17.52 simulated vs $4,548 on the live web** | Template for cheaply training in-house agents |
| MolmoWeb 2 | Open web agent with an RL harness | Self-hosted browser automation |

**What is genuinely new vs rebranding:**
- *New:* training agents with RL in simulated environments (DR-Tulu2); evaluating agents by deployment cost and telemetry, e.g. GPU latency and VRAM on OSWorld ([2612.02758](https://arxiv.org/abs/2612.02758)); and a benchmark where the agent chooses between shell and GUI on a computer that is actively in use ([2612.04217](https://arxiv.org/html/2612.04217v1)).
- *Mostly rebranding:* "agentic" labels on ordinary function-calling models.
- *Governance:* AWS Bedrock Gateway (gated preview) adds per-user and per-group spend caps. Useful for controlling agent spending.

---

## Section 8 — AI Infrastructure & Deployment

| Platform | In-window change | Implication |
|---|---|---|
| **SGLang** | **v1.0.0 (Dec 4)**. Strict config validation; deprecated flags removed; `--admin-api-key` required for admin routes; sgl-router 0.1.0; opt-in Rust frontend; Paged Experts; **CUDA 13 required**; Kimi-K3.1-Pro and ERNIE-5.5-Flash support. Vendor claims: up to +59% per-GPU throughput for DeepSeek-V4.1-Flash on GB300, and V4-Flash at ~14 tok/s on a single 16 GB GPU. [Release](https://github.com/sgl-project/sglang/releases) | Breaking upgrade. Audit configs and driver stack before upgrading. |
| **Ollama** | v0.40.21 (Dec 4): Qwen4-35B-A3B; sm120 (consumer Blackwell) in the Windows CUDA preset. v0.40.22-rc0 (Dec 5): MLX cache retention. [Release](https://github.com/ollama/ollama/releases) | Qwen4 is available locally on Windows and RTX 50-series today. |
| **HF transformers** | v5.25.0 (Dec 1): **kernels on by default** (`use_kernels=True`); tensor parallelism on MoE deprecated; Ergo, MiniCPM5, PI0.5 added. v5.26.0 (Dec 4): Qwen4, Molmo3, WeatherNext 2; flash-attn4 v2; RotaryEmbedding classes renamed (breaking). [Release](https://github.com/huggingface/transformers/releases) | Pin `use_kernels=False` where you need numerical reproducibility. |
| **llama.cpp** | b13028–b13039 (Dec 6): native F8_E4M3 on Metal; qwen4exp CUDA fusions. [Release](https://github.com/ggml-org/llama.cpp/releases) | Faster FP8 on Mac (contributor claims). |
| **Ray** | **2.61.0 (Dec 5)**: token auth **on by default**, including Prometheus metrics; Train V1 removal warned for Ray 3.0. [Release](https://github.com/ray-project/ray/releases) | Breaking for clusters running without auth; update monitoring scrapers. |
| **AWS (re:Invent, Nov 30–Dec 4)** | Ergo on Bedrock (cross-Region inference only); Trainium3SR preview; Trainium4 due 2H 2027; Bedrock Gateway (spend caps, routing); "AI Factories" on-premises; GPT-6 Cyber on Bedrock for eligible customers. [NextPlatform](https://www.nextplatform.com/compute/2026/12/02/aws-forges-its-own-sram-heavy-ai-compute-engine-for-decode/5313987) · [Moor](https://moorinsightsstrategy.com/field-notes/aws-reinvent-2026-recap-silicon-and-on-prem-models-for-enterprise/) | Cross-Region-only serving raises data-residency questions for Indian and EU workloads. |
| **NVIDIA (GTC DC, Dec 1–3)** | Nemotron 4 announced; Vera Rubin at a claimed >1,000 racks/month. NIM and DGX Cloud: no verified change. [Constellation](https://www.constellationr.com/insights/news/nvidia-launches-nemotron-4-family) | Rubin supply should ease into 2027 (executive claim). |
| **Lambda** | 1× H100 PCIe reportedly $3.29 → **$3.79/hr** (Dec 1) [third-party tracker] | GPU rental prices are rising. |
| **Modal** | H100 reportedly $3.95 → $4.29/hr; A100-80G $2.50 → $2.69 ("Dec 2026", no exact date) [third-party] | Same direction. |
| **RunPod** | Only a B300 how-to blog post (Dec 6) | — |
| **Northflank, BentoML (latest v1.4.40, Oct 23), Replicate (now part of Cloudflare), Together, HF Inference Providers/Endpoints/Spaces, Vertex (now "Gemini Enterprise Agent Platform"), Azure AI Foundry, Databricks, Fireworks, Groq, Cerebras, OpenRouter, DeepInfra, Baseten, Fal, Cloudflare Workers AI, vLLM (v0.34.0, Nov 16), LM Studio, Open WebUI (v0.13.5, Nov 25)** | **No verified change in window** | — |

Pre-window note: since Nov 18, Hugging Face routes LLM calls through OpenRouter and no longer accepts your own provider keys for them.

---

## Section 9 — Research Papers & Technical Breakthroughs

| # | Paper | Date | Problem → Innovation | Result / limitation | Implication |
|---|---|---|---|---|---|
| 1 | Characterizing Latent Reasoning Dynamics in LLMs (Humane, Chakraborty, Naphade, Sahu, Rish) [2612.02425](https://arxiv.org/abs/2612.02425) | Dec 1 | Can we see latent reasoning? A VAE over the KV cache, used for state-space analysis | Reasoning trajectories descend into "error basins". Analysis only, no benchmark gains | Evidence for the latent-reasoning / concept-model line |
| 2 | Nemotron 3.5 Embed & Rerank (NVIDIA) [2612.02850](https://arxiv.org/abs/2612.02850) | Dec 1 | Multimodal, multilingual retrieval at 1B and 8B | ViDoRe V3: 8B scores 61.47 image+text (vendor). OpenMDW license | Strong open multimodal RAG stack |
| 3 | Laying Off Experts [2612.01722](https://arxiv.org/abs/2612.01722) | Dec 1 | Domain-conditioned MoE expert pruning | Removing 25% of experts: +7–15% in-domain perplexity vs ~52% for random | Cheaper domain-specific MoE deployment |
| 4 | ZOMoE [2612.03361](https://arxiv.org/abs/2612.03361) | Dec 2 | Zeroth-order fine-tuning breaks when perturbations flip expert routing | One-sided estimation plus expert replay | Memory-light MoE fine-tuning |
| 5 | SealKV (Yang, **Tri Dao**, Netravali, Saha, Balın) [2612.02036](https://arxiv.org/abs/2612.02036) **[low-confidence, single index]** | Dec 1 | Low-bit KV-cache compression via trellis-coded quantization, no calibration | ~6.6× memory reduction on Qwen3-14B with −0.37 quality; 2.8–3.4× decode speedup at 64K context in vLLM | Long-context serving cost |
| 6 | Shell or Screen? [2612.04217](https://arxiv.org/html/2612.04217v1) | early Dec | 207 tasks on a live, in-use computer; agent chooses shell or GUI | First benchmark of this kind (authors' claim) | More realistic computer-use evaluation |
| 7 | Beyond Binary Benchmarks [2612.02758](https://arxiv.org/pdf/2612.02758) | Dec 1 | Reruns OSWorld's 369 tasks measuring latency and VRAM | Telemetry-grounded evaluation | Cost-aware agent selection |
| 8 | AlignVLA [2612.01027](https://arxiv.org/abs/2612.01027) | Dec 1 | VLA robustness to perturbations via action and progress consistency | — | Robotics reliability |
| 9 | Consecutive Action Chunks Generation [2612.01298](https://arxiv.org/abs/2612.01298) | Dec 1 | Samples several action chunks and picks the one that best continues the previous chunk | — | Smoother VLA control |
| 10 | Dr. SAM3 (Youn et al.) [2612.06248](https://arxiv.org/abs/2612.06248) | Dec 3 | Text-prompted 3D CT/MRI segmentation by adapting SAM 3 | Best Dice among text-prompted models on external data, no fine-tuning (authors) | Medical imaging with no labelled data |
| 11 | Cross-Domain Few-Shot Segmentation via Dual-level Distillation on SAM3 [2612.03468](https://arxiv.org/abs/2612.03468) | Dec 2 | Learns a reusable category prototype in SAM3's prompt space | — | Industrial inspection with few labels |
| 12 | From Dilution to Alignment: SALSA (Guan et al.) [2612.01078](https://arxiv.org/abs/2612.01078) | Dec 1 | Safety alignment degrades as context grows | Improves long-context safety over GSPO baselines | Relevant to long-context agent safety |
| 13 | DR-Tulu2 / DR-Anything (Ai2) [coverage](https://letsdatascience.com/news/ai2-releases-dr-tulu-2-open-4b-deep-research-agent-4b8632cd) | ~Dec 1 | RL for deep-research agents fully inside simulated search | State of the art among open agents on 9 of 10 benchmarks (vendor); 4B parameters | Cheap agent training |
| 14 | FLUNG 8B (BFL) [coverage](https://explainx.ai/blog/black-forest-labs-flung-8b-language-flow-model-december-2026) | ~Dec 3 | Flow-matching, non-autoregressive language model | Quality vs autoregressive models unverified | Possible new decoding paradigm |

Also posted in the window, not reviewed: *The Impossibility of Universal Alignment* (2612.04420, position paper), *TagOut* (2612.04470, restricting agent tools), and *Mask-Driven Multi-Token Prediction for Speech LLMs* (2612.06192; its date may fall just after the window).

**NeurIPS 2026** is in Sydney (starting ~Dec 6), with satellites in Atlanta and Paris from Dec 9. Awards session Dec 10. **No Best Paper announcements in window; check next week.**

---

## Section 10 — Benchmarks & Performance

| Benchmark | Development | Verification |
|---|---|---|
| ARC Prize 2026 (Dec 4) | ARC-AGI-3: 1st Tufa Labs 72.56%, 2nd Fields Model 71.2%, 3rd NVARC3 59.3%. ARC-AGI-2: Fields Model ~91.25%. [arcprize.org](https://arcprize.org/blog/arc-prize-2026-results-analysis) | **Independent** |
| Artificial Analysis Intelligence Index v5.0.2 | Added: Ling 3.2 Flash (33, Dec 5), MiniMax-M4 (47), GLM-5.4 Max (42), Ergo (38), Qwen4-35B-A3B (25), Step 5 (40). Third-party Dec 2 snapshot of the top: Claude Fable 5.2 (max) 65, GPT-6.2 Astra (max) 62, Gemini 4 Neon 62; top open-weights model Kimi K3.1 Pro 47 (snapshot not confirmed on AA's own site). [changelog](https://artificialanalysis.ai/changelog) | Independent (secondhand) |
| Terminal-Bench (Dec 5 snapshot) | Base board: Kimi-K3.1-Pro #1 at 59.7, replacing GLM-5.3 | Self-reported submissions |
| SWE-bench Verified | Sources conflict: Ornith-1.5-397B at 86, Claude Fable 5 at 95.0 on llm-stats | Self-reported; **not comparable**. No independent update in window |
| LMArena | Aggregators: Gemini 4 Carbon #1 on Text (~1527–1539); Claude Opus 5.5 (Max) #1 on WebDev at 1818 (Dec 4) | **Unverified**; official page not reached |
| Voice | AA Pronunciation Robustness: Fish S3 Pro 95.8% #1. AA-WER: MAI-Transcribe-2.5 ~1.95% | Independent (secondhand) |

**Methodology caveats:**
- MiniMax M4 claims the best open-weight score on 27 of 30 benchmarks, but the independent Vals Index places it **15th of 45**. Vendor-chosen benchmark suites overstate rankings.
- Vendor "Terminal-Bench 4.0" and "4.1" figures (Ergo, M4) are different versions and are **not comparable** with each other.
- AA-WER is mostly English. It does not tell you how a model handles Hinglish.

---

## Section 11 — Pricing & Cost Optimisation

| Item | Old | New | Status |
|---|---|---|---|
| Gemini 4 Carbon / Argon (per M tokens, in/out) | $2 / $10 | **$4 / $20** (cached $0.10 → $0.20) | Published by Google per aggregators, effective Dec 1; verify on Google's pricing page |
| Gemini 3.8 / 3.6 Flash | — | Doubling Jan 1, 2027 | Reported |
| Amazon Ergo (Bedrock) | new | $1 / $3; cached $0.03 | Published |
| MiniMax M4 | new | $0.80 / $3.10 | Published |
| Qwen4-35B-A3B (API) | new | $0.06 / $0.36 | Published (secondary) |
| Kimi K3.1 Pro (one reseller) | — | −8% output | Verified analysis; the apparent "47% cuts" were mostly provider switching |
| MAI-Transcribe-2.5 | — | $0.10/audio-hour (promo) | Published |
| Voxtral Transcribe 3 Small / Mini | — | $0.24 / $0.21 per audio-hour | Published |
| Fish Transcribe Stream 2 | — | $0.12 → $0.26 per session-hour from Jan 1 | Published |
| FLUX 3.1 | — | $0.015 / $0.030 per MP | Published |
| Lambda H100 PCIe | $3.29/hr | $3.79/hr | Third-party tracker |
| Modal H100 | $3.95/hr | $4.29/hr | Third-party tracker |

**Example workload (calculated estimate).** Assumptions: an agentic coding job of 2M input tokens (50% cache hits) plus 0.3M output tokens, per developer per day.
- **Ergo:** 1M × $1 + 1M × $0.03 + 0.3M × $3 = **≈ $1.93/day**.
- **Gemini 4 Carbon (new price):** 1M × $4 + 1M × $0.20 + 0.3M × $20 = **≈ $10.20/day**.
- **Qwen4-35B-A3B API:** **≈ $0.17/day**, assuming no cache discount.

These estimates are about cost, not quality; the models are not equivalent.

**Best capability per dollar this week:** Qwen4-35B-A3B (local or API), Ergo (frontier-class open model on Bedrock), and MAI-Transcribe-2.5 (ASR).

---

## Section 12 — Strategic Recommendations

| Priority | Model / Technology | Why It Matters | Recommended Action |
|---|---|---|---|
| 1 | Qwen4-35B-A3B (Ollama / llama.cpp) | Apache-2.0 multimodal MoE that fits on a laptop | **Experiment immediately.** Run it as the local coding/RAG model in VS Code (Continue or OpenCode) and compare with your current SLM |
| 2 | GPT-5 / GPT-5 mini / o3 retirement on Dec 11 | Production breakage risk | **Experiment immediately.** Inventory dependencies and migrate this week |
| 3 | Gemini 4 price doubling | Budget impact | **Experiment immediately.** Re-cost Gemini workloads; add routing fallbacks |
| 4 | Amazon Ergo on Bedrock | Frontier-class open model at $1/$3 | **Evaluate within 30 days.** Run an agentic-coding bake-off; have legal review the license clause and cross-Region data residency |
| 5 | MAI-Transcribe-2.5 vs Voxtral 3 vs your current ASR | ASR price falling | **Evaluate within 30 days** on Indian-English and Hinglish call audio |
| 6 | Gnani Evon v3.5 | Indic-first voice-agent LLM hosted in India | **Evaluate within 30 days** on Hinglish and regional-language test sets; request independent IndicGenBench scores |
| 7 | SGLang 1.0 / Ray 2.61 / transformers 5.25 | Breaking defaults | **Evaluate within 30 days.** Stage upgrades; CUDA 13 driver plan; Ray auth tokens |
| 8 | Gemini 4 Live / SOV-Omni-1-Mini | Speech-to-action agents | **Evaluate within 30 days.** Prototype one voice workflow that makes tool calls |
| 9 | MiniMax M4 | Strong computer-use claims; weights pending | **Monitor** until the weights and license are published |
| 10 | Mistral Multimodal Embed / Nemotron 3.5 Embed | Multilingual multimodal retrieval | **Evaluate within 30 days** for document-intelligence RAG |
| 11 | Trainium3SR | Decode-optimised silicon | **Monitor** (limited preview, no price) |
| 12 | FLUNG 8B, Large Concept Models | Non-autoregressive / latent paradigms | **Not ready for adoption.** Research watch |

---

## Section 13 — Emerging AI Architecture Watchlist

| Architecture / Model Family | Latest Development | Maturity | Strategic Importance | Recommended Action |
|---|---|---|---|---|
| Very large sparse MoE (>1T) | Ergo 1.1T/55B; MiniMax M4 2.74T/66B; Paged Experts in SGLang | Production-capable | High: sets frontier open-model economics | Evaluate |
| Small MoE (≤4B active) | Qwen4-35B-A3B, MedGemma 2 26B-A4B, Unlimited-SVG | Production-capable | High for local and edge AI | Experiment |
| Hybrid Mamba-Transformer MoE | Gnani Evon v3.5 (on Nemotron) | Emerging | Medium–High for low-latency voice | Evaluate |
| Loop / recurrent-depth Transformer | GLM-5.4 "Loop Transformer" | Early experimental | Medium | Monitor |
| Flow-matching / non-autoregressive LMs | BFL FLUNG 8B | Research-stage | Potentially high (latency) | Monitor |
| Large Concept / latent reasoning | Latent-reasoning dynamics paper (2612.02425) | Research-stage | Medium | Monitor |
| Speech-to-action (LAM-like) | SOV-Omni-1-Mini, Gemini 4 Live with thinking, Qwen-Audio-3.1-Live | Emerging | High for voice agents | Evaluate |
| Open visual web agents | MolmoWeb 2 | Emerging | Medium–High | Evaluate |
| VLA (robotics) | AlignVLA, action-chunk continuity | Early experimental | Medium | Monitor |
| Promptable segmentation (SAM 3 derivatives) | Dr. SAM3 (medical 3D), few-shot SAM3 distillation | Production-capable base; derivatives research-stage | Medium | Monitor |
| Prefill/decode disaggregated silicon | Trainium3SR | Emerging | Medium–High | Monitor |

---

## Section 14 — Research Backlog
1. **Verify on primary sources next run:** Qwen4 exact active parameter count; Molmo 3 license; Gemini 4 Live pricing and context; Voxtral 3 release date (Oct 20 vs Dec 1); SealKV existence and authorship; MolmoWeb 2 details.
2. **NeurIPS 2026 Best Paper awards** (Dec 10) and notable orals.
3. **Grok 4.8** (teased for ~Dec 9) and **Nemotron 3.5 Decision 8B** (~Dec 15).
4. **MiniMax M4 open weights:** license and the hardware needed to run 2.74T parameters.
5. **Indic benchmarking:** run IndicGenBench, IndicQA and FLORES subsets on Gnani Evon 3.5, Qwen4 and Ergo.
6. **Ergo license deep-dive:** what the $20M model-revenue clause means for enterprise SaaS.
7. **Hinglish ASR shoot-out:** MAI-Transcribe-2.5, Voxtral 3, Fish Transcribe Stream 2, EchoFlex.
8. **Fallback pipeline:** implement the provider-neutral GitHub Actions runner in `docs/fallback-architecture.md`.
9. **Network allowlist:** add huggingface.co, arxiv.org, aws.amazon.com, mistral.ai, blog.google and the main vendor domains to the environment policy so specifications can be checked against primary sources.

---

*Database: `data/model-database.json` (initialised this week; all entries status `new`). Next report: Monday 2026-12-14 IST, covering Dec 7–13.*
