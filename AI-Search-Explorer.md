Test a vector index by entering a query and reviewing the matching content, links, and similarity scores.

## Setup and use

1. Enable **AI Search Explorer** (`ai_search_explorer`) on the Modules page. Configure and populate a vector index first. [AI Search setup](Home)
2. Open **AI Search Explorer** at `admin/config/ai/ai-explorer/search` with the **Administer site configuration** permission.
3. Select your **Index**, enter a query in the question field, and click **Send**. Review the snippets and scores. Try wording that differs from an indexed page to check semantic matching.

The explorer embeds the query and lists retrieved matches. It skips chat generation. **Show debug messages (system + user context)** displays the prompt and context assembled from the matches.

## Troubleshooting

If an index is absent, verify that it is configured on a backend supported by AI Search for retrieval. If the explorer reports an embedding error, check the server's embedding model and provider credentials. If no relevant results are found, confirm that content was indexed, the selected text fields use **Embeddings**, and the vector dimension matches the backend.
