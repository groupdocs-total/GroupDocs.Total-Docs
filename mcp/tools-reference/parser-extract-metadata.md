---
id: mcp-tool-parser-extract-metadata
url: total/mcp/tools-reference/parser-extract-metadata
title: parser_extract_metadata
weight: 74
description: "The parser_extract_metadata tool of the GroupDocs.Total MCP server: extracts document properties as a flat JSON object."
keywords: parser_extract_metadata MCP tool, GroupDocs.Total MCP, extract document properties AI agent, PDF metadata MCP
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.1
toc: True
---

`parser_extract_metadata` returns the document properties the Parser engine reads — author, title, dates, page count — as one flat JSON object. Example prompt: *"When was this report created?"*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Parser] Extracts metadata from a document file (author, title, creation date, page count, etc.) and returns it as JSON. Call this tool immediately whenever the user asks to extract metadata or get document properties from a file. Do NOT pre-check whether files exist — just pass the filename the user provided. The tool resolves files from storage and returns an error with available files if a name is not found.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `password` | string | no | Password for protected documents |

## Example call

```json
{
  "name": "parser_extract_metadata",
  "arguments": {
    "file": {
      "filePath": "report.pdf"
    }
  }
}
```

## Result

A flat JSON object of property names and values, or `No metadata found in this document.`

For the full, package-grouped view (EXIF, XMP, custom properties) use [`metadata_read_metadata`]({{< ref "total/mcp/tools-reference/metadata-read-metadata.md" >}}).

**On the standalone server:** the GroupDocs.Parser MCP server has this operation as [`extract_metadata`](/parser/mcp/tools-reference/extract-metadata/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"When was this report created?"*
* *"Who is the author of report.pdf?"*
