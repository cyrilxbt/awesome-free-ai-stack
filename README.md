<div align="center">

# 🆓 Awesome Free AI Stack

**A curated, honest list of AI you can use for $0: LLM APIs, coding agents, media models, embeddings, search, GPUs and local runtimes.**

[![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)
![Services](https://img.shields.io/badge/services-64-7c5cff?style=flat-square)
![Categories](https://img.shields.io/badge/categories-7-00b894?style=flat-square)
![Updated](https://img.shields.io/badge/updated-2026--12--17-1f7a5a?style=flat-square)
![License](https://img.shields.io/badge/license-CC0-111?style=flat-square)

**[🔍 Searchable website](#-searchable-website)** · **[🚀 Quick start](#-quick-start)** · **[📚 Contents](#-contents)** · **[🤝 Contribute](CONTRIBUTING.md)**

</div>

---

## Legend

| Badge | Meaning |
|---|---|
| 🟢 **Free** | A permanent free tier or permanently free models |
| 🔁 **Renews** | Free quota/credits that refill daily, weekly or monthly |
| 🎁 **One-time** | Sign-up credit or trial; good for testing, not for living on |
| 🧩 **Open source** | Free software; you bring the model or the hardware |
| ✅ / 💳 / ❔ | No card needed / card needed / not clearly stated |

> Free tiers change often. Every entry links to the provider so you can check the current limits before you build on it. Spot something outdated? [Open an issue](../../issues) or a PR.

## 🔍 Searchable website

This repo ships a filterable web version of the list (search, category, tier and "no card" filters), served by GitHub Pages from [`index.html`](index.html) and powered by [`data.json`](data.json).

## 🚀 Quick start

Most LLM APIs below speak the OpenAI format. Grab one free key and change two lines:

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://generativelanguage.googleapis.com/v1beta/openai/",  # Google AI Studio
    api_key="YOUR_FREE_KEY",
)
resp = client.chat.completions.create(
    model="gemini-flash-latest",
    messages=[{"role": "user", "content": "Give me one tip for writing good prompts."}],
)
print(resp.choices[0].message.content)
```

Swap `base_url` for any other entry with a base URL (Groq, OpenRouter, Cerebras, Mistral, a local Ollama…) and you're done. Stack several with a router like [LiteLLM](https://github.com/BerriAI/litellm) to fail over when one hits its limit.

## 🧭 Pick your path

| I want to… | Start with |
|---|---|
| Chat with strong models for free, today | Google AI Studio, Groq, OpenRouter `:free` models |
| Build an app with no credit card | Filter for ✅ on the [website](#-searchable-website) |
| Run a coding agent without a subscription | Gemini CLI, Qwen Code, or OpenCode / Aider / Cline + a free key |
| Give my agent web access | Jina Reader, Tavily, SearXNG |
| Train or fine-tune | Kaggle, Colab, Lightning AI |
| Stay private and unlimited | Ollama, LM Studio, llama.cpp |

## 📚 Contents

- [🧠 LLM APIs](#-llm-apis) (18)
- [👩‍💻 Coding agents & IDEs](#-coding-agents--ides) (11)
- [🎨 Image, video & voice](#-image-video--voice) (7)
- [🧬 Embeddings & rerank](#-embeddings--rerank) (5)
- [🔎 Search & scraping](#-search--scraping) (7)
- [⚡ Free GPUs & notebooks](#-free-gpus--notebooks) (6)
- [💻 Run it locally](#-run-it-locally) (10)

## 🧠 LLM APIs

| Service | Tier | What you get | Limits | Card | OpenAI base URL |
|---|---|---|---|---|---|
| [OpenRouter](https://openrouter.ai) | 🟢 Free | Dozens of open models with a `:free` suffix behind one key | Small daily cap on free models; rises after a one-time credit purchase | ✅ | `https://openrouter.ai/api/v1` |
| [Google AI Studio](https://aistudio.google.com) | 🟢 Free | Free tier on Gemini Flash / Flash-Lite and Gemma, plus web playground | Per-model RPM/RPD; free-tier data may improve Google products | ✅ | `https://generativelanguage.googleapis.com/v1beta/openai/` |
| [Groq](https://console.groq.com) | 🟢 Free | Very fast Llama, Qwen, GPT-OSS and Whisper | Per-model per-minute and per-day limits | ✅ | `https://api.groq.com/openai/v1` |
| [Cerebras Inference](https://cloud.cerebras.ai) | 🟢 Free | Thousands of tokens/sec on open models | Daily token budget; shorter context than paid | ✅ | `https://api.cerebras.ai/v1` |
| [Mistral La Plateforme](https://console.mistral.ai) | 🟢 Free | "Experiment" plan covering most Mistral models incl. Codestral | Low rate limits; phone verification; may train on free-plan data | ✅ | `https://api.mistral.ai/v1` |
| [GitHub Models](https://github.com/marketplace/models) | 🟢 Free | OpenAI, Meta, Mistral, DeepSeek and more with a GitHub token | Per-model daily caps; prototyping only | ✅ | `https://models.github.ai/inference` |
| [Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/) | 🔁 Renews | Daily "Neurons" allocation across text, image, embedding and speech | Resets daily 00:00 UTC | ✅ | `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/v1` |
| [NVIDIA NIM](https://build.nvidia.com) | 🟢 Free | Hosted endpoints for many open models (Developer Program) | Prototyping only; per-minute limits | ✅ | `https://integrate.api.nvidia.com/v1` |
| [Hugging Face Inference Providers](https://huggingface.co/docs/inference-providers) | 🔁 Renews | Monthly credit routed to many providers via one HF token | Small credit on free accounts | ✅ | `https://router.huggingface.co/v1` |
| [Cohere](https://dashboard.cohere.com) | 🔁 Renews | Trial key for Command, Embed and Rerank | Monthly call cap; no production use | ✅ | `https://api.cohere.ai/compatibility/v1` |
| [SambaNova Cloud](https://cloud.sambanova.ai) | 🟢 Free | Fast hosted Llama, DeepSeek and Qwen | Per-model rate limits | ✅ | `https://api.sambanova.ai/v1` |
| [Z.ai GLM Flash](https://z.ai) | 🟢 Free | GLM "Flash" text and vision models priced at $0 | Only Flash variants; concurrency limits | ❔ | `https://api.z.ai/api/paas/v4/` |
| [SiliconFlow](https://siliconflow.com) | 🟢 Free | Several small open models permanently free | Modest free-model limits | ❔ | `https://api.siliconflow.com/v1` |
| [OVHcloud AI Endpoints](https://endpoints.ai.cloud.ovh.net) | 🟢 Free | Try catalog models anonymously, no key | A few requests/min per IP | ✅ | `https://oai.endpoints.kepler.ai.cloud.ovh.net/v1` |
| [AI Horde](https://aihorde.net) | 🟢 Free | Volunteer-run text and image generation, no account | Queue-based, no SLA | ✅ | `https://oai.aihorde.net/v1` |
| [Fireworks AI](https://fireworks.ai) | 🎁 One-time | Starter credit for serverless open models | Low limits until a card is added | ✅ | `https://api.fireworks.ai/inference/v1` |
| [Arka API](https://arka.builditomi.com/keys) | 🎁 One-time | 1,000,000 free tokens of arka-1.3-max (262,144-token context, text, image and speech input, tool calling, JSON mode, streaming); zero data retention | Given once per account, does not renew; then $0.10 / $0.40 per million input / output tokens | ✅ | `https://api.builditomi.com/v1` |
| [Scaleway Generative APIs](https://www.scaleway.com/en/generative-apis/) | 🎁 One-time | EU-hosted open models with free starter tokens | Billing account required | 💳 | `https://api.scaleway.ai/v1` |

## 👩‍💻 Coding agents & IDEs

| Tool | Tier | What you get | Limits | Card |
|---|---|---|---|---|
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 🟢 Free | Open-source terminal agent; Google sign-in gives a generous free quota | Daily request limits | ✅ |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 🟢 Free | Open-source CLI agent with free daily quota via Qwen OAuth | Daily request cap | ✅ |
| [GitHub Copilot Free](https://github.com/features/copilot) | 🔁 Renews | Completions and chat in VS Code, JetBrains, github.com | Monthly completion/chat caps | ✅ |
| [Windsurf](https://windsurf.com) | 🔁 Renews | AI IDE: unlimited tab completions + monthly agent credits | Monthly credit cap | ✅ |
| [Zed](https://zed.dev) | 🔁 Renews | Fast open-source editor with built-in AI | Monthly prompt cap; unlimited with your own key/Ollama | ✅ |
| [OpenCode](https://opencode.ai) | 🧩 Open source | Terminal agent for any provider | Your provider's limits | ✅ |
| [Cline](https://cline.bot) | 🧩 Open source | Autonomous agent for VS Code | Your provider's limits | ✅ |
| [Kilo Code](https://kilo.ai) | 🧩 Open source | VS Code / JetBrains agent with free gateway models | Free models may be rate limited | ✅ |
| [Roo Code](https://roocode.com) | 🧩 Open source | Multi-mode agent (code, architect, debug) | Your provider's limits | ✅ |
| [Aider](https://aider.chat) | 🧩 Open source | Git-aware pair programmer in the terminal | Your provider's limits | ✅ |
| [Continue](https://continue.dev) | 🧩 Open source | IDE assistant; pair with Ollama for fully local | Your provider's limits | ✅ |

## 🎨 Image, video & voice

| Service | Tier | What you get | Limits | Card |
|---|---|---|---|---|
| [Pollinations.ai](https://pollinations.ai) | 🟢 Free | Image and text generation via plain URLs, no sign-up | Anonymous rate limits | ✅ |
| [Hugging Face Spaces](https://huggingface.co/spaces) | 🟢 Free | Thousands of free demos (FLUX, TTS, music, video) | Shared ZeroGPU queues | ✅ |
| [Groq Whisper](https://console.groq.com/docs/speech-to-text) | 🟢 Free | Whisper large-v3 transcription at high speed | Audio-seconds caps | ✅ |
| [ElevenLabs](https://elevenlabs.io) | 🔁 Renews | High-quality TTS and sound effects | Monthly character credits; attribution | ✅ |
| [Leonardo.Ai](https://leonardo.ai) | 🔁 Renews | Image generation with daily free tokens | Free images are public | ✅ |
| [Ideogram](https://ideogram.ai) | 🔁 Renews | Image model great at rendering text | Slow queue, public generations | ✅ |
| [Cloudflare Workers AI (images)](https://developers.cloudflare.com/workers-ai/models/) | 🔁 Renews | FLUX and Stable Diffusion from the daily allocation | Shares daily Neurons budget | ✅ |

## 🧬 Embeddings & rerank

| Service | Tier | What you get | Limits | Card |
|---|---|---|---|---|
| [Gemini Embedding](https://ai.google.dev/gemini-api/docs/embeddings) | 🟢 Free | Gemini embedding models on the free tier | Shared free-tier limits | ✅ |
| [Jina AI](https://jina.ai) | 🎁 One-time | Free key with large token grant (embed, rerank, Reader) | Per-key rate limits | ✅ |
| [Voyage AI](https://www.voyageai.com) | 🎁 One-time | Free tokens on embedding and rerank models | Low limits until card added | ✅ |
| [Mixedbread](https://www.mixedbread.com) | 🧩 Open source | Open-weight embed/rerank models + hosted API | Self-host is unlimited | ✅ |
| [Ollama embeddings](https://ollama.com/search?c=embedding) | 🧩 Open source | nomic-embed-text, bge-m3, mxbai-embed locally | Your hardware | ✅ |

## 🔎 Search & scraping

| Service | Tier | What you get | Limits | Card |
|---|---|---|---|---|
| [Jina Reader](https://jina.ai/reader) | 🟢 Free | Prefix any URL with `r.jina.ai/` for clean markdown | Low rate without a key | ✅ |
| [Tavily](https://tavily.com) | 🔁 Renews | Search API built for agents, plus extract/crawl | Monthly free credits | ✅ |
| [Brave Search API](https://brave.com/search/api/) | 🔁 Renews | Independent web index | Monthly cap, 1 qps | 💳 |
| [Exa](https://exa.ai) | 🎁 One-time | Neural search and content retrieval | Sign-up credit | ✅ |
| [Firecrawl](https://firecrawl.dev) | 🎁 One-time | Scrape/crawl to LLM-ready markdown (also OSS) | Free credits; self-host unlimited | ✅ |
| [SearXNG](https://github.com/searxng/searxng) | 🧩 Open source | Self-hosted metasearch with JSON API | Upstream throttling | ✅ |
| [Crawl4AI](https://github.com/unclecode/crawl4ai) | 🧩 Open source | Async crawler that outputs markdown for RAG | Your hardware | ✅ |

## ⚡ Free GPUs & notebooks

| Service | Tier | What you get | Limits | Card |
|---|---|---|---|---|
| [Google Colab](https://colab.research.google.com) | 🟢 Free | Notebooks with free T4 GPU / TPU | Session limits; availability varies | ✅ |
| [Amazon SageMaker Studio Lab](https://studiolab.sagemaker.aws) | 🟢 Free | JupyterLab + GPU, no AWS account | Daily GPU hours; approval wait | ✅ |
| [Kaggle Notebooks](https://www.kaggle.com/code) | 🔁 Renews | P100 / 2×T4 GPUs and TPUs | Weekly GPU quota; phone verification | ✅ |
| [Lightning AI Studios](https://lightning.ai) | 🔁 Renews | Cloud IDE/notebooks with monthly GPU credits | Monthly credits; verification | ✅ |
| [Modal](https://modal.com) | 🔁 Renews | Serverless GPUs from Python | Monthly credit; concurrency caps | ❔ |
| [Hugging Face ZeroGPU](https://huggingface.co/docs/hub/spaces-zerogpu) | 🔁 Renews | Shared H200-class GPUs for Spaces | Daily quota; hosting needs PRO | ✅ |

## 💻 Run it locally

| Tool | What it does | OpenAI base URL |
|---|---|---|
| [Ollama](https://ollama.com) | One-command local LLMs | `http://localhost:11434/v1` |
| [LM Studio](https://lmstudio.ai) | Desktop app to download, chat with and serve models (GGUF, MLX) | `http://localhost:1234/v1` |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | The engine behind most local tools; CPU, Metal, CUDA, Vulkan | `http://localhost:8080/v1` |
| [vLLM](https://github.com/vllm-project/vllm) | High-throughput GPU serving | `http://localhost:8000/v1` |
| [Open WebUI](https://openwebui.com) | Self-hosted chat UI with RAG and tools | — |
| [Jan](https://jan.ai) | Offline ChatGPT-style desktop app | — |
| [MLX LM](https://github.com/ml-explore/mlx-lm) | Run and fine-tune LLMs on Apple silicon | — |
| [LocalAI](https://localai.io) | Drop-in OpenAI API for text, images, audio, embeddings | — |
| [whisper.cpp](https://github.com/ggml-org/whisper.cpp) | Fast local speech-to-text | — |
| [ComfyUI](https://github.com/comfyanonymous/ComfyUI) | Node-based local image/video generation | — |

## ⚠️ Fine print

- **Free tiers often trade privacy for price.** Several providers may log or train on free-tier prompts. Don't send secrets or customer data.
- **Prototyping ≠ production.** Many free keys forbid commercial use. Read the terms before shipping.
- **Limits move.** Numbers are deliberately kept general here; the provider's page is the source of truth.

## 🤝 Contributing

PRs welcome! Edit [`data.json`](data.json) (it powers the website) and the matching table in this README. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[CC0 1.0](LICENSE): public domain. Use it however you like.
