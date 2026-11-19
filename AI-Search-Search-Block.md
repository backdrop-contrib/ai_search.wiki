Add a search form that answers questions using content retrieved from an AI Search index. You can also show conventional results from a View underneath the answer.

## Setup and use

1. Enable **AI Search Search Block** (`ai_search_search_block`) on the Modules page. Configure an AI provider with a chat model and populate a vector index. [AI Search setup](Home)
2. Edit the target layout and add the **AI Search Block**.
3. Under **Source data**, set **Source database** to the Search API index. Under **RAG Settings**, choose the **LLM Model**. Adjust the prompt and model settings if needed.
4. To include traditional results, open **Database Results Settings**, enable database results, and select the **Database results View display**.
5. Save the layout and ask a question about known indexed content. Confirm the answer uses a relevant source. If you enabled conventional results, confirm they appear.

Use **Form config** to change the placeholder, labels, loading text, and streaming behavior. To record searches and responses, enable and configure [AI Search Search Block Log](AI-Search-Search-Block-Log). To launch searches from site navigation, add [AI Search Header](AI-Search-Header).

## Troubleshooting

If retrieval fails, query the same index using [AI Search Explorer](AI-Search-Explorer). If retrieval succeeds but no answer appears, verify the selected chat model and provider access. If conventional results are missing, check that the chosen View display is enabled and accessible to the visitor.

## Developer notes

Ported from Drupal 11. The Backdrop port uses `.info` metadata, procedural APIs and forms, PHPTemplate instead of Twig, and helper classes registered through `hook_autoload_info()`.

Created for Backdrop CMS by [Justin Keiser](https://github.com/keiserjb). Developed with AI assistance.
