---
name: notion-mcp-pro
description: >
  Use this skill for ANY task involving Notion via MCP or the ntn CLI.
  Activates when the user asks to fetch, query, create, update, or search
  Notion databases, pages, or data sources. Provides critical API versioning
  knowledge, the mandatory database→data-source discovery workflow, and
  field-level JSON shapes that the official skills omit — preventing the
  silent failures every agent hits on the modern API.
---

# Notion MCP — Pro Guide (API 2026-03-11)

## Install

```bash
# This skill (drop into your skills folder)
npx skills add makenotion/skills                      # official CLI skill
npx skills add makenotion/claude-code-notion-plugin   # official workflow skills

# Notion CLI (used for self-documenting API exploration)
npm i -g ntn@latest
```

---

## 0. Look things up before answering — official approach

The `ntn` CLI is self-documenting. **Always prefer these over guessing:**

```bash
ntn api ls                          # list every public endpoint
ntn api <path> --help               # methods, doc links, usage
ntn api <path> --docs               # full official docs for endpoint
ntn api <path> --spec               # reduced OpenAPI fragment (great for schemas)
ntn pages get <page-id>             # retrieve a page as Markdown
ntn <command> --help                # help for any subcommand
```

Auth: set `NOTION_API_TOKEN` env var. Check it first — if already set, skip `ntn login`.

---

## 1. THE #1 REASON AGENTS FAIL — READ THIS FIRST

**"Database" and "Data Source" are NOT the same object.**

Every agent that silently fails on Notion MCP fails here. Before 2025-09-03 they
were effectively the same thing. Now they are completely separate objects with
separate IDs and separate endpoints.

> **You cannot query a database. You query a data source.**
> **You must first retrieve the database to discover its data source ID(s).**

---

## 2. API VERSION IN EFFECT

**Always use:** `Notion-Version: 2026-03-11`

Every HTTP request must include:
```
Notion-Version: 2026-03-11
Authorization: Bearer <NOTION_TOKEN>
Content-Type: application/json
```

### Breaking changes from 2025-09-03 → 2026-03-11

| Change | Old (2025-09-03) | New (2026-03-11) |
|---|---|---|
| Block positioning | `"after": "block-id"` | `"position": { "type": "after_block", "after_block": { "id": "..." } }` |
| Trash/archive | `"archived": true/false` | `"in_trash": true/false` |
| Block type | `"transcription"` | `"meeting_notes"` |

**Never use `archived`. Never use `after` in block append.**

### Version history at a glance

| Version | Status | Key trait |
|---|---|---|
| `2022-06-28` | ⚠️ Avoid | database_id = data source, `archived` field |
| `2025-09-03` | ✅ Supported | Database/data-source split introduced |
| `2026-03-11` | ✅ **LATEST** | `archived` fully removed, `after` → `position` |

---

## 3. THE DATA MODEL

```
Database (container — has a database_id)
├── data_source (id: "abc-123")  ← this is what you READ and WRITE
│   ├── Row 1 (page)
│   ├── Row 2 (page)
│   └── Row 3 (page)
└── data_source (id: "def-456")  ← multi-source databases can have more
    └── Row A (page)
```

| Object | Has | Endpoint namespace |
|---|---|---|
| **Database** | `database_id`, title, list of data sources | `/v1/databases` |
| **Data Source** | `data_source_id`, schema (properties/columns), rows | `/v1/data_sources` |

---

## 4. MANDATORY WORKFLOW: QUERY A DATABASE

**Never skip Step 1. A `data_source_id` is NOT a `database_id`.**

### Step 1 — Resolve: GET the database, extract data_source_id

```bash
ntn api v1/databases/{database_id}
# or via MCP: API-retrieve-a-database / notion-fetch
```

Response:
```json
{
  "object": "database",
  "id": "{database_id}",
  "data_sources": [
    { "id": "{data_source_id}", "name": "My Tracker" }
  ]
}
```

Pick `data_sources[0].id`. If multiple, match by `name` or ask the user.

### Step 2 — Inspect: GET the data source schema

```bash
ntn api v1/data_sources/{data_source_id}
# or via MCP: API-retrieve-a-data-source / notion-fetch collection://{ds_id}
```

Returns all `properties` (columns) with types. Use this to know what filters/sorts are valid.

### Step 3 — Query: POST to the data source

```bash
ntn api v1/data_sources/{data_source_id}/query \
  -d '{"page_size": 100}'
# or via MCP: API-query-data-source
```

### Step 4 — Paginate until done

```json
{ "page_size": 100, "start_cursor": "{next_cursor}" }
```

Repeat while `has_more: true`. Stop when `has_more: false`.

### Step 5 — Present results cleanly

Do NOT dump raw JSON. Return a compact table with key properties (Name, Status,
Owner, Due Date). Add a short summary if the content is rich text. If no rows
match, say so clearly and suggest alternative filters.

---

## 5. TASK TEMPLATES (ready to copy into a prompt)

### "Fetch all rows from database \<URL\>"
```
1. Extract database_id from URL
2. GET /v1/databases/{database_id}          → get data_source_id
3. GET /v1/data_sources/{data_source_id}    → inspect schema
4. POST /v1/data_sources/{data_source_id}/query  { "page_size": 100 }
5. Paginate while has_more: true
6. Return all rows with all properties as a readable table
```

### "Add a new row to database \<URL\>"
```
1. GET /v1/databases/{database_id}          → get data_source_id
2. GET /v1/data_sources/{data_source_id}    → check schema, required fields
3. Map user's natural-language values to actual property names
   (be robust to capitalization/spacing differences)
4. Ask for missing required values before creating
5. POST /v1/pages  { parent: { type: "data_source_id", data_source_id: "..." } }
6. Confirm with: database name, key properties of new row, page URL
```

### "Find rows where Status = Done"
```
1. GET /v1/databases/{database_id}          → get data_source_id
2. POST /v1/data_sources/{data_source_id}/query
   { "filter": { "property": "Status", "status": { "equals": "Done" } } }
```

### "Search for a database by name"
```
POST /v1/search
{ "query": "tracker", "filter": { "value": "data_source", "property": "object" } }
→ Each result has a data_source_id you can use directly (skip Step 1)
```

---

## 6. FILTERING & SORTING

### Simple filter:
```json
{
  "filter": {
    "property": "Status",
    "status": { "equals": "In Progress" }
  }
}
```

### Compound filter:
```json
{
  "filter": {
    "and": [
      { "property": "Status",   "status":   { "equals": "In Progress" } },
      { "property": "Priority", "select":   { "equals": "High" } }
    ]
  }
}
```

### Sort:
```json
{
  "sorts": [{ "property": "Due Date", "direction": "ascending" }]
}
```

### Property type → filter key map

| Notion column type | Filter key | Example |
|---|---|---|
| Title | `title` | `{ "title": { "contains": "hello" } }` |
| Text | `rich_text` | `{ "rich_text": { "contains": "value" } }` |
| Number | `number` | `{ "number": { "greater_than": 5 } }` |
| Select | `select` | `{ "select": { "equals": "Option A" } }` |
| Multi-select | `multi_select` | `{ "multi_select": { "contains": "Tag" } }` |
| Status | `status` | `{ "status": { "equals": "Done" } }` |
| Date | `date` | `{ "date": { "on_or_after": "2025-01-01" } }` |
| Checkbox | `checkbox` | `{ "checkbox": { "equals": true } }` |
| People | `people` | `{ "people": { "contains": "user-uuid" } }` |
| Relation | `relation` | `{ "relation": { "contains": "page-uuid" } }` |

---

## 7. CREATING & WRITING

### Create a page (row) in a data source

```json
POST /v1/pages
{
  "parent": {
    "type": "data_source_id",
    "data_source_id": "{DS_ID}"
  },
  "properties": {
    "Name": { "title": [{ "text": { "content": "New Task" } }] },
    "Status": { "status": { "name": "Not started" } },
    "Priority": { "select": { "name": "High" } }
  }
}
```

**Never use** `"parent": { "database_id": "..." }` — that is the old broken syntax.

### Update data source schema (add/remove columns)

```json
PATCH /v1/data_sources/{data_source_id}
{
  "properties": {
    "New Column": { "type": "checkbox", "checkbox": {} },
    "Old Column": null
  }
}
```

Database-level changes (title, icon, cover, is_inline) still go to:
`PATCH /v1/databases/{database_id}`

---

## 8. BLOCK OPERATIONS (2026-03-11)

### Append blocks — position syntax (replaces old `after` param)

```json
PATCH /v1/blocks/{block_id}/children
{
  "position": {
    "type": "after_block",
    "after_block": { "id": "b5d8fd79-..." }
  },
  "children": [
    { "paragraph": { "rich_text": [{ "text": { "content": "Hello" } }] } }
  ]
}
```

Position types: `"after_block"` | `"start"` | `"end"` (default when omitted)

### Trash a page

```json
PATCH /v1/pages/{page_id}
{ "in_trash": true }
```

### Markdown for comments and pages (preferred over raw rich_text)

```bash
# Comment with markdown
ntn api v1/comments -d '{"parent":{"page_id":"abc"},"markdown":"**bold** and [link](https://example.com)"}'

# Page with markdown content
ntn pages create --parent page:abc --content '## Heading\n\nSome *italic* content.'
```

Only fall back to `rich_text` when you need mentions, custom emoji, or colors.

---

## 9. SEARCH API

```json
POST /v1/search
{
  "query": "project tracker",
  "filter": { "value": "data_source", "property": "object" }
}
```

Valid filter values: `"page"` or `"data_source"` — **not** `"database"` (removed).

---

## 10. MCP TOOL REFERENCE

### Official Notion MCP (cloud — `https://mcp.notion.com/mcp`)

| Tool | Purpose |
|---|---|
| `notion-search` | Search workspace + connected tools (requires Notion AI) |
| `notion-fetch` | Fetch page/database/data-source by URL or ID. Pass `collection://DS_ID` to inspect schema |
| `notion-create-pages` | Create pages. Use data_source as parent, not database |
| `notion-update-page` | Update properties, content, icon, cover |
| `notion-move-pages` | Move pages to a new parent |
| `notion-duplicate-page` | Duplicate async |
| `notion-create-database` | Create database + initial data source + view |
| `notion-update-data-source` | Update data source schema/properties (≠ update database) |
| `notion-create-view` | Create table/board/calendar/timeline/chart view |
| `notion-update-view` | Rename, refilter, re-sort a view |
| `notion-query-data-sources` | Cross-database AI query (Enterprise only) |
| `notion-create-comment` | Add comment |
| `notion-get-comments` | List comments |

Rate limits: 180 req/min average, 30/min for search.

### Raw API tools (official MCP Docker / `@notionhq/notion-mcp-server`)

`API-retrieve-a-database` → `API-retrieve-a-data-source` → `API-query-data-source`

---

## 11. SETUP CONFIGS

### Cloud MCP (OAuth — recommended)
```
https://mcp.notion.com/mcp
```
One-click OAuth. No token management. Works in Claude Code, Cursor, VS Code, ChatGPT.

### Local MCP — official (`@notionhq/notion-mcp-server`)
```json
{
  "mcpServers": {
    "notionApi": {
      "command": "npx",
      "args": ["-y", "@notionhq/notion-mcp-server"],
      "env": { "NOTION_TOKEN": "ntn_xxxx" }
    }
  }
}
```

### Local MCP — community (`@suekou/mcp-notion-server`, targets 2026-03-11)
```json
{
  "mcpServers": {
    "notion": {
      "command": "npx",
      "args": ["-y", "@suekou/mcp-notion-server"],
      "env": { "NOTION_API_TOKEN": "ntn_xxxx" }
    }
  }
}
```

### ntn CLI
```bash
npm i -g ntn@latest
export NOTION_API_TOKEN=ntn_xxxx
```

---

## 12. GETTING A DATA SOURCE ID WITHOUT THE API

1. Open the database in Notion
2. Click `•••` menu (top right of the database)
3. Go to **"Manage data sources"**
4. Click **"Copy data source ID"**

In MCP fetch calls it appears as: `collection://f336d0bc-b841-465b-8045-024475c079dd`

---

## 13. MISTAKES & FIXES (quick reference)

| ❌ Wrong | ✅ Correct |
|---|---|
| `POST /v1/databases/{id}/query` | `POST /v1/data_sources/{ds_id}/query` |
| `"parent": { "database_id": "..." }` | `"parent": { "type": "data_source_id", "data_source_id": "..." }` |
| `"archived": true` | `"in_trash": true` |
| `"after": "block-id"` in append | `"position": { "type": "after_block", "after_block": { "id": "..." } }` |
| Querying database_id directly on data_sources endpoint | Always call GET /v1/databases first |
| `filter: { value: "database" }` in search | `filter: { value: "data_source" }` |
| Dumping raw JSON at the user | Readable table, key columns, short summary |
| Assuming 1 database = 1 data source always | Check `data_sources` array — there may be multiple |

---

## 14. RELATED OFFICIAL SKILLS TO INSTALL ALONGSIDE THIS

```bash
# Raw API CLI skill (self-documenting API explorer)
npx skills add makenotion/skills --skill notion-cli

# Workflow skills (content creation, meetings, research)
npx skills add makenotion/claude-code-notion-plugin --skill notion-knowledge-capture
npx skills add makenotion/claude-code-notion-plugin --skill notion-meeting-intelligence
npx skills add makenotion/claude-code-notion-plugin --skill notion-research-documentation
npx skills add makenotion/claude-code-notion-plugin --skill notion-spec-to-implementation

# Operational skills (query, create row, create page)
npx skills add makenotion/cursor-notion-plugin --skill database-query
npx skills add makenotion/cursor-notion-plugin --skill create-database-row
npx skills add makenotion/cursor-notion-plugin --skill create-page
```

**Stack:** this skill (API plumbing) + official workflow skills (content layer) = full coverage.

---

*Sources: developers.notion.com (2026-03-11 upgrade guide, 2025-09-03 upgrade guide, MCP tools)*
*Official skills: github.com/makenotion/skills · github.com/makenotion/claude-code-notion-plugin · github.com/makenotion/cursor-notion-plugin*
