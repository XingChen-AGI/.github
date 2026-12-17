<div align="center">

# XingChen-AGI

**English** | [简体中文](README.zh-CN.md)

<sub>Last updated: 2026-12-17 (v2026-12-17)</sub>

The open-source organization of **China Telecom Artificial Intelligence Technology (Beijing) Co., Ltd.** — agentic LLMs, document and vision models, speech, and decision engines.

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://github.com/XingChen-AGI/Xing4.1-Preview/blob/main/LICENSE)
[![Params 285B / 17B](https://img.shields.io/badge/Params-285B%20%2F%2017B%20active-7C3AED)](https://github.com/XingChen-AGI/Xing4.1-Preview)
[![Context 1M](https://img.shields.io/badge/Context-1M%20native-orange)](https://github.com/XingChen-AGI/Xing4.1-Preview)
[![Speech stack](https://img.shields.io/badge/Speech-8%20projects-0F8A5F)](#speech--audio)

[![Hosted API](https://img.shields.io/badge/Hosted_API-China_Telecom_AI-1F6FEB?style=for-the-badge)](https://www.teleai.com.cn/product/Xing4-1-Preview)
[![Free trial](https://img.shields.io/badge/Free_trial-claim_on_signup-2EA043?style=for-the-badge)](https://www.teleai.com.cn/product/Xing4-1-Preview)
[![Pricing](https://img.shields.io/badge/Pricing-see_rates-D97A00?style=for-the-badge)](https://xingchen-agi.github.io/pricing/)

---

</div>

## Model index

| Model / Project | Type | Headline | Released |
|---|---|---|---|
| **[Xing4.1-Preview](https://github.com/XingChen-AGI/Xing4.1-Preview)** | MoE LLM · 285B total / 17B active · 1M context | MMLU-Pro **85.2** · SWE-Bench Pro V2 (Hard51) **74.5** · Terminal-Bench 2.1 **80.8** | 2026-11-23 |
| [Xing4.0-29B-A4B](https://github.com/XingChen-AGI/Xing4.0-29B-A4B) | MoE LLM · 29B / 4B active · 256K context | SWE-bench Verified **75.0** · SuperCLUE Agent **93.52** (#3) | 2026-09-16 |
| [Xing4.0-29B-Intent](https://github.com/XingChen-AGI/Xing4.0-29B-Intent) | Schema-guided structured output · 29B | Overall **58**, best on 5 of 6 tasks | 2026-10-15 |
| [TeleOCR](https://github.com/caipeng328/TeleOCR) | Document-parsing VLM · ~1.2B | OmniDocBench V1.6 **#1** · **96.87** | 2026-08-14 |
| [Xing-VL2.0-Decision](https://huggingface.co/XingChen-AGI/Xing-VL2.0-Decision-20261208) | Multimodal typed decision · 27B | Public Vision Index **80.27** (12,210 rows, 0 errors) | 2026-12-08 |
| [Xing-Audio-DialectASR](https://huggingface.co/XingChen-AGI/Xing-Audio-DialectASR) | Dialect ASR · 12 dialect classes | Avg CER **24.85** (GiGaSpeechBench) · **12.52** (WenetSpeech) | 2026-11-24 |
| [Xing-Audio-NVVASR](https://huggingface.co/XingChen-AGI/Xing-Audio-NVVASR) | ASR + non-verbal vocalizations · 1.7B | Composite **64.46**, #1 of 9 | 2026-11-24 |
| [Xing-Audio-UniFrontEnd](https://github.com/XingChen-AGI/Xing-Audio-UniFrontEnd) | Unified speech front-end · SR + TSE | One model, two tasks, 9-metric eval suite | 2026-11-24 |
| [Xing-Audio-TTSJudge](https://github.com/XingChen-AGI/Xing-Audio-TTSJudge) | TTS reward model (LoRA) | **+16.01 pp** preference accuracy over backbone | 2026-11-24 |
| [Xing-Audio-InteractionEval](https://github.com/XingChen-AGI/Xing-Audio-InteractionEval) | Spoken interaction benchmark | **40,000+** samples · 5 Chinese dialects · 11 acoustic conditions | 2026-11-24 |
| [Xing-Audio-GSREval](https://github.com/XingChen-AGI/Xing-Audio-GSREval) | Generative ASR evaluation benchmark | Four levels of speech-grounded reformulation · hallucination robustness | 2026-11-24 |

---

## Featured project

### Xing4.1-Preview — our newest workhorse

- Repo: [GitHub](https://github.com/XingChen-AGI/Xing4.1-Preview) · [Hugging Face](https://huggingface.co/XingChen-AGI/Xing4.1-Preview) · [ModelScope](https://modelscope.cn/models/XingChen-AGI/Xing4.1-Preview) · License: Apache 2.0

**Trained end-to-end on 8,192 Ascend 910C accelerators, the open-source MindSpore framework, and an in-house training system.** A **285B-total / 17B-active Mixture-of-Experts (MoE)** model purpose-built for **agentic coding and long-horizon agent workflows**, with a **native 1M context** and an architecture co-designed around the accelerator's matrix-heavy compute profile rather than ported onto it.

| Dimension | Value |
|---|---|
| Total / Activated params | **285B / 17B** (~6% activation) |
| Architecture | MoE · MLA + DSA |
| Routed / shared experts | **256 routed experts · Top-8 active · 1 shared** |
| Context length | **1M native** (full 1M via the public API: up to 896K input / 128K output) |
| License | Apache 2.0 |
| Release date | **2026-11-23** |

**Benchmarks** — evaluated across reasoning, coding, agent, and long-document reasoning benchmarks against same-class models, including **85.2** on MMLU-Pro, **89.34** on GPQA Diamond, **74.5** on SWE-Bench Pro V2 (Hard51), **80.8** on Terminal-Bench 2.1, and **80.6** on Claw-Eval (text-only). Competitor scores are taken from their public reports; the full table with notes is in the [model card](https://github.com/XingChen-AGI/Xing4.1-Preview#evaluation).

**Weights are released in PyTorch (Hugging Face Transformers) format** — the native training format is MindSpore; the weights were fully converted before release (safetensors shards), so they load directly in Transformers, SGLang and vLLM. Additional builds: [FP8](https://huggingface.co/XingChen-AGI/Xing4.1-Preview-FP8) · [NVFP4](https://huggingface.co/XingChen-AGI/Xing4.1-Preview-NVFP4) · [MindSpore native](https://huggingface.co/XingChen-AGI/Xing4.1-Preview-MindSpore).

**Native in the open ecosystem** — Xing4.1-Preview runs directly on the upstream integrations already merged for the Xing 4 family: [**ms-swift**](https://github.com/modelscope/ms-swift) (`v4.6.0+`) and [**LLaMA-Factory**](https://github.com/hiyouga/LLaMA-Factory) (main branch) for fine-tuning, [**SGLang**](https://github.com/sgl-project/sglang) (main branch), the official **vLLM** [plugin](https://github.com/XingChen-AGI/xing4-vllm-plugin) and **vLLM-Ascend** on [Ascend NPUs](https://github.com/XingChen-AGI/Xing4.1-Preview/blob/main/tutorial/vLLM-Ascend/README.md) for serving.

**In agent tooling** — [CC Switch](https://github.com/farion1231/cc-switch), the open-source provider switcher for coding agents, ships built-in **TeleAI** presets for Xing4.1-Preview as of `v4.0.44`, covering Claude Code, Claude Desktop, Codex, OpenCode, OpenClaw, Hermes and Pi: select the provider, paste an API key, and switch — no hand-editing of config files. Thanks to [@farion1231](https://github.com/farion1231) for adding and maintaining the presets.

**Related papers:** [Xing4 Technical Report](https://arxiv.org/abs/2611.22115)

---

## Run it on the official API

The weights are open under Apache 2.0, so you can self-host. If you would rather not stand up 285B on your own hardware, **Xing4.1-Preview is also served on the Tianyi AI open platform through an OpenAI-compatible API** — full 1M context (896K input / 128K output), tool and function calling, reasoning toggle and JSON mode, with no deployment work. Create an account to claim a free trial quota; billing is per token.

| | |
|---|---|
| **Get access / buy** | [teleai.com.cn/product/Xing4-1-Preview](https://www.teleai.com.cn/product/Xing4-1-Preview) — sign up, claim the free trial, then pay as you go |
| **Endpoint** | `https://api-maas.teleai.com.cn/v1` · model id `Xing4.1-Preview` |
| **Price** (USD / 1M tokens) | List **$0.225 input · $0.90 output**; cache hits at 5% of input. **Limited-time 80% off through 2026-12-20**: $0.045 input · $0.18 output. Mainland-China billing is in CNY on the platform. |
| **Current rates** | [xingchen-agi.github.io/pricing](https://xingchen-agi.github.io/pricing/) |
| **Terms** | [User Agreement](https://www.teleai.com.cn/doc/RUgY3cSPMuhKl06aM1hw/CA3EOJi8MlwJH7gkEVQx) · [Privacy Policy](https://www.teleai.com.cn/doc/xewi3C5y15p87wcRIKfH/GJet9K8NKJrIKnz1hYuK) |

```python
from openai import OpenAI

client = OpenAI(api_key="YOUR_API_KEY", base_url="https://api-maas.teleai.com.cn/v1")

response = client.chat.completions.create(
    model="Xing4.1-Preview",
    messages=[{"role": "user", "content": "Hello!"}],
)
print(response.choices[0].message.content)
```

> The open weights and the hosted API are two independent paths: self-hosting costs you GPUs, the hosted API costs you tokens. The API endpoint is operated by China Telecom AI, not by Hugging Face or GitHub, and is governed by the User Agreement above.

---

## More LLMs

**[Xing4.0-29B-A4B](https://github.com/XingChen-AGI/Xing4.0-29B-A4B)** — our first agentic workhorse: a 29B / 4B-active MoE with a native 256K context (extensible to 512K), **SWE-bench Verified 75.0** and **SuperCLUE Agent 93.52** (ranked #3), open under Apache 2.0 with BF16 / FP8 / W8A8 / GGUF builds. Ecosystem support mirrors Xing4.1 (the two generations use different architectures but keep compatible upstream interfaces): fine-tuning via [**ms-swift**](https://github.com/modelscope/ms-swift) (`v4.6.0+`) and [**LLaMA-Factory**](https://github.com/hiyouga/LLaMA-Factory), serving via [**SGLang**](https://github.com/sgl-project/sglang) and [vLLM](https://github.com/XingChen-AGI/Xing4.0-plugin) (out-of-tree plugin), plus [**llama.cpp**](https://github.com/ggml-org/llama.cpp) (`b12174+`) for local GGUF inference — a deployment path not available for Xing4.1-Preview.

**[Xing4.0-29B-Intent](https://github.com/XingChen-AGI/Xing4.0-29B-Intent)** — schema-guided intent recognition and structured extraction: turns natural language into structured JSON for assistants, request routing and document extraction. Four tasks in one model (intent & slot filling, NER, relation extraction, event extraction), unified `category + args` output, **[XingIntent SDK](https://github.com/XingChen-AGI/Xing4.0-29B-Intent/tree/main/XingIntentSDK)**, and a **2.75M-sample** companion dataset unifying 61 public datasets (4 task types · 19 domains · 52 languages). Overall score **58**, ahead of Gemini-3.6-Flash (49), Qwen3.8-Max (46) and GPT-5.6-Sol (45) — best on 5 of 6 metrics. Precision build: [FP8](https://huggingface.co/XingChen-AGI/Xing4.0-29B-Intent-FP8).

Related: [Xing4.0-plugin](https://github.com/XingChen-AGI/Xing4.0-plugin) (out-of-tree vLLM plugin) · [CMPA-SLU](https://github.com/XingChen-AGI/CMPA-SLU) (spoken-language understanding research)

---

## Speech & audio

The Xing-Audio speech stack includes four models, two evaluation benchmarks, and two engineering toolkits, covering speech data processing, front-end processing, recognition, and evaluation of generated speech, spoken interaction, and ASR APIs. Each project can be used independently for speech research and real-world applications.

- **[Xing-Audio-DialectASR](https://huggingface.co/XingChen-AGI/Xing-Audio-DialectASR)** — end-to-end recognition over **12 Chinese dialect and accent classes**: one forward pass returns the dialect tag, a punctuated transcript and CTC timestamps, with no dialect router. Average CER **24.85** on the 6-dialect GiGaSpeechBench subset and **12.52** on the WenetSpeech dialect subset, the lowest among the systems compared; companion **DialectLID** reaches **84.92%** on 12-class fine-grained identification. Trained on a companion 460k-hour dialect corpus.
- **[Xing-Audio-NVVASR](https://huggingface.co/XingChen-AGI/Xing-Audio-NVVASR)** — 1.7B joint recognizer that keeps **non-verbal vocalizations** in the transcript (`[breath] [laugh] [cry] [cough] [throat clearing] [sigh]`), in place and counted. Composite **64.46** across four human-annotated benchmarks, **#1 of 9** systems and **+6.03** over the strongest comparison model.
- **[Xing-Audio-UniFrontEnd](https://github.com/XingChen-AGI/Xing-Audio-UniFrontEnd)** — unified **generative** front-end: one shared-parameter model for speech restoration (denoising, dereverberation, interference suppression, bandwidth extension, declipping, packet loss) and **target-speaker extraction** from a 3–5 s enrollment clip. Ships with a 9-metric evaluation suite and the MultiDistortion benchmark.
- **[Xing-Audio-TTSJudge](https://github.com/XingChen-AGI/Xing-Audio-TTSJudge)** — evidence-linked **reward model** for generated speech: pairwise preference plus a traceable rationale (audio span → perceptual cue → dimension → verdict). **+16.01 / +11.41 pts** preference accuracy over its backbone, ahead of open baselines SpeechJudge and UniSRM.
- **[Xing-Audio-InteractionEval](https://github.com/XingChen-AGI/Xing-Audio-InteractionEval)** — benchmark for real-world spoken interaction in Chinese, evaluating **reliable content fulfillment** and **interactional appropriateness**. Covers over 40,000 samples across five Chinese dialects and 11 acoustic conditions; LLM judgments achieve a Spearman correlation above **0.77** with human ratings.
- **[Xing-Audio-GSREval](https://github.com/XingChen-AGI/Xing-Audio-GSREval)** — evaluation framework and benchmark for **grounded generative speech recognition**, covering four levels of reformulation from literal transcription to speech-grounded structuring. Assesses contextual transcription, concise meeting transcription, dialect translation, structured information generation, and hallucination robustness.
- **[Xing-Audio-DataPipeline](https://github.com/XingChen-AGI/Xing-Audio-DataPipeline)** — modular, distributed pipeline for **million-hour-scale speech data production**, covering audio processing, speaker-aware segmentation, transcription, alignment, and quality assessment. Supports multi-level parallelism, configurable model backends, and task-level fault recovery.
- **[Xing-Audio-ASR-EvalKit](https://github.com/XingChen-AGI/Xing-Audio-ASR-EvalKit)** — open-source **ASR API evaluation toolkit** for rapid testing and comparison of recognition results across different service providers using a common set of audio samples.

---

## Vision & document intelligence

**[TeleOCR](https://github.com/caipeng328/TeleOCR)** — a compact (~1.2B) document-parsing VLM that parses complex layouts, tables, formulas and scientific charts, including distorted real-world captures. **OmniDocBench V1.6 #1** with **96.87**, **Wild-OmniDocBench 88.53**, and **Winner** of the ICDAR 2026 Sci-Chart Document Mining Challenge.

**[Xing-VL2.0-Decision](https://huggingface.co/XingChen-AGI/Xing-VL2.0-Decision-20261208)** — a 27B **typed decision model**, not a chat model: given a state, up to 4 images, a question and 1–255 candidate options, it returns the chosen option and a calibrated probability over all of them in **one non-autoregressive forward pass**. Public Vision Index **80.27** on the Decision Index 0.3 vision suite (11 benchmarks, 12,210 rows, zero errors), with document/KIE, UI-action and multi-image reasoning as its strongest skills.

---

## Where to find us

| Platform | Handle |
| --- | --- |
| GitHub (here) | `XingChen-AGI` |
| Hugging Face | [huggingface.co/XingChen-AGI](https://huggingface.co/XingChen-AGI) |
| ModelScope | [modelscope.cn/XingChen-AGI](https://modelscope.cn/organization/XingChen-AGI) |
| AtomGit | [atomgit.com/XingChen-AGI](https://atomgit.com/XingChen-AGI) |
| Modelers | [modelers.cn/XingChen-AGI](https://modelers.cn/user/XingChen-AGI) |
| Tianyi AI Open Platform | [teleai.com.cn](https://www.teleai.com.cn/) |

---

## Get started

```bash
# clone the workhorse
git clone https://github.com/XingChen-AGI/Xing4.1-Preview.git
```

Or try the models through the OpenAI-compatible API on the [Tianyi AI open platform](https://www.teleai.com.cn/).

---

<p align="center">
<b>Built by China Telecom Artificial Intelligence Technology (Beijing) Co., Ltd.</b>
</p>
