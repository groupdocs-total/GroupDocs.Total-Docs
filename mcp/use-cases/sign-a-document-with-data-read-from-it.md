---
id: mcp-uc-sign-a-document-with-data-read-from-it
url: total/mcp/use-cases/sign-a-document-with-data-read-from-it
title: How to sign a document with a QR code built from data the agent read from it
linkTitle: Parse, then sign
weight: 3
description: "Read an invoice number and total from a PDF with an AI agent over MCP, sign the invoice with a QR code that carries them, and verify it — locally, with one GroupDocs.Total server."
keywords: sign document with QR code AI agent, extract invoice data and sign MCP, QR code signature from document data, Claude sign PDF locally
productName: GroupDocs.Total MCP Server
toc: True
structuredData:
    showOrganization: True
    howTo:
        name: "How to sign a document with a QR code built from data the agent read from it"
        description: "Read an invoice number and total from a PDF with an AI agent over MCP, sign the invoice with a QR code that carries them, and verify it — locally, with one GroupDocs.Total server."
        steps:
        - name: "Install the server"
          text: "Run the GroupDocs.Total MCP server with Docker and register it in your AI client."
        - name: "Put the documents in the storage folder"
          text: "Point GROUPDOCS_MCP_STORAGE_PATH at the folder that holds the files the agent should use."
        - name: "Ask the agent"
          text: "Read the invoice number and total from invoice.pdf, sign it with a QR code that contains both, then read the QR code back and confirm it matches."
---

Run the GroupDocs.Total MCP server locally and ask your agent to *read the invoice number and total from invoice.pdf and sign it with a QR code that contains both*: it calls [`parser_extract_text`]({{< ref "total/mcp/tools-reference/parser-extract-text.md" >}}) to read the values, [`signature_sign`]({{< ref "total/mcp/tools-reference/signature-sign.md" >}}) with `type: qrcode` to sign, and [`signature_search_qr_codes`]({{< ref "total/mcp/tools-reference/signature-search-qr-codes.md" >}}) to read the code back — the parser and the signature engine in one conversation, nothing uploaded:

```bash
docker run --rm -i -v $(pwd)/documents:/data \
  ghcr.io/groupdocs-total/total-net-mcp:latest
```

> Read the invoice number and total from invoice.pdf, sign it with a QR code that contains both, then read the QR code back and confirm it matches.

{{< alert style="info" >}}
The commands and config snippets on this page are for the **.NET** build of the server, which ships as a Docker image only. Installation and client setup: [MCP server for .NET]({{< ref "total/net/mcp/_index.md" >}}). Other platforms will expose the same tools with their own launch command; everything else on this page applies unchanged.
{{< /alert >}}

## Prerequisites

* Docker, and the server registered in your AI client — [quick start]({{< ref "total/mcp/getting-started/_index.md" >}}).
* `invoice.pdf` — a born-digital invoice with a text layer — in the folder mounted at `/data`.

## What the agent does

The responses are worded as the tools word them; file names, values and counts are examples.

```text
-> parser_extract_text {"file":{"filePath":"invoice.pdf"},"page":1}
<- ... Invoice no. INV-2026-0142 ... Total due EUR 4,850.00 ...

-> signature_sign {"file":{"filePath":"invoice.pdf"},"type":"qrcode",
                   "text":"INV-2026-0142 | EUR 4,850.00"}
<- Signed 'invoice.pdf' with qrcode signature
   Saved to: /data/invoice_signed.pdf

-> signature_search_qr_codes {"file":{"filePath":"invoice_signed.pdf"}}
<- {"found": 1, "signatures": [{"page": 1, "type": "QR",
     "text": "INV-2026-0142 | EUR 4,850.00", ...}]}
```

1. **Read** — [`parser_extract_text`]({{< ref "total/mcp/tools-reference/parser-extract-text.md" >}}) returns the page text, and the agent picks out the number and the total. For line items, [`parser_extract_tables`]({{< ref "total/mcp/tools-reference/parser-extract-tables.md" >}}) with `format: json` gives rows the agent can add up and compare with the total first.
2. **Sign** — [`signature_sign`]({{< ref "total/mcp/tools-reference/signature-sign.md" >}}) writes `invoice_signed.pdf` with a QR code that encodes the text you agreed on.
3. **Read back** — [`signature_search_qr_codes`]({{< ref "total/mcp/tools-reference/signature-search-qr-codes.md" >}}) decodes the QR signature; [`signature_verify`]({{< ref "total/mcp/tools-reference/signature-verify.md" >}}) with `type: qrcode` returns `{"isValid": true, "succeeded": 1, "failed": 0}`.

## Expected result

`invoice_signed.pdf` with a QR code that anyone can scan and compare with the printed total. Render page 1 with [`get_document_page_image`]({{< ref "total/mcp/tools-reference/get-document-page-image.md" >}}) to see where it landed — the tool places it at the engine's default position.

## Choosing the signature type

| `type` | Carries | Use it for |
|---|---|---|
| `qrcode` | text, scannable by any phone | values a person or a scanner should check against the page |
| `barcode` | text, Code 128 | an id a warehouse or archive scanner reads |
| `text` | visible text | *"Approved by Alice, 9 Dec 2026"* |
| `digital` | a certificate signature (`.pfx` in storage) | tamper evidence — the one type that proves the file was not changed |

A QR code is **data, not proof**: anyone can put one on a page. For tamper evidence, sign with `digital` and check with [`signature_search_digital_signatures`]({{< ref "total/mcp/tools-reference/signature-search-digital-signatures.md" >}}).

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| the extracted text is empty | a scanned PDF without a text layer | convert it to `tiff` with [`conversion_convert`]({{< ref "total/mcp/tools-reference/conversion-convert.md" >}}) and read that file: text in pictures is read with OCR |
| `Digital signature requires a certificate file.` | `type: digital` without `certificate` | put the `.pfx` in the documents folder and name it |
| the QR code covers the logo | default position | render the page and decide; for exact placement use the library |

## FAQ

**Can it read a QR code that was already on the invoice?** Yes — [`parser_extract_barcodes`]({{< ref "total/mcp/tools-reference/parser-extract-barcodes.md" >}}) decodes any barcode printed on a page. [`signature_search_qr_codes`]({{< ref "total/mcp/tools-reference/signature-search-qr-codes.md" >}}) finds the ones added as signatures.

**Does the certificate password travel to the model?** Yes: it is a tool argument, like every argument. Use a certificate you accept that for, or sign with a certificate in a library integration instead.

## Honest limits

* **Evaluation mode:** each bundled engine applies its own limits, and a pipeline collects them — a converted, redacted and watermarked file can carry a notice from each step. [Licensing]({{< ref "total/mcp/getting-started/licensing.md" >}}).
* **Scanned PDFs** without a text layer have no text for the parser or the redactor to find. The parser reads pictures with OCR: convert the scan to `tiff` with [`conversion_convert`]({{< ref "total/mcp/tools-reference/conversion-convert.md" >}}) first.
* **Docker only:** there is no `dnx` channel for Total ([why]({{< ref "total/net/mcp/_index.md" >}})).

## Related

* [Convert, then watermark]({{< ref "total/mcp/use-cases/convert-and-watermark-in-one-conversation.md" >}})
* [Compare, then redact]({{< ref "total/mcp/use-cases/compare-then-redact-before-sharing.md" >}})
* [Build a disclosure pack]({{< ref "total/mcp/use-cases/build-a-disclosure-pack-with-one-server.md" >}})
* [On-premise deployment]({{< ref "total/mcp/use-cases/on-premise-document-processing.md" >}})
* [Tools reference]({{< ref "total/mcp/tools-reference/_index.md" >}}) · [Licensing]({{< ref "total/mcp/getting-started/licensing.md" >}}) · [Troubleshooting & FAQ]({{< ref "total/mcp/troubleshooting-faq.md" >}}) · [All GroupDocs MCP servers]({{< ref "total/mcp/servers.md" >}})
* Questions: [Total forum](https://forum.groupdocs.com/c/total/)
