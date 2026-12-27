# Weekly Frontier AI Intelligence | 2026-12-28

| Field | Value |
|---|---|
| Report generated | Monday 2026-12-28 (IST) |
| Research period | Mon 2026-12-21 → Sun 2026-12-27 (IST) |
| Catch-up period | Mon 2026-12-14 → Sun 2026-12-20. **No report was sent on 21 December**, so that week is covered briefly here and always marked "catch-up" |
| Final source verification | 2026-12-28, early morning IST |
| New models discovered | 12 in the research period + 13 in catch-up |
| Model updates identified | 2 in the research period + 1 in catch-up |
| Architecture developments | 5 |
| Research papers reviewed | 16 (9 in the research period + 7 in catch-up), from abstracts and search extracts, not full texts |
| Infrastructure developments | 4 in the research period + 6 in catch-up |
| Voice and multilingual developments | 2 in the research period + 2 in catch-up |

> **How far to trust this report**
> - The run's network settings blocked direct access to huggingface.co, arxiv.org and nearly every vendor site. **No Hugging Face model card was opened.** Most facts come from web-search extracts, and the links point to the pages those extracts came from.
> - **Read directly:** Anthropic's announcements, the Claude Code and Open WebUI changelogs, and the release tag dates for vLLM, SGLang, Ollama, llama.cpp and Open WebUI.
> - **Labels:** *vendor* = the developer's own number. *independent* = measured by a third party. **[single-source]** = found in one outlet only.
> - **Conflict of interest:** this report is written by Claude, an Anthropic product, and Anthropic's release is a top story. Independent results are shown next to Anthropic's own wherever they were found, including the unfavourable ones.

---

## Section 1 — Executive Intelligence Brief

### Ten most important developments

1. **Claude Opus 5.6 and Sonnet 5.6 (Dec 21).** Prices are unchanged at $4/$20 and $2/$10 per million input/output tokens. Opus 5.6 is #1 on the Artificial Analysis Intelligence Index v5.1 at 65 ([Artificial Analysis changelog](https://artificialanalysis.ai/changelog)), but only #3 on the Vals Index ([Vals](https://www.vals.ai/models/anthropic_claude-opus-5-6)). **The upgrade breaks some existing API calls** (Section 7). [Announcement](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
2. **OpenAI GPT-Ada and the Voyager programme (Dec 21).** OpenAI's most capable model is invitation-only. Named early partners are AMD, Shopify and Epic Games. No price is published. [TechCrunch](https://techcrunch.com/2026/12/21/openai-wants-partners-for-gpt-ada-a-powerful-unreleased-ai-model/)
3. **GLM-5.4 weights published (Dec 23).** Z.ai's 754B looped model can now be self-hosted, but the download is about 780 GB. The licence threshold for a security review was reportedly cut from $10B to $1B in revenue about four hours after upload. [Let's Data Science](https://letsdatascience.com/blog/zai-glm-5-4-754b-weights-license-tightened-four-hours-later)
4. **Tencent Hy4.1 Flash (Dec 23/24).** Open weights, 220B total / ~12B active, 1M context, text and image input. The licence is Tencent's own. [Pandaily](https://pandaily.com/tencent-hunyuan-hy4-1-flash-open-weight-220b-parameters-1m-context)
5. **Ling-3.3-flash (Dec 25).** Ant Group's open model: 560B total / 25B active, ~1M context, MIT licence. Artificial Analysis score 41. [AI Weekly](https://aiweekly.co/alerts/inclusionais-ling-33-flash-560b-moe-25b-active-1m-context)
6. **Kimi K3.2 Flash (Dec 22).** Announced at $0.30/$1.20 with 1M context, and scores 44 on the Artificial Analysis index. **The public API and the weights were not available as of Dec 24.** [Digital Applied](https://www.digitalapplied.com/blog/kimi-k3-2-flash-price-access-weights)
7. **NVIDIA Dory2.0 4B (Dec 22).** A 4B open model that repeats a block of its layers one to four times per request, so you choose how hard it thinks. [Model card](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16)
8. **Two voice releases that matter for India.** Zyphra **ZONOS3-Small** (Dec 22, Apache 2.0) handles speech generation, transcription and audio Q&A, and lists Hindi, Tamil, Bengali and Urdu. Mistral **Voxtral 3.1** (Dec 21) transcribes 54 languages from $0.0035 per minute. [ZONOS3 card](https://huggingface.co/Zyphra/ZONOS3-Small) · [Voxtral 3.1](https://emergent.sh/news/mistral-voxtral-3-1-speech-models-public-preview)
9. **Independent test finds weak control of internal AI agents (Dec 22).** METR reported that Anthropic's automated monitors blocked about 15% of 861 simulated attempts to launch an unmonitored agent. The testers knew the monitors' weak points in advance, and Anthropic disputes some conclusions. [BankInfoSecurity](https://www.bankinfosecurity.com/anthropics-monitoring-may-miss-rogue-ai-agent-deployments-a-33805)
10. **US chip-export bill set to become law (Dec 27).** It bans sales of NVIDIA Blackwell chips to China and seeks location-based security features on chips. President Trump says he will let it take effect without his signature. [CNBC](https://cnbc.com/2026/12/27/trump-chip-export-control-bill.html) · [Al Jazeera](https://www.aljazeera.com/news/2026/12/25/trump-set-to-sign-bill-seeking-ai-chip-curbs-on-china-what-we-know)

### By track

- **Architecture:** looped models had the busiest week of any architecture, with GLM-5.4's weights, Dory2.0 and at least four new papers.
- **Infrastructure:** vLLM 0.36.0 (Dec 24) removes several components. B200 rental reached $7.54 per GPU-hour, up 8.6% in a month.
- **Voice:** ZONOS3-Small and Voxtral 3.1. Catch-up: Meta Muse Realtime Voice, with Hindi among its 11 verified languages.
- **Multilingual and Indian languages:** no Indian lab released a model in the research period. Catch-up: BharatGen Param 2 Embedding covers all 22 scheduled languages.
- **Small and local models:** Dory2.0 4B and Neutrino-2 (26.4B squeezed into 4.8 GB). Catch-up: Meta Muse Glimmer 1.5 30B, for a single 24 GB GPU.

### Three strategic implications

1. **The strongest models are splitting into public and gated tiers.** GPT-Ada is available only to approved partners. Claude Opus 5.6 is public, but blocks research on language-model pretraining and needs 30-day data retention unless your organisation qualifies for an exemption. Plan for access rules as well as price.
2. **Cheap open models are now close together, so licence and hardware decide.** Kimi K3.2 Flash, DeepSeek V4.1 Flash and Ling-3.3-flash score 41–44 on the same index. GLM-5.4 is larger and dearer yet scores 37.
3. **Self-hosting is easier in software and costlier in hardware.** vLLM, SGLang and llama.cpp are maturing, while B200 rental keeps rising. Move steady workloads to models that fit one GPU before reserving more capacity.

---

## Section 2 — Frontier Model Release Tracker

### 2.1 New releases, 21–27 December

| Model | Developer | Release Date | Max Context Window | Best For |
|---|---|---|---|---|
| Claude Opus 5.6 | Anthropic | 2026-12-21 | 1M | Hard coding, long documents, computer use |
| Claude Sonnet 5.6 | Anthropic | 2026-12-21 | 1M | High-volume professional and coding work |
| GPT-Ada (restricted) | OpenAI | 2026-12-21 (announced) | Not disclosed | Maths, chip and game design; approved partners only |
| GPT-6.2 Cyber (restricted) [single-source] | OpenAI | 2026-12-21 | Not disclosed | Finding and patching vulnerabilities; selected customers |
| Voxtral 3.1 (4 models, public preview) | Mistral AI | 2026-12-21 | Audio limit not verified | Transcription and speech generation by API |
| Kimi K3.2 Flash (apps only so far) | Moonshot AI | 2026-12-22 | 1M | Low-cost agents, once the API opens |
| Nemotron-Labs Dory2.0 4B | NVIDIA | 2026-12-22 | 256K | Local reasoning with adjustable effort |
| ZONOS3-Small | Zyphra | 2026-12-22 | Audio limit not verified | Self-hosted speech, transcription, audio Q&A |
| Hy4.1 Flash | Tencent | 2026-12-23 or 24 (sources differ) | 1M | Open multimodal agents, office and computer use |
| Neutrino-2 | Fermion Research | 2026-12-23 or 24 (sources differ) | 131K | Reasoning on laptops and 8 GB GPUs |
| Ling-3.3-flash | Ant Group (inclusionAI) | 2026-12-25 | ~1M | Open agents and automation under MIT |
| FastNet v2.0 [single-source] | UK Met Office / Alan Turing Institute | Week of 2026-12-21 | N/A | Global weather forecasting |

### 2.2 Updates and retirements, 21–27 December

| Item | Type | Date | What changed |
|---|---|---|---|
| GLM-5.4 | Open-weight release of a model launched Nov 23 | Dec 23 | API-only → downloadable under the custom "GLM-5.4 License". [Overview](https://flaviocopes.com/glm-5-4/) |
| GPT-5.6 Sol and Terra | Retirement | Dec 23 | Sol removed from Chat; Sol and Terra removed from Work for eligible paid users. Luna stays. The API is reported as unaffected. [OpenAI release notes](https://help.openai.com/en/articles/9624314-model-release-notes) |

### 2.3 Catch-up: 14–20 December

| Model | Developer | Release Date | Max Context Window | Best For |
|---|---|---|---|---|
| DeepSeek V4.1 Flash 1214 (update) | DeepSeek | 2026-12-14 | 1M | Low-cost open agents and computer use |
| Granite Switch 4.2 preview [single-source] | IBM | 2026-12-14 | Not verified | Not verified (9.6B, open weights) |
| Kling 4.5 Preview | Kuaishou | 2026-12-14 or 21 (sources differ) | N/A | Video generation |
| Nemotron 3.5 Decision 8B | NVIDIA | 2026-12-15 | Not verified | Choosing between options in agent routing |
| Param 2 Embedding | BharatGen | 2026-12-16 | Not verified | Search across 22 Indian languages and English |
| Seedance 2.6 / 2.6 Flash | ByteDance | 2026-12-16 | N/A | Video generation; API not yet open |
| Seed3D 3.0 | ByteDance | 2026-12-16 | N/A | 3D generation |
| Seed 2.2 Turbo [single-source] | ByteDance | 2026-12-16 | Not verified | Not verified |
| Mistral 5 Flash (preview) | Mistral AI | 2026-12-17 | 1M | Low-cost open model from a European vendor |
| Mistral 5 Nano (preview) | Mistral AI | 2026-12-17 | 1M | Self-hosting on one H100 |
| Muse Realtime Voice | Meta | 2026-12-17 | 60-minute sessions | Speech-to-speech agents, including Hindi |
| Gemini Helium | Google DeepMind | 2026-12-18 | 1M | High-volume and parallel agent work |
| Muse Glimmer 1.5 30B | Meta | 2026-12-18 | ~1M | Local coding agents on a 24 GB GPU |
| INTELLECT-4 | Prime Intellect | 2026-12-18 | 1M | Long agent runs under MIT |

**Still pending, or not found:** MiniMax M4 weights (delayed for safety evaluations as of Dec 10), Grok 4.8 and Grok 5, DeepSeek V5, any new Qwen model after Dec 9, and a public GR00T 2 code release.

### 2.4 Detail on the main models

| Model | Parameters (total / active) | Licence | Price in/out per M tokens | Evidence |
|---|---|---|---|---|
| Claude Opus 5.6 | Not disclosed | Proprietary | $4 / $20 | *Independent:* AA v5.1 65 (#1); Vals Index 70.03% (#3 of 40); Terminal-Bench 4.1 67.17%. *Vendor:* Terminal-Bench 4.1 73.0%; FrontierCode 2.0 57.6% |
| Claude Sonnet 5.6 | Not disclosed | Proprietary | $2 / $10 | *Vendor-published:* AA v5.1 59; FrontierCode 2.0 52.1%; Terminal-Bench 4.1 67.9%, slightly **below** Sonnet 5.5 (68.8%) |
| Gemini Helium | Not disclosed | Proprietary | $1.50 / $7.50 | AA v5.1 55, against 50 for its predecessor ([NeuralTrust](https://neuraltrust.ai/blog/gemini-helium)) |
| Kimi K3.2 Flash | Not disclosed | Not published | $0.30 / $1.20 (announced) | AA 44, against 43 for K3.1 Pro ([OpenTools](https://opentools.ai/news/kimi-k3-2-flash-pricing-benchmarks-open-weights)) |
| DeepSeek V4.1 Flash 1214 | 552B / 8B–16B | MIT | $0.30 / $1.20 peak; half off-peak | *Independent:* AA 41, up from 32. *Vendor:* Terminal-Bench 4.1 61.1, up from 39.2 ([Requesty](https://www.requesty.ai/blog/deepseek-v4-1-flash-1214)) |
| GLM-5.4 | 754B / 32B–40B (sources differ) | GLM-5.4 License | $1.40 / $4.40 | *Independent:* AA 37 on v5.1.1 ([Artificial Analysis](https://artificialanalysis.ai/models/glm-5-4)) |

---

## Section 3 — Hugging Face Intelligence

Hugging Face could not be opened, so repository revision dates, file lists and full licence texts are **unverified**. Read the model card before downloading.

| Repository | Licence | Size and formats | Runtime notes |
|---|---|---|---|
| `zai-org/GLM-5.4` | Custom | ~780 GB (default); ~1.5 TB BF16; FP8 repo added Dec 24 | vLLM support reported at release |
| [`tencent/Hy4.1-flash`](https://huggingface.co/tencent/Hy4.1-flash) | Tencent Hy License | ~440 GB BF16; ~215 GB INT4 | vLLM and SGLang recipes; INT4 runs across 8 GPUs |
| Ling-3.3-flash (inclusionAI) | MIT | Size not verified | Also on ModelScope |
| [`nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-NVFP4`](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-NVFP4) | OpenMDW 1.1, commercial use allowed | BF16, NVFP4, GGUF | May need development builds of vLLM or llama.cpp |
| [`Zyphra/ZONOS3-Small`](https://huggingface.co/Zyphra/ZONOS3-Small) | Apache 2.0 | 61B total / 3.9B active | Base checkpoint; a post-trained version is promised |
| Neutrino-2 (Fermion Research) | Fermion Community License 1.1 [single-source] | 4.8 GB | Check the licence's revenue limit |
| [`PrimeIntellect/INTELLECT-4`](https://huggingface.co/PrimeIntellect/INTELLECT-4) (catch-up) | MIT | 284B / 13B active | Built on DeepSeek-V4-Flash-Base |
| [`bharatgenai/Param2-Embedding-1.4B`](https://huggingface.co/bharatgenai/Param2-Embedding-1.4B) (catch-up) | Apache 2.0; access terms must be accepted | ~1.42B | About 8 GB of GPU memory |

**Trending is not the same as new.** A [Dec 27 snapshot](https://github.com/datnguyenquy94/news-radar/issues/1511) shows the unsloth GGUF of Muse Glimmer 1.5 30B at about 3.48M downloads. Qwen4-35B-A3B variants also trend heavily, but that model dates from Dec 3–4. One [analysis of the top 100 trending models](https://dev.to/minerjoven/i-tracked-hugging-faces-top-100-trending-models-for-a-week-81-of-new-downloads-went-to-gguf-12i8) found that 81% of new downloads went to GGUF builds, not the official repositories. Several popular Qwen4 builds are uncensored third-party edits, so check the publisher before enterprise use.

---

## Section 4 — Architecture and Emerging Paradigms

### The week's main theme: looped models

A looped model passes data through the same block of layers more than once. That adds computation without adding parameters. GLM-5.4 stores 78 layers and runs 106 per token by repeating the middle 28. Dory2.0 lets the caller pick one to four loops, and NVIDIA reports its 13-benchmark average rising from 43.3 to 58.6 across that range (*vendor*).

New research adds four cautions:
- **More loops are slower.** [OmegaLoop](https://arxiv.org/abs/2612.35519) reports that accuracy gains taper off as latency rises. It proposes a training and decoding recipe with a 4.41× speed-up at four loops, tested on a 4.8B model.
- **English-tuned settings shortchange other languages.** [The Depth Tax](https://arxiv.org/abs/2612.35043) tested four looped models in 29 languages. Tuning the exit rule per language closed 78% of the worst gap for 7% more compute.
- **Loops are not reasoning steps.** A [Dec paper](https://arxiv.org/abs/2612.25599) finds that longer chain-of-thought helps more than extra loops at equal compute.
- **Privacy audits must check every loop,** not only the last ([2612.30129](https://arxiv.org/abs/2612.30129)).

**Implication:** test Hindi and other Indian languages separately before adopting GLM-5.4 or Dory2.0. This is my inference; the paper did not test either model.

### Status by family

| Family | What changed | Maturity |
|---|---|---|
| LCM / latent reasoning | No new latent concept model. [2612.26220](https://arxiv.org/abs/2612.26220) (Dec 16) finds that current latent-reasoning models barely use input-specific latent states: accuracy was 41.56 with quantized states and 41.94 without. That weakens the efficiency case at small scale (tested up to 3B) | Research-stage |
| LAM / agents | [MiniSkydive](https://arxiv.org/abs/2612.35593) wraps existing models so they can watch, listen and act at the same time. It is orchestration, not a new action-native model. Unitree published an open RobotSkills library | Early experimental |
| MoE | Six recent open models activate 7–40B parameters per token (table below) | Production-capable |
| VLM | Hy4.1 Flash (text and image), Ling-3.3-flash (text, image, video) and Kimi K3.2 Flash (image, video) are all described as natively multimodal | Production-capable |
| MLM / encoders | Nemotron 3.5 Decision (catch-up) uses **bidirectional attention** and returns a probability for each option instead of text. It is a modern use of the encoder idea | Emerging |
| SLM | Dory2.0 4B, Neutrino-2 | Early experimental |
| SAM | No official Segment Anything release; SAM 3.1 remains current. SAM 3 research is active (Section 9) | Production-capable |

### MoE comparison

| Model | Total | Active per token | Experts (used / total) | Context | Serving |
|---|---|---|---|---|---|
| GLM-5.4 | 754B | 32B or 40B (sources differ) | Not verified | 1M | ~780 GB of weights: multi-GPU server |
| Ling-3.3-flash | 560B | 25B | 8 of 512, plus 1 shared | ~1M | Not verified |
| Mistral 5 Flash | 422B | 24B | Not verified | 1M | Not verified |
| INTELLECT-4 | 284B | 13B | Not verified | 1M | Not verified |
| Hy4.1 Flash | 220B (155.5B language model + 63.5B lookup embeddings) | ~12B | 16 of 512, plus 1 shared | 1M | INT4 across 8 GPUs |
| Mistral 5 Nano | 95B | 6.7B | Not verified | 1M | One H100 |

**Total versus active:** total parameters decide how much memory you need. Active parameters largely decide the compute per token, and therefore speed and cost. Hy4.1 Flash computes like a 12B model but still needs about 215 GB of memory in INT4.

### Small and local models

| Model | Size class | Quantized size | Context | Licence | Best use and caution |
|---|---|---|---|---|---|
| Param 2 Embedding (catch-up) | 1B–3B | Not verified | Not verified | Apache 2.0 | Indian-language search |
| Dory2.0 4B | 3B–8B | Not verified | 256K | OpenMDW 1.1 | Local maths and reasoning. Reported SWE-bench Verified scores conflict (61.5 and 65.5) |
| Nemotron 3.5 Decision (catch-up) | 8B–14B | ~7 GB NVFP4 | Not verified | OpenMDW 1.1 | Tool routing. Cannot generate text |
| Neutrino-2 | 14B–32B | 4.8 GB | 131K | Custom | Laptop reasoning. **Testers report endless loops** ([Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-startup-crams-26-4b-reasoning-model-into-4-8gb-file-for-fanless-macbook-air-and-8gb-nvidia-gpus-neutrino-2-hits-102-tokens-per-second-but-early-testers-report-endless-loops)) |
| Muse Glimmer 1.5 30B (catch-up) | 14B–32B | Fits a 24 GB GPU or 32 GB Mac (*vendor*) | ~1M | Apache 2.0 | Local coding agents. AA score 31, reported as the best for open models under 40B |

**Strongest capability for its size:** Muse Glimmer 1.5 30B, because its score is independent and its licence is simple.

---

## Section 5 — Voice and Audio Intelligence

| Model | Developer | Release Date | Context Window / Audio Limit | Best For |
|---|---|---|---|---|
| Voxtral Mini Transcribe 3.1 | Mistral AI | 2026-12-21 | Not verified | Low-cost batch transcription |
| Voxtral Small Transcribe 3.1 | Mistral AI | 2026-12-21 | Not verified | Batch transcription, larger model |
| Voxtral Mini Transcribe Realtime 3.1 | Mistral AI | 2026-12-21 | Streaming | Live agents and captions |
| Voxtral Mini TTS 3.1 | Mistral AI | 2026-12-21 | Reference clip up to 30 s | Speech generation and voice cloning |
| ZONOS3-Small | Zyphra | 2026-12-22 | Not verified | One self-hosted model for all speech tasks |
| Muse Realtime Voice (catch-up) | Meta | 2026-12-17 | 60-minute session | Speech-to-speech agents |

| Model | Languages | Latency and streaming | Weights | Price | Evidence |
|---|---|---|---|---|---|
| Voxtral 3.1 batch | 54 | Batch; speaker labels and timestamps (Mini) | Closed | $0.0035/min (Mini), $0.004/min (Small) | "37% fewer errors than ElevenLabs" (*vendor*) |
| Voxtral 3.1 realtime | 46 | Under 500 ms reported, with end-of-turn detection | Closed | $0.008/min | Vendor |
| Voxtral 3.1 TTS | 39 | Not verified | Closed | $13 per M characters | #3 on Artificial Analysis' provider voice arena (secondary report) |
| ZONOS3-Small | 100+ for speech | Streaming and batch (one listing) | **Open, Apache 2.0** | Self-hosted | 4.84% average word error rate over 35 languages, on Zyphra's own test |
| Muse Realtime Voice | 11 verified, including Hindi | 0.88 s to first audio (secondary); turn-based, WebSocket only | Closed | $0.02/min | Trained on 70+ languages; only 11 recommended |

Sources: [Voxtral 3.1 overview](https://4geeks.com/en/blog/ai-tools/what-is-voxtral-3-1) · [Salt Index review](https://saltindex.com/blog/mistral-voxtral-3-1-speech-models-review) · [MLQ on Voxtral](https://mlq.ai/news/mistrals-voxtral-31-claims-37-fewer-transcription-errors-than-elevenlabs/) · [Zyphra](https://www.zyphra.com/our-work/zonos3-small) · [Meta docs](https://dev.meta.ai/docs/muse-realtime-voice) · [MarkTechPost on Meta](https://www.marktechpost.com/2026/12/18/meta-muse-realtime-voice-speech-to-speech/)

**What it means**
- **ZONOS3-Small is the most useful open release this week for private voice workloads.** With 3.9B active parameters it should compute lightly, but 61B total still needs a large GPU. It is a base checkpoint, so wait for the post-trained version before production.
- **Voxtral 3.1 Mini costs about $0.21 per hour** of audio, close to Gemini Transcribe 1 (about $0.19 per hour, Dec 14 report). At this price, compare accuracy on your own calls first.
- **Voice cloning needs written consent** from the speaker, whichever model you use.

No dated releases were found from ElevenLabs, Deepgram, Cartesia, Inworld or OpenAI voice.

---

## Section 6 — Multilingual and Indian Language AI

| Development | Developer | Date | Indian-language coverage | Evidence |
|---|---|---|---|---|
| ZONOS3-Small | Zyphra | Dec 22 | Hindi, Tamil, Bengali and Urdu listed | Vendor list; no per-language Hindi score found |
| Voxtral 3.1 | Mistral AI | Dec 21 | Mistral's docs list Hindi and Tamil transcription for Voxtral 3. TTS has two Hindi voices and none for Tamil | 3.1 coverage needs checking in the [docs](https://docs.mistral.ai/studio/audio/specs-and-limits/languages) |
| **Param 2 Embedding** (catch-up) | BharatGen | Dec 16 | **All 22 scheduled languages and English** | 79.97 on MTEB Indic (*vendor*). [Announcement](https://bharatgen.com/blogs/introducing-param-2-embedding-model/) |
| Muse Realtime Voice (catch-up) | Meta | Dec 17 | Hindi verified; mid-conversation language switching reported | Vendor |

**Best find: BharatGen Param 2 Embedding.** It is a small open model for asking in Hindi and finding English documents. Vectors can be cut from 2,048 to 256 dimensions with little loss (79.97 → 79.12). BharatGen says larger models retrieve better: Qwen3-Embedding-8B scores 94.7 against 89.9.

**Pilot stack for "ask in Hindi, search in English, answer in Hinglish":**
1. Transcribe with Voxtral 3.1 or Gemini Transcribe 1.
2. Retrieve with Param 2 Embedding, compared against Qwen3-Embedding-8B.
3. Answer with your current LLM, and score Hinglish quality by hand.

**Hosting in India:** Northflank added GPU capacity in Delhi ([changelog](https://northflank.com/changelog/november-and-december-2026), Dec 15), which may help with data residency.

**Not found:** Hinglish benchmarks for any model this week, new IndicGenBench, IndicQA or FLORES results, or December releases from Sarvam, AI4Bharat, Krutrim or Gnani.ai beyond those already reported on Dec 7.

---

## Section 7 — Coding and Agentic AI

### Before you switch to Claude 5.6

| Change | Effect | Source |
|---|---|---|
| Thinking is always on | Requests that turn it off return an error | [Anthropic](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) |
| Conversation history is checked | Editing earlier turns, tools or the system prompt can return a 400 error | [DEV migration guide](https://dev.to/mvplab/moving-from-claude-opus-55-to-56-8-breaking-changes-and-a-preflight-check-for-your-requests-44kk) (secondary) |
| Forced tool choice and sampling settings | Reported as rejected on Opus 5.6 | [DEV guide](https://dev.to/jimclydegm/claude-opus-56-migration-what-breaks-in-the-api-2phe) (secondary) |
| Data retention | Opus 5.6 needs 30-day retention unless your organisation is confirmed for zero retention | Anthropic; Claude Code changelog |
| Claude Code 2.1.354 | Saved Opus 5.5 and Sonnet 5.5 choices move to 5.6 and effort resets to medium. On Enterprise plans 5.6 is off until an admin enables it | [Changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) |
| Bedrock | Claude Code stays on older models in the EU, Japan and Australia, which have no 5.6 profile yet | Same changelog |
| GitHub Copilot | Generally available; Business and Enterprise admins must enable the Opus 5.6 policy | [GitHub](https://blog.github.com/changelog/2026-12-21-claude-opus-5-6-and-claude-sonnet-5-6-in-github-copilot/) |

Sonnet 5.6 costs about 10% more per default Claude Code session than Sonnet 5.5, according to Anthropic, although token prices are the same.

### Fit by task

| Need | Candidate | Evidence and limits |
|---|---|---|
| Large repositories, hard tasks | Claude Opus 5.6 or GPT-6.3 Astra | Each leads one independent index. On SWE-bench Multimodal, Opus 5.6 scores 61.67% (Vals) against 43.1% for Astra (Dec 14 report) |
| Daily coding at volume | Claude Sonnet 5.6 or Gemini Helium | Test cost per completed task |
| Low-cost open agents | DeepSeek V4.1 Flash 1214 | MIT licence. OSWorld V2.1 at 83.3 is vendor-reported |
| Long agent runs, self-hosted | INTELLECT-4 | MIT. Its own tables show it behind GLM-5.3 Flash on Terminal-Bench 2.1 ([Machine Herald](https://machineherald.io/article/2026-12/22-prime-intellect-releases-intellect-4-a-284b-open-weight-agent-model-under-mit-license-its-own-tables-show-it-trailing-on-some-coding-tests/)) |
| Local coding on one GPU | Muse Glimmer 1.5 30B | Apache 2.0, with GGUF builds for llama.cpp-based tools |
| Not for coding | Ling-3.3-flash | Reported last of nine on FrontierCode-AA 2.0 |

### New versus rebranded
- **New:** per-request loop depth (Dory2.0). A decision-only model for tool routing (Nemotron 3.5 Decision). A shared control interface for physical devices, Anthropic and Arm's [Model Hardware Standard](https://www.anthropic.com/news/model-hardware-standard-arm) (research preview, Dec 16).
- **Mostly packaging:** "full-duplex agent" as used by MiniSkydive, which is a training-free layer over existing models.

### Safety and governance
- **METR's findings apply beyond Anthropic.** If a specialist lab's monitors miss most simulated rogue launches, automated monitoring alone is not enough. Restrict what agents can start, and log every launch.
- Anthropic now blocks Opus 5.6 from research on LLM pretraining, tokenizers, architectures, optimizers and scaling. Fine-tuning and traditional machine learning are not the target. [Policy](https://www.anthropic.com/news/expanding-safeguards-ai-research)
- Anthropic also tested a 14-day wait before using a new internal model for capabilities research. [Pilot](https://www.anthropic.com/news/piloting-a-speed-limit)

---

## Section 8 — AI Infrastructure and Deployment

### Serving software

| Project | Version and date | What matters |
|---|---|---|
| **vLLM** | **0.36.0**, Dec 24 | Adds Qwen4 MoE and Amazon Ergo support, FP8 KV cache, and Anthropic-style `/v1/messages` in the Rust front end. Up to 3.4× throughput for one kernel (project claim). **Removes** the Rust front end's gRPC Render service and the older GPTQ and ExLlama kernels. [Release notes summary](https://changelogs.us/vllm/updates/v0.36.0/) |
| **Ollama** | 0.40.26, Dec 23 | Contents not verified |
| **SGLang** | 1.0.1, tagged Dec 18 (reported as released Dec 22) | Breaking command-line changes; the CUDA 13.4 build needs PyTorch 2.15; Python gRPC bridge removed. [Notes](https://changelogs.us/sglang/updates/v1.0.1/) |
| **Open WebUI** (catch-up) | 0.14.3, Dec 18 | **Contains undisclosed security fixes; the project urges everyone to update as soon as possible.** [Changelog](https://github.com/open-webui/open-webui/blob/v0.14.3/CHANGELOG.md) |
| **llama.cpp** (catch-up) | 1.2.0, Dec 16 | Contents not verified |

### Mandatory platforms

| Platform | Latest verified change | Meaning |
|---|---|---|
| Northflank | Dec 15: GPUs in London and Delhi; an MCP server that lets coding agents deploy services | Useful for hosting in India |
| Modal | Dec 16: Python SDK 1.7.1, easier to observe and reconnect to Sandboxes ([notes](https://modal.com/docs/sdk/py/releases)) | Minor |
| Together AI | Dec 18: Beam-1.0-501B removed from serverless; Inkling-2-Small suggested ([Cloud Changelog](https://cloudchangelog.com/products/ai/together-ai)) | Check any serverless model you depend on |
| RunPod | Nothing new found. Dec 9: Ray Clusters beta. Dec 7: tuned defaults for new LLM endpoints ([docs](https://docs.runpod.io/release-notes)) | — |
| Lambda | No announcement found. H100 listed at $4.59 and B200 at $7.69 per GPU-hour | Among the lower B200 list prices |
| BentoML | No new release since 1.4.40 (Oct 23) | — |
| Replicate | No dated change found | — |
| Hugging Face | Could not be opened | — |

**Other platforms:** Opus 5.6 is on AWS, Google Cloud and Microsoft Foundry. No verified changes were found this week for the remaining platforms on the list. That reflects what search returned; it does not prove nothing shipped.

### Export controls
The bill covers sales to China, not India. Two effects are worth watching for Indian buyers: location-based security features on chips, and changes in global supply. Both are my inference, not reported outcomes.

---

## Section 9 — Research Papers and Technical Breakthroughs

Dates without "~" were stated in the source. Dates with "~" are estimated from the arXiv number.

### 21–27 December

| Paper | Date | Problem and idea | Result and limits | Practical use |
|---|---|---|---|---|
| [The Depth Tax](https://arxiv.org/abs/2612.35043) (Chollangi et al.) | Dec 21 | Do looped models treat languages equally? | Per-language exit rules close 78% of the worst gap for 7% more compute. Comprehension in the lowest-resource languages stays near chance | Calibrate by language |
| [OmegaLoop](https://arxiv.org/abs/2612.35519) (Zhou et al.) | Dec 21 | Deeper looping is slow and gains fade | 4.41× speed-up at four loops, on a small model | Watch for production support |
| [MiniSkydive](https://arxiv.org/abs/2612.35593) (Nie et al., Nanjing University) | Dec 21 | Agents cannot listen and act at once | 47.2% success on OSWorld-Verified; training-free; open code | Prototype for live assistants |
| [Learning What to Remember](https://arxiv.org/abs/2612.37536) | Dec 22 | Which facts should an agent store? | 52.1% fewer memory tokens for a 3.13-point drop in answer quality | Cheaper long-term agent memory |
| [Memory in the Last Place](https://arxiv.org/abs/2612.41406) | Dec 24 | Stored records can hurt coding agents | Bounds the loss; figures not verified | Measure memory before enabling it |
| [Closing the Quantization Gap at Runtime](https://arxiv.org/abs/2612.40254) (Hangzhou Dianzi University) | ~Dec 24 | Low-precision drafts slow MoE speculative decoding | 48–50% less divergence between draft and target; tested on a 3B model | Faster quantized MoE serving |
| [Roll-JEPA](https://trendoday.com/hugging-face/papers/2612.37438-roll-jepa-compressing-the-world-without-losing-control) (Tianjin University) | ~Dec 22 | Compress robot world representations without losing control | Figures not verified | Robotics research |
| [Multivac-RSI](https://trendoday.com/hugging-face/papers/2612.39353-multivac-rsi-enabling-general-recursive-self-improvement) (Shanghai AI Laboratory) | ~Dec 23 | A general loop for systems that improve themselves | Figures not verified | Research only |
| [SAM 3 fine-tuning versus fusion](https://arxiv.org/abs/2612.37845) | ~Dec 22 | How to adapt SAM 3 with few labelled images | Neither approach wins on all six datasets | Fine-tuning is a reasonable default |

### Catch-up, 14–20 December

| Paper | Date | Finding |
|---|---|---|
| [Rethinking Latent Reasoning Methods](https://arxiv.org/abs/2612.26220) | Dec 16 | Current latent reasoning makes little use of input-specific states |
| [Do Loops Count as Reasoning Steps?](https://arxiv.org/abs/2612.25599) | ~Dec 15 | Longer chain-of-thought beats extra loops at equal compute |
| [DEFECT](https://arxiv.org/abs/2612.22714) | Dec 14 | KV cache storage cut 7.33× against BF16, at 2.13 bits per element |
| [Coda](https://arxiv.org/html/2612.22688) | Dec 14 | Keeps a small KV subset on the GPU while drafting, with the full cache in host memory |
| [MUTE](https://arxiv.org/abs/2612.25873) | Dec 15 | Controls what enters agent memory and unlearns what persists |
| [AwSAM](https://arxiv.org/abs/2612.33114) | ~Dec 19 | One example defines a new concept for frozen SAM 3; +11.3 mIoU over the strongest prior method |
| [High-frequency restoration for SAM 3](https://arxiv.org/abs/2612.33088) | ~Dec 19 | Improves edges on camouflaged and transparent objects |

---

## Section 10 — Benchmarks and Performance

**Do not compare this week's Artificial Analysis scores with the Dec 14 report.** The index moved to v5.1, which lowered scores by [about 3 points on average](https://pasqualepillitteri.it/en/news/44140/artificial-analysis-intelligence-index-v5-1-scores). GPT-6.3 Astra went from 64 to 61 because the test changed, not the model.

| Model | AA Intelligence Index v5.1 / v5.1.1 |
|---|---|
| Claude Opus 5.6 | 65 |
| Claude Fable 5.2 | 62 |
| GPT-6.3 Astra | 61 |
| Claude Sonnet 5.6 | 59 |
| Gemini Helium | 55 |
| Kimi K3.2 Flash | 44 |
| DeepSeek V4.1 Flash 1214 | 41 (40 in one report) |
| Ling-3.3-flash | 41 |
| GLM-5.4 | 37 |
| Mistral 5 Flash | 36.7 [single-source]; 40.4 on the older v5.0.2 |
| Muse Glimmer 1.5 30B | 31 |

Scores were collected from several reports and some mix v5.1 with v5.1.1, so treat gaps of one or two points as ties.

**Where independent results disagree with the headline**
- **Vals Index:** GPT-6.3 Astra 71.74%, Claude Fable 5.2 70.35%, Claude Opus 5.6 70.03%.
- **Terminal-Bench 4.1, Opus 5.6:** 73.0% from Anthropic, 67.17% from Vals.
- **Weak spots for Opus 5.6:** 14th of 49 on the Vals Legal Index and 26th of 27 on its Access to Justice test.
- **AutomationBench 1.5:** in Anthropic's own table, Gemini 4 Neon (71%) beats Opus 5.6 (63%).

These tests usually run at maximum effort. By Anthropic's figures, Opus 5.6 scores 65 at maximum effort and 59 at medium, which is the Claude Code default. Judge models at the setting you will pay for.

---

## Section 11 — Pricing and Cost Optimisation

### Worked example (calculated estimate)
Assumes 2M input and 0.3M output tokens per developer per day, at list price with no caching discount.

| Model | Price in/out per M | Estimated cost per day |
|---|---|---|
| GPT-6.3 Astra | $8 / $40 | $28.00 |
| Claude Opus 5.6 | $4 / $20 | $14.00 |
| Claude Sonnet 5.6 | $2 / $10 | $7.00 |
| Gemini Helium | $1.50 / $7.50 | $5.25 |
| GLM-5.4 | $1.40 / $4.40 | $4.12 |
| Kimi K3.2 Flash (announced price) | $0.30 / $1.20 | $0.96 |
| DeepSeek V4.1 Flash 1214 (peak) | $0.30 / $1.20 | $0.96 |
| Mistral 5 Flash | $0.21 / $0.60 | $0.60 |
| INTELLECT-4 (OpenRouter) | $0.10 / $0.40 | $0.32 |

These are token costs, not quality. A cheap model that needs three attempts may cost more in staff time. Token use per task also varies by model.

### GPU rental

| Item | Figure | Source |
|---|---|---|
| H100 index | About $3.17 per GPU-hour on Dec 24, against $3.19 on Dec 8: flat | [Silicon Data](https://www.silicondata.com/products/silicon-index/h100) |
| H100, different index | $2.73 on Dec 15, down 10.8% in 30 days (Ornn) | [Cenet Capital](https://www.cenetcapital.com/blog/h100-price) |
| **B200 index** | **$7.54 on Dec 20, against $6.94 on Nov 21: up 8.6%** | [Agora Intelligence](https://agora-intelligence.com/en/blog/b200-rental-price-index-december-2026-blackwell-scarcity/) |
| AWS P7 Rubin | $25.83 per GPU-hour, Capacity Blocks only | [Price tracker](https://iotdigitaltwinplm.com/gpu-cloud-pricing-december-2026-h100-h200-b200-gb300-rubin-hourly-rates-aws-azure-google-neoclouds/) |
| AWS P6-B200 | $15.629 per GPU-hour from Jan 7, 2027; the current rate was not verified | [Pricing guide](https://gpusmith.com/articles/en/aws-gpu-instance-pricing) |

**Best value this week:** Claude Opus 5.6 at medium or high effort for hard work, DeepSeek V4.1 Flash 1214 for low-cost agents you can use today, and Voxtral Mini 3.1 for transcription trials.

---

## Section 12 — Strategic Recommendations

| Priority | Model / Technology | Why It Matters | Recommended Action |
|---|---|---|---|
| 1 | Open WebUI 0.14.3 | Undisclosed security fixes in a tool many teams expose internally | **Experiment immediately:** update any instance you run |
| 2 | Claude 5.6 migration | Claude Code changes defaults, and some API calls break | **Experiment immediately:** test in staging, confirm data-retention terms, then switch |
| 3 | Opus 5.6 versus GPT-6.3 Astra | Independent indexes disagree on the leader; Opus lists at half the price | **Experiment immediately:** compare cost per finished task on 20 of your own tasks |
| 4 | BharatGen Param 2 Embedding | Open search model for 22 Indian languages | **Evaluate within 30 days** against Qwen3-Embedding-8B |
| 5 | Voxtral 3.1 and ZONOS3-Small | Hosted and self-hosted speech options with Indian languages | **Evaluate within 30 days** on real Hindi and Hinglish calls |
| 6 | Muse Glimmer 1.5 30B | Local coding on one GPU under Apache 2.0 | **Evaluate within 30 days** in VS Code against Qwen4-35B-A3B |
| 7 | DeepSeek V4.1 Flash 1214 | Large gains at low cost; MIT | **Evaluate within 30 days.** Self-host or use a vetted host if data location matters |
| 8 | vLLM 0.36 and SGLang 1.0.1 | Both include breaking removals | **Evaluate within 30 days** in staging |
| 9 | Agent launch controls | METR's results show the limits of monitoring | **Evaluate within 30 days:** allow-list who and what can start agents |
| 10 | Kimi K3.2 Flash | Highest-scoring low-cost model in this report | **Monitor** until the API, weights and licence appear |
| 11 | GLM-5.4 self-hosting | ~780 GB, custom licence, modest score | **Monitor** |
| 12 | GPT-Ada | Invitation-only, no price | **Monitor;** register only if you have a strong research case |
| 13 | Neutrino-2 | Impressive size, but testers report loops | **Not ready for adoption** |

---

## Section 13 — Emerging AI Architecture Watchlist

| Architecture / Model Family | Latest Development | Maturity | Strategic Importance | Recommended Action |
|---|---|---|---|---|
| Looped Transformers | GLM-5.4 weights, Dory2.0, several papers | Early experimental → Emerging | High: more ability without more memory | Prototype; test per language |
| Sparse MoE with 1M context | Ling-3.3-flash, Hy4.1 Flash | Production-capable | High | Evaluate through hosted APIs first |
| Lookup embeddings inside MoE | 63.5B of Hy4.1 Flash's 220B parameters | Early experimental | Medium | Monitor |
| Decision-only models | Nemotron 3.5 Decision | Emerging | High for low-cost agent routing | Evaluate |
| Unified speech models | ZONOS3-Small | Early experimental | High | Evaluate after post-training |
| Extreme compression | Neutrino-2 (about 11×) | Early experimental | Medium–High for edge use | Monitor |
| Full-duplex computer-use agents | MiniSkydive | Research-stage | Medium | Monitor |
| Agent control of hardware | Model Hardware Standard | Early experimental | Medium–High for industry | Monitor the open-source release |
| Latent reasoning / LCM | New evidence against current methods | Research-stage | Low–Medium | Monitor |
| Promptable segmentation | SAM 3 adaptation papers | Production-capable | Medium | Use SAM 3 with light tuning |

---

## Section 14 — Research Backlog

1. **Read the licences:** GLM-5.4, Hy4.1 Flash, Neutrino-2 and Mistral 5 (which reportedly needs a separate licence above $1B revenue or for hosted model services).
2. **Resolve conflicts:** GLM-5.4 active parameters, Dory2.0 SWE-bench score, and the Hy4.1 Flash and Kling 4.5 release dates.
3. **Watch for:** Kimi K3.2 Flash API and weights, MiniMax M4 weights, the ZONOS3-Small post-trained version, and GR00T 2 code.
4. **Measure:** Hindi and Hinglish word error rate for Voxtral 3.1, ZONOS3-Small and Gemini Transcribe 1. No published figures were found.
5. **Test:** looped models on Indian languages.
6. **Confirm:** the enactment date and final text of the US chip-export bill.
7. **Still open from Dec 14:** whether the GPT-5 and o3 API shutdown scheduled for Dec 11 actually took effect.

### Corrections and changes to earlier reports
- **GLM-5.4** was recorded as proprietary with no weights. It is now open-weight under a custom licence.
- **Nemotron 3.5 Decision 8B**, listed as "due mid-December" on Dec 14, shipped on Dec 15.

### Running this report reliably
- The Dec 21 run left no report, log entry or email. The cause is unknown.
- The fallback described in `docs/fallback-architecture.md` **is still a design and is not deployed.** It needs API and email credentials that only the repository owner can add.
- Allowing huggingface.co, arxiv.org and the main vendor sites in the environment's network settings would make future reports considerably more reliable.
