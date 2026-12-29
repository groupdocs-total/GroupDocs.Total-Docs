---
id: mcp-tool-parser-extract-barcodes
url: total/mcp/tools-reference/parser-extract-barcodes
title: parser_extract_barcodes
weight: 75
description: "The parser_extract_barcodes tool of the GroupDocs.Total MCP server: finds and decodes barcodes and QR codes on document pages."
keywords: parser_extract_barcodes MCP tool, GroupDocs.Total MCP, read barcode from PDF AI agent, decode QR code MCP
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.3
toc: True
---

`parser_extract_barcodes` finds and decodes barcodes and QR codes printed on document pages — Code 128, QR, PDF417, DataMatrix, EAN, UPC, Aztec and more. Example prompt: *"Read the barcode on the shipping label."*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Parser] Extracts all barcodes and QR codes from a document and returns their decoded values and type names as JSON. Detects Code128, QR Code, PDF417, DataMatrix, EAN-13, EAN-8, UPC, Aztec, and many more symbologies. Call this tool immediately whenever the user asks to read, scan, or extract barcodes or QR codes from a document. Do NOT pre-check whether files exist — just pass the filename the user provided. The tool resolves files from storage and returns an error with available files if a name is not found.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `page` | integer | no | Page number to scan (1-based). Omit for all pages. |
| `password` | string | no | Password for protected documents |

## Example call

```json
{
  "name": "parser_extract_barcodes",
  "arguments": {
    "file": {
      "filePath": "label.pdf"
    }
  }
}
```

## Result

`Found N barcode(s) in 'label.pdf':` followed by the decoded values and their types. `page` limits the scan to one page.

This reads any barcode on the page. To find barcodes **added as signatures** by [`signature_sign`]({{< ref "total/mcp/tools-reference/signature-sign.md" >}}), use [`signature_search_barcodes`]({{< ref "total/mcp/tools-reference/signature-search-barcodes.md" >}}).

**On the standalone server:** the GroupDocs.Parser MCP server has this operation as [`extract_barcodes`](/parser/mcp/tools-reference/extract-barcodes/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Read the barcode on the shipping label."*
* *"Decode every QR code in invoice.pdf."*
