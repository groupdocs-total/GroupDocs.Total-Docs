---
id: mcp-tool-signature-sign
url: total/mcp/tools-reference/signature-sign
title: signature_sign
weight: 91
description: "The signature_sign tool of the GroupDocs.Total MCP server: signs with a text, QR code, barcode or digital certificate signature."
keywords: signature_sign MCP tool, GroupDocs.Total MCP, sign PDF AI agent, QR code signature MCP, digital signature
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.3
toc: True
---

`signature_sign` signs a document with a `text`, `qrcode`, `barcode` or `digital` (certificate) signature and saves `<name>_signed.<ext>`. Example prompt: *"Sign invoice.pdf with a QR code that holds the invoice number and total."*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Signature] Signs a document with a text, QR code, barcode, or digital certificate signature and saves the signed file to storage. Supports PDF, DOCX, XLSX, PPTX, and 30+ more document formats. Call this tool immediately whenever the user asks to sign a document, add a signature, or apply a digital signature. Do NOT pre-check whether files exist — just pass the filenames the user provided. The tool resolves files from storage and returns an error with available files if a name is not found. Returns a saved-path message ('Signed <file> with <type> signature') and the download URL or storage path. On failure, the response text starts with 'Signing failed for' followed by the underlying exception type, message, and inner-exception chain. Signing with a digital certificate that is outside its validity period fails unless allowExpired or allowNotYetValid is set; when one of them is set, the response additionally contains a 'Certificate warning: ...' line for each affected certificate.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `type` | string | yes | Signature type: text, qrcode, barcode, digital |
| `text` | string | no | Signature text (for text/qrcode/barcode types) |
| `certificate` | object | no | Digital certificate file (for type 'digital') — [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `certificatePassword` | string | no | Certificate password |
| `password` | string | no | Password for protected documents |
| `allowExpired` | boolean | no | Sign even if the certificate's validity period has already ended. Applies to type 'digital' only. Default false: signing with an expired certificate fails and no file is written. Set true only when that certificate must be used anyway - the document IS signed, but signature validators report such a signature as NOT valid. |
| `allowNotYetValid` | boolean | no | Sign even if the certificate's validity period has not started yet. Applies to type 'digital' only. Default false: signing with such a certificate fails and no file is written. Usually means the certificate was issued for a later date or the machine clock is wrong. Set true only when that certificate must be used anyway - the document IS signed, but signature validators report such a signature as NOT valid. |

## Example call

```json
{
  "name": "signature_sign",
  "arguments": {
    "file": {
      "filePath": "invoice.pdf"
    },
    "type": "qrcode",
    "text": "INV-2026-0142 | EUR 4,850.00"
  }
}
```

## Result

`Signed 'invoice.pdf' with qrcode signature`, then the saved path of `invoice_signed.pdf`. The tool never overwrites: if the name is taken it writes `<name> (1).<ext>`, and the response names the file it wrote. Unlicensed, the response starts with `[Evaluation mode] Output may include watermarks.`

* `text` is the content for `text`, `qrcode` and `barcode`.
* `digital` needs `certificate` — a `.pfx` file in the storage folder, like any other input — and `certificatePassword`. The password is a tool argument, so it passes through the conversation and your model provider; use a certificate you accept that for.
* A certificate that has expired or is not valid yet is refused, and no file is written. `allowExpired` or `allowNotYetValid` signs anyway; the response then adds a `Certificate warning: ...` line, and validators report that signature as not valid.
* There is no position parameter: the signature goes where the engine places it by default. Look with [`get_document_page_image`]({{< ref "total/mcp/tools-reference/get-document-page-image.md" >}}) before you send the file.

On failure the text starts with `Signing failed for`, followed by the exception type and message.

**On the standalone server:** the GroupDocs.Signature MCP server has this operation as [`sign`](/signature/mcp/tools-reference/sign/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Sign invoice.pdf with a QR code that holds the invoice number and total."*
* *"Add a text signature 'Approved by Alice'."*
* *"Sign the contract with company.pfx."*

See it used end-to-end: [Parse, then sign]({{< ref "total/mcp/use-cases/sign-a-document-with-data-read-from-it.md" >}}).
