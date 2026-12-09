---
id: mcp-tool-markdown-convert-to-markdown
url: total/mcp/tools-reference/markdown-convert-to-markdown
title: markdown_convert_to_markdown
weight: 41
description: "The markdown_convert_to_markdown tool of the GroupDocs.Total MCP server: converts a document to Markdown, saved to storage and returned inline."
keywords: markdown_convert_to_markdown MCP tool, GroupDocs.Total MCP, document to Markdown AI agent, PDF to Markdown MCP, LLM-ready Markdown
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.0
toc: True
---

`markdown_convert_to_markdown` turns PDF, Word, Excel, EPUB and other documents into clean Markdown, saves the `.md` file **and** returns the content inline, so the agent can read it at once. Example prompt: *"Convert report.pdf to Markdown without images."*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Markdown] Converts a document to clean, structured Markdown (.md). Supports PDF, DOCX/DOC/RTF/ODT, XLSX/XLS/ODS/CSV/TSV, EPUB, MOBI, TXT, CHM and other formats. By default, images are embedded as base64 data URIs so the output is fully self-contained. Use 'images' to control image handling: 'base64' (default), 'file' (save images alongside the .md and reference by path), or 'skip' (omit images — text-only). Use 'pages' to limit output to specific 1-based pages or worksheets. The generated Markdown is saved to storage AND the content is returned inline. Call this tool immediately whenever the user asks to convert a document to Markdown, export as MD, or extract as Markdown. Do NOT pre-check whether files exist — just pass the filename the user provided. The tool resolves files from storage and returns an error with available files if a name is not found.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `images` | string | no | Image handling: 'base64' (default — embed as data URIs, self-contained), 'file' (save images alongside .md), or 'skip' (text-only, no images) |
| `pages` | string | no | Comma-separated 1-based page or worksheet numbers to convert, e.g. '1,3,5'. Omit for the whole document. |
| `frontMatter` | boolean | no | Include YAML front matter (title, author, format, page count) at the top of the output |
| `flavor` | string | no | Markdown dialect: 'github' (default) or 'commonmark' |
| `password` | string | no | Password for protected documents |

## Example call

```json
{
  "name": "markdown_convert_to_markdown",
  "arguments": {
    "file": {
      "filePath": "report.pdf"
    },
    "images": "skip",
    "pages": "1,2"
  }
}
```

## Result

A saved-path line for the `.md` file, then the Markdown itself.

| Parameter | Values |
|---|---|
| `images` | `base64` (default, self-contained), `file` (images saved next to the `.md`), `skip` (text only) |
| `pages` | `"1,3,5"` — pages or worksheets; omitted, the whole document |
| `frontMatter` | `true` adds YAML front matter: title, author, format, page count |
| `flavor` | `github` (default) or `commonmark` |

`skip` keeps the inline answer small enough for the conversation; `base64` images can run to megabytes. On failure the text starts with `Conversion failed:`.

**On the standalone server:** the GroupDocs.Markdown MCP server has this operation as [`convert_to_markdown`](/markdown/mcp/tools-reference/convert-to-markdown/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Convert report.pdf to Markdown without images."*
* *"Give me page 1 and 2 of the handbook as Markdown."*
* *"Turn the EPUB into Markdown with front matter."*
