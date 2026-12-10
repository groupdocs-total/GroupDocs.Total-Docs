---
id: mcp-tool-signature-search-image-signatures
url: total/mcp/tools-reference/signature-search-image-signatures
title: signature_search_image_signatures
weight: 97
description: "The signature_search_image_signatures tool of the GroupDocs.Total MCP server: finds image signatures and returns them as base64 PNGs."
keywords: signature_search_image_signatures MCP tool, GroupDocs.Total MCP, find image signature PDF AI agent
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.1
toc: True
---

`signature_search_image_signatures` finds image signatures — scanned handwriting, stamps — and returns them as base64 PNGs. Example prompt: *"Is there a handwritten signature image in this document?"*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Signature] Searches a document for embedded image signatures (logo, stamp image, picture overlays) and returns each image's page, position, size, and content as a base64-encoded PNG ready for display. Supports PDF, DOCX, XLSX, PPTX, and 30+ more document formats. Do NOT pre-check whether the file exists — pass the filename the user provided directly. Returns a JSON object with `found` (count) and `signatures` (array with `index`, `page`, position, dimensions, `sizeBytes`, and `imageBase64`). On failure, the response text starts with 'Image signature search failed for' followed by the underlying exception type, message, and inner-exception chain.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `password` | string | no | Password for protected documents. |

## Example call

```json
{
  "name": "signature_search_image_signatures",
  "arguments": {
    "file": {
      "filePath": "contract_signed.pdf"
    }
  }
}
```

## Result

A JSON object with `found` and the signatures with page, position and the image as base64. Images make the response large; ask for one document at a time.

On failure the text starts with `Image signature search failed for`.

**On the standalone server:** the GroupDocs.Signature MCP server has this operation as [`search_image_signatures`](/signature/mcp/tools-reference/search-image-signatures/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Is there a handwritten signature image in this document?"*
* *"Extract the stamp image from page 4."*
