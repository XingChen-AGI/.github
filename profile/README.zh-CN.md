<div align="center">

# XingChen-AGI

[English](README.md) | **简体中文**

<sub>最后更新：2026-12-10（v2026-12-10）· 以英文版为准</sub>

**中电信人工智能科技（北京）有限公司**的开源组织 —— 智能体大模型、文档与视觉、语音、决策引擎。

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://github.com/XingChen-AGI/Xing4.1-Preview/blob/main/LICENSE)
[![Params 285B / 17B](https://img.shields.io/badge/Params-285B%20%2F%2017B%20active-7C3AED)](https://github.com/XingChen-AGI/Xing4.1-Preview)
[![Context 1M](https://img.shields.io/badge/Context-1M%20native-orange)](https://github.com/XingChen-AGI/Xing4.1-Preview)
[![Speech stack](https://img.shields.io/badge/Speech-4%20models-0F8A5F)](https://huggingface.co/XingChen-AGI)

[![Hosted API](https://img.shields.io/badge/Hosted_API-China_Telecom_AI-1F6FEB?style=for-the-badge)](https://www.teleai.com.cn/product/Xing4-1-Preview)
[![Free trial](https://img.shields.io/badge/Free_trial-claim_on_signup-2EA043?style=for-the-badge)](https://www.teleai.com.cn/product/Xing4-1-Preview)
[![Pricing](https://img.shields.io/badge/Pricing-see_rates-D97A00?style=for-the-badge)](https://www.teleai.com.cn/product/Xing4-1-Preview)

---

</div>

## 模型索引

| 模型 | 类型 | 关键成绩 | 发布日期 |
|---|---|---|---|
| **[Xing4.1-Preview](https://github.com/XingChen-AGI/Xing4.1-Preview)** | MoE 大模型 · 总参 285B / 激活 17B · 1M 上下文 | MMLU-Pro **85.2** · SWE-Bench Pro V2 (Hard51) **74.5** · Terminal-Bench 2.1 **80.8** | 2026-11-23 |
| [Xing4.0-29B-A4B](https://github.com/XingChen-AGI/Xing4.0-29B-A4B) | MoE 大模型 · 29B / 4B 激活 · 256K 上下文 | SWE-bench Verified **75.0** · SuperCLUE Agent **93.52**（第 3） | 2026-09-16 |
| [Xing4.0-29B-Intent](https://github.com/XingChen-AGI/Xing4.0-29B-Intent) | Schema 引导的结构化输出 · 29B | 综合 **58** 分，6 项任务中 5 项最优 | 2026-10-15 |
| [TeleOCR](https://github.com/caipeng328/TeleOCR) | 文档解析 VLM · 约 1.2B | OmniDocBench V1.6 **第一** · **96.87** | 2026-08-14 |
| [Xing-VL2.0-Decision](https://huggingface.co/XingChen-AGI/Xing-VL2.0-Decision-20261208) | 多模态类型化决策 · 27B | 视觉公开集指数 **80.27**（12,210 条，零错误） | 2026-12-08 |
| [Xing-Audio-DialectASR](https://huggingface.co/XingChen-AGI/Xing-Audio-DialectASR) | 方言识别 · 12 类 | 平均 CER **24.85**（GiGaSpeechBench）· **12.52**（WenetSpeech） | 2026-11-24 |
| [Xing-Audio-UniFE](https://github.com/XingChen-AGI/Xing-Audio-UniFE) | 统一语音前端 · 修复增强 + 目标说话人提取 | 一套权重两个任务 · 九类指标评测套件 | 2026-11-24 |
| [Xing-Audio-NVVASR](https://huggingface.co/XingChen-AGI/Xing-Audio-NVVASR) | 语音 + 非言语发声识别 · 1.7B | 综合 **64.46**，9 个模型中第 1 | 2026-11-24 |
| [Xing-Audio-RealJudge](https://github.com/XingChen-AGI/Xing-Audio-RealJudge) | 语音奖励模型（LoRA） | 偏好准确率较骨干 **+16.01 pp** | 2026-11-24 |

---

## 主推项目

### Xing4.1-Preview —— 新一代主力模型

- 仓库：[GitHub](https://github.com/XingChen-AGI/Xing4.1-Preview) · [Hugging Face](https://huggingface.co/XingChen-AGI/Xing4.1-Preview) · [ModelScope](https://modelscope.cn/models/XingChen-AGI/Xing4.1-Preview) · 协议：Apache 2.0

**在 8,192 张昇腾 910C 加速卡上、基于开源 MindSpore 框架与自研训练系统完成端到端训练。** 总参 285B、激活 17B 的 MoE 模型，面向**智能体编程与长程任务**，原生 **1M 上下文**；架构是围绕加速卡矩阵计算特性共同设计的，不是把已有模型移植过来。

| 维度 | 数值 |
|---|---|
| 总参 / 激活 | **285B / 17B**（激活约 6%） |
| 架构 | MoE · MLA + DSA |
| 路由 / 共享专家 | **256 个路由专家，Top-8 激活，1 个共享** |
| 上下文 | **原生 1M**（通过官方 API 可用满血 1M：输入最多 896K / 输出最多 128K） |
| 协议 | Apache 2.0 |
| 发布日期 | **2026-11-23** |

**评测成绩** —— 覆盖推理、编程、智能体与长文档四类基准，与同量级模型对比：MMLU-Pro **85.2**、GPQA Diamond **89.34**、SWE-Bench Pro V2 (Hard51) **74.5**、Terminal-Bench 2.1 **80.8**、Claw-Eval（纯文本）**80.6**。对比模型成绩取自各自公开报告，完整表格与口径说明见[模型卡](https://github.com/XingChen-AGI/Xing4.1-Preview#evaluation)。

**权重以 PyTorch / Hugging Face Transformers 格式发布** —— 原生训练格式为 MindSpore，发布前已完成全量转换（safetensors 分片），可直接在 Transformers、SGLang 与 vLLM 中加载。另有 [FP8](https://huggingface.co/XingChen-AGI/Xing4.1-Preview-FP8) · [NVFP4](https://huggingface.co/XingChen-AGI/Xing4.1-Preview-NVFP4) · [MindSpore 原生](https://huggingface.co/XingChen-AGI/Xing4.1-Preview-MindSpore) 三个版本。

**开箱可用的生态支持** —— 微调侧已合并 [ms-swift](https://github.com/modelscope/ms-swift)（`v4.6.0+`）与 [LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory)（main 分支）；服务侧支持 [SGLang](https://github.com/sgl-project/sglang)（main 分支）、官方 [vLLM 插件](https://github.com/XingChen-AGI/xing4-vllm-plugin) 与[昇腾 NPU 上的 vLLM-Ascend](https://github.com/XingChen-AGI/Xing4.1-Preview/blob/main/tutorial/vLLM-Ascend/README.md)。

**智能体工具链** —— 编码智能体的开源供应商切换工具 [CC Switch](https://github.com/farion1231/cc-switch) 自 `v4.0.44` 起内置 **TeleAI** 预设，覆盖 Claude Code、Claude Desktop、Codex、OpenCode、OpenClaw、Hermes 与 Pi：选择供应商、粘贴 API Key、切换即可，无需手改配置文件。感谢 [@farion1231](https://github.com/farion1231) 的维护。

**相关论文：**[Xing4 技术报告](https://arxiv.org/abs/2611.22115)

---

## 使用官方 API，免自建

权重以 Apache 2.0 开源，可以自行部署。如果不想自己扛 285B，**Xing4.1-Preview 已在天翼 AI 开放平台通过 OpenAI 兼容接口提供服务** —— 满血 1M 上下文（输入 896K / 输出 128K）、工具与函数调用、思考开关、JSON 模式，无需任何部署工作。注册即可领取免费试用额度，按 token 计费。

|                       |                                                                                                                                                                   |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **开通 / 购买**           | [teleai.com.cn/product/Xing4-1-Preview](https://www.teleai.com.cn/product/Xing4-1-Preview) —— 注册、领取试用额度、按量付费                                                      |
| **接入地址**              | `https://api-maas.teleai.com.cn/v1` · 模型 ID `Xing4.1-Preview`                                                                                                     |
| **价格**（人民币 / 百万 token） | 刊例价 **输入 ¥1.5 · 输出 ¥6.0**，缓存命中 ¥0.075。**限时 2 折收取（省 80%），至 2026-12-20**：输入 ¥0.3 · 缓存命中 ¥0.015 · 输出 ¥1.2。                                                                                                |
| **最新价格**              | [teleai.com.cn/product/Xing4-1-Preview](https://www.teleai.com.cn/product/Xing4-1-Preview) —— 以平台模型页为准                                                          |
| **法律文件**              | [用户协议](https://www.teleai.com.cn/doc/RUgY3cSPMuhKl06aM1hw/CA3EOJi8MlwJH7gkEVQx) · [隐私政策](https://www.teleai.com.cn/doc/xewi3C5y15p87wcRIKfH/GJet9K8NKJrIKnz1hYuK) |

```python
from openai import OpenAI

client = OpenAI(api_key="YOUR_API_KEY", base_url="https://api-maas.teleai.com.cn/v1")

response = client.chat.completions.create(
    model="Xing4.1-Preview",
    messages=[{"role": "user", "content": "Hello!"}],
)
print(response.choices[0].message.content)
```

> 开源权重与托管 API 是两条独立路径：自建付算力成本，官方 API 付 token 成本。该接口由中电信人工智能科技运营，非 Hugging Face 或 GitHub 提供，使用受上方用户协议约束。

---

## 更多语言模型

**[Xing4.0-29B-A4B](https://github.com/XingChen-AGI/Xing4.0-29B-A4B)** —— 第一代智能体主力模型：29B / 4B 激活 MoE，原生 256K 上下文（可扩展至 512K），**SWE-bench Verified 75.0**、**SuperCLUE Agent 93.52**（第 3），Apache 2.0 开放 BF16 / FP8 / W8A8 / GGUF 四种版本。生态适配与 Xing4.1 同源（两者架构不同，但上游接口保持兼容）：微调支持 [ms-swift](https://github.com/modelscope/ms-swift)（`v4.6.0+`）与 [LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory)，服务支持 [SGLang](https://github.com/sgl-project/sglang)、[vLLM](https://github.com/XingChen-AGI/Xing4.0-plugin)（外置插件）；并可额外经 [llama.cpp](https://github.com/ggml-org/llama.cpp)（`b12174+`）直接进行 GGUF 本地推理，这是 Xing4.1-Preview 不提供的部署路径。

**[Xing4.0-29B-Intent](https://github.com/XingChen-AGI/Xing4.0-29B-Intent)** —— Schema 引导的意图识别与结构化信息抽取：把自然语言转成结构化 JSON，供智能助手、请求路由与文档抽取使用。四类任务合一（意图识别与槽位填充、命名实体识别、关系抽取、事件抽取），统一 `category + args` 输出，配套 [XingIntent SDK](https://github.com/XingChen-AGI/Xing4.0-29B-Intent/tree/main/XingIntentSDK) 与 **275 万条**样本的配套数据集（合并 61 个公开数据集，4 类任务 · 19 个领域 · 52 种语言）。综合得分 **58**，高于 Gemini-3.6-Flash（49）、Qwen3.8-Max（46）与 GPT-5.6-Sol（45），6 项指标中 5 项最优。另有 [FP8](https://huggingface.co/XingChen-AGI/Xing4.0-29B-Intent-FP8) 版本。

相关：[Xing4.0-plugin](https://github.com/XingChen-AGI/Xing4.0-plugin)（vLLM 外置插件）· [CMPA-SLU](https://github.com/XingChen-AGI/CMPA-SLU)（口语理解研究代码）

---

## 语音与音频

2026-11-24 一次释出的四个模型，覆盖同一条链路 —— 前端净化、识别、评测。每个都可单独使用，组合起来是一套面向客服质检、会议转写与有声内容的语音栈。

- **[Xing-Audio-UniFE](https://github.com/XingChen-AGI/Xing-Audio-UniFE)** —— 统一**生成式**语音前端：一套共享参数同时处理语音修复（去噪、去混响、抑制干扰人声、带宽扩展、削波修复、丢包补偿）与**目标说话人提取**（给定 3–5 秒参考音）。随仓提供九类指标评测套件与 MultiDistortion 基准。
- **[Xing-Audio-DialectASR](https://huggingface.co/XingChen-AGI/Xing-Audio-DialectASR)** —— 覆盖 **12 类汉语方言与口音**的端到端识别：一次前向同时输出方言标签、带标点转写与 CTC 时间戳，无需方言路由。GiGaSpeechBench 六方言子集平均 CER **24.85**、WenetSpeech 方言子集平均 **12.52**，为本次对比系统中最低；配套 **DialectLID** 在 12 类细粒度识别上达 **84.92%**。训练使用配套的 46 万小时方言语料。
- **[Xing-Audio-NVVASR](https://huggingface.co/XingChen-AGI/Xing-Audio-NVVASR)** —— 1.7B 联合识别模型，在转写中保留**非言语发声**（`[breath] [laugh] [cry] [cough] [throat clearing] [sigh]`），保留次数与原位。四个自建人标基准综合 **64.46**，**9 个系统中第 1**，较最强对比模型高 **6.03** 分。
- **[Xing-Audio-RealJudge](https://github.com/XingChen-AGI/Xing-Audio-RealJudge)** —— 生成语音的**证据链式奖励模型**：输出偏好判定，并给出可追溯理由（音频片段 → 感知现象 → 受影响维度 → 结论）。偏好准确率较骨干模型 **+16.01 / +11.41 个百分点**，优于开源基线 SpeechJudge 与 UniSRM。

---

## 视觉与文档智能

**[TeleOCR](https://github.com/caipeng328/TeleOCR)** —— 约 1.2B 的文档解析 VLM，可解析复杂版式、表格、公式与科研图表，包括拍摄畸变的真实场景图像。**OmniDocBench V1.6 第一**（**96.87**）、**Wild-OmniDocBench 88.53**、**ICDAR 2026 科研图表文档挖掘挑战赛冠军**。

**[Xing-VL2.0-Decision](https://huggingface.co/XingChen-AGI/Xing-VL2.0-Decision-20261208)** —— 27B **类型化决策模型**，不是聊天模型：给定 state、最多 4 张图、一个问题与 1–255 个候选选项，**单次非自回归前向**返回选中项及全部选项的校准概率。Decision Index 0.3 视觉公开集指数 **80.27**（11 个基准、12,210 条、零错误），强项在文档与关键信息判定、UI 动作选择与多图推理。

---

## 在哪里找到我们

| 平台 | 账号 |
| --- | --- |
| GitHub（本站） | `XingChen-AGI` |
| Hugging Face | [huggingface.co/XingChen-AGI](https://huggingface.co/XingChen-AGI) |
| ModelScope | [modelscope.cn/XingChen-AGI](https://modelscope.cn/organization/XingChen-AGI) |
| AtomGit | [atomgit.com/XingChen-AGI](https://atomgit.com/XingChen-AGI) |
| Modelers | [modelers.cn/XingChen-AGI](https://modelers.cn/user/XingChen-AGI) |
| 天翼 AI 开放平台 | [teleai.com.cn](https://www.teleai.com.cn/) |

---

## 快速开始

```bash
# 克隆主力模型
git clone https://github.com/XingChen-AGI/Xing4.1-Preview.git
```

或直接通过[天翼 AI 开放平台](https://www.teleai.com.cn/)的 OpenAI 兼容接口调用。

---

<p align="center">
<b>由中电信人工智能科技（北京）有限公司构建</b>
</p>
