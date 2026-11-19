## AI Search

Help visitors find relevant content even when their query uses different words from the page. AI Search adds semantic search to Backdrop’s Search API. It can also supply matching content to AI search blocks and assistants.

## Requirements and setup

1. Use Backdrop CMS 1.x with PHP 8.2 or later. Install and enable the [AI module](https://github.com/backdrop-contrib/ai), [Search API](https://backdropcms.org/project/search_api), and AI Search. [Backdrop module installation guide](https://backdropcms.org/user-guide/modules)
2. Configure an AI provider with an embedding model under **Configuration → AI → Settings → Providers** (`admin/config/ai/settings`).
3. Enable one storage backend and meet its service requirements. See the setup guides for [MariaDB](https://github.com/backdrop-contrib/ai_search_provider_mariadb/wiki), [Milvus or Zilliz Cloud](https://github.com/backdrop-contrib/ai_search_provider_milvus/wiki), [PostgreSQL pgvector](https://github.com/backdrop-contrib/ai_search_provider_pgvector/wiki), or [Pinecone](https://github.com/backdrop-contrib/ai_search_provider_pinecone/wiki).
4. Open **Configuration → Search and Metadata → Search API** (`admin/config/search/search_api`). Add a server with the selected vector backend, choose an **Embeddings Engine**, and verify its dimension matches the vector store.
5. Add an index on the server. Pick the content to index, add meaningful text fields such as a title or body, and set the fields that should generate vectors to **Embeddings**. Save the index and index the content.

## Test the index

Enable [AI Search Explorer](AI-Search-Explorer). Query the index using different wording from a page you expect to match. Compare the resulting scores and snippets. If indexing succeeds but results are weak, check which fields supply text, test queries against known pages, and review chunk size and overlap for long fields. Rebuild the index after changing embedding models or dimensions.

If the server offers no embedding models, check the provider's key, enablement, and Model Capabilities. If the backend reports a size mismatch, compare model output with the configured dimension and storage schema. If no items are indexed, check the selected content, indexing status, and recent log messages.

## Combine vector and keyword results

On a traditional Search API database index, enable the **Boost Database by AI Search** processor. Select the populated **AI Search index to combine with**, then set the minimum relevance score and maximum number of AI results. Compare a query with and without the processor to see which semantic matches it places first.

## Included modules

- [AI Search Explorer](AI-Search-Explorer) lets administrators test a vector index and review its matches.
- [AI Search Header](AI-Search-Header) links a compact search form to a page with an AI Search Block.
- [AI Search Search Block](AI-Search-Search-Block) shows answers based on indexed content and can include conventional results from a View.
- [AI Search Search Block Log](AI-Search-Search-Block-Log) stores search queries and answers for review.
- [AI Search Simple Chatbot](AI-Search-Simple-Chatbot) provides a block for routed assistants or an existing index-based chat setup.

## Developer notes

AI Search discovers embedding models from enabled AI providers. OpenAI, Ollama, and OpenRouter are examples of providers that can supply embedding models. Long fields can be split into overlapping chunks. The AI Search framework includes hybrid search logic for boosting conventional database results with similarity scores. Developers can extend it through embedding engine and backend hooks, the embedding and vector backend base classes, and Search API service definitions.
