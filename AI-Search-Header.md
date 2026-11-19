Put a small search form in the header or navigation and send visitors to a page with the full AI search form.

## Setup and use

1. Enable **AI Search Header** (`ai_search_header`) and [AI Search Search Block](AI-Search-Search-Block) on the Modules page.
2. In the destination page's layout, place and configure the **AI Search Block**.
3. Add **AI Search Header** to the desired layout region. Set **Destination path** to the page containing the search block, such as `search-ai`. Save the layout and submit a query from the header.

The header stores the query in browser session storage and redirects with an `ai_q` query parameter. The search block auto-submits when it reads the query from session storage. A shared URL with just `?ai_q=...` fills the query field and leaves submission to the visitor. The script scrolls to the search form, and the results reflect the search block's configuration.

## Troubleshooting

Check the destination path and confirm the visitor can open it. If the form fills without running, verify that session storage is available and that the query came from a header submission. Open the browser console to look for `AI Search Header: query input not found on AI form.` That warning means the destination form was found without the expected query input.

## Developer notes

The header form uses `.ai-search-header-form` and an input named `q`. The script finds the destination form through `.search-api-ai-search-block-form` and looks for `input[name="query"]`. Its Backdrop behaviors are `aiSearchHeaderCapture` and `aiSearchHeaderAutoRun`. It clears the stored query after use. The header shares the core search classes `.search-block-form`, `.search-form`, `.form-search`, and `.form-control`. The module stylesheet is `css/header-search.css`. Themes can use these selectors to match core search styling.

Converted from Drupal 11 to Backdrop CMS.
