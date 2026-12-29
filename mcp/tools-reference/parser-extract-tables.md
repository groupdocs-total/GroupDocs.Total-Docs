---
id: mcp-tool-parser-extract-tables
url: total/mcp/tools-reference/parser-extract-tables
title: parser_extract_tables
weight: 72
description: "The parser_extract_tables tool of the GroupDocs.Total MCP server: extracts tables as Markdown or JSON."
keywords: parser_extract_tables MCP tool, GroupDocs.Total MCP, extract tables from PDF AI agent, table to JSON MCP
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.3
toc: True
---

`parser_extract_tables` returns the tables of a document as Markdown (default — readable in chat) or JSON (for structured use). Example prompt: *"Extract the line items table from invoice.pdf as JSON."*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Parser] Extracts tables from a document and returns them as Markdown (default) or JSON. Markdown tables render instantly in VS Code, GitHub, and AI chat — use this format to visually review table data right in the response. Use format='json' to get a structured array of rows for programmatic processing or further manipulation. Call this tool immediately whenever the user asks to extract, read, or view tables from a document. Do NOT pre-check whether files exist — just pass the filename the user provided. The tool resolves files from storage and returns an error with available files if a name is not found.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `format` | string | no | Output format: 'markdown' (default — renders in IDE and chat) or 'json' (structured data) |
| `page` | integer | no | Page number to extract tables from (1-based). Omit for all pages. |
| `password` | string | no | Password for protected documents |

## Example call

```json
{
  "name": "parser_extract_tables",
  "arguments": {
    "file": {
      "filePath": "invoice.pdf"
    },
    "format": "json",
    "page": 1
  }
}
```

## Result

The tables, inline — Markdown tables, or JSON rows and cells. `page` limits it to one page. `Table extraction is not supported for this document format.` when the format has no table support.

Unlicensed, the response starts with `[Evaluation mode] Output may be limited.`

**On the standalone server:** the GroupDocs.Parser MCP server has this operation as [`extract_tables`](/parser/mcp/tools-reference/extract-tables/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Extract the line items table from invoice.pdf as JSON."*
* *"Show the tables in report.xlsx as Markdown."*
* *"Sum the amounts in the table on page 2."*

See it used end-to-end: [Parse, then sign]({{< ref "total/mcp/use-cases/sign-a-document-with-data-read-from-it.md" >}}).
