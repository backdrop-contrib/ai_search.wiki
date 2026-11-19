Place a chat form that answers questions using a configured assistant or a legacy AI Search index. The block keeps its transcript in the visitor’s session and can progressively display the answer. AI Search documents this module as deprecated in favor of [AI Assistants](https://github.com/backdrop-contrib/ai_assistants).

## Setup and use

1. Enable **AI Search Simple Chatbot** (`ai_search_simple_chatbot`) on the Modules page.
2. Edit the target layout and add the **AI Search: Simple Chatbot** block.
3. To route through an assistant, enable AI Assistants, create an assistant, and pick it in the block's **Assistant** field.
4. For an existing index-based setup, leave **Assistant** empty. Choose the populated **Index** under **Legacy RAG settings** and a **Chat model** under **Legacy chat configuration**. Optionally restrict retrieval to a View or entity types.
5. Save the layout and test a short question about a known page. Review the answer and source links.

## Troubleshooting

If an assistant is configured but unavailable, verify that AI Assistants and the selected assistant are enabled. For the legacy mode, use [AI Search Explorer](AI-Search-Explorer) to confirm the index returns relevant sources. Review the **Score threshold** and **Top K** settings when too few sources reach the chat model. If results are good but answers fail, check the chat provider configuration and recent site logs.
