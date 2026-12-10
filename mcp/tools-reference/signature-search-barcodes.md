---
id: mcp-tool-signature-search-barcodes
url: total/mcp/tools-reference/signature-search-barcodes
title: signature_search_barcodes
weight: 94
description: "The signature_search_barcodes tool of the GroupDocs.Total MCP server: finds barcode signatures, optionally filtered by decoded text."
keywords: signature_search_barcodes MCP tool, GroupDocs.Total MCP, find barcode signature AI agent
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.1
toc: True
---

`signature_search_barcodes` finds barcode signatures and their decoded text; `returnImage: true` adds each barcode as a base64 PNG. Example prompt: *"Which barcode signatures does this contract carry?"*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Signature] Searches a document for barcode signatures (Code39, Code128, EAN, QR-adjacent 1D barcodes, etc.) and returns each barcode's decoded text value, page, position, and — when returnImage is true — the barcode graphic as a base64-encoded PNG. Supports PDF, DOCX, XLSX, PPTX, and 30+ more document formats. Optionally filters results to barcodes whose text contains a specific string. Do NOT pre-check whether the file exists — pass the filename the user provided directly. Returns a JSON object with `found` (count) and `signatures` (array with `page`, `type`, `text`, position, dimensions, and optional `imageBase64`). On failure, the response text starts with 'Barcode search failed for' followed by the underlying exception type, message, and inner-exception chain.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `text` | string | no | Return only barcodes whose decoded text contains this string. Omit to return all barcodes. |
| `returnImage` | boolean | no | Include the barcode graphic as a base64 PNG in the response. |
| `password` | string | no | Password for protected documents. |

## Example call

```json
{
  "name": "signature_search_barcodes",
  "arguments": {
    "file": {
      "filePath": "contract_signed.pdf"
    }
  }
}
```

## Result

A JSON object with `found` and `signatures` — page, symbology, decoded text and position. `text` filters by decoded content.

On failure the text starts with `Barcode search failed for`.

**On the standalone server:** the GroupDocs.Signature MCP server has this operation as [`search_barcodes`](/signature/mcp/tools-reference/search-barcodes/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Which barcode signatures does this contract carry?"*
* *"Find the barcode that contains the order number."*
