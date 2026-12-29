---
id: mcp-tool-parser-extract-images
url: total/mcp/tools-reference/parser-extract-images
title: parser_extract_images
weight: 73
description: "The parser_extract_images tool of the GroupDocs.Total MCP server: extracts embedded images and saves them to storage."
keywords: parser_extract_images MCP tool, GroupDocs.Total MCP, extract images from PDF AI agent, save embedded images MCP
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.3
toc: True
---

`parser_extract_images` saves the embedded images of a document — or of one `page` — as files named `<name>_image1.<ext>`, `<name>_image2.<ext>`, …. Example prompt: *"Extract the images from brochure.pdf."*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Parser] Extracts all images from a document and saves them to storage. Returns a list of saved image file paths or download URLs. Call this tool immediately whenever the user asks to extract images, get images, or save images from a document. Do NOT pre-check whether files exist — just pass the filename the user provided. The tool resolves files from storage and returns an error with available files if a name is not found.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `password` | string | no | Password for protected documents |
| `page` | integer | no | Page number to extract images from (1-based). Omit for all pages. |

## Example call

```json
{
  "name": "parser_extract_images",
  "arguments": {
    "file": {
      "filePath": "brochure.pdf"
    }
  }
}
```

## Result

`Extracted N image(s):` followed by a saved-path line per image. `No images found in this document.` or `Image extraction is not supported for this document format.` otherwise.

**On the standalone server:** the GroupDocs.Parser MCP server has this operation as [`extract_images`](/parser/mcp/tools-reference/extract-images/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Extract the images from brochure.pdf."*
* *"Save the pictures on page 3 as files."*
