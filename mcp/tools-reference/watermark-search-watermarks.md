---
id: mcp-tool-watermark-search-watermarks
url: total/mcp/tools-reference/watermark-search-watermarks
title: watermark_search_watermarks
weight: 102
description: "The watermark_search_watermarks tool of the GroupDocs.Total MCP server: lists the watermarks in a document as JSON."
keywords: watermark_search_watermarks MCP tool, GroupDocs.Total MCP, find watermark in PDF AI agent
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.1
toc: True
---

`watermark_search_watermarks` lists the watermarks a document carries — type, text, position, page — as JSON. Example prompt: *"Is this file still marked DRAFT?"*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Watermark] Searches for watermarks in a document and returns their details (type, text, position, size) as JSON. Call this tool immediately whenever the user asks to search for watermarks, find watermarks, or check if a document has watermarks. Do NOT pre-check whether files exist — just pass the filename the user provided. The tool resolves files from storage and returns an error with available files if a name is not found.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `password` | string | no | Password for protected documents |

## Example call

```json
{
  "name": "watermark_search_watermarks",
  "arguments": {
    "file": {
      "filePath": "contract_watermarked.pdf"
    }
  }
}
```

## Result

A JSON object with `count` and `watermarks` — each with `type` (`text` or `image`), `text`, `page`, `x`, `y`, `width`, `height` and `rotateAngle`. Nothing is changed.

**On the standalone server:** the GroupDocs.Watermark MCP server has this operation as [`search_watermarks`](/watermark/mcp/tools-reference/search-watermarks/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Is this file still marked DRAFT?"*
* *"Which watermarks does the report carry?"*
