---
id: mcp-tool-signature-search-qr-codes
url: total/mcp/tools-reference/signature-search-qr-codes
title: signature_search_qr_codes
weight: 95
description: "The signature_search_qr_codes tool of the GroupDocs.Total MCP server: finds QR code signatures, optionally filtered by decoded text."
keywords: signature_search_qr_codes MCP tool, GroupDocs.Total MCP, read QR code signature AI agent, decode QR in PDF MCP
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.3
toc: True
---

`signature_search_qr_codes` finds QR code signatures and returns what they encode — the way to read back what [`signature_sign`]({{< ref "total/mcp/tools-reference/signature-sign.md" >}}) wrote. Example prompt: *"What does the QR code on invoice_signed.pdf say?"*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Signature] Searches a document for QR code signatures and returns each QR code's decoded text, page, position, and — when returnImage is true — the QR code graphic as a base64-encoded PNG. Supports PDF, DOCX, XLSX, PPTX, and 30+ more document formats. Optionally filters results to QR codes whose decoded text contains a specific string. Do NOT pre-check whether the file exists — pass the filename the user provided directly. Returns a JSON object with `found` (count) and `signatures` (array with `page`, `type`, `text`, position, dimensions, and optional `imageBase64`). On failure, the response text starts with 'QR code search failed for' followed by the underlying exception type, message, and inner-exception chain.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `text` | string | no | Return only QR codes whose decoded text contains this string. Omit to return all QR codes. |
| `returnImage` | boolean | no | Include the QR code graphic as a base64 PNG in the response. |
| `password` | string | no | Password for protected documents. |

## Example call

```json
{
  "name": "signature_search_qr_codes",
  "arguments": {
    "file": {
      "filePath": "invoice_signed.pdf"
    }
  }
}
```

## Result

```json
{
  "found": 1,
  "signatures": [
    { "page": 1, "type": "QR", "text": "INV-2026-0142 | EUR 4,850.00",
      "left": 100, "top": 100, "width": 100, "height": 100, "imageBase64": null }
  ]
}
```

Values illustrate the shape. `text` filters by decoded content; `returnImage: true` fills `imageBase64`.

On failure the text starts with `QR code search failed for`.

**On the standalone server:** the GroupDocs.Signature MCP server has this operation as [`search_qr_codes`](/signature/mcp/tools-reference/search-qr-codes/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"What does the QR code on invoice_signed.pdf say?"*
* *"Does the QR code match the invoice total?"*

See it used end-to-end: [Parse, then sign]({{< ref "total/mcp/use-cases/sign-a-document-with-data-read-from-it.md" >}}).
