Record search queries and generated answers from the AI Search Block so administrators can review usage and response quality.

## Setup and use

1. Enable **AI Search Search Block Log** (`ai_search_search_block_log`). It ships inside [AI Search Search Block](AI-Search-Search-Block) and depends on it. Logging is enabled by default.
2. Open **AI Search Block Log Settings** at `admin/config/ai/search/block-log`. Set **Enable logging** and **Log retention period**. The initial retention period is 30 days. Cron removes expired entries.
3. Submit a search through the AI Search Block. Visit **AI Search Block Logs** at `admin/reports/ai/search-block-log` and open the new record. The report can include user feedback and scores where available.

Grant **View AI search block logs** to staff who review entries. Grant **Administer AI search block logs** to staff who change settings or edit and delete entries. Logs contain the search query, response, and user ID, so choose permissions and retention appropriate to the data being collected.

If no entry appears, check **Enable logging**, submit through the AI Search Block, and confirm that your account has report access. If expired records remain, check that cron is running.

## Developer notes

The `ai_search_search_block_log` table stores `id`, `block_id`, `uid`, `query`, `response`, `created`, `changed`, `score`, `feedback`, and `expiration`. The Drupal 11 port uses Backdrop's procedural forms, PHPTemplate, an `.install` schema, and an autoloaded logger class.

Created for Backdrop CMS by [Justin Keiser](https://github.com/keiserjb). Developed with AI assistance.
