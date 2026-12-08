---
name: confluence-search
description: "Search and retrieve information from Confluence. Use when the user needs to find documentation, runbooks, design docs, or any knowledge buried in Confluence pages. Systematically search, filter, navigate page trees, and extract relevant content."
---

# confluence-search

Search and retrieve information from Confluence. Use when the user needs to find documentation, runbooks, design docs, or any knowledge buried in Confluence pages. Systematically search, filter, navigate page trees, and extract relevant content.

## Available Tools

If the dbgAtlassian MCP server is available, use:
- `confluence_search_pages` — search using CQL; returns id, title, space, excerpt, labels, last-modified, URL. Supports `start` offset for pagination.
- `confluence_get_page` — read a page's full content. Supports `body_format`: `"storage"` (default, raw XML), `"view"` (rendered HTML), or `"export_view"` (clean HTML for processing).
- `confluence_get_child_pages` — list child pages of a given page by `page_id`. Returns id, title, type, space_key, version, URL.
- `confluence_create_page` — create a new page
- `confluence_update_page` — replace content of an existing page
- `confluence_list_spaces` — list all accessible spaces
- `confluence_add_attachment` — attach a file to a page
- `confluence_list_attachments` — list the attachments of a page by `page_id`; returns id, title, size, mediaType, version, download URL
- `confluence_download_attachment` — download one attachment by `page_id` and `attachment_id` into a local `destination_dir`; the file is saved to disk, its content is not returned inline

### Page Placement (Parent Page)

**Always** place pages under the correct parent. The `confluence_create_page` tool
uses the parameter **`parent_page_id`** (not `parent_id`).

Workflow:
1. Search for the parent page by title using `confluence_search_pages`
2. Extract the `id` field from the search result
3. Pass it as `parent_page_id` when calling `confluence_create_page`

```
# Example: find parent page
confluence_search_pages(cql='space = OBSV AND title = "004 - 04 OpenSearch"')
# Returns: {"id": "116723892", ...}

# Create child page — use parent_page_id, NOT parent_id
confluence_create_page(
  space_key="OBSV",
  title="My New Page",
  body="<h1>Content</h1>",
  parent_page_id="116723892"   # ← correct parameter name
)
```

> **Warning:** If `parent_page_id` is omitted or misspelled, the page is created
> at the **space root** with no error. Always verify the parameter name.

## Search Strategy

Finding information in Confluence requires a systematic approach. Pages are often
deeply nested, inconsistently named, or outdated. Follow this workflow:

### 1. Start with CQL Search

Use `confluence_search_pages` with CQL. Start broad, then narrow down:

```
# Search by content keyword in a specific space
confluence_search_pages(cql='space = "OBSV" AND text ~ "etcd alerting"')

# Search by title
confluence_search_pages(cql='title ~ "runbook" AND space = "OBSV"')

# Search by label
confluence_search_pages(cql='label = "runbook" AND space = "OBSV"')

# Search across all spaces
confluence_search_pages(cql='text ~ "deployment pipeline"')

# Filter by recency (prefer fresh content)
confluence_search_pages(cql='text ~ "monitoring" AND lastModified > "2025-01-01"')
```

### 2. Triage Results Using Excerpts

Search results include an `excerpt` field with a text snippet showing the match context.
Use this to quickly evaluate relevance **before** fetching full page content.
Results also include `labels` and `last_modified` — prefer newer pages and pages
with relevant labels.

### 3. Fetch Relevant Pages

Once you identify promising results, fetch the full content:

```
# Use export_view for cleaner, easier-to-read HTML
confluence_get_page(page_id="116723892", body_format="export_view")
```

Prefer `body_format="export_view"` over `"storage"` when reading — it produces
cleaner HTML without Confluence macros and XML noise.

### 4. Navigate Page Trees

Information is often spread across parent/child pages. When a search hit is a
section landing page, explore its children:

```
confluence_get_child_pages(page_id="116723892")
```

Then selectively fetch the children that look relevant based on their titles.

### 5. Paginate Large Result Sets

If results are truncated, paginate:

```
# First page
confluence_search_pages(cql='space = "OBSV" AND text ~ "alert"', max_results=25, start=0)

# Next page
confluence_search_pages(cql='space = "OBSV" AND text ~ "alert"', max_results=25, start=25)
```

### 6. Retrieve Attachments

Some answers live in an attached file rather than in the page text — a diagram, spreadsheet, PDF, log or export that the body only references. When the page text points to such a file, or clearly does not contain the answer itself, list the page's attachments, download the relevant one into a dedicated download directory, then read it locally:

```
# List attachments — each entry has id, title, size, mediaType, version, download
confluence_list_attachments(page_id="116723892")
# Returns: [{"id": "att12345", "title": "architecture.pdf", "size": 48213, "mediaType": "application/pdf", ...}]

# Download one attachment into an existing directory given as an absolute path
confluence_download_attachment(
  page_id="116723892",
  attachment_id="att12345",
  destination_dir="/home/user/downloads/confluence"
)
# Returns: {"path": "/home/user/downloads/confluence/architecture.pdf", ...}
```

The file is saved to disk and nothing is returned inline — read the returned `path` with your own file tools. `destination_dir` must be an absolute path to an existing, writable directory (the server's `JIRA_MCP_ALLOWED_PATHS` policy applies to uploads only), and an existing file of the same name is not replaced unless `overwrite=True`. See "How downloads work" in the jira-confluence-mcp-server README for the full contract.

## CQL Quick Reference

| Operator | Example | Notes |
|----------|---------|-------|
| `text ~` | `text ~ "deploy"` | Full-text search across page content |
| `title ~` | `title ~ "runbook"` | Search in page titles |
| `title =` | `title = "Exact Title"` | Exact title match |
| `space =` | `space = "OBSV"` | Restrict to a space |
| `label =` | `label = "runbook"` | Filter by label |
| `type =` | `type = "page"` | Page vs. blogpost |
| `ancestor =` | `ancestor = "12345"` | Pages under a parent (recursive) |
| `lastModified >` | `lastModified > "2025-01-01"` | Recency filter |
| `creator =` | `creator = "username"` | Pages by author |
| `AND` / `OR` | Combine clauses | Standard boolean logic |

## Tips

- **Try synonyms** — if "alerting" returns nothing, try "alerts", "monitoring", "notifications"
- **Check labels first** — `label = "runbook"` is faster and more precise than `text ~ "runbook"`
- **Use space scoping** — always scope to a space when you know it, to avoid noise from unrelated teams
- **Watch for staleness** — always check `last_modified` date; Confluence is full of abandoned pages
- **Summarize, don't dump** — extract the relevant section and present it concisely; don't paste entire pages
- **Check attachments before downloading** — read `mediaType` and `size` from `confluence_list_attachments` first; prefer the page text when it already answers the question, and skip files you cannot read locally

