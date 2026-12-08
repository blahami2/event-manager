---
name: confluence-doc
description: "Create and update Confluence documentation — Use when creating or updating pages in Confluence."
---

# confluence-doc

Create and update Confluence documentation — Use when creating or updating pages in Confluence.

## Confluence Instance

- **URL**: `https://confluence.deutsche-boerse.com`
- **Space Key**: `XBID` or as specified per request
- **Parent Pages**: Follow the existing page tree hierarchy

## Confluence Storage Format

When generating Confluence content programmatically:

- Use `<h2>` for section headers
- Use `<ac:structured-macro ac:name="code">` for code blocks
- Use `<ac:structured-macro ac:name="info">` for info panels
- Use `<ac:structured-macro ac:name="warning">` for warning callouts
- Tables use standard HTML `<table>`, `<tr>`, `<th>`, `<td>` tags

## MCP Integration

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

### Attachments

Page bodies reference attached files by name, e.g. `<ac:image><ri:attachment ri:filename="diagram.png" /></ac:image>`. `confluence_update_page` replaces the whole body, so before writing a body that keeps or adds such references, list the page's attachments and make sure every `ri:filename` matches the `title` of an attachment that exists:

```
confluence_list_attachments(page_id="116723892")
# Returns: [{"id": "att12345", "title": "diagram.png", "size": 48213, "mediaType": "image/png", "version": 2, "download": "https://..."}]
```

To change an attached file, download it, edit it locally, and upload the result with `confluence_add_attachment`. That tool only creates new attachments, and an upload whose file name already exists on the page is rejected; this server has no tool that adds a new version of an existing attachment. With these tools the workaround is therefore to upload the changed file under a new name and then repoint the `ri:filename` references in the page body with `confluence_update_page`:

```
# 1. Download — saved to disk, nothing is returned inline; edit the file at the returned path in place
confluence_download_attachment(
  page_id="116723892",
  attachment_id="att12345",
  destination_dir="/home/user/downloads/confluence"
)
# Returns: {"path": "/home/user/downloads/confluence/diagram.png", ...}

# 2. Upload the edited file under a new attachment name
confluence_add_attachment(
  page_id="116723892",
  file_path="/home/user/downloads/confluence/diagram.png",
  file_name="diagram-v2.png"
)

# 3. Repoint the page body: read it with body_format="storage", replace ri:filename="diagram.png" with ri:filename="diagram-v2.png", write it back
confluence_update_page(
  page_id="116723892",
  title="<unchanged title>",
  body="<body with ri:filename=\"diagram-v2.png\">"
)
```

`destination_dir` for downloads must be an absolute path to an existing, writable directory; `file_path` for uploads must be an absolute path inside a directory allowed by the server's `JIRA_MCP_ALLOWED_PATHS` policy; a download does not replace an existing file unless `overwrite=True`. See "How downloads work" in the jira-confluence-mcp-server README for the full contract.

