# Awesome-AI-LLM-Framework-Integrations

# Awesome AI & LLM Framework Integrations [![Awesome](https://awesome.re)](https://awesome.re)



Top AI LLM Framework Integrations (Opensource) 🌟 Star if you like it! 🌟



A curated list of the best open-source AI & LLM framework integrations, orchestration & RAG frameworks, open-source vector databases & Postgres vector extensions, unified LLM gateways & local inference runtimes, document loaders & unstructured data connectors, Model Context Protocol (MCP) & agent tool integrations, and commercial SaaS AI & vector platforms.



## Contents



- [Open-Source Software](#open-source-software)

  - [Core LLM Orchestration, Agent & RAG Frameworks](#core-llm-orchestration-agent--rag-frameworks)

  - [Open-Source Vector Databases & Hybrid Search Engines](#open-source-vector-databases--hybrid-search-engines)

  - [Relational & NoSQL Database AI/Vector Extensions](#relational--nosql-database-aivector-extensions)

  - [LLM Gateways, Unified SDKs & Local Inference Runtimes](#llm-gateways-unified-sdks--local-inference-runtimes)

  - [Data Connectors, Document Loaders & ETL Pipelines for LLMs](#data-connectors-document-loaders--etl-pipelines-for-llms)

  - [Tool Calling, MCP Integrations & Structured Output Libraries](#tool-calling-mcp-integrations--structured-output-libraries)

- [SaaS / Hosted Platforms](#saas--hosted-platforms)

- [Contributing](#contributing)

- [License](#license)



---



## Open-Source Software



### Core LLM Orchestration, Agent & RAG Frameworks



* [LangChain](https://langchain.com) - The most widely adopted open-source framework for building context-aware, reasoning LLM applications with 700+ database, API, and model integrations. ([Source Code](https://github.com))

* [LlamaIndex](https://llamaindex.ai) - Comprehensive open-source data framework for connecting custom data sources, vector stores, and knowledge graphs to large language models. ([Source Code](https://github.com))

* [LangGraph](https://langchain.comlanggraph) - Stateful, graph-based orchestration library for building multi-actor LLM agents with cyclic workflows, memory persistence, and human-in-the-loop controls. ([Source Code](https://github.com))

* [Haystack (deepset)](https://deepset.ai) - End-to-end open-source LLM orchestration framework for building production-ready RAG pipelines, semantic search, and agentic workflows. ([Source Code](https://github.com))

* [DSPy (Stanford NLP)](https://dspy.ai) - Declarative open-source framework for programming—rather than prompting—language models with automatic prompt and weight optimization. ([Source Code](https://github.com))

* [Semantic Kernel (Microsoft)](https://microsoft.com) - Lightweight, open-source SDK integrating cutting-edge LLMs with conventional programming languages (C#, Python, Java) and enterprise plugins. ([Source Code](https://github.com))

* [Vercel AI SDK](https://vercel.ai) - Open-source TypeScript toolkit designed to help developers build streaming, generative UI, and multi-provider AI applications in React, Next.js, Vue, and Svelte. ([Source Code](https://github.com))

* [Spring AI](https://spring.io) - Official open-source application framework for AI engineering in Java, bringing portable APIs across major AI models and vector databases. ([Source Code](https://github.com))

* [Rig (Rust)](https://rig.rs) - Modular, ergonomic open-source Rust library for building scalable, high-performance LLM-powered applications and RAG pipelines. ([Source Code](https://github.com))



### Open-Source Vector Databases & Hybrid Search Engines



* [Qdrant](https://qdrant.tech) - High-performance, open-source vector similarity search engine and vector database written in Rust with rich payload filtering and sparse/dense hybrid search. ([Source Code](https://github.com))

* [Weaviate](https://weaviate.io) - Open-source AI-native vector database supporting hybrid vector + BM25 keyword search, built-in vectorization modules, and multi-tenancy. ([Source Code](https://github.com))

* [Milvus](https://milvus.io) - Cloud-native, distributed open-source vector database engineered for billion-scale embedding storage, similarity search, and GPU acceleration. ([Source Code](https://github.com))

* [Chroma](https://trychroma.com) - AI-native open-source embedding database built for developer productivity, local prototyping, and seamless Python/JS integration. ([Source Code](https://github.com))

* [LanceDB](https://lancedb.com) - Developer-friendly, serverless open-source vector database built on the Lance columnar format for multimodal AI data. ([Source Code](https://github.com))

* [Typesense](https://typesense.org) - Fast, typo-tolerant open-source search engine featuring built-in vector search, semantic search, and conversational RAG capabilities. ([Source Code](https://github.com))

* [Meilisearch](https://meilisearch.com) - Lightning-fast, open-source search API combining full-text keyword search with hybrid semantic vector search. ([Source Code](https://github.com))



### Relational & NoSQL Database AI/Vector Extensions



* [pgvector](https://github.com) - Open-source vector similarity search extension for PostgreSQL enabling exact and approximate nearest neighbor search (HNSW, IVFFlat) alongside relational SQL.

* [pgai (Timescale)](https://github.com) - Open-source PostgreSQL extension bringing automated embedding generation, LLM reasoning, and RAG pipelines directly inside SQL.

* [pgvectorscale (Timescale)](https://github.com) - High-performance open-source extension complementing pgvector with DiskANN-inspired indexing and statistical binary quantization.

* [PostgresML](https://postgresml.org) - Open-source GPU-accelerated machine learning and AI extension allowing developers to run embeddings and LLM inference directly inside PostgreSQL. ([Source Code](https://github.com))

* [MindsDB](https://mindsdb.com) - Open-source AI platform for federated data allowing developers to connect LLMs, vector stores, and ML models to hundreds of databases via standard SQL. ([Source Code](https://github.com))

* [Redis Stack (RediSearch)](https://redis.io) - In-memory data platform supporting real-time vector indexing, semantic caching, and LLM session memory. ([Source Code](https://github.com))



### LLM Gateways, Unified SDKs & Local Inference Runtimes



* [LiteLLM](https://litellm.ai) - Open-source Python SDK and proxy server standardizing calls to 100+ LLM APIs (OpenAI, Anthropic, Bedrock, Vertex, Ollama) in the OpenAI format. ([Source Code](https://github.com))

* [Ollama](https://ollama.com) - Leading open-source runtime for running Llama, DeepSeek, Qwen, and Mistral models locally with an OpenAI-compatible REST API. ([Source Code](https://github.com))

* [vLLM](https://vllm.ai) - High-throughput, memory-efficient open-source inference and serving engine for LLMs powered by PagedAttention. ([Source Code](https://github.com))

* [OpenRouter-style Gateways / Portkey AI Gateway](https://portkey.ai) - Fast open-source AI gateway routing traffic across 200+ LLMs with fallbacks, load balancing, and semantic caching. ([Source Code](https://github.com))

* [One API](https://github.com) - Open-source LLM API management and distribution gateway unifying multiple model providers behind a single OpenAI-compatible endpoint.



### Data Connectors, Document Loaders & ETL Pipelines for LLMs



* [Unstructured](https://unstructured.io) - Open-source library and ETL pipeline for ingesting, partitioning, and cleaning PDFs, HTML, Word docs, emails, and images for LLM frameworks. ([Source Code](https://github.com))

* [Docling (IBM Research)](https://github.com) - Open-source document parsing toolkit converting complex PDFs, tables, and office documents into structured Markdown and JSON for RAG.

* [Airbyte (Vector DB Destinations)](https://airbyte.com) - Open-source data integration platform with native connectors syncing SaaS apps and databases directly into Pinecone, Qdrant, Weaviate, Milvus, and pgvector. ([Source Code](https://github.com))

* [CocoIndex](https://cocoindex.io) - Open-source ultra-fast incremental data transformation framework for building real-time indexing pipelines into vector and graph databases. ([Source Code](https://github.com))

* [Crawl4AI](https://crawl4ai.com) - Open-source LLM-friendly web crawler and scraper designed to feed clean Markdown and structured JSON into RAG frameworks. ([Source Code](https://github.com))



### Tool Calling, MCP Integrations & Structured Output Libraries



* [Model Context Protocol (MCP) SDKs & Servers](https://modelcontextprotocol.io) - Open protocol standardizing how LLM frameworks connect to external databases, APIs, local files, and developer tools. ([Source Code](https://github.com))

* [Instructor](https://useinstructor.com) - Structured outputs library for LLMs built on Pydantic, guaranteeing validated JSON schemas across OpenAI, Anthropic, and open-weights models. ([Source Code](https://github.com))

* [Outlines](https://github.io) - Open-source library for structured text generation guaranteeing regex, JSON Schema, and CFG compliance during LLM decoding. ([Source Code](https://github.com))

---

## SaaS / Hosted Platforms

### Sector Overview & Market Dynamics

The global AI & LLM infrastructure, vector database, and orchestration SaaS market is estimated at tens of billions of dollars and is expanding rapidly alongside enterprise agentic AI adoption. The sector is **moderately fragmented**: foundational model providers and hyperscalers compete at the top, while specialized platforms (vector databases, LLM observability, and multi-model routing gateways) carve out distinct niches rather than converging on a single winner-take-all player.

| Platform | Description | Pricing (Starting Paid Tier) | Free Tier Limits | Company Size (Valuation / Funding) |
| :--- | :--- | :--- | :--- | :--- |
| [Cohere](https://cohere.com) | Enterprise LLM, Embed, and Rerank APIs for RAG and search. | Command R7B: $0.0375 / 1M input tokens, $0.15 / 1M output tokens; Embed: $0.10–$0.12 / 1M tokens. | Trial key (non-commercial): 1,000 API calls/month total; 20 RPM (Chat), 10 RPM (Rerank). | ~$5B–$6B+ valuation |
| [LangSmith (LangChain)](https://smith.langchain.com) | Commercial observability, tracing, evaluation, and deployment platform for LLM apps. | Plus Plan: $39/seat/month (includes 10,000 base traces/month; $2.50 per 1,000 extra traces). | Developer Plan: $0/month, max 1 seat, 5,000 base traces/month, 14-day data retention. | $3B valuation (Series C) |
| [Pinecone](https://pinecone.io) | Fully managed serverless vector database for low-latency semantic search and RAG. | Builder Plan: $20/month (10 GB storage, 2M read units, 5M write units); Standard starts at $50/month min. | Starter Plan: $0/month, up to 2 GB storage, 1M read units/month, 2M write units/month, 5 indexes (AWS us-east-1 only). | $750M valuation ($138M total funding) |
| [Zilliz Cloud](https://zilliz.com) | Managed cloud vector database built on open-source Milvus. | Serverless: ~$4 per 1M vector operations; Dedicated Clusters start at ~$99+/month. | Free Tier: $0/month, up to 5 GB storage (~1M 768-dim vectors), 2 collections, 1 admin user, no credit card required. | ~$100M–$500M est. valuation ($113M total funding) |
| [OpenRouter](https://openrouter.ai) | Unified multi-model LLM routing gateway passing through provider list prices. | Standard Plan: Pay-as-you-go with a 5.5% platform fee on credit purchases (Business: 8% fee). | Free `:free` models: 20 RPM, 50 requests/day (<$10 lifetime spend) or 1,000 requests/day (>=$10 lifetime spend). | Private (undisclosed valuation) |
