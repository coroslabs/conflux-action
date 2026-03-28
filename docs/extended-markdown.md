# Extended markdown (xMD)

Conflux extends standard Markdown with `{adf:*}` syntax for features that exist in Confluence but have no native Markdown equivalent. These extensions — status lozenges, panels, comments, and expand sections — round-trip losslessly between Markdown and Confluence.

Standard Markdown features (headings, bold, code blocks, tables, etc.) pass through without any special syntax.

## How it works

Conflux converts between Markdown and Confluence's storage format (ADF — Atlassian Document Format) through an intermediate representation:

```
Push: Markdown → xMD AST → ADF JSON → Confluence
Pull: Confluence → ADF JSON → xMD AST → Markdown
```

Standard Markdown elements map directly to their ADF equivalents. Extended `{adf:*}` blocks are parsed into typed AST nodes that serialise cleanly in both directions.

## Standard Markdown mapping

### Block elements

| Markdown | Confluence | Notes |
|----------|-----------|-------|
| Paragraph | Paragraph | Direct mapping. |
| `# H1` through `###### H6` | Heading 1–6 | Level preserved. |
| Fenced code block | Code block | Language hint preserved. |
| `>` blockquote | Blockquote | Nested blockquotes supported. |
| `-` / `*` unordered list | Bullet list | Nested lists supported. |
| `1.` ordered list | Ordered list | Start number preserved. |
| Table | Table | Header row via `tableHeader` cells. |
| `---` horizontal rule | Rule | |

### Inline elements

| Markdown | Confluence | Notes |
|----------|-----------|-------|
| `**bold**` | Bold | |
| `*italic*` | Italic | |
| `~~strike~~` | Strikethrough | |
| `` `code` `` | Inline code | |
| `[text](url)` | Link | |
| `![alt](src)` | Image / attachment | Local images uploaded as attachments. |

## ADF extension syntax

Extensions use the `{adf:TYPE}...{/adf:TYPE}` syntax. The `adf:` namespace prefix is required — plain `{status}` or `{panel}` are treated as literal text.

### Status lozenges

Render as coloured status badges in Confluence.

**Syntax:**

```markdown
{adf:status color="COLOR"}TEXT{/adf:status}
```

**Attributes:**

| Attribute | Required | Valid values | Description |
|-----------|----------|-------------|-------------|
| `color` | **Yes** | `blue`, `green`, `yellow`, `red`, `grey`, `purple` | Lozenge background colour. |

**Examples:**

Valid usage:

```markdown
This task is {adf:status color="green"}DONE{/adf:status} and ready for review.

Deployment is {adf:status color="yellow"}IN PROGRESS{/adf:status} — check back in 10 minutes.

The build is {adf:status color="red"}FAILED{/adf:status}.
```

Invalid usage:

```markdown
<!-- Missing color attribute — will not render -->
{adf:status}DONE{/adf:status}

<!-- Unquoted attribute value — will not parse -->
{adf:status color=green}DONE{/adf:status}

<!-- Wrong namespace — treated as literal text -->
{status color="green"}DONE{/status}
```

### Panels

Render as coloured callout boxes in Confluence (similar to GitHub alerts but with more control).

**Syntax:**

```markdown
{adf:panel type="TYPE"}
Panel content goes here.

Multiple paragraphs, **bold**, `code`, and other inline formatting are supported.
{/adf:panel}
```

**Attributes:**

| Attribute | Required | Valid values | Confluence colour | Description |
|-----------|----------|-------------|-------------------|-------------|
| `type` | **Yes** | `info` | Blue | Informational callout. |
| | | `note` | Yellow | Notable detail. |
| | | `warning` | Red/orange | Warning message. |
| | | `error` | Red | Error or critical alert. |
| | | `success` | Green | Success confirmation. |

**Examples:**

Valid usage:

```markdown
{adf:panel type="info"}
This API is rate-limited to 100 requests per minute.
{/adf:panel}

{adf:panel type="warning"}
Changing this setting requires a full restart.

All active connections will be dropped.
{/adf:panel}
```

Invalid usage:

```markdown
<!-- Missing type attribute -->
{adf:panel}
Content here.
{/adf:panel}

<!-- Invalid type value -->
{adf:panel type="danger"}
Content here.
{/adf:panel}

<!-- Content on same line as opening tag — must be on a new line -->
{adf:panel type="info"}Content here.
{/adf:panel}
```

### Comments

Represent Confluence page comments in Markdown. Comments round-trip between the two formats, preserving authorship and timestamps.

**Syntax:**

```markdown
{adf:comment [id="ID" author="EMAIL" date="DATE"]}
Comment text goes here.
{/adf:comment}
```

**Attributes:**

| Attribute | Required | Default | Description |
|-----------|----------|---------|-------------|
| `id` | No | -- | Confluence comment ID. Omit for new comments. |
| `author` | No | -- | Email of the comment author. Set automatically on pull. |
| `date` | No | -- | ISO 8601 timestamp. Set automatically on pull. |

**New comment** (no `id`) — created on the next push:

```markdown
{adf:comment}
We should revisit this section after the Q3 review.
{/adf:comment}
```

**Existing comment** (with `id`) — preserved across syncs:

```markdown
{adf:comment id="12345" author="alice@example.com" date="2026-01-15T10:30:00Z"}
Approved with minor edits.
{/adf:comment}
```

**Behaviour:**

| Action | Behaviour |
|--------|-----------|
| Push (new comment, no `id`) | Created in Confluence. ID assigned on next pull. |
| Push (existing comment, with `id`) | Preserved. Content updates synced if changed. |
| Pull | All page comments written to Markdown with `id`, `author`, and `date`. |
| Local render | Comment blocks are hidden (not rendered in Markdown previews). |

### Expand sections

Render as collapsible/expandable sections in Confluence.

**Syntax:**

```markdown
{adf:expand title="TITLE"}
Collapsed content goes here.

Supports full block-level Markdown: paragraphs, lists, code blocks, tables.
{/adf:expand}
```

**Attributes:**

| Attribute | Required | Default | Description |
|-----------|----------|---------|-------------|
| `title` | **Yes** | -- | Text shown in the collapsed header. |

**Examples:**

Valid usage:

```markdown
{adf:expand title="Detailed error output"}
```
Error: connection refused at 10.0.0.1:5432
Retried 3 times, last attempt at 2026-01-15T10:30:00Z
```
{/adf:expand}

{adf:expand title="Migration steps"}
1. Back up the database.
2. Run `migrate up`.
3. Verify with `migrate status`.
{/adf:expand}
```

Invalid usage:

```markdown
<!-- Missing title attribute -->
{adf:expand}
Content here.
{/adf:expand}

<!-- Empty title -->
{adf:expand title=""}
Content here.
{/adf:expand}
```

## GitHub alert auto-conversion

Conflux automatically converts [GitHub-style alerts](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#alerts) to Confluence panels on push, and back to alerts on pull.

| GitHub alert | Confluence panel type |
|-------------|----------------------|
| `> [!NOTE]` | `info` |
| `> [!TIP]` | `note` |
| `> [!IMPORTANT]` | `warning` |
| `> [!WARNING]` | `warning` |
| `> [!CAUTION]` | `error` |

**Source Markdown:**

```markdown
> [!WARNING]
> This endpoint is deprecated and will be removed in v3.
```

**Renders in Confluence as:** a yellow/orange warning panel.

Override the default mappings in your config file:

```yaml
transform:
  alerts:
    enabled: true
    mappings:
      note: info
      tip: note
      important: warning
      warning: warning
      caution: error
```

Set `transform.alerts.enabled: false` to pass alerts through as blockquotes without conversion.

## Diagrams

Conflux renders fenced code blocks tagged with `mermaid` or `d2` as SVG images, then uploads them as Confluence attachments.

````markdown
```mermaid
graph LR
    A[Markdown] --> B[Conflux] --> C[Confluence]
```

```d2
Markdown -> Conflux -> Confluence
```
````

Diagram rendering is disabled by default. Enable it in your config:

```yaml
transform:
  diagrams:
    enabled: true
    output-format: svg
    mermaid:
      enabled: true
      theme: default
    d2:
      enabled: true
      layout: dagre
      theme: 0
```

The `mermaid` renderer requires the `mmdc` CLI (Mermaid CLI) on PATH. The `d2` renderer requires the `d2` CLI. The TALA layout engine for D2 requires a `TSTRUCT_TOKEN` environment variable.

## Images and attachments

| Image type | Behaviour |
|-----------|-----------|
| Local path (`![alt](./img/diagram.png)`) | Uploaded as a Confluence attachment. Referenced by attachment name in ADF. |
| External URL (`![alt](https://example.com/img.png)`) | Preserved as external media. Not downloaded or uploaded. |

Attachment settings (max size, allowed/excluded extensions) are configured under `settings.attachments` in the config file.

## Round-trip behaviour

Not all Markdown and Confluence features map perfectly in both directions. The tables below describe what survives a push-pull round-trip.

### Lossless

These elements round-trip without data loss:

- Paragraphs
- Headings (H1–H6)
- Bold, italic, strikethrough, inline code
- Links
- Fenced code blocks (with language)
- Ordered and unordered lists
- Horizontal rules
- `{adf:status}` lozenges
- `{adf:panel}` panels
- `{adf:expand}` sections
- `{adf:comment}` comments (with `id`, `author`, `date`)

### Lossy

These elements may lose information during round-trip:

| Element | What's lost |
|---------|------------|
| Tables | Column alignment hints. |
| Images | Alt text may be normalised or lost. |
| Internal links | Cross-page links may not resolve after pull if target pages aren't synced. |
| Nested blockquotes | Deep nesting (> 2 levels) may be flattened. |
| Complex list nesting | Mixed ordered/unordered nesting beyond 3 levels may simplify. |

### Confluence-only features

These Confluence features are converted to the closest Markdown equivalent on pull:

| Confluence feature | Markdown representation |
|-------------------|------------------------|
| @mention | `@username` (plain text) |
| Emoji | `:name:` (shortcode text) |
| Date | ISO 8601 string (plain text) |
| Layout sections | Flattened to sequential content. |

## Transform config reference

The `transform` section of `.conflux.yaml` controls how Markdown features are converted to ADF. See the [configuration file reference](../README.md#transform-section) in the README for the full list of options and defaults.
