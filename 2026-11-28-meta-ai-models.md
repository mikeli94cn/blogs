# **Meta AI: Leading AI models and model families**

Meta Platforms (formerly Facebook) is one of the world's major artificial intelligence companies, competing with OpenAI, Google DeepMind, Anthropic, DeepSeek and Mistral AI.

Meta's AI strategy is particularly notable for its emphasis on **open-weight foundation models**, AI research, multimodal intelligence and integration with its social media platforms.

Its major AI research and development areas include:

- **Llama** — large language models (LLMs).
- **SAM (Segment Anything Model)** — computer vision and image segmentation.
- **Movie Gen** — video and audio generation.
- **Seamless** — multilingual speech and translation.
- **DINO** — self-supervised visual foundation models.
- **AudioCraft** — music and audio generation.
- **JEPA** — world models and predictive learning.

Unlike companies that primarily provide proprietary AI through cloud APIs, Meta has released many models that developers can download, customize and deploy on their own infrastructure.

However, a major change happened in 2026: **Meta introduced the Muse model family**, which is now its leading generation of AI models, alongside the established Llama ecosystem.

The following overview is based on Meta's official model catalog and research announcements as of November 29, 2026.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://ai.meta.com\&sz=32)

Meta+1



## **1. Overview of Meta's leading AI models**

| Model family | Leading models          | Main purpose                          |
| ------------ | ----------------------- | ------------------------------------- |
| Muse Wonder  | Wonder, Wonder Full     | Advanced reasoning, coding, AI agents |
| Muse Spark   | Spark 1.3, Spark Open   | General intelligence, programming     |
| Muse Ember   | Ember 1.0               | Efficient inference                   |
| Muse Glimmer | Glimmer                 | Local AI deployment                   |
| Llama        | Llama 4 Maverick, Scout | Open-weight LLMs                      |
| Muse Image   | Muse Image              | Image generation                      |
| Muse Video   | Muse Video              | Video generation                      |
| Muse Voice   | Voice Transcribe        | Speech recognition                    |
| SAM          | SAM 3.1, SAM 3D         | Computer vision                       |
| DINO         | DINOv3                  | Visual understanding                  |
| JEPA         | V-JEPA                  | World models                          |
| Seamless     | SeamlessM4T             | Multilingual translation              |
| AudioCraft   | MusicGen, AudioGen      | Music and audio generation            |

## **2. Muse — next-generation foundation models**

Muse was introduced in April 2026 by Meta Superintelligence Labs (MSL). It represents Meta's newer direction toward advanced reasoning, autonomous agents and personal superintelligence.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://about.fb.com\&sz=32)

About Facebook



## **Muse Wonder / Wonder Full**

Released October 12, 2026 · Flagship

Meta's most advanced model family, designed for complex software engineering, autonomous agents, tool use and extended task execution.

## **Muse Spark 1.3**

Released September 2, 2026

A general-purpose multimodal model particularly suited to software development, reasoning and agentic workflows.

## **Muse Spark Open**

Released October 15, 2026 · 816B parameters

A large open-weight model designed for self-hosting, customization and agentic software development.

## **Muse Ember 1.0**

Released November 9, 2026

A smaller, economical model for repeated API requests, document processing and delegated agent tasks.

## **Muse Glimmer**

Released August 10, 2026 · Open-weight

Designed for local inference and continuously available personal AI agents.

[image](https://www.google.com/s2/favicons?domain=https://ai.meta.com\&sz=32)

Meta+2

### **Muse model comparison**

| Feature           | Wonder            | Spark 1.3         | Ember           |
| ----------------- | ----------------- | ----------------- | --------------- |
| Positioning       | Flagship          | General-purpose   | Efficient       |
| Complex reasoning | Primary focus     | Supported         | Supported       |
| Coding            | Advanced          | Advanced          | Routine tasks   |
| AI agents         | Complex workflows | General workflows | Delegated tasks |
| Multimodal input  | Yes               | Yes               | Yes             |
| Context window    | 1M tokens         | 1M tokens         | —               |
| Deployment        | Cloud             | Cloud             | Cloud           |

Wonder Full is the higher-capability Wonder variant currently offered through Muse Code.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://dev.meta.ai\&sz=32)

Meta Model API



## **3. Llama — open-weight large language models**

Llama stands for **Large Language Model Meta AI**.

It is historically Meta's most influential AI model family and has played an important role in the development of the open-weight AI ecosystem.

### **3.1 Evolution of Llama**

February 2023

**LLaMA 1**

Initial research foundation models: 7B–65B parameters.

July 2023

**Llama 2**

Broader commercial adoption and conversational models.

August 2023

**Code Llama**

Specialized programming and code generation models.

April 2024

**Llama 3**

Improved language understanding, reasoning and coding.

July 2024

**Llama 3.1**

405B flagship and expanded context length.

September 2024

**Llama 3.2**

Lightweight and vision-language models.

December 2024

**Llama 3.3**

Improved 70B instruction-tuned model.

April 2025

**Llama 4**

Native multimodality and mixture-of-experts architecture.

April 2026 onward

**Muse generation**

New foundation model family focused on agents and advanced intelligence.

### **3.2 Llama 4**

Llama 4 introduced native multimodality and the Mixture of Experts (MoE) architecture.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://dev.meta.ai\&sz=32)

Meta



| Specification     | Llama 4 Scout   | Llama 4 Maverick |
| ----------------- | --------------- | ---------------- |
| Total parameters  | 109B            | 400B             |
| Active parameters | 17B             | 17B              |
| Experts           | 16              | 128              |
| Context window    | 10M tokens      | 1M tokens        |
| Architecture      | MoE             | MoE              |
| Input             | Text and images | Text and images  |
| Weights available | Yes             | Yes              |

Meta also announced Llama 4 Behemoth, a much larger model, but it should be distinguished from generally released downloadable models.

### **3.3 Mixture of Experts architecture**

Unlike traditional dense neural networks, MoE models activate only selected parts of the neural network for each token.

Conceptual MoE architecture: only selected experts process each token. The actual number of experts varies by model.

The advantages include lower computation per token, larger total model capacity and more efficient inference. However, hosting a large MoE model can still require substantial memory.

### **3.4 Llama 3 series**

Despite the introduction of Llama 4 and Muse, Llama 3 remains useful for local deployment and learning.

| Model            | Parameters | Application                      |
| ---------------- | ---------- | -------------------------------- |
| Llama 3.2 1B     | 1B         | Lightweight local inference      |
| Llama 3.2 3B     | 3B         | Edge devices, local assistants   |
| Llama 3.1 8B     | 8B         | Chatbots, RAG, local development |
| Llama 3.2 Vision | 11B / 90B  | Image understanding              |
| Llama 3.3 70B    | 70B        | Enterprise applications          |
| Llama 3.1 405B   | 405B       | Large-scale AI applications      |

## **4. Muse Image, Muse Video and Movie Gen**

Meta also develops generative media foundation models.

**Muse Image**

A newer image generation and editing model with multi-step planning and refinement capabilities. It can generate images based on natural-language instructions.

**Muse Video**

A generative video model introduced in July 2026 alongside Muse Image.

**Movie Gen**

An earlier media foundation model family introduced in 2024, covering text-to-video generation, personalized videos, video editing and synchronized audio generation.

[image](https://www.google.com/s2/favicons?domain=https://ai.meta.com\&sz=32)

Meta+2

## **5. SAM — Segment Anything Model**

SAM is one of Meta's most important contributions to computer vision.

Unlike an LLM, which primarily processes language, SAM is designed to identify and separate objects within visual data.

| Model        | Main capability                       |
| ------------ | ------------------------------------- |
| SAM (2023)   | Image segmentation                    |
| SAM 2 (2024) | Image and video segmentation          |
| SAM 3        | Prompt-based detection and tracking   |
| SAM 3.1      | Advanced image and video segmentation |
| SAM 3D       | 3D object and human reconstruction    |
| SAM Audio    | Audio segmentation                    |

[image](https://www.google.com/s2/favicons?domain=https://ai.meta.com\&sz=32)

Meta+1

Typical applications include autonomous driving, robotics, industrial inspection, medical image analysis, satellite imagery and video editing.

## **6. DINO — visual foundation models**

DINO is a family of self-supervised computer vision models.

Its major generations are DINO, DINOv2 and **DINOv3**, Meta's more advanced visual foundation model.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://ai.meta.com\&sz=32)

AI Meta



Unlike image generation models, DINO learns visual representations that other applications can use to understand images.

Typical applications include object recognition, image similarity search, depth estimation, feature extraction and industrial defect detection.

## **7. JEPA — world models**

JEPA stands for **Joint Embedding Predictive Architecture**.

It is an important AI research direction associated with computer scientist Yann LeCun.

Simplified JEPA learning architecture.

Traditional generative models often predict individual tokens or pixels. JEPA instead learns to predict abstract representations of observations.

Major research models include:

- **I-JEPA:** predictive learning from images.
- **V-JEPA:** predictive learning from videos.
- **V-JEPA 2:** world understanding and action planning, including robotics research.

The long-term objective is to develop AI systems that better understand physical environments, anticipate events and plan actions.

## **8. Speech, audio and translation models**

| Model                 | Application                                   |
| --------------------- | --------------------------------------------- |
| Muse Voice Transcribe | Speech recognition and speaker identification |
| SeamlessM4T           | Multilingual speech and text translation      |
| SeamlessStreaming     | Real-time streaming translation               |
| SeamlessExpressive    | Expressive speech translation                 |
| MusicGen              | Music generation                              |
| AudioGen              | Sound effect generation                       |
| EnCodec               | Neural audio compression                      |
| MMS                   | Multilingual speech recognition and synthesis |

These models are particularly relevant to international communication, voice assistants, video production and accessibility applications.

## **9. Meta AI developer ecosystem**

Meta provides more than foundation models. It also has an extensive AI software ecosystem.

| Technology     | Purpose                                              |
| -------------- | ---------------------------------------------------- |
| Muse Code      | Agentic coding assistant                             |
| Meta Model API | Cloud model inference                                |
| Llama Stack    | AI application infrastructure                        |
| PyTorch        | Deep learning framework originally developed at Meta |
| FAISS          | Vector similarity search                             |
| ExecuTorch     | On-device model execution                            |
| torchtune      | LLM fine-tuning                                      |
| Llama Guard    | AI safety classification                             |
| Prompt Guard   | Prompt security                                      |

### **Muse Code**

Muse Code, introduced in August 2026, is Meta's terminal-based AI coding tool powered by Muse models.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://ai.meta.com\&sz=32)

Meta+1



It occupies a similar product category to:

| Company   | AI coding tool |
| --------- | -------------- |
| Meta      | Muse Code      |
| OpenAI    | Codex          |
| Anthropic | Claude Code    |
| Google    | Gemini CLI     |
| Anysphere | Cursor         |
| GitHub    | GitHub Copilot |

Since you are already using Codex, Claude Code and Cursor for Java backend development, Muse Code is another tool worth evaluating for your Spring Boot projects.

## **10. Running Meta AI models locally**

Meta's open-weight models can be deployed using inference frameworks such as Ollama, llama.cpp, vLLM, SGLang and Hugging Face Transformers.

Here is an example using Ollama on Ubuntu or Debian.

```
ollama run llama3.2:1b
```

For a more capable model:

```
ollama run llama3.2:3b
```

For an 8B model:

```
ollama run llama3.1:8b
```

### **Approximate model memory requirements**

The following estimates assume 4-bit quantization and show model weight memory, excluding runtime overhead and context caches.

Llama 3.2 1B

0.5 GB

Llama 3.2 3B

1.5 GB

Llama 3.1 8B

4 GB

Llama 3.3 70B

35 GB

Llama 4 Scout

54.5 GB

Llama 4 Maverick

200 GB

Muse Spark Open

408 GB

Theoretical weight-only estimates. Actual RAM/VRAM requirements are higher.

Considering your existing computers:

| Computer                                    | Suggested model                        |
| ------------------------------------------- | -------------------------------------- |
| Lenovo server, Core 2 Duo E8400, GTX 750 Ti | Llama 3.2 1B, experimental use         |
| Dell E6440, i5-4200M, 8 GB RAM              | Llama 3.2 1B or 3B                     |
| ThinkPad T470, i7-7500U, 16 GB RAM          | Llama 3.2 3B or quantized Llama 3.1 8B |

Your older Debian server may encounter CPU instruction-set and GPU compatibility problems with modern inference binaries. These are hardware-based suggestions, not verified performance tests. Your ThinkPad is the better starting point for local LLM experiments.

## **11. Meta AI's advantages and disadvantages**

| Advantages                          | Disadvantages                               |
| ----------------------------------- | ------------------------------------------- |
| Extensive open-weight ecosystem     | Not every model has downloadable weights    |
| Supports private deployment         | Large models require expensive hardware     |
| Strong computer vision research     | Custom model licensing restrictions         |
| Extensive developer community       | Self-hosting requires technical expertise   |
| Broad AI research portfolio         | Multiple model families increase complexity |
| Integration with social platforms   | Potential privacy concerns                  |
| Increasingly powerful coding models | Newer tool ecosystem is still developing    |

Note that **open-weight and open-source are not necessarily the same thing**. Llama models use Meta's own community licenses, which include conditions and restrictions.

## **12. Official resources**

| Resource                | Website                                                                                   |
| ----------------------- | ----------------------------------------------------------------------------------------- |
| Meta AI assistant       | [meta.ai](https://www.meta.ai/?utm_source=chatgpt.com)                                    |
| Meta AI research        | [research.meta.ai](https://research.meta.ai/?utm_source=chatgpt.com)                      |
| Meta developer platform | [dev.meta.ai](https://dev.meta.ai/?utm_source=chatgpt.com)                                |
| Model API documentation | [Model documentation](https://dev.meta.ai/docs/models?utm_source=chatgpt.com)             |
| Llama documentation     | [Llama](https://dev.meta.ai/llama?utm_source=chatgpt.com)                                 |
| Meta GitHub             | [github.com/facebookresearch](https://github.com/facebookresearch?utm_source=chatgpt.com) |
| Hugging Face models     | [huggingface.co/meta-llama](https://huggingface.co/meta-llama?utm_source=chatgpt.com)     |

## **13. Summary**

Meta's AI development can broadly be divided into three generations.

2013–2022

**Fundamental AI research**

FAIR · PyTorch · Computer vision

2023–2025

**Llama generation**

Open-weight LLMs · Multimodality · MoE

2026 onward

**Muse generation**

Advanced reasoning · AI agents · Software engineering · Personal superintelligence

If you want to study Meta's AI ecosystem from a software developer's perspective, I recommend focusing on **Llama 3/4, Muse Wonder, Muse Spark Open, Muse Code, PyTorch, FAISS and SAM**.

Together, these technologies cover local LLM deployment, enterprise AI integration, AI-assisted software engineering, retrieval-augmented generation (RAG), computer vision and autonomous AI agents.
