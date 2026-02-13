# 🌲 TreeHacks 2026: Hackathon Resources

This guide provides the essential links and snippets for building context-aware AI agents, automated workflows, and high-performance retrieval using JINA models on Elastic.

---

## 🤖 1. Elastic Agent Builder
The **Agent Builder** allows you to create conversational agents that can "reason" over your private data using the latest LLMs.

* **[Official Documentation: Getting Started with Agent Builder](https://www.elastic.co/docs/explore-analyze/ai-features/elastic-agent-builder)** – Comprehensive guide on creating custom agents, configuring LLMs (OpenAI, Bedrock, Vertex), and setting instructions.
* **[Elasticsearch Labs: Intro to Agent Builder](https://www.elastic.co/search-labs/blog/elastic-ai-agent-builder-context-engineering-introduction)** – A technical deep dive into "Context Engineering" and how the agent uses ES|QL to search indices.
* **[Tutorial: Your First Elastic Agent](https://www.elastic.co/search-labs/blog/ai-agent-builder-elasticsearch)** – A step-by-step walkthrough from writing a single query to a full AI-powered chat interface.

> **Hack Tip:** Use the **`index_explorer`** tool within Agent Builder. It helps the agent identify which indices are relevant to a user's query, reducing token noise and costs.

---

## ⚙️ 2. Elastic Workflows
Workflows bridge the gap between "creative" AI reasoning and "reliable" scripted automation.



* **[Elastic Workflows Technical Blog](https://www.elastic.co/blog/elastic-workflows-technical-preview)** – Explains how to unify scripted automation with AI agents.
* **[Guide: Connecting Agents and Workflows](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/agent-builder-agents)** – Learn how a workflow can act as the "hands" for an agent, and how an agent can be a "step" in a workflow.
* **[Video: Live Coding Agent Builder & Workflows](https://www.youtube.com/watch?v=G5D8LcitCMg)** – A session showing real-time development of agents that trigger automated tasks.

---

## 🔍 3. Jina AI Models & Elastic Inference Service (EIS)
**EIS** allows you to use Jina's state-of-the-art embedding and reranker models as a managed service—no ML nodes or GPUs to manage.

### Key Resources
* **[Elastic Inference Service (EIS) Overview](https://www.elastic.co/docs/explore-analyze/elastic-inference/eis)** – How to use AI-powered search as a service.
* **[Jina Embeddings v3 on EIS](https://www.elastic.co/search-labs/blog/jina-embeddings-v3-elastic-inference-service)** – Details on the `jina-embeddings-v3` model, which supports 8192 token context and multilingual search.
* **[Jina Reranker on EIS](https://www.elastic.co/search-labs/blog/jina-ai-embeddings-rerank-model-open-inference-api)** – Tutorial on setting up reranking to boost your RAG (Retrieval-Augmented Generation) precision.

### Quick Start: Create Jina Endpoint
Run this in your **Kibana Dev Console**:

```json
PUT _inference/text_embedding/jina_embeddings
{
  "service": "jinaai",
  "service_settings": {
    "api_key": "<YOUR_JINA_API_KEY>",
    "model_id": "jina-embeddings-v3"
  }
}
