---
id: mcp-tool-signature-verify
url: total/mcp/tools-reference/signature-verify
title: signature_verify
weight: 92
description: "The signature_verify tool of the GroupDocs.Total MCP server: verifies the signatures in a document and returns a JSON report."
keywords: signature_verify MCP tool, GroupDocs.Total MCP, verify document signature AI agent, check signed PDF MCP
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.1
toc: True
---

`signature_verify` checks the signatures in a document — `text`, `qrcode`, `barcode`, `digital` or `all` (default) — and returns a JSON verdict. Example prompt: *"Verify the signatures in invoice_signed.pdf."*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Signature] Verifies signatures in a document and returns the result (valid/invalid, counts) as JSON. Supports text, QR code, barcode, and digital signatures. Supports PDF, DOCX, XLSX, PPTX, and 30+ more document formats. Call this tool immediately whenever the user asks to verify a signature, check if a document is signed, or validate a signature. Do NOT pre-check whether files exist — just pass the filename the user provided. The tool resolves files from storage and returns an error with available files if a name is not found. Returns a JSON object with `isValid`, `succeeded` (count), and `failed` (count) fields. On failure, the response text starts with 'Verification failed for' followed by the underlying exception type, message, and inner-exception chain.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `type` | string | no | Signature type to verify: text, qrcode, barcode, digital, all |
| `password` | string | no | Password for protected documents |

## Example call

```json
{
  "name": "signature_verify",
  "arguments": {
    "file": {
      "filePath": "invoice_signed.pdf"
    },
    "type": "qrcode"
  }
}
```

## Result

```json
{ "isValid": true, "succeeded": 1, "failed": 0 }
```

`succeeded` and `failed` count the signatures that passed and failed. To see **what** a QR code or barcode says, search for it: [`signature_search_qr_codes`]({{< ref "total/mcp/tools-reference/signature-search-qr-codes.md" >}}).

On failure the text starts with `Verification failed for`, followed by the exception type and message.

**On the standalone server:** the GroupDocs.Signature MCP server has this operation as [`verify`](/signature/mcp/tools-reference/verify/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Verify the signatures in invoice_signed.pdf."*
* *"Is the digital signature on this contract valid?"*

See it used end-to-end: [Parse, then sign]({{< ref "total/mcp/use-cases/sign-a-document-with-data-read-from-it.md" >}}).
