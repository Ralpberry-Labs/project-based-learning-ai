# Project-Based Learning: AI Edition - Build AI Apps, Chatbots, RAG and Agents by Language and Difficulty

A curated list of project-based tutorials for building AI applications: chatbots, retrieval-augmented generation (RAG) apps, AI agents, image classifiers, speech apps, on-device AI and fine-tuned models. Tutorials are grouped by programming language (Python, JavaScript and TypeScript, Go, Rust, Java and Kotlin, C# and .NET, Swift, C and C++, R) and by difficulty, so you can learn AI engineering by building real projects in the language you already know.

> Last reviewed: December 2026. All links were opened during review. AI libraries change quickly; if a tutorial uses an older API version, check the library's changelog or pin the version the tutorial used.

---

## Table of Contents

- [How to Use This List](#how-to-use-this-list)
- [Difficulty Levels](#difficulty-levels)
- [Best First Project in Each Language](#best-first-project-in-each-language)
- [Python](#python)
- [JavaScript and TypeScript](#javascript-and-typescript)
- [Go](#go)
- [Rust](#rust)
- [Java and Kotlin](#java-and-kotlin)
- [C# and .NET](#c-and-net)
- [Swift and Apple Platforms](#swift-and-apple-platforms)
- [C and C++](#c-and-c)
- [R](#r)
- [Any Language: Official API Cookbooks and Quickstarts](#any-language-official-api-cookbooks-and-quickstarts)
- [Free Courses Built Around Projects](#free-courses-built-around-projects)
- [Framework Comparison: Which Library Should You Build With?](#framework-comparison-which-library-should-you-build-with)
- [The Project Ladder: 20 AI Projects from Beginner to Advanced](#the-project-ladder-20-ai-projects-from-beginner-to-advanced)
- [How to Turn a Tutorial into a Portfolio Project](#how-to-turn-a-tutorial-into-a-portfolio-project)
- [FAQ](#faq)
- [Where to Go Next](#where-to-go-next)
- [Contributing](#contributing)
- [License](#license)
- [Credits](#credits)

---

## How to Use This List

1. Pick your language section.
2. Start at the **Beginner** level even if you are an experienced developer; AI apps fail in new ways (non-deterministic output, prompt injection, cost), and the simple projects teach them fastest.
3. After each tutorial, **change something meaningful**: new data, a new feature, a different model, an evaluation. The [Project Ladder](#the-project-ladder-20-ai-projects-from-beginner-to-advanced) gives specific twists.
4. Keep API keys out of your code. Use environment variables and a `.env` file that is listed in `.gitignore`.

Entry format: `[Tutorial](link) - Level. What you build.`

Many tutorials use a hosted model API, which may require an account and may cost a small amount per request. Where possible, this list also includes tutorials that run local open-weight models for free (via Ollama, llama.cpp, MLX, Transformers.js or WebLLM).

---

## Difficulty Levels

| Level | You should already know | Typical project size |
| --- | --- | --- |
| Beginner | Basic programming in the language; how to install packages | An afternoon to a weekend; one file to a small app |
| Intermediate | Building small web apps or CLIs; JSON and HTTP APIs | One to two weeks; several components (UI, API, storage) |
| Advanced | Comfortable with ML basics or production engineering | Several weeks; training, evaluation, deployment, or performance work |

---

## Best First Project in Each Language

| Language | Best first project | Why |
| --- | --- | --- |
| Python | [Streamlit: Build a basic LLM chat app](https://docs.streamlit.io/develop/tutorials/chat-and-llm-apps/build-conversational-apps) | A working chat UI in under 50 lines, then you can swap in any model |
| JavaScript / TypeScript | [Transformers.js: Building a React application](https://huggingface.co/docs/transformers.js/tutorials/react) | Runs a model entirely in the browser; no API key, no server |
| Go | [Genkit for Go: Get started](https://genkit.dev/docs/go/get-started/) | Idiomatic Go, typed flows, and a local developer UI for testing prompts |
| Rust | [The Burn Book: Basic workflow, from training to inference](https://burn.dev/books/burn/basic-workflow/) | Trains a real model end to end in pure Rust |
| Java | [Spring AI: Getting started](https://docs.spring.io/spring-ai/reference/getting-started.html) | Familiar Spring Boot patterns for chat, RAG and tools |
| C# / .NET | [Build an AI chat app with .NET](https://learn.microsoft.com/en-us/dotnet/ai/quickstarts/build-chat-app) | Official quickstart using the standard .NET AI abstractions |
| Swift | [Meet the Foundation Models framework (WWDC25)](https://developer.apple.com/videos/play/wwdc2025/286/) | On-device language model on Apple platforms with no server costs |
| C / C++ | [llama.cpp examples](https://github.com/ggml-org/llama.cpp/tree/master/examples) | Learn how local LLM inference really works |
| R | [ellmer](https://ellmer.tidyverse.org/) | Chat with LLMs, structured data extraction and tool calling from R |

---

## Python

Python has the largest AI ecosystem, so this section is the biggest.

### Beginner

- [Streamlit: Build a basic LLM chat app](https://docs.streamlit.io/develop/tutorials/chat-and-llm-apps/build-conversational-apps) - Beginner. A chat interface with message history and streaming responses.
- [Gradio: Creating a Chatbot Fast](https://gradio.app/guides/creating-a-chatbot-fast) - Beginner. A shareable chatbot web UI around any Python function or model.
- [Ollama Python library](https://github.com/ollama/ollama-python) - Beginner. Chat with a local open-weight model from Python; the README examples are a complete first project.
- [Training a classifier (PyTorch)](https://docs.pytorch.org/tutorials/beginner/blitz/cifar10_tutorial.html) - Beginner. An image classifier on CIFAR-10, the classic first deep learning project.
- [Image classification from scratch (Keras)](https://keras.io/examples/vision/image_classification_from_scratch/) - Beginner. A cats-versus-dogs classifier with data augmentation.
- [Text classification from scratch (Keras)](https://keras.io/examples/nlp/text_classification_from_scratch/) - Beginner. A movie review sentiment classifier.
- [Classification of text documents using sparse features (scikit-learn)](https://scikit-learn.org/stable/auto_examples/text/plot_document_classification_20newsgroups.html) - Beginner. Compare several classic classifiers on a news dataset; a strong, cheap baseline for any text task.
- [Titanic: Machine Learning from Disaster (Kaggle)](https://www.kaggle.com/competitions/titanic) - Beginner. The classic first tabular ML project, with many public notebooks to learn from.
- [Ultralytics YOLO: Model training](https://docs.ultralytics.com/modes/train) - Beginner. Train an object detector on your own labeled images.

### Intermediate

- [LlamaIndex Starter Tutorial](https://developers.llamaindex.ai/python/framework/getting_started/starter_example/) - Intermediate. A RAG app over your own documents, then an agent that uses it as a tool.
- [Question answering using embeddings-based search (OpenAI Cookbook)](https://developers.openai.com/cookbook/examples/question_answering_using_embeddings) - Intermediate. Embed a document collection, search it, and answer questions with retrieved context.
- [Semantic search with FAISS (Hugging Face LLM Course)](https://huggingface.co/learn/llm-course/chapter5/6) - Intermediate. Semantic search over GitHub issues with open embedding models.
- [Fine-tuning a pretrained model (Hugging Face LLM Course, Chapter 3)](https://huggingface.co/learn/llm-course/chapter3/1) - Intermediate. Fine-tune a transformer for text classification with the Trainer API and a custom training loop.
- [Token classification](https://huggingface.co/learn/llm-course/chapter7/2), [Translation](https://huggingface.co/learn/llm-course/chapter7/4), [Summarization](https://huggingface.co/learn/llm-course/chapter7/5) and [Question answering](https://huggingface.co/learn/llm-course/chapter7/7) (Hugging Face LLM Course, Chapter 7) - Intermediate. Four complete fine-tuning projects for classic NLP tasks.
- [Image Similarity with Hugging Face Datasets and Transformers](https://huggingface.co/blog/image-similarity) - Intermediate. A "find similar images" search engine using image embeddings.
- [Transfer learning for computer vision (PyTorch)](https://docs.pytorch.org/tutorials/beginner/transfer_learning_tutorial.html) - Intermediate. Fine-tune a pretrained CNN on a small custom dataset.
- [TorchVision object detection fine-tuning (PyTorch)](https://docs.pytorch.org/tutorials/intermediate/torchvision_tutorial.html) - Intermediate. Fine-tune Mask R-CNN for pedestrian detection and segmentation.
- [OCR model for reading captchas (Keras)](https://keras.io/examples/vision/captcha_ocr/) - Intermediate. A CNN and RNN model trained with CTC loss to read text in images.
- [Timeseries forecasting for weather prediction (Keras)](https://keras.io/examples/timeseries/timeseries_weather_forecasting/) - Intermediate. An LSTM that forecasts temperature from weather station data.
- [OpenAI Agents SDK quickstart](https://openai.github.io/openai-agents-python/quickstart/) - Intermediate. A multi-agent setup with handoffs and guardrails.
- [Pydantic AI examples](https://pydantic.dev/docs/ai/examples/setup/) - Intermediate. Type-safe agents: a bank support agent, a weather agent, SQL generation and a RAG example.
- [smolagents](https://github.com/huggingface/smolagents) - Intermediate. Agents that write and run Python code as their actions; small enough to read.
- [Hugging Face Cookbook](https://huggingface.co/learn/cookbook/index) - Intermediate. Dozens of notebooks; good project starters include [multimodal RAG with document retrieval and vision-language models](https://huggingface.co/learn/cookbook/multimodal_rag_using_document_retrieval_and_vlms) and [structured generation](https://huggingface.co/learn/cookbook/structured_generation).
- [DSPy tutorials](https://dspy.ai/tutorials/) - Intermediate. Build RAG, classification and agent programs whose prompts are optimized automatically against a metric.
- [Claude Quickstarts](https://github.com/anthropics/claude-quickstarts) - Intermediate. Complete starter apps, such as a customer support agent and a data analyst app, that you can extend.
- [Modal examples](https://modal.com/docs/examples) - Intermediate. Deploy Python AI apps (LLM inference, Whisper transcription, image generation) to cloud GPUs.

### Advanced

- [Training a causal language model from scratch (Hugging Face LLM Course)](https://huggingface.co/learn/llm-course/chapter7/6) - Advanced. Train a small code-completion model on Python code.
- [Fine-tuning a code LLM on a single GPU (Hugging Face Cookbook)](https://huggingface.co/learn/cookbook/fine_tuning_code_llm_on_single_gpu) - Advanced. Parameter-efficient fine-tuning of a code model on a specific codebase.
- [Unsloth documentation](https://unsloth.ai/docs) - Advanced. Memory-efficient fine-tuning notebooks for many open-weight models, including reinforcement learning recipes.
- [Hugging Face Audio Course, Unit 7: Putting it all together](https://huggingface.co/learn/audio-course/chapter7/introduction) - Advanced. Speech-to-speech translation, a voice assistant and meeting transcription projects.
- [vLLM quickstart](https://docs.vllm.ai/en/latest/getting_started/quickstart.html) - Advanced. Serve an open-weight model with an OpenAI-compatible API and benchmark throughput.
- [Pipecat quickstart](https://docs.pipecat.ai/pipecat/get-started/quickstart) - Advanced. A real-time voice AI agent with speech-to-text, an LLM and text-to-speech in a pipeline.
- [browser-use](https://github.com/browser-use/browser-use) - Advanced. Agents that operate a web browser; build a task-specific browsing agent on top.
- [RAG Techniques](https://github.com/NirDiamant/RAG_Techniques) - Advanced. A large collection of notebooks implementing advanced retrieval techniques (reranking, query transformations, hierarchical indices) to compare against your own system.
- [Hugging Face Community Computer Vision Course](https://huggingface.co/learn/computer-vision-course/unit0/welcome/welcome) - Intermediate to Advanced. Vision transformers, generative vision models, 3D vision and video, with project-style notebooks.

---

## JavaScript and TypeScript

### Beginner

- [Transformers.js: Building a React application](https://huggingface.co/docs/transformers.js/tutorials/react) - Beginner. A translation app that runs a model in the browser with a Web Worker.
- [Transformers.js: Building a Next.js application](https://huggingface.co/docs/transformers.js/tutorials/next) - Beginner. The same idea with client-side and server-side inference.
- [Transformers.js: Building a browser extension](https://huggingface.co/docs/transformers.js/tutorials/browser-extension) - Beginner. A Chrome extension that classifies text on any page, fully on-device.
- [Handwritten digit recognition with CNNs (TensorFlow.js)](https://www.tensorflow.org/js/tutorials/training/handwritten_digit_cnn) - Beginner. Train a CNN in the browser and watch it learn.
- [ml5.js learning resources](https://ml5js.org/learn/) - Beginner. Friendly creative-coding projects: body pose, hand tracking and image classification with p5.js.
- [Teachable Machine](https://teachablemachine.withgoogle.com/) - Beginner. Train an image, sound or pose model in the browser without code, then export it to TensorFlow.js and build an app around it.
- [Ollama JavaScript library](https://github.com/ollama/ollama-js) - Beginner. Chat with a local model from Node.js.

### Intermediate

- [AI SDK introduction](https://ai-sdk.dev/docs/introduction) and the [RAG agent guide](https://ai-sdk.dev/cookbook/guides/rag-chatbot) - Intermediate. A Next.js chatbot with tool calling that stores and retrieves knowledge with embeddings in Postgres.
- [Build a Retrieval Augmented Generation (RAG) AI (Cloudflare Workers AI)](https://developers.cloudflare.com/workers-ai/guides/tutorials/build-a-retrieval-augmented-generation-ai/) - Intermediate. A notes app with RAG using Workers AI, a vector index and a database at the edge.
- [Built-in AI in Chrome](https://developer.chrome.com/docs/ai/built-in) - Intermediate. Use on-device model APIs (such as summarization, translation and prompting) available in Chrome to build private, offline-friendly features.
- [WebLLM](https://github.com/mlc-ai/web-llm) - Intermediate. Run open-weight LLMs in the browser with WebGPU behind an OpenAI-style API; build a fully local chat app.
- [ONNX Runtime Web tutorials](https://onnxruntime.ai/docs/tutorials/web/) - Intermediate. Run exported models (image classification, and more) in the browser.
- [OpenAI Agents SDK for TypeScript](https://openai.github.io/openai-agents-js/) - Intermediate. Agents with tools, handoffs and voice in TypeScript.
- [Mastra documentation](https://mastra.ai/docs) - Intermediate. A TypeScript framework for agents, workflows, RAG and evals.
- [Genkit: Get started (JavaScript)](https://genkit.dev/docs/js/get-started/) - Intermediate. Typed AI flows with a local developer UI for tracing and testing prompts.

### Advanced

- [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) - Advanced. Build an MCP server exposing your app's data and actions to AI assistants.
- [Claude Agent SDK for TypeScript](https://github.com/anthropics/claude-agent-sdk-typescript) - Advanced. Build an autonomous agent with file, shell and web tools, permissions and sub-agents. See the [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview).
- [Vercel AI chatbot template](https://github.com/vercel/ai-chatbot) - Advanced. A full-featured, open-source chat app (auth, persistence, artifacts) to study and extend.

---

## Go

- [Genkit for Go: Get started](https://genkit.dev/docs/go/get-started/) - Beginner. Define a typed AI flow, call a model and test it in the developer UI.
- [How to Build an Agent (Amp)](https://ampcode.com/how-to-build-an-agent) - Beginner to Intermediate. A code-editing agent in Go: a model, a loop and three tools.
- [LangChainGo](https://github.com/tmc/langchaingo) - Intermediate. LLM chains, embeddings and vector stores in Go; its examples folder is a project starter kit.
- [Google Gen AI SDK for Go](https://github.com/googleapis/go-genai), [Anthropic Go SDK](https://github.com/anthropics/anthropic-sdk-go) and [OpenAI Go SDK](https://github.com/openai/openai-go) - Intermediate. Official SDKs; build a CLI that summarizes logs, or a Slack bot.
- [MCP Go SDK](https://github.com/modelcontextprotocol/go-sdk) - Advanced. Build an MCP server in Go, for example one that exposes your company's internal service status.
- [Ollama](https://github.com/ollama/ollama) - Advanced. Ollama itself is written in Go; reading how it manages models and serves an API is a great advanced study project.

---

## Rust

- [The Burn Book: Basic workflow, from training to inference](https://burn.dev/books/burn/basic-workflow/) - Beginner. Build, train and run an MNIST model with the Burn deep learning framework.
- [Candle documentation](https://huggingface.github.io/candle/) - Intermediate. A minimalist ML framework from Hugging Face; run open-weight models (LLMs, Whisper, Stable Diffusion) from its examples.
- [Rig](https://github.com/0xPlaygrounds/rig) - Intermediate. Build LLM apps and agents in Rust with a unified API across providers and vector stores.
- [mistral.rs](https://github.com/EricLBuehler/mistral.rs) - Advanced. A fast LLM inference engine in Rust; study it, then add a feature or a model.
- [MCP Rust SDK](https://github.com/modelcontextprotocol/rust-sdk) - Advanced. Build a fast, single-binary MCP server.

---

## Java and Kotlin

- [Spring AI: Getting started](https://docs.spring.io/spring-ai/reference/getting-started.html) - Beginner. A Spring Boot app that calls a chat model; then add structured output, RAG and tool calling from the [reference docs](https://docs.spring.io/spring-ai/reference/).
- [LangChain4j: Get started](https://docs.langchain4j.dev/get-started/) - Beginner. LLM calls from plain Java, then AI services with memory.
- [LangChain4j: RAG tutorial](https://docs.langchain4j.dev/tutorials/rag/) - Intermediate. Easy, naive and advanced RAG in Java.
- [Deep Java Library (DJL)](https://djl.ai/) - Intermediate. Train and run deep learning models in Java; try image classification and object detection examples.
- [Koog](https://docs.koog.ai/) - Intermediate. JetBrains' Kotlin framework for building AI agents with tools and strategies.
- [MCP Java SDK](https://github.com/modelcontextprotocol/java-sdk) and [MCP Kotlin SDK](https://github.com/modelcontextprotocol/kotlin-sdk) - Advanced. Build MCP servers for JVM services.
- [ML Kit GenAI APIs (Android)](https://developers.google.com/ml-kit/genai) - Intermediate. On-device summarization, proofreading and rewriting in Android apps on supported devices.

---

## C# and .NET

- [Build an AI chat app with .NET](https://learn.microsoft.com/en-us/dotnet/ai/quickstarts/build-chat-app) - Beginner. A console chat app using the `Microsoft.Extensions.AI` abstractions.
- [Build a minimal .NET AI RAG app](https://learn.microsoft.com/en-us/dotnet/ai/vector-stores/how-to/build-vector-search-app) - Intermediate. Vector search over your own data, then answers grounded in it.
- [.NET AI documentation hub](https://learn.microsoft.com/en-us/dotnet/ai/) - Intermediate. Quickstarts for tool calling, image generation, evaluation and more.
- [ML.NET tutorial: Analyze sentiment](https://learn.microsoft.com/en-us/dotnet/machine-learning/tutorials/sentiment-analysis) - Beginner. A classic binary classifier trained in C#; see all [ML.NET tutorials](https://learn.microsoft.com/en-us/dotnet/machine-learning/tutorials/).
- [Semantic Kernel quick start](https://learn.microsoft.com/en-us/semantic-kernel/get-started/quick-start-guide) - Intermediate. An agent with plugins (tools) in C#, Python or Java.
- [MCP C# SDK](https://github.com/modelcontextprotocol/csharp-sdk) - Advanced. Expose .NET services to AI assistants via MCP.

---

## Swift and Apple Platforms

- [Meet the Foundation Models framework (WWDC25)](https://developer.apple.com/videos/play/wwdc2025/286/) and the [Foundation Models documentation](https://developer.apple.com/documentation/foundationmodels) - Beginner. Use Apple's on-device language model with guided generation and tool calling in a Swift app (requires a supported device and OS version).
- [Creating an Image Classifier Model (Create ML)](https://developer.apple.com/documentation/createml/creating-an-image-classifier-model) - Beginner. Train an image classifier with no ML code, then use it in an app.
- [Core ML](https://developer.apple.com/documentation/coreml) - Intermediate. Integrate trained models into iOS and macOS apps.
- [MLX Swift examples](https://github.com/ml-explore/mlx-swift-examples) - Advanced. Run LLMs and other models on Apple silicon from Swift; build a local chat app. Python users can use [mlx-lm](https://github.com/ml-explore/mlx-lm).
- [MCP Swift SDK](https://github.com/modelcontextprotocol/swift-sdk) - Advanced. Build MCP clients and servers in Swift.

---

## C and C++

- [llama.cpp examples](https://github.com/ggml-org/llama.cpp/tree/master/examples) - Intermediate. Small programs that show embedding, batched generation, speculative decoding and more with local models.
- [whisper.cpp real-time stream example](https://github.com/ggml-org/whisper.cpp/tree/master/examples/stream) - Intermediate. Live microphone transcription; extend it into a dictation tool or meeting note-taker.
- [ONNX Runtime tutorials](https://onnxruntime.ai/docs/tutorials/) - Intermediate. Run exported models from C++, C# and other languages on many platforms.

---

## R

- [ellmer](https://ellmer.tidyverse.org/) - Beginner. Chat with LLMs, extract structured data and use tools from R.
- [tidymodels: Get started](https://www.tidymodels.org/start/) - Beginner. Five connected articles that build, evaluate and tune a predictive model.

---

## Any Language: Official API Cookbooks and Quickstarts

- [OpenAI Cookbook](https://developers.openai.com/cookbook/examples/question_answering_using_embeddings) - Recipes for embeddings, function calling ([example](https://developers.openai.com/cookbook/examples/how_to_call_functions_with_chat_models)) and structured outputs ([example](https://developers.openai.com/cookbook/examples/structured_outputs_intro)).
- [Claude Cookbooks](https://github.com/anthropics/claude-cookbooks) and [Anthropic courses](https://github.com/anthropics/courses) - Notebooks for tool use, RAG and sub-agents, plus courses on prompt engineering and tool use. Start at [Get started with Claude](https://platform.claude.com/docs/en/get-started).
- [Gemini API cookbook](https://github.com/google-gemini/cookbook) and [Gemini API getting started](https://aistudio.google.com/docs/get-started) - Notebooks for multimodal prompting, function calling and long context.
- [Mistral documentation](https://docs.mistral.ai/) - Guides for chat, embeddings, function calling and fine-tuning.
- [Chroma getting started](https://docs.trychroma.com/docs/overview/getting-started), [Qdrant documentation](https://qdrant.tech/documentation/) and [pgvector-python](https://github.com/pgvector/pgvector-python) - Vector databases for your RAG projects.

---

## Free Courses Built Around Projects

| Course | Languages | What you build | Level |
| --- | --- | --- | --- |
| [Generative AI for Beginners (Microsoft)](https://github.com/microsoft/generative-ai-for-beginners) | Python, TypeScript | Chat, search, image generation and RAG apps across 21 lessons | Beginner |
| [AI Agents for Beginners (Microsoft)](https://github.com/microsoft/ai-agents-for-beginners) | Python | Agents with tools, planning, multi-agent patterns | Beginner |
| [MCP for Beginners (Microsoft)](https://github.com/microsoft/mcp-for-beginners) | Several | MCP servers and clients in multiple languages | Beginner to Intermediate |
| [ML for Beginners (Microsoft)](https://github.com/microsoft/ML-For-Beginners) | Python, R | Classic ML projects with scikit-learn | Beginner |
| [AI for Beginners (Microsoft)](https://github.com/microsoft/AI-For-Beginners) | Python | Neural networks, vision and NLP labs | Beginner |
| [Practical Deep Learning for Coders (fast.ai)](https://course.fast.ai/) | Python | Image, text and tabular models deployed as apps | Beginner to Intermediate |
| [Kaggle Learn](https://www.kaggle.com/learn) | Python, SQL | Short courses with hands-on exercises in notebooks | Beginner |
| [Hugging Face LLM Course](https://huggingface.co/learn/llm-course/chapter3/1) | Python | Fine-tuning and NLP task projects | Intermediate |
| [Hugging Face Agents Course](https://huggingface.co/learn/agents-course/unit0/introduction) | Python | Agents graded against a benchmark | Intermediate |

---

## Framework Comparison: Which Library Should You Build With?

You do not need a framework to build AI apps; plain HTTP calls to a model API plus your own code is a perfectly good choice and often the easiest to debug. Frameworks help when you want ready-made integrations or patterns.

| Framework | Languages | Strengths | Good first project |
| --- | --- | --- | --- |
| [LlamaIndex](https://developers.llamaindex.ai/python/framework/) | Python, TypeScript | Data loading, indexing and retrieval for RAG | Chat with a folder of PDFs |
| [LangChain](https://github.com/langchain-ai/langchain) and [LangGraph](https://github.com/langchain-ai/langgraph) | Python, JavaScript | Many integrations; LangGraph for stateful, controllable agent workflows | A support agent with a human approval step |
| [AI SDK](https://github.com/vercel/ai) | TypeScript | Streaming UI hooks, tool calling, provider-agnostic API | A Next.js chatbot |
| [Pydantic AI](https://github.com/pydantic/pydantic-ai) | Python | Type-safe agents and structured output validation | An agent that returns validated JSON |
| [smolagents](https://github.com/huggingface/smolagents) | Python | Tiny, readable, code-writing agents | A data analysis agent |
| [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | Python, TypeScript | Handoffs, guardrails, tracing | A triage agent with specialists |
| [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk-python) | Python, TypeScript | File, shell and web tools, permissions, sub-agents | A repository maintenance agent |
| [Google ADK](https://google.github.io/adk-docs/) | Python and others | Multi-agent systems, evaluation, deployment | A multi-step research agent |
| [DSPy](https://dspy.ai/tutorials/) | Python | Optimizing prompts and pipelines against metrics | A classifier whose prompt is tuned automatically |
| [Spring AI](https://docs.spring.io/spring-ai/reference/) | Java | Spring Boot integration, RAG, tools | An internal docs assistant |
| [LangChain4j](https://docs.langchain4j.dev/) | Java | AI services, memory, RAG | A chatbot for a Java web app |
| [Semantic Kernel](https://learn.microsoft.com/en-us/semantic-kernel/get-started/quick-start-guide) | C#, Python, Java | Plugins, enterprise integration | A plugin-based assistant |
| [Genkit](https://genkit.dev/docs/go/get-started/) | TypeScript, Go, Python | Typed flows, developer UI, observability | A typed summarization flow |
| [Rig](https://github.com/0xPlaygrounds/rig) | Rust | Unified provider API, vector stores | A Rust CLI assistant |

**Rule of thumb:** for your first two projects, use the model provider's SDK directly. Add a framework when you can name the specific problem it solves for you.

---

## The Project Ladder: 20 AI Projects from Beginner to Advanced

Use these as twists on the tutorials above, or as standalone projects. Each one lists what "done" means.

### Beginner

1. **Personal prompt library CLI.** Save, tag and run prompt templates with variables against a model. *Done:* templates are stored as files, outputs are logged with the model name and timestamp.
2. **Meeting notes summarizer.** Paste a transcript, get decisions, action items and owners as JSON. *Done:* output validates against a schema; invalid output is retried once.
3. **Image sorter.** Classify a folder of photos (receipts, screenshots, documents, people) with a pretrained image model. *Done:* a dry-run mode and an accuracy check on 50 hand-labeled images.
4. **Local chatbot.** A chat UI over a local model via Ollama or WebLLM. *Done:* streaming responses, conversation history, a "clear chat" button, no data leaves the machine.
5. **Sentiment dashboard.** Classify reviews or comments from a CSV and chart sentiment over time. *Done:* compare an LLM against a classic scikit-learn baseline on 200 labeled rows.

### Intermediate

6. **Chat with your docs (RAG).** Index a folder of Markdown or PDF files and answer questions with citations. *Done:* a 30-question eval set with retrieval recall and answer accuracy reported.
7. **Structured extraction pipeline.** Turn invoices, resumes or job ads into database rows. *Done:* field-level accuracy measured on 50 documents; low-confidence rows are flagged for review.
8. **Natural language to SQL.** Ask questions about a SQLite database in plain English. *Done:* read-only database user, query validation, and 25 test questions with expected results.
9. **Voice note taker.** Record audio, transcribe it with a speech model, summarize and tag it. *Done:* works offline with a local model; word error rate measured on 5 recordings.
10. **Browser extension assistant.** Summarize or translate the current page in the browser. *Done:* runs on-device or behind your own server; never sends page content without the user clicking.
11. **Semantic photo search.** Search your photos by description using image-text embeddings. *Done:* incremental indexing of new photos, and a top-5 accuracy check on 20 queries.
12. **Customer support triage.** Route incoming emails to categories and draft replies. *Done:* a human must approve every reply; routing accuracy measured on past data.

### Advanced

13. **Coding agent for one repository.** An agent that fixes failing tests in a small project. *Done:* runs in a sandbox, a benchmark of 15 tasks, and a success rate reported.
14. **MCP server for a real system.** Expose a calendar, ticket system or database to AI assistants. *Done:* input validation, read-only by default, authentication for remote use, tested with MCP Inspector.
15. **Fine-tuned small model.** Fine-tune a small open model to replace a large model on one narrow task. *Done:* quality within a target margin of the large model at a fraction of the latency, both measured.
16. **Real-time voice agent.** Speech-to-text, LLM and text-to-speech with interruptions. *Done:* end-to-end response latency measured and reported; handles a user interrupting mid-sentence.
17. **Multimodal document QA.** Answer questions about scanned documents with charts and tables using a vision-language model. *Done:* eval set with questions that need the visual layout.
18. **Self-hosted inference service.** Serve an open model with vLLM or llama.cpp, add rate limits and metrics. *Done:* load test with tokens per second and p95 latency at three concurrency levels.
19. **Evaluation platform.** A small web app that runs eval suites against prompts and models and shows regressions. *Done:* diff view between runs and a CI job that fails on regressions.
20. **On-device AI app.** A mobile or desktop app that runs a model locally (Foundation Models, MLX, Core ML, ML Kit, Transformers.js). *Done:* works in airplane mode; battery and latency measured.

---

## How to Turn a Tutorial into a Portfolio Project

1. **Pick a real user.** Yourself, a friend, a club or a former employer. Real users produce real requirements.
2. **Add evaluation.** A test set of inputs and expected behavior is what separates a demo from a product. Report numbers in the README.
3. **Handle failure.** Timeouts, rate limits, bad model output, empty retrieval results. Show what the user sees in each case.
4. **Control cost.** Log token usage per request and set a budget or cache.
5. **Think about safety.** Treat model output and retrieved documents as untrusted input; never let them trigger destructive actions without confirmation.
6. **Write the README like a case study:** problem, approach, architecture diagram, results, limitations, next steps.
7. **Deploy it.** A live link or a short demo video doubles the value of a project.

---

## FAQ

**What is the best programming language for AI projects?**
Python has the most libraries and tutorials, especially for training and fine-tuning models. For AI-powered applications (calling models, RAG, agents), TypeScript, Go, Java, C# and others are fully capable; pick the language your app would be written in anyway.

**Can I build AI apps for free?**
Yes. Run open-weight models locally with Ollama, llama.cpp, MLX, Transformers.js or WebLLM, and use free tiers or free notebook GPUs for training small models. Hosted APIs usually charge per token, often with a free tier or trial credits; check current pricing before you start.

**Do I need to know machine learning to build AI apps?**
Not for Beginner and most Intermediate projects that use pretrained models. You will need ML basics for fine-tuning, training and serious evaluation, which is why the ladder introduces them gradually.

**What is RAG and why is it in so many projects?**
Retrieval-augmented generation finds relevant documents for a question and passes them to the model, so it can answer from your data with citations. It is the most common pattern in business AI apps.

**What is an AI agent?**
A program where a model decides which tools to call (search, code execution, APIs) in a loop until a task is done. Start with a single tool and a step limit; add complexity only when you can measure that it helps.

**Should I use LangChain?**
Use it, or any framework, when its integrations save you real work. Many developers start with the provider SDK directly to understand the basics. See the [framework comparison](#framework-comparison-which-library-should-you-build-with).

**How do I keep my API keys safe?**
Environment variables, a `.gitignore`d `.env` file, and a server-side proxy for browser apps. Never ship a secret key in client-side JavaScript or a mobile app.

---

## Where to Go Next

- **Learn the internals:** build an LLM, a tokenizer or a vector database from scratch to understand what the APIs hide.
- **Study production systems:** read open-source AI apps (chat UIs, coding agents, inference servers) and contribute fixes.
- **Specialize:** voice agents, document AI, on-device AI and evaluation tooling are all in demand.
- **Share your work:** publish one project per month with a write-up, and link it in a pull request to this list's "Built with this list" discussion.

---

## Contributing

Pull requests are welcome. Please keep entries accurate:

- Tutorials must build a complete project, not only show an API call.
- Include the language section, a difficulty level and one sentence describing what you build.
- Only free tutorials. Note when a tutorial needs a paid API (a free alternative is welcome).
- Check that the code works with current library versions, or say which version it needs.

## License

This list is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). Linked tutorials belong to their authors and keep their own licenses.

If this helped you, a star helps others find it.

## More free resources
Part of the [Ralpberry Labs](https://github.com/Ralpberry-Labs) open-source collection. See also [Top 100 Open Source](https://github.com/Ralpberry-Labs/top-100-oss).
