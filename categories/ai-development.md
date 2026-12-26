# AI Development

LLM and agent frameworks, official SDKs, local and production model serving, retrieval, and evaluation.

## SDKs and app frameworks

| Repository | What it is and why it's useful |
| --- | --- |
| [vercel/ai](https://github.com/vercel/ai) | The AI SDK for TypeScript, from the creators of Next.js. A practical library for adding model calls, streaming, and agents to TypeScript and Next.js apps. |
| [openai/openai-python](https://github.com/openai/openai-python) | The official Python library for the OpenAI API. The standard client for OpenAI models from Python services. |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | A framework for building resilient agents, including stateful and multi-step workflows. Useful when an agent needs explicit control flow rather than a single prompt. |
| [pydantic/pydantic-ai](https://github.com/pydantic/pydantic-ai) | A typed Python framework for agents, embeddings, and model calls across providers. Fits Python services that already rely on Pydantic models. |

## Models, retrieval, and gateways

| Repository | What it is and why it's useful |
| --- | --- |
| [ollama/ollama](https://github.com/ollama/ollama) | Runs open models locally with a simple CLI and API. Useful for private experiments and offline development without a hosted API. |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | A high-throughput, memory-efficient inference and serving engine for LLMs. The usual choice when self-hosting models for production traffic. |
| [run-llama/llama_index](https://github.com/run-llama/llama_index) | A document processing and data framework for AI applications. Common starting point for retrieval-augmented generation over private documents. |
| [pgvector/pgvector](https://github.com/pgvector/pgvector) | Open-source vector similarity search for Postgres. Lets an existing Postgres database store embeddings without a separate vector database. |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | An AI gateway and Python SDK that calls many LLM APIs through an OpenAI-style interface, with cost tracking. Useful for switching providers without rewriting application code. |

## Evaluation

| Repository | What it is and why it's useful |
| --- | --- |
| [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) | Tests prompts, agents, and RAG setups, and compares model performance from declarative configs and CI. Useful for catching regressions when prompts or models change. |
