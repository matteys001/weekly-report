# Weekly Frontier AI Intelligence | 2026-12-14

| Field | Value |
|---|---|
| Report generated | Monday 2026-12-14, ~05:30 IST |
| Research period | Mon 2026-12-07 → Sun 2026-12-13 (IST) |
| Final source verification | 2026-12-14 ~05:20 IST |
| New models discovered | 24 (including 2 research models and 1 announced but not yet generally available) |
| Model updates identified | 9 |
| Architecture developments | 8 |
| Research papers reviewed | 20 (9 NeurIPS 2026 award papers + 11 arXiv) |
| Infrastructure developments | 10 |
| Voice & multilingual developments | 13 |
| Run type | Primary (Claude Code scheduled run). Second weekly run; database updated |

> **Source-confidence notice (read first).** As last week, the sandbox network policy blocked direct fetches of huggingface.co, arxiv.org, openai.com, fortune.com, blog.neurips.cc and most vendor sites, and the GitHub REST API also returned 403. The facts below come from:
> - **(a)** release tags read with `git ls-remote`, and the Open WebUI CHANGELOG read from its repo (**high confidence**);
> - **(b)** dated search-engine results that point to primary URLs (official blogs, changelogs and the OpenAI deprecations page) (**medium–high**);
> - **(c)** aggregator coverage (**medium**).
>
> **[single-source]** marks items found in only one outlet. All numbers are **vendor-reported** unless marked *independent*. arXiv posting dates were inferred from the IDs and should be checked.

---

## Section 1 — Executive Intelligence Brief

### Ten most important developments
1. **OpenAI GPT-6.3 Astra (Dec 11), the new flagship.**
   - **Price:** $8 / $40 per M tokens, unchanged from GPT-6.2 Astra. Cached input $0.40. A long-context rate applies to the whole request when input exceeds 272K tokens.
   - **Context:** ~1.05M tokens (≈922K input + 128K output).
   - **New:**
     - **"Persistent mode"** in Codex and the API keeps working on one task for more than 24 hours.
     - **Native audio and video input** in the Responses API, with no separate transcription step.
   - **Benchmarks:**
     - **Artificial Analysis Intelligence Index 64**, #2, one point behind Claude Fable 5.2 (65), at about 1/4 of Fable's cost per index task ($6.13 vs $26.54) *(independent)*.
     - **Vals Index #1** at 71.74% *(independent)*.
     - Terminal-Bench 4.1: 67.3% *(vendor)*.
2. **The GPT-5 family API shutdown was scheduled for Dec 11** (OpenAI deprecations page). No delay was reported, but no source confirmed it actually happened. It covers gpt-5, gpt-5-mini, gpt-5-nano, gpt-5-pro and older o3/o3-pro snapshots. The official replacements are gpt-5.6-sol, -terra and -luna. **Next:** GPT-5.6 Sol leaves ChatGPT and Codex on **Dec 23**.
3. **Google Gemini Transcribe 1 and Transcribe Live 1 (Dec 10).**
   - **Transcribe 1** is batch ASR: up to 8 h of audio, 93 languages, word-level timestamps, diarization of up to 8 speakers (for clips under 15 min), and up to 1,000 custom terms.
   - **Price:** ~$0.19/h batch, ~$0.38/h streaming.
   - **Accuracy:** AA-WER 2.2%, down from 2.6% *(independent)*.
4. **Cohere Transcribe 2 and Transcribe 2 Nano (Dec 7).**
   - **Models:** open-weight Conformer encoder-decoder ASR, ~2B and ~450M parameters, 14 languages, Apache 2.0.
   - **Accuracy:** #1 among open models on the HF Open ASR Leaderboard, at 4.39% average English WER (vendor).
   - **Support:** supported in transformers 5.27 on release day.
   - **Gaps:** **no Indic languages, no streaming, no diarization.**
5. **Zyphra ZAYA1.5-8B-Diffusion (Dec 10).**
   - **Model:** open-weight (Apache 2.0) MoE, 8.8B total / 1.3B active, with diffusion draft heads used for *self-speculative* decoding.
   - **Speed:** ~2.1× decoding throughput.
   - **Benchmark:** SWE-bench Verified 61.1% (vendor).
   - **Why it matters:** this is the first open diffusion-accelerated MoE coder with a vLLM recipe.
6. **Nanbeige4.3-3B (Dec 8).** A 3B looped-Transformer SLM with 512K context, Apache 2.0 license and official GGUF builds. The vendor claims **SWE-bench Pro 67.85**, which is implausibly high for 3B; **verify it independently before relying on it.**
7. **Meta Muse Ember 1.1 (Dec 8).**
   - **Model:** closed agent/sub-agent model with 1M context that takes text, image, video, PDF and audio.
   - **Price:** $0.07 / $0.35 per M tokens (aggregator).
   - **Benchmark:** Terminal-Bench 4.0 45.96% *(Vals, independent)*.
   - **Why it matters:** a very cheap sub-agent tier.
8. **NeurIPS 2026 Best Papers (Dec 8).** NVIDIA's **Nemotron-Cascade** won Best Paper. It uses cascaded RL, and its 14B model beats the 671B DeepSeek-R1-0528 on LiveCodeBench v5/v6 (77.5/74.6 vs 74.8/73.3). Separately, **FM-Pochi-32B**, a *fully open* model trained from Olmo 3.1, reached an IMO silver-equivalent score.
9. **Image and video generation week.**
   - Nano Banana 3 (Dec 8): layers, object edits, up to 8K upscaling.
   - Midjourney V9 (Dec 9).
   - FLUX 3.1 Video (Dec 9).
   - Alibaba HappyWan (Dec 7/8): 45-second video with dialogue; #1 on the Higgsfield Video Arena.
   - **Ideogram 4.6 Dev**: open weights, 9.3B DiT, non-commercial above ~$1M revenue.
10. **GPU rental prices keep rising.**
    - Silicon Data H100 index $3.19/GPU-hr (Dec 8), **+60% year on year**.
    - CoreWeave raised its on-demand HGX H100 node price from $49.24 to $64.56/hr. Its CFO reportedly cited +30–50% quarter-on-quarter pricing for Hopper and Ampere.

### At a glance by track
- **Major releases:** GPT-6.3 Astra, Gemini Transcribe 1/Live 1, Nano Banana 3, Muse Ember 1.1, Cohere Transcribe 2, ZAYA1.5-8B-Diffusion, Nanbeige4.3-3B, Magenta RealTime 3, AlphaFold Kinome, Grafana O11y-1 / Gavel open models.
- **Architecture:**
  - Diffusion-drafted MoE decoding (ZAYA).
  - Looped-Transformer SLM (Nanbeige).
  - Weight-space foundation model (Theta).
  - Ai2 previewed its next Olmo, a 72.6B / 4.1B-active MoE.
  - A paper finds MoE transformers do **not** repair routing errors (2612.12529).
- **Infrastructure:**
  - vLLM v0.35.0: Python 3.14 / CUDA 13.2 images; legacy entrypoints deprecated.
  - transformers 5.27.
  - Ollama 0.40.22.
  - Open WebUI 0.14: coding-agent connectors, programmatic tool calling, Tool Sandbox.
  - GPU prices rising.
- **Voice:**
  - Gemini Transcribe 1/Live 1, Cohere Transcribe 2.
  - AssemblyAI TTS-1.1 (25 languages, **adds Hindi**).
  - Qwen-Audio-3.1 Understanding and TTS-Flash.
  - Gradium Phonon (40M on-device TTS).
  - Tether QVAC TranscribePsy2 (offline ASR).
  - GPT-6.3 Astra native audio input.
- **Multilingual / Indic:** **No new Indic-lab model this week.** Hindi now appears in AssemblyAI TTS-1.1 and in Gemini Transcribe's 93 languages (per-language WER not published).
- **SLM / local:** Nanbeige4.3-3B (GGUF), ZAYA1.5-8B-Diffusion (1.3B active), Cohere Transcribe 2 Nano (450M), QVAC TranscribePsy2 (254M/627M), Krummholz Atlantic Lite 4B [single-source], Gradium Phonon.

### Three strategic implications
1. **Long-running autonomous agents are now a product tier.** GPT-6.3 Astra's persistent mode (>24 h tasks), Anthropic's async tools for the Messages API and Managed Agents (reported Dec 9), and OpenRouter's finding that **79% of tokens now come from agentic keys** all point the same way. Enterprises need run-level budgets, checkpointing, and audit trails that last days, not single requests.
2. **The frontier is converging on price at $8/$40.** GPT-6.3 Astra and Claude Fable 5.2 sit at the same list price and within 1 index point of each other. The difference now shows in **cost per completed task**, set by token efficiency ($6.13 vs $26.54 per AA task). Procurement should benchmark cost per task, not per-token price.
3. **Self-hosting is getting more expensive while small open models get stronger.** H100 rental is +60% year on year, but this week's 1–3B-active models (ZAYA 1.3B active, Nanbeige 3B, Qwen4-35B-A3B from last week) target laptop and edge hardware. Plan to push routine coding, RAG and ASR workloads onto small local models, and keep paying frontier prices only for hard tasks.

---

## Section 2 — Frontier Model Release Tracker

### 2.1 Mandatory primary model table (new releases in window)

| Model | Developer | Release Date | Max Context Window | Best For |
|---|---|---|---|---|
| GPT-6.3 Astra | OpenAI | 2026-12-11 | ~1.05M tokens (≈922K in + 128K out) | Frontier coding, professional work, long-running agents (persistent mode), audio/video understanding |
| Muse Ember 1.1 | Meta | 2026-12-08 | 1,048,576 tokens (OpenRouter) | Cheap agent / sub-agent tier, multimodal input |
| Nano Banana 3 | Google | 2026-12-08 | N/A (image) | Image generation and editing with layers and object edits; 1K/2K native, 4K/8K upscale |
| Gemini Transcribe 1 | Google | 2026-12-10 | Up to 8 h of audio | Batch multilingual ASR (93 languages) with diarization |
| Gemini Transcribe Live 1 | Google | 2026-12-10 | Streaming | Real-time captions and voice-agent ASR |
| Qwen-Audio-3.1-Understanding | Alibaba Qwen | 2026-12-08 | Not disclosed | Speaker-attributed transcription, speech/sound/music understanding |
| qwen-audio-3.1-tts-flash | Alibaba Qwen | 2026-12-09 [single-source changelog line] | N/A | Low-latency TTS (details not published) |
| Cohere Transcribe 2 / 2 Nano | Cohere | 2026-12-07 | N/A (batch audio) | Self-hosted open ASR, 14 languages |
| ZAYA1.5-8B-Diffusion | Zyphra | 2026-12-10 | Not verified | Fast local coding and agents (8.8B / 1.3B active) |
| Nanbeige4.3-3B | Nanbeige LLM Lab | 2026-12-08 | 512K | On-device agentic coding (claims unverified) |
| Magenta RealTime 3 | Google (Magenta) | 2026-12-08 | N/A (live audio) | Live music accompaniment (2.3B, open weights) |
| HappyWan / HappyWan Prime | Alibaba | 2026-12-07/08 | N/A | 45-second video with dialogue, music and SFX (API, $0.10/s) |
| Midjourney V9 | Midjourney | 2026-12-09 | N/A | Image generation (no API) |
| FLUX 3.1 Video | Black Forest Labs | 2026-12-09 | N/A | Reference-driven short video with sound |
| Ideogram 4.6 Dev | Ideogram | 2026-12-09/10 | N/A | Open-weight image editing and typography (9.3B DiT) |
| MAI Code 2.1 | Microsoft AI | 2026-12-10 (announced; Copilot/Foundry "very soon") [single-source] | Not verified | Coding agent; AA Coding Agent Index 53 |
| AlphaFold Kinome | Google DeepMind + EMBL-EBI | 2026-12-10 | N/A | Kinase–phosphosite mapping (research) |
| O11y-1 Flash; Gavel-1 / Flash / Nano | Grafana Labs | 2026-12-10 | Not disclosed | Observability agents; agent-success judges |
| QVAC TranscribePsy2 (0.6B / 0.25B) | Tether AI Research | 2026-12-10 | N/A | Offline on-device ASR (25 / 8 European languages) |
| Gradium Phonon | Gradium | 2026-12-10 | N/A | 40M on-device TTS, 15 languages (CC BY-NC) |
| Atlantic 27B / Atlantic Lite 4B 1.0 | Krummholz AI | 2026-12-07 [single-source] | Not verified | Evidence-seeking VLM that abstains when unsure |
| Theta (200M/1B/3B) | Weight Space Labs | 2026-12-08 | N/A | Research: latent space of neural-network weights |
| Vernier-Det / Vernier-Prob | Ai2 | 2026-12-07 | N/A | Downscaling weather forecasts to 100 m (research) |

### 2.2 Updates, previews, announcements and deprecations

| Item | Type | Date | What changed |
|---|---|---|---|
| GPT-5 / -mini / -nano / -pro, o3 / o3-pro (API) | **Deprecation (scheduled; execution not independently confirmed)** | Dec 11 | Scheduled shutdown per the [OpenAI deprecations page](https://developers.openai.com/api/docs/deprecations). Replacements: gpt-5.6-sol / -terra / -luna. GPT-5.6 Sol leaves ChatGPT, Work and Codex on **Dec 23** |
| Claude Duet | Research preview → GA | Dec 10 | Pro, Max, Ultra and Team plans in 150+ countries; excludes the UK, EEA and Switzerland. [Changelog](https://claude.com/changelog/claude-duet-out-of-research-preview) |
| Anthropic async tools (Messages API, Managed Agents) | Feature | Dec 9 (aggregator) | Agents keep working while slow tool calls run |
| Anthropic usage policy | Policy | Dec 8 (aggregator) | Bans developing new attacks on widely used cryptography |
| Next Olmo (unnamed) | Preview | Dec 10 (NeurIPS) | 72.6B MoE with 4.1B active, 14T tokens. Vendor claims it matches Olmo 3 32B at ~70% less compute. Release in early 2027 [mainly single-source] |
| AssemblyAI-TTS-1.1 | Update | Dec 7–9 | 6 → **25 languages, including Hindi**; watermarked; $15 per M characters |
| AssemblyAI STT-3.7 | Default switch | Dec 8 | Existing Universal-3.x Pro accounts were moved automatically. **Check whether any regression tests are pinned to the old model** |
| Gradium TTS API | Update | Dec 8 | 15 languages / 45+ accents; Arena Elo 1011 → 1051 (vendor) |
| Deepgram Nova-3 | Update | Dec 9–10 [single-source] | Accuracy improvements for several languages (unspecified) |

**Expected but not shipped in the window:**
- **xAI Grok 4.8:** no release. The xAI docs still list Grok 4.7.
- **NVIDIA Nemotron 3.5 Decision 8B:** due mid-December; weights not confirmed public.
- **DeepSeek V5 / V4.2:** rumour only.
- **Zhipu GLM-5.5 (~3T):** a December target was reported, but it may slip to Q1 2027.
- **MiniMax M4 weights:** still pending.

**Checked with nothing new found:** Amazon, Mistral (last changelog entry Oct 22), IBM Granite, Baidu, Tencent, ByteDance Seed, Moonshot, Xiaomi, Meituan, Liquid, Thinking Machines, LG, StepFun, Ant, 01.AI, Huawei, AI21, Databricks, Reka, Stability, Apple, Samsung. Google released no new Gemini or Gemma text model this week.

### 2.3 Frontier model detail

| Model | Params | Architecture | License | Modalities | Price (in/out per M) | Key benchmarks | Sources |
|---|---|---|---|---|---|---|---|
| GPT-6.3 Astra | Not disclosed | Not disclosed | Proprietary | Text, image, audio, video → text | $8 / $40; cached $0.40; batch −50% | **Independent:** AA Index 64 (#2); FrontierCode-AA 2.0 48%; Vals Index 71.74% (#1 of 31); Vals Terminal-Bench 4.1 71.72%; **SWE-bench Multimodal 43.1% vs 70.2% for the prior best (a weak spot)**. **Vendor:** Terminal-Bench 4.1 67.3% | [AA](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence) · [Vals](https://www.vals.ai/blogs/gpt-6-3-astra-evaluation) · [CNBC](https://www.cnbc.com/2026/12/11/openai-announces-gpt-6point3-astra-its-latest-ai-model.html) · [OpenAI model page](https://developers.openai.com/api/docs/models/gpt-6.3-astra) · [OpenRouter](https://openrouter.ai/openai/gpt-6.3-astra) |
| Muse Ember 1.1 | Not disclosed | Not disclosed | Proprietary (Meta Model API) | Text, image, video, PDF, audio → text | $0.07 / $0.35 (aggregator; unverified) | **Independent (Vals):** Terminal-Bench 4.0 45.96%. **Vendor:** ALE v1.0 Linux 66.4 | [OpenRouter](https://openrouter.ai/meta/muse-ember-1.1) · [Meta research blog](https://research.meta.ai/blog/muse-ember-1-1) |
| MAI Code 2.1 | Not disclosed | Not disclosed | Proprietary | Code | ~$0.52/task | **Independent:** AA Coding Agent Index 53, level with GPT-6.2 Astra (MAI Code 2 scored 39) | [aichatdaily](https://www.aichatdaily.com/ai-models/microsoft-mai-code-2-1-matches-gpt-6-2) [single-source] |

---

## Section 3 — Hugging Face Intelligence

*huggingface.co was blocked. These repos are taken from secondary coverage and could not be inspected.*

**New this week (first release in window):**
| Repo / model | License | Size / quant | Runtimes | Notes |
|---|---|---|---|---|
| Zyphra ZAYA1.5-8B-Diffusion | Apache 2.0 | 9.5B checkpoint (8.8B MoE + 0.67B draft heads) | vLLM recipe ([recipes.vllm.ai](https://recipes.vllm.ai/Zyphra/ZAYA1.5-8B-Diffusion)) | Technical report pending |
| Nanbeige4.3-3B | Apache 2.0 | Official GGUF, ~2.8 GB | llama.cpp / Ollama via GGUF | Thinking and fast modes |
| CohereLabs Transcribe 2 / Nano | Apache 2.0 (secondary) | 2.15B / 0.45B | transformers ≥ 5.27 | 14 languages |
| google/magenta-realtime-3 | Weights CC BY 4.0, code Apache 2.0 (secondary) | 2.3B | — | Technical report "forthcoming" |
| ideogram-ai/ideogram-4.6-dev | Code Apache 2.0; **weights non-commercial** (business use allowed under ~$1M revenue) | bf16 38 GB / fp8 21 GB / nf4 14 GB | Diffusers-style | Fits a 24 GB GPU when quantized |
| Grafana O11y-1 Flash, Gavel-1 Flash, Gavel-1 Nano | Apache 2.0 | 27B LoRA on Qwen3.8-27B; 5B; 2B | — | o11y-bench 81.3% vs 64.1% for the base model (vendor) |
| Tether QVAC TranscribePsy2 | Apache 2.0 | 627M / 254M, GGUF | llama.cpp-style | Beats Parakeet-TDT-0.6B-v3 on 25 sets (vendor) |
| Gradium Phonon | CC BY-NC 4.0 | ~40M per language model | On-device | Not for commercial use |
| Weight Space Labs Theta | MIT | 200M / 1B / 3B | `pip install wsl-theta` | Research |
| Krummholz Atlantic 27B / Lite 4B | Apache 2.0 | Lite ~2.7 GB | — | [single-source tracker] |

**Not new (do not treat as releases):** NVIDIA Nemotron 3.5 Embed/Rerank and OpenEmbed (Dec 1), LTX-2.5 snapshot (Dec 2), Microsoft Sico-GUI (Dec 4), Qwen4-35B-A3B (Dec 3–4), MolmoWeb 2 (Dec 2).

---

## Section 4 — Architecture & Emerging Paradigms

| Track | What changed this week | Maturity |
|---|---|---|
| **LCM (Large Concept Models / latent reasoning)** | No new Large Concept Model release or verifiable paper. The nearest relevant work is *Native Fine-Grained Controllability for Token-Efficient Reasoning* ([2612.10965](https://arxiv.org/abs/2612.10965)): it controls reasoning length by masking attention to an end-of-thinking boundary token, with no weight updates. That is a token-level technique, not a latent one. *"LCM" here means Large Concept Model, not Latent Consistency Model.* | Research-stage |
| **Diffusion / non-autoregressive LMs** | **ZAYA1.5-8B-Diffusion** is a hybrid, not a pure diffusion LM. Diffusion draft heads propose blocks of tokens, and the autoregressive MoE verifies them (self-speculative decoding), for ~2.1× throughput (1× B200, FP8). This is a more practical path than last week's pure flow-matching FLUNG. | Early experimental → Emerging |
| **Looped / recurrent-depth Transformers** | **Nanbeige4.3-3B** reuses its layers in a loop to add depth without adding parameters, much as GLM-5.4's "Loop Transformer" did. That is now two production-facing models in two weeks. | Early experimental |
| **LAM / agents / computer use** | Persistent mode in GPT-6.3 Astra runs tasks for more than a day. Anthropic added async tools. Papers: *LAGEN* ([2612.08038](https://arxiv.org/abs/2612.08038)) measures how action latency hurts VLA agents; *Safety Gates for Vision Language Agents* ([2612.14401](https://arxiv.org/abs/2612.14401)) checks each click before it executes. *None of these is a new action-native architecture. They are LLM and VLM backbones with orchestration around them.* | Emerging |
| **MoE** | *Do MoE Transformers Repair Routing Errors?* ([2612.12529](https://arxiv.org/abs/2612.12529)) finds **no evidence of recovery**, and dense models damp equivalent noise better. **Implication:** routing robustness matters for quantized or pruned MoE (compare last week's expert-pruning paper). Ai2's next Olmo is a 72.6B / 4.1B-active MoE (~5.6% active), and ZAYA is 8.8B / 1.3B (~15%). | Production-capable |
| **VLM** | GPT-6.3 Astra adds native audio and video perception. Krummholz Atlantic is an evidence-seeking VLM that abstains when unsure [single-source]. *Omni2Vec* ([2612.09747](https://arxiv.org/abs/2612.09747)) turns omni-modal LLMs into embedders. | Production-capable |
| **MLM / encoders** | No new encoder-only release. ASR shows the encoder-decoder pattern (Cohere Transcribe 2 is a Conformer encoder-decoder). An interpretability paper finds coreference signals in pretrained attention ([2612.11810](https://arxiv.org/abs/2612.11810)). | Widely adopted; no change |
| **SLM** | Strongest capability per unit of compute this week: ZAYA1.5-8B-Diffusion (1.3B active), Nanbeige4.3-3B (pending verification), Cohere Transcribe 2 Nano. *SRLA* ([2612.08353](https://arxiv.org/abs/2612.08353)): a 9B solver consults a large advisor only when it suspects an error, a cheap way to route between small and large models. | Production-capable |
| **SAM / segmentation** | **No new SAM release or derivative found in the window.** SAM 3 remains the baseline. | Production-capable (no change) |
| **Weight-space models** | **Theta** encodes the weights of 50K Hugging Face models into a latent space and decodes them back, a possible foundation for model merging and generating weights directly. | Research-stage |

### SLM / local table

| Model | Size class | Quantized size | Context | License | Runtimes | Best use |
|---|---|---|---|---|---|---|
| Nanbeige4.3-3B | 1–3B | ~2.8 GB GGUF | 512K | Apache 2.0 | llama.cpp, Ollama (GGUF) | On-device coding agent (test before relying on its claims) |
| ZAYA1.5-8B-Diffusion | 8–14B total (1.3B active) | Not verified | Not verified | Apache 2.0 | vLLM | Fast local coding |
| Atlantic Lite 4B | 3–8B | ~2.7 GB | Not verified | Apache 2.0 | — | Grounded QA [single-source] |
| Cohere Transcribe 2 Nano | <1B (450M) | — | N/A | Apache 2.0 | transformers 5.27 | Laptop ASR |
| QVAC TranscribePsy2 | <1B | GGUF | N/A | Apache 2.0 | llama.cpp-style | Offline European-language ASR |
| Gradium Phonon | <1B (40M) | — | N/A | CC BY-NC | On-device | Non-commercial TTS prototyping |
| Gavel-1 Nano / Flash | 1–3B / 3–8B | — | — | Apache 2.0 | — | Judge models for agent evaluation |

---

## Section 5 — Voice & Audio Intelligence

| Model | Developer | Release Date | Context / Audio Limit | Best For | Languages | Latency | Open weights | Price | Benchmark |
|---|---|---|---|---|---|---|---|---|---|
| Gemini Transcribe 1 | Google | 2026-12-10 | 8 h per file; diarization of up to 8 speakers for clips <15 min | Long-form batch ASR | 93 | ~30% faster than Gemini 3.5 Transcribe (vendor) | No | ~$0.19/h | AA-WER 2.2% *(independent)* |
| Gemini Transcribe Live 1 | Google | 2026-12-10 | Streaming | Voice-agent ASR, captions | Not itemised | Streaming | No | ~$0.38/h | — |
| Cohere Transcribe 2 / Nano | Cohere | 2026-12-07 | Batch | Self-hosted ASR | 14 (no Indic) | Batch only | **Yes (Apache 2.0)** | Free (self-host) | Open ASR Leaderboard 4.39% / 5.22% avg WER (vendor; #1 among open models; the closed Zoom Scribe v2.1 Pro scores 4.19%); FLEURS 2.99% / 4.51% |
| Qwen-Audio-3.1-Understanding | Alibaba | 2026-12-08 | Not disclosed | Multi-speaker transcription, audio Q&A | Not disclosed | — | No | — | — |
| qwen-audio-3.1-tts-flash | Alibaba | 2026-12-09 | — | Low-latency TTS | Not disclosed | — | No | — | — [single-source] |
| AssemblyAI-TTS-1.1 | AssemblyAI | 2026-12-07/09 | — | Multilingual voice agents | 25, incl. **Hindi** | — | No | $15 per M characters | None published |
| Gradium TTS API / Phonon | Gradium | 2026-12-08 / 12-10 | — | Low-latency TTS / on-device | 15 | ~68 ms time to first audio (API) | Phonon only (non-commercial) | — | Arena Elo 1051 (vendor) |
| QVAC TranscribePsy2 | Tether | 2026-12-10 | Batch | Offline ASR | 25 / 8 European | Batch | Yes (Apache 2.0) | Free | Beats Parakeet-TDT-0.6B-v3 (vendor) |
| Magenta RealTime 3 | Google | 2026-12-08 | Live audio | Live music accompaniment | N/A | Generates 320 ms ahead (secondary) | Yes | Free | Technical report pending |
| GPT-6.3 Astra (audio input) | OpenAI | 2026-12-11 | Not verified | Audio understanding inside the LLM (tone, overlapping speakers, music) | Not itemised | — | No | Token pricing | None verified |

**Sources:**
- [Google blog: Gemini Transcribe 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/) · [eWeek](https://www.eweek.com/news/google-gemini-transcribe-1-live-1/)
- [TechCrunch: Cohere](https://techcrunch.com/2026/12/07/cohere-updates-its-open-source-transcription-model-launches-a-nano-version/) · [MarkTechPost: Cohere](https://www.marktechpost.com/2026/12/09/cohere-transcribe-2-0-open-speech-recognition-model/)
- [AssemblyAI TTS-1.1](https://www.assemblyai.com/blog/introducing-assemblyai-tts-1-1)
- [Gradium Phonon](https://gradium.ai/blog/phonon-15-languages-dec-2026)
- [QwenCloud changelog](https://docs.qwencloud.com/changelog/models)
- [Tether QVAC](https://cryptobriefing.com/tether-qvac-transcribepsy2-offline-speech)
- [Magenta RT3](https://alphasignal.ai/model/google-s-magenta-realtime-3-plays-live-music-with-you-in-40ms)
- [Unite.ai: GPT-6.3 audio](https://www.unite.ai/openai-launches-gpt-6-3-astra-with-native-audio-and-video-perception/)

**Analysis:**
- **Batch ASR is now very cheap** in both open and closed forms:
  - Gemini Transcribe 1 at ~$0.19/h and MAI-Transcribe-2.5 (last week) at $0.10/h.
  - Cohere Transcribe 2 and QVAC as free open weights.
- The useful differences are now diarization, custom vocabulary (Gemini allows up to 1,000 terms), streaming, and **language-specific accuracy**. Vendors still do not publish Indic-language results separately.
- ASR is also moving into frontier LLMs: GPT-6.3 Astra understands audio natively.
- For call analytics, this raises the choice between a dedicated ASR followed by an LLM, and a single audio-native LLM call.

**Checked with nothing new found:** ElevenLabs (Scribe v3 was in Nov), OpenAI realtime voice models, Cartesia (voices only), Kyutai, Sesame, Speechmatics, Resemble, Hume, Soniox, Inworld, Microsoft VibeVoice, NVIDIA Parakeet/Canary, Meta voice, Suno, Udio.

---

## Section 6 — Multilingual & Indian-Language AI

**No new model releases from Indian AI labs in the window.** Sarvam, Krutrim, BharatGen, AI4Bharat, CoRover/BharatGPT, Soket, Gnani, Tech Mahindra Indus, the IndiaAI Mission and Smallest.ai were all checked. No new IndicGenBench, IndicQA, MILU or FLORES results were found either.

| Development | Developer | Date | Indic relevance | Evidence |
|---|---|---|---|---|
| AssemblyAI-TTS-1.1 | AssemblyAI | Dec 7–9 | **Adds Hindi** among 25 languages | Vendor; no quality metrics |
| Gemini Transcribe 1 / Live 1 | Google | Dec 10 | 93 languages; Hindi and Hinglish coverage **not itemised** in the sources | Test on your own call audio |
| Cohere Transcribe 2 | Cohere | Dec 7 | **No Indic languages** | Vendor |
| GPT-6.3 Astra | OpenAI | Dec 11 | Native audio input; multilingual audio quality not published | — |

**Pre-window baseline:**
- Gnani Evon v3.5 (Dec 3–4): 30 Indian languages plus Hinglish.
- Chariot-1 (Nov 26).
- Sarvam 105B upgrade (~Nov 23).

**Cross-lingual retrieval (Hindi query → English documents → Hinglish answer):** the candidate stack is unchanged from last week. Use Mistral Multimodal Embed or Nemotron 3.5 Embed as the retriever, with Qwen4-35B-A3B or Gnani Evon 3.5 as the generator. Add Gemini Transcribe 1 versus MAI-Transcribe-2.5 as the ASR front end, with custom vocabulary for Indian proper nouns.

---

## Section 7 — Coding & Agentic AI

| Model / tech | Coding evidence | Fit |
|---|---|---|
| GPT-6.3 Astra | Terminal-Bench 4.1: 67.3% (vendor) and 71.72% (Vals harness, independent). FrontierCode-AA 2.0: 48% (independent). **SWE-bench Multimodal: 43.1%, weak** | Large repos and autonomous agents via the Codex/OpenAI API. Persistent mode suits overnight refactors. Usable from Cursor, Aider, OpenCode and Continue through the OpenAI-compatible API |
| MAI Code 2.1 | AA Coding Agent Index 53 *(independent)* [single-source] | Coming to GitHub Copilot and Foundry. Matters if you are a Microsoft-stack enterprise |
| Muse Ember 1.1 | Terminal-Bench 4.0 45.96% *(Vals)* | Cheap sub-agent for orchestrated multi-agent coding |
| ZAYA1.5-8B-Diffusion | SWE-bench Verified 61.1%, LCB v6 77.3% (vendor) | **Local coding on one GPU via vLLM.** Pairs with Continue or OpenCode |
| Nanbeige4.3-3B | SWE-bench Pro 67.85 (vendor; **implausible, verify**) | Laptop-class coding experiments only |
| Grafana O11y-1 Flash / Gavel | o11y-bench 81.3% (vendor) | Domain agents for SRE and observability; Gavel judges whether an agent succeeded |
| Open WebUI 0.14 | Connectors for Claude Code, Codex and ACP over HTTP MCP; Programmatic Tool Calling; Tool Sandbox | A self-hosted front end that can orchestrate coding agents |

**What is genuinely new and what is rebranding:**
- **New:**
  - Multi-day persistent agent execution sold as a product mode (GPT-6.3 Astra).
  - Async tool calls, so agents keep working while slow tools run (Anthropic).
  - Open-weight judge models trained specifically to score agent success (Grafana Gavel).
  - Programmatic tool calling, where the model writes Python that calls tools (Open WebUI 0.14).
- **Rebranding:** "agentic" labels on models whose only change is a longer context window.
- **Governance:** the OpenRouter State of AI report says agentic keys sent 79% of its tokens (up from 19% a year ago). Spend caps and kill switches for agent runs are now essential.

---

## Section 8 — AI Infrastructure & Deployment

| Platform | In-window change | Implication |
|---|---|---|
| **vLLM** | **v0.35.0** (tagged Dec 7, released ~Dec 8). DeepSeek-V4/V4.1 now runs on A100/H100. Removed: Mamba1, DBRX, TeleChat2/3, TeleFLM, OpenPangu-VL. **Deprecated:** legacy `api_server`, `grpc_server`, `run_batch` and the TorchAO backend (removal in v0.37). Docker images default to **Python 3.14 + CUDA 13.2**. Headlines claim 24 security fixes. [ai-tldr](https://ai-tldr.dev/releases/vllm-v0-35-0/) | Breaking. Move off the legacy entrypoints and check that your driver supports CUDA 13.2. Upgrade promptly for the security fixes |
| **HF transformers** | **v5.27.0** (Dec 7) adds Cohere ASR v2 and restores the MegaBlocks MXFP4 MoE kernel on CPU/XPU, with 4 breaking changes. **v5.27.1** patch (Dec 11). [ai-tldr](https://ai-tldr.dev/releases/huggingface-transformers-5-27-0/) | Read the breaking-change notes before upgrading |
| **Ollama** | **v0.40.22** final (Dec 10): MLX disk-cache expiry; EmbeddingGemma 2 image budget | Minor |
| **Open WebUI** | **v0.14.0** (Dec 7): Teams sharing; Python automations; CalDAV sync; Programmatic Tool Calling; Tool Sandbox; paragraph-level citations; Claude Code / Codex / ACP connectors and the `owui` CLI (needs Open Terminal 0.19+); much faster large uploads | A significant upgrade for self-hosted enterprise chat and agent portals |
| **SGLang / Ray / BentoML / llama.cpp (semver)** | No new tag after SGLang 1.0.0, Ray 2.61.0, BentoML 1.4.40 or llama.cpp v1.1.1 | — |
| **OpenAI / OpenRouter** | GPT-6.3 Astra on the OpenAI API and OpenRouter (`openai/gpt-6.3-astra-20261211`, served only by OpenAI); **not available with EU in-region routing**. Bedrock availability reports conflict | A data-residency concern for EU workloads; check the India region position |
| **OpenRouter State of AI 2026** | 250T tokens/week (late Nov); agentic keys 79% of tokens | Agent traffic now dominates inference demand |
| **CoreWeave** | On-demand list prices up ~Dec 1, with Dec 8 earnings commentary: HGX H100 node $49.24 → $64.56/hr; GB200 NVL72 $42.00 → $55.08/hr | Plan for higher GPU costs |
| **Crusoe / Together / RunPod / Lambda / Modal** | Reported increases: Crusoe H100 $3.90 → $4.50; RunPod B300 +17%; Lambda H100 on-demand to $4.59/hr; Together H100/H200 up [third-party, low confidence] | Same direction across the market |
| **Northflank, Replicate, HF Endpoints/Spaces, NVIDIA NIM/DGX Cloud, Bedrock/SageMaker, Vertex, Azure Foundry, Databricks, Fireworks, Groq, Cerebras, DeepInfra, Baseten, Fal, Cloudflare Workers AI** | **No verified in-window change** (a gap in what search returned, not confirmation that nothing shipped) | — |

---

## Section 9 — Research Papers & Technical Breakthroughs

### NeurIPS 2026 awards (announced Dec 8; [blog.neurips.cc](https://blog.neurips.cc/2026/12/08/neurips-2026-best-paper-awards/))
| Award | Paper | Authors / org | Why it matters |
|---|---|---|---|
| Best Paper (Main) | **Nemotron-Cascade: Scaling Cascaded RL for General-Purpose Reasoning Models** | NVIDIA | Training RL in stages, one domain at a time, let a 14B model beat its 671B teacher on LiveCodeBench v5/v6 (77.5/74.6 vs 74.8/73.3). A recipe for strong small reasoners |
| Best Paper (Main) | Geometry-Aware Similarity Metrics for Neural Representations on Riemannian and Statistical Manifolds | Cayco-Gajic, Pellegrino | Compares model representations along the manifold they lie on, not in flat space |
| Best Paper (Main) | Scale-Sensitive Shattering: Learnability and Evaluability at Optimal Scale | Aiyer, Mansour, Moran, Shao, Waknine | Learning theory |
| Best Paper (Main) | AI-assisted biodiversity surveys (occupancy modelling) | Haucke, Harrell et al. (Google Research co-authors) | Title not fully verified |
| Best Paper (E&D) | MOVEBENCH: global-scale wildlife movement forecasting | Kay, Bar et al. | Benchmark |
| Runner-up (Main) | Approximate MDL theory | Li, Mao, Teng, Yang | Theory |
| Runner-up (Main) | Weak propagation of chaos in shallow networks | Glasgow, Bruna | Theory of training dynamics |
| Runner-up (E&D) | HABIT: Human-Aware Behaviour and Interaction Training dataset for robot manipulation | — | Data for embodied AI |
| Runner-up (E&D) | Are Evaluation Outcomes Artifacts of Design Choices? Evidence from 1,134 counterfactual resume-screening studies | — | **Directly relevant to enterprise evaluation:** small design choices in a study can flip its conclusions about AI fairness |

The Test of Time winner was not verified.

### arXiv (in-window; dates inferred from IDs unless stated)
| # | Paper | Date | Problem → Innovation | Result / limitation | Implication |
|---|---|---|---|---|---|
| 1 | **FM-Pochi-32B: Beyond Open Weights With a Fully Open IMO-Medalist LLM** (Fields Model; built on Olmo 3.1 32B Think) [2612.17241](https://arxiv.org/abs/2612.17241) | Dec 11 | No *fully open* model (data, code and weights) had reached medal level → SFT, multi-agent on-policy full-vocabulary distillation, and proof search | Human-graded IMO 2025: 28/42 (silver equivalent); IMO 2026: 21/42 (bronze); IMO-ProofBench-V2 66.4% (LLM-graded) | Fully reproducible frontier-class reasoning at 32B |
| 2 | **Do Mixture-of-Experts Transformers Repair Routing Errors?** [2612.12529](https://arxiv.org/abs/2612.12529) | Dec 8 | Do later layers recover from routing mistakes? | No evidence of repair; dense models damp similar noise better | Be cautious when quantizing or pruning routers |
| 3 | **GALA: Global Amortized Latent Attention for KV-Cache Compression** [2612.10105](https://arxiv.org/pdf/2612.10105) | ~Dec 9 | One shared global base plus compact residuals, conditioned on FP8 quantization | Results not verified | Long-context serving cost |
| 4 | **SRLA: SLM Reasons, LLM Advises** [2612.08353](https://arxiv.org/abs/2612.08353) | ~Dec 7–8 | A small solver (Qwen3.5-9B) asks a large advisor (GPT-5.4) only when it suspects an error | Cheaper joint math and code reasoning (authors) | A pattern for cost-aware routing |
| 5 | **Native Fine-Grained Controllability for Token-Efficient Reasoning** [2612.10965](https://arxiv.org/abs/2612.10965) | ~Dec 9 | Inserts an end-of-thinking boundary token in advance and masks attention to it | Controls reasoning budget with no weight updates | Thinking budgets for open models |
| 6 | **ProcessLID** [2612.12665](https://arxiv.org/abs/2612.12665) | ~Dec 10 | Training-free step-level reward from local intrinsic dimension | State of the art on 4 math benchmarks (authors) | Process rewards without training a PRM |
| 7 | **LAGEN: Are Vision-Language Agents Latency Aware?** [2612.08038](https://arxiv.org/abs/2612.08038) | ~Dec 8 | Effect of action latency across 12 environments | — | Latency belongs in agent evaluation |
| 8 | **Safety Gates for Vision-Language Agents That Act on Screenshots** [2612.14401](https://arxiv.org/abs/2612.14401) | ~Dec 12–13 (may fall just after the window) | A two-stage visual gate checks each click before it executes | — | A guardrail pattern for computer-use agents |
| 9 | **Hybrid Episodic-Recurrent Memory-Augmented VLA** [2612.14495](https://arxiv.org/abs/2612.14495) | ~Dec 12–13 | Memory for long-horizon robot manipulation | — | Embodied AI |
| 10 | **Omni2Vec** [2612.09747](https://arxiv.org/abs/2612.09747) | ~Dec 9 | Turns omni-modal LLMs into unified embedders | Technical report | Multimodal RAG |
| 11 | **Coreference Signals in Pretrained LM Attention** [2612.11810](https://arxiv.org/abs/2612.11810) | ~Dec 10 | Probes attention heads for coreference structure | — | Interpretability |

**No verifiable in-window papers found on:** quantization, Large Concept Models, speech, multilingual.

---

## Section 10 — Benchmarks & Performance

| Benchmark | Development | Verification |
|---|---|---|
| Artificial Analysis Intelligence Index v5 (Dec 11) | GPT-6.3 Astra (max effort) **64**, #2; Claude Fable 5.2 65, #1. Cost per index run: $6.13 vs $26.54 (Fable) and $6.44 (Gemini 4 Neon). Score by reasoning effort: persistent 63 / xhigh 62 / high 61 / medium 57 / low 43 | **Independent** |
| Vals Index | GPT-6.3 Astra **#1 of 31** at 71.74%, Fable 5.2 70.35%; Terminal-Bench 4.1 (Vals harness) 71.72%; SWE-bench Multimodal 43.1% | **Independent** |
| Terminal-Bench 4.1 | GPT-6.3 Astra 67.3%; vendor lists Opus 5.5 and Fable 5.2 at 65.8% | **Vendor** (the Vals harness score differs, see above) |
| AA Coding Agent Index | MAI Code 2.1: 53 | Independent [single-source] |
| Vals Terminal-Bench 4.0 | Muse Ember 1.1: 45.96% | Independent |
| AA-WER | Gemini Transcribe 1: 2.2% | Independent |
| HF Open ASR Leaderboard | Cohere Transcribe 2: #1 among open models (4.39% avg; how the average is taken varies) | Public leaderboard, submitted by the vendor |
| LMArena | No confirmed change at #1 on Text. Muse Ember 1.1 and Nano Banana 3 added to their arenas | Independent (low confidence) |
| NeurIPS: resume-screening evaluation paper | Design choices change evaluation outcomes | Peer-reviewed |

**Methodology caveats:**
- GPT-6.3 Astra scores **67.3% (OpenAI) and 71.72% (Vals)** on the same Terminal-Bench 4.1 because the two harnesses differ. Compare models only within one harness.
- The AA index is *max effort*. In a production configuration (medium effort) the same model scores 57, so the leaderboard position overstates everyday quality.
- Nanbeige's SWE-bench Pro 67.85 at 3B parameters is an outlier until it is independently reproduced.
- A single headline index can hide a weak spot, as with GPT-6.3 Astra's SWE-bench Multimodal score.

---

## Section 11 — Pricing & Cost Optimisation

| Item | Old | New | Status |
|---|---|---|---|
| GPT-6.3 Astra | (GPT-6.2 Astra $8/$40) | $8 / $40; cached $0.40; batch −50%; long-context rate above 272K input | Published (via aggregators) |
| Claude Fable 5.2 (reference) | $10 / $50 (Fable 5.1) | $8 / $40; fast mode $16 / $80 | Pre-window (Nov 9) |
| Muse Ember 1.1 | 1.0: $0.10 / $0.50 | $0.07 / $0.35 | Aggregator; unverified |
| Gemini Transcribe 1 / Live 1 | — | ~$0.19/h / ~$0.38/h | Google estimate |
| AssemblyAI-TTS-1.1 | $15 per M characters | Unchanged | Published |
| HappyWan | — | $0.10 per second of video | OpenRouter |
| FLUX 3.1 Video | — | 50% launch discount Dec 9–23 | Published |
| Gemini 3.6 Flash | Introductory price | Cached input to $0.15/M after Dec 31 | Reported (low confidence) |
| H100 market index (Silicon Data) | $2.00 (Dec 2025) / $2.88 (Oct 24) | **$3.19/GPU-hr (Dec 8)** | Third-party index |
| CoreWeave HGX H100 node | $49.24/hr | $64.56/hr | Third-party trackers |
| Spheron index (Dec 11; on-demand / spot) | — | H100 $2.86 / $1.30; H200 $5.22 / $2.91; B200 $9.59 / $6.53; B300 $11.82 / $6.88 | Marketplace data (low confidence; its own pages conflict) |

**Example workload (calculated estimate).** Assumptions: an agentic coding job of 2M input tokens (50% cache hits) plus 0.3M output tokens per developer per day.
- **GPT-6.3 Astra / Fable 5.2:** 1M × $8 + 1M × $0.40 + 0.3M × $40 = **≈ $20.40/day**. At the same token counts the list prices are identical, so real cost depends on tokens used per task (AA: $6.13 vs $26.54 per index run).
- **Muse Ember 1.1** (aggregator price, no cache discount): 2M × $0.07 + 0.3M × $0.35 = **≈ $0.25/day**.
- **Amazon Ergo** (last week): ≈ $1.93/day.

These estimates are about cost, not quality. The models are not equivalent.

**Best capability per dollar this week:**
- GPT-6.3 Astra, for frontier work, on cost per task.
- Muse Ember 1.1, as a sub-agent.
- Gemini Transcribe 1 or the open Cohere Transcribe 2, for ASR.
- ZAYA1.5-8B-Diffusion, for local coding.

---

## Section 12 — Strategic Recommendations

| Priority | Model / Technology | Why It Matters | Recommended Action |
|---|---|---|---|
| 1 | GPT-5 / o3 API shutdown (scheduled Dec 11); GPT-5.6 Sol ChatGPT/Codex retirement Dec 23 | Calls to the retired models now fail | **Experiment immediately.** Check logs for 404 or model-not-found errors; move to gpt-5.6-sol/terra/luna or GPT-6.x |
| 2 | GPT-6.3 Astra vs Claude Fable 5.2 vs Opus 5.5 | Same list price; frontier tie; persistent mode | **Experiment immediately.** Run a cost-per-completed-task bake-off on your own repo tasks at *medium* and *high* effort |
| 3 | vLLM 0.35 (security fixes, deprecations) | 24 reported security fixes; legacy entrypoints going away | **Experiment immediately.** Stage the upgrade; check CUDA 13.2 driver support |
| 4 | Gemini Transcribe 1 vs MAI-Transcribe-2.5 vs Cohere Transcribe 2 | Cheap batch ASR with diarization and custom vocabulary | **Evaluate within 30 days** on Indian-English and Hinglish call audio. Cohere is the self-hosted option for English and European languages |
| 5 | ZAYA1.5-8B-Diffusion | Open, fast local coder | **Evaluate within 30 days** in vLLM with Continue/OpenCode, against Qwen4-35B-A3B |
| 6 | Open WebUI 0.14 | Self-hosted agent portal with Claude Code/Codex connectors and a Tool Sandbox | **Evaluate within 30 days** as an internal agent front end |
| 7 | Muse Ember 1.1 | $0.07/$0.35 multimodal sub-agent | **Evaluate within 30 days** as the worker tier in multi-agent pipelines (check data terms) |
| 8 | Agent run governance (persistent mode, async tools) | Multi-day autonomous runs | **Evaluate within 30 days.** Define run budgets, checkpoints and kill switches before enabling them |
| 9 | Nanbeige4.3-3B | Extraordinary claims at 3B | **Monitor** until independent SWE-bench Pro results appear |
| 10 | GPU rental inflation | H100 +60% year on year | **Evaluate within 30 days.** Lock reserved capacity or shift steady workloads to small or serverless models |
| 11 | Ai2 next Olmo (72.6B / 4.1B-active MoE) | Fully open MoE, early 2027 | **Monitor** |
| 12 | Looped Transformers, diffusion-drafted decoding, weight-space models | New efficiency paradigms | **Not ready for adoption.** Research watch |

---

## Section 13 — Emerging AI Architecture Watchlist

| Architecture / Model Family | Latest Development | Maturity | Strategic Importance | Recommended Action |
|---|---|---|---|---|
| Persistent / long-running agents | GPT-6.3 Astra persistent mode (>24 h); Anthropic async tools | Emerging | High | Evaluate with governance |
| Diffusion-drafted (self-speculative) decoding | ZAYA1.5-8B-Diffusion (~2.1× throughput) | Early experimental | Medium–High (latency and cost) | Evaluate |
| Looped / recurrent-depth Transformers | Nanbeige4.3-3B; GLM-5.4 (last week) | Early experimental | Medium | Monitor |
| Small MoE (≤4B active) | ZAYA (1.3B active), Ai2 next Olmo (4.1B active), Qwen4-35B-A3B | Production-capable | High for local and edge | Experiment |
| MoE routing robustness | 2612.12529: routing errors are not repaired | Research-stage | Medium (affects quantization and pruning) | Monitor |
| Cascaded / domain-staged RL | Nemotron-Cascade (NeurIPS Best Paper) | Emerging | High for training in-house reasoners | Evaluate (the recipe) |
| Fully open reasoning models | FM-Pochi-32B (IMO silver-equivalent) | Emerging | Medium–High for auditability | Monitor |
| Audio-native frontier LLMs | GPT-6.3 Astra audio/video input; Qwen-Audio-3.1-Understanding | Emerging | High for call analytics | Evaluate |
| Open ASR | Cohere Transcribe 2 / Nano; QVAC TranscribePsy2 | Production-capable | High for data residency | Experiment |
| Weight-space foundation models | Theta | Research-stage | Low–Medium | Monitor |
| Large Concept / latent reasoning | No new development this week | Research-stage | Medium | Monitor |
| Promptable segmentation (SAM 3) | No new development this week | Production-capable | Medium | Monitor |

---

## Section 14 — Research Backlog
1. **Carried over and still unverified:** Qwen4 exact active parameters; Molmo 3 license; Gemini 4 Live pricing; SealKV authorship. **New this week:** Muse Ember 1.1 pricing and whether Meta has a primary blog post; MAI Code 2.1 primary source; the Qwen TTS-Flash spec.
2. **Independent reproduction of Nanbeige4.3-3B's SWE-bench Pro score**, and the ZAYA technical report.
3. **Hinglish ASR shoot-out**, now with six entrants: Gemini Transcribe 1, MAI-Transcribe-2.5, Voxtral 3, Fish Transcribe Stream 2, EchoFlex, Cohere Transcribe 2 (English baseline).
4. **Releases to watch:** Grok 4.8, Nemotron 3.5 Decision 8B weights, DeepSeek V5/V4.2, GLM-5.5, MiniMax M4 weights.
5. **NeurIPS 2026 Test of Time award** and the full title of the fourth main-track Best Paper.
6. **GPT-6.3 Astra data residency:** check India and EU in-region routing, and whether it is on Bedrock or Azure.
7. **Nemotron-Cascade recipe:** assess whether it is practical for in-house domain reasoners.
8. **Fallback pipeline:** implement the GitHub Actions runner described in `docs/fallback-architecture.md` (still not deployed).
9. **Network allowlist (raised for the second week running):** allow huggingface.co, arxiv.org, openai.com, blog.neurips.cc, blog.google and api.github.com in the environment policy so specifications can be checked against primary sources.

---

*Database: `data/model-database.json` (updated this week). Next report: Monday 2026-12-21 IST, covering Dec 14–20.*
