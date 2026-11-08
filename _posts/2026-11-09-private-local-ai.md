---
layout: post
title_en: "Local AI Deployment Guide: Ollama, vLLM, LM Studio & Self-Hosted Gateways for Private LLM Operations"
title_cn: "本地AI部署实战：Ollama、vLLM、LM Studio与自托管网关"
date: 2026-11-09 04:19:06 +0800
category: ai
content_type: tool_guide
content_type_cn: "工具攻略"
content_type_en: "Tool Guide"
tags:
  - "local-llm"
  - "ollama"
  - "vllm"
  - "lm-studio"
  - "self-hosted-gateway"
summary_en: "A practical guide to deploying private, local LLMs with OpenAI-compatible APIs using Ollama, vLLM, LM Studio, and self-hosted gateways. Covers installation, integration, privacy, and production risks for teams that cannot send data to hosted models."
summary_cn: "面向无法将数据发送到托管模型的团队，介绍如何使用Ollama、vLLM、LM Studio和自托管网关部署本地LLM，并提供OpenAI兼容API的安装、集成、隐私与生产风险说明。"
view_count_seed: 0
---

<!-- Chinese Version -->
<div class="lang-cn" markdown="1">

## 本地AI部署实战：Ollama、vLLM、LM Studio与自托管网关

# 本地AI部署实战：Ollama、vLLM、LM Studio与自托管网关

## 这是什么

当团队不能把敏感数据发送到OpenAI、Claude等托管模型时，本地部署开源大模型成为唯一合规路径。Ollama、vLLM、LM Studio是目前最主流的三种本地推理引擎，它们都提供OpenAI兼容API，让你用现有代码直接切换后端。再加上一个自托管网关（如AI Model Gateway），你就能在多个本地模型或混合云模型之间做路由、回退、监控和成本控制。这套组合让私有化AI从“能跑”变成“能用”。

## 怎么用

### 1. Ollama（CLI优先，适合快速原型）

**安装**  
- macOS: `brew install ollama`  
- Linux: `curl -fsSL https://ollama.com/install.sh | sh`  
- Windows: 从官网下载安装包  

**拉取并运行模型**  
```bash
ollama pull llama3.3
ollama run llama3.3
```

**启动API服务**（默认监听localhost:11434）  
```bash
ollama serve
```

**集成**：任何支持自定义`base_url`的OpenAI SDK，只需将`api_base`改为`http://localhost:11434/v1`即可。例如Python：  
```python
from openai import OpenAI
client = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")
```

### 2. vLLM（生产级，高吞吐，需GPU）

**安装**（需要CUDA环境）  
```bash
pip install vllm
```

**启动OpenAI兼容服务**  
```bash
python -m vllm.entrypoints.openai.api_server \
    --model meta-llama/Llama-3.3-70B-Instruct \
    --tensor-parallel-size 2 \
    --max-model-len 8192
```
服务默认在localhost:8000启动。

**关键参数**：`--tensor-parallel-size`根据GPU数量设置；`--max-model-len`控制上下文长度。vLLM支持连续批处理、PagedAttention，显存利用率远高于Ollama。

### 3. LM Studio（GUI友好，零代码）

**步骤**  
1. 下载LM Studio并安装（支持Windows、macOS、Linux）。  
2. 在Model Hub中搜索并下载GGUF格式模型（如Llama、Qwen、Mistral、Gemma）。  
3. 打开Developer/Server标签页，加载模型，点击Start Server。  
4. 默认暴露REST API于`localhost:1234`，完全兼容OpenAI的chat completions、completions、embeddings端点。

**适用场景**：非开发者、快速验证、单机使用。无需写一行代码。

### 4. 自托管网关：AI Model Gateway

当你有多个本地模型或需要混合云路由时，需要一个网关来统一入口、做fallback、记录遥测数据。

**部署**（Go二进制，单文件）  
```bash
# 从GitHub Releases下载对应平台二进制
./ai-model-gateway --config config.yaml
```

**配置示例**（config.yaml）  
```yaml
routes:
  - name: primary
    provider: ollama
    base_url: http://localhost:11434/v1
    model: llama3.3
    weight: 1
  - name: fallback
    provider: vllm
    base_url: http://localhost:8000/v1
    model: llama3.3-70b
    weight: 0
telemetry:
  enabled: true
  output: stdout
```

网关暴露OpenAI兼容API于`localhost:8080`，客户端只需改一个base_url即可享受路由、健康检查、自动回退。支持多租户隔离、预算控制、基准测试。

## 适合谁

- **数据敏感团队**：金融、医疗、政务、法律等不能将数据传出本地的行业。  
- **成本敏感团队**：高频调用API费用过高，用本地模型降低推理成本（尤其70B以下模型）。  
- **安全工程师**：需要完全控制模型输入输出日志、审计、访问控制。  
- **DevOps/SRE**：需要将AI推理纳入现有监控和部署流水线。  
- **独立开发者/小团队**：用Ollama或LM Studio快速搭建个人助手、代码补全、文档分析。  

**不适合**：  
- 需要最新最强模型（如GPT-4o、Claude 3.5 Sonnet）且对延迟不敏感的场景。  
- 没有GPU或只有低端CPU的团队（推理速度可能无法接受）。  
- 需要多模态（图像、音频）且本地模型支持不完善的场景（目前本地多模态模型质量仍落后于云端）。

## 限制和注意事项

1. **硬件要求**：  
   - 7B模型至少需要8GB显存（FP16），70B模型需要80GB+显存。  
   - vLLM需要NVIDIA GPU（CUDA），AMD ROCm支持有限。  
   - CPU推理可用，但速度极慢（7B模型每秒1-2 token）。  

2. **模型质量**：  
   - 本地开源模型在复杂推理、指令遵循、多语言能力上仍落后于GPT-4等闭源模型。  
   - 需要根据任务选择合适模型（如CodeLlama用于代码，Qwen用于中文）。  

3. **稳定性与运维**：  
   - vLLM和Ollama在长时间运行下可能出现OOM，需配置自动重启和监控。  
   - 网关本身是单点，需高可用部署（多副本+负载均衡）。  
   - 模型更新需要手动拉取新版本，没有云端自动升级。  

4. **安全风险**：  
   - 本地部署不意味着自动安全：模型文件可能包含恶意内容（从不可信源下载时）。  
   - API暴露在内网仍需认证，建议使用API Key或OAuth代理。  
   - 日志可能包含敏感数据，需配置脱敏或加密存储。  

5. **合规**：  
   - 即使本地部署，若使用受出口管制模型（如Llama 3在某些地区受限）仍需遵守许可证。  
   - 中国《生成式人工智能服务管理暂行办法》要求对生成内容进行审核，本地部署仍需实现内容过滤。  

## 我的判断

**短期推荐组合**：  
- 个人/小团队：Ollama + LM Studio（零成本起步，快速验证）。  
- 生产环境：vLLM（高吞吐） + AI Model Gateway（路由+监控） + 内容过滤中间件。  

**长期趋势**：本地推理引擎正在快速追赶云端性能，vLLM的连续批处理和PagedAttention已经让70B模型在单卡A100上达到可用的吞吐。但模型质量差距仍需开源社区追赶。对于数据合规要求严格的团队，本地部署是唯一选择，且成本可控（电费远低于API调用费）。**不要幻想本地模型能完全替代GPT-4**，但70%的日常任务（摘要、分类、代码生成、客服问答）本地模型已经足够。  

**行动建议**：今天就可以在笔记本上装Ollama跑一个7B模型，把API base_url改成本地，看看你的应用是否还能正常工作。如果效果可接受，再考虑上vLLM和网关。

---

## English Brief

**What it is**: A practical guide to deploying local LLMs using Ollama, vLLM, LM Studio, and a self-hosted gateway (AI Model Gateway). All tools expose OpenAI-compatible APIs, allowing drop-in replacement for hosted models.

**Why it matters**: Teams handling sensitive data cannot send everything to cloud APIs. Local deployment provides privacy, cost control, and full auditability. These tools make it feasible to run 7B–70B models on consumer or server GPUs.

**How to try**:  
- Ollama: `brew install ollama` → `ollama pull llama3.3` → `ollama serve` → change `base_url` to `localhost:11434/v1`.  
- vLLM: `pip install vllm` → start server with `python -m vllm.entrypoints.openai.api_server --model meta-llama/Llama-3.3-70B-Instruct`.  
- LM Studio: download GUI, load a GGUF model, click Start Server.  
- Gateway: download AI Model Gateway binary, configure routes in YAML, run.

**Risks**: Requires GPU with sufficient VRAM (8GB+ for 7B, 80GB+ for 70B). Local model quality still lags behind GPT-4/Claude. Need to manage model updates, OOM, and security (API authentication, content filtering). Compliance with local AI regulations (e.g., China’s generative AI rules) still requires output moderation.

**Take**: Start with Ollama on a laptop today. If performance and quality meet your needs, scale to vLLM + gateway for production. Local AI is not a full replacement for top-tier cloud models, but it covers 70% of common use cases with full data control.

</div>

---

<!-- English Version -->
<div class="lang-en" markdown="1">

## Local AI Deployment Guide: Ollama, vLLM, LM Studio & Self-Hosted Gateways for Private LLM Operations

# Local AI Deployment Guide: Ollama, vLLM, LM Studio & Self-Hosted Gateways for Private LLM Operations

## What It Is

This guide covers the current landscape of tools for running large language models (LLMs) entirely on your own infrastructure—no data leaves your machine or network. The core stack includes:

- **Ollama** – CLI-first tool for pulling and running open models (Llama, Mistral, Qwen) with an OpenAI-compatible API on port 11434.
- **vLLM** – Production-grade inference engine optimized for high throughput and tensor parallelism, exposing an OpenAI-compatible server on port 8000.
- **LM Studio** – GUI-based desktop app that downloads GGUF models and starts a local OpenAI-compatible REST API with zero coding.
- **Self-hosted gateways** (e.g., AI Model Gateway, Routerly) – Go or Python-based proxies that route requests across multiple local or remote providers, handle fallback, telemetry, cost tracking, and multi-tenant isolation.

## Why It Matters Now

Three converging forces make local AI deployment urgent for many teams:

1. **Data privacy regulations** – PIPL, GDPR, and internal compliance policies increasingly prohibit sending sensitive data to third-party API endpoints. Running models locally eliminates data egress entirely.
2. **Cost control** – Token-based pricing for hosted models can spiral unpredictably. Local inference on your own GPUs or CPUs has a fixed hardware cost.
3. **Latency and reliability** – Local inference avoids network hops and API outages. For real-time or high-frequency workloads, this is a hard requirement.

## Practical Next Steps

1. **Choose your runtime** – For quick prototyping, start with Ollama (`ollama pull llama3.3` then `ollama serve`). For production throughput, use vLLM with CUDA. For non-developers, LM Studio is the fastest path.
2. **Point your client to localhost** – Change `base_url` in your OpenAI SDK from `https://api.openai.com` to `http://localhost:11434` (Ollama) or `http://localhost:8000` (vLLM). No code changes beyond the URL.
3. **Add a gateway for operations** – Deploy AI Model Gateway or Routerly to add routing, fallback, telemetry, and budget enforcement across multiple local models or a hybrid of local + hosted providers.
4. **Test with a compliance scenario** – Run a sample workload that would normally hit OpenAI, confirm no outbound traffic, and document the setup for audit.

## Risks and Limitations

- **Model quality gap** – Open models (Llama 3, Qwen 2.5) are competitive but still lag behind GPT-4o or Claude 3.5 on complex reasoning and instruction following. Benchmark your specific use case.
- **Hardware requirements** – 7B-parameter models run on consumer GPUs (RTX 3090/4090) or even CPU with quantization. 70B+ models require multiple A100s or H100s. Quantization (GGUF, AWQ) reduces quality.
- **Operational overhead** – You own the uptime, updates, and security patching. No SLA from a cloud provider.
- **No automatic compliance** – Running locally does not automatically satisfy PIPL or GDPR. You still need to document data flows, access controls, and model governance.

## Take

For teams that cannot send data to hosted models due to regulation, cost, or latency, the local stack is now production-ready for many workloads. Start with Ollama or LM Studio for evaluation, then graduate to vLLM + a self-hosted gateway for operational control. The trade-off is model quality and hardware cost—benchmark before committing. This is not a replacement for frontier models on complex tasks, but for privacy-sensitive, high-frequency, or latency-critical use cases, it is the right default.

</div>

---

### 参考来源 / Sources

- [Private, Local AI with Open LLM Models - Autoize](https://autoize.com/private-local-ai-with-open-llm-models)
- [Local LLM Deployment: Privacy-First AI Complete Guide](https://www.digitalapplied.com/blog/local-llm-deployment-privacy-guide-2025)
- [How to Deploy OpenAI-Compatible Endpoints as Local LLM Servers | LMSA](https://lmsa.app/blog/how-to-deploy-openai-compatible-endpoints-as-local-llm-servers)
- [GitHub - SSC-STUDIO/Ai-Model-Gateway: Self-hosted LLM operations gateway for routing, fallback, telemetry, benchmarking, config publishing, updates, and rollbac](https://github.com/SSC-STUDIO/Ai-Model-Gateway)
- [GitHub - yenanjing/awesome-model-routing: A curated list of awesome LLM/AI model routing frameworks, gateways, inference engines, and tools. ⭐ 53+ repos · GitHu](https://github.com/yenanjing/awesome-model-routing)
