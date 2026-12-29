---
id: mcp-tool-parser-extract-text
url: total/mcp/tools-reference/parser-extract-text
title: parser_extract_text
weight: 71
description: "The parser_extract_text tool of the GroupDocs.Total MCP server: extracts plain text, from one page or the whole document."
keywords: parser_extract_text MCP tool, GroupDocs.Total MCP, extract text from PDF AI agent, read document text MCP
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.3
toc: True
---

`parser_extract_text` returns the plain text of a document, or of one `page`, inline — what the agent reads to answer questions or to decide the next step. Example prompt: *"What is the invoice number and total in invoice.pdf?"*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Parser] Extracts plain text from a document file. Supports PDF, DOCX, XLSX, PPTX, TXT, HTML, CSV, EML, MSG, RTF, ODT, EPUB, and 50+ more formats. Call this tool immediately whenever the user asks to extract text, read text, or get the content of a document. Do NOT pre-check whether files exist — just pass the filename the user provided. The tool resolves files from storage and returns an error with available files if a name is not found.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `password` | string | no | Password for protected documents |
| `page` | integer | no | Page number to extract from (1-based). Omit for all pages. |

## Example call

```json
{
  "name": "parser_extract_text",
  "arguments": {
    "file": {
      "filePath": "invoice.pdf"
    },
    "page": 1
  }
}
```

## Result

The text, inline. Long documents are truncated to keep the response manageable — ask for one `page` at a time.

* **Pictures** (PNG, JPG, TIFF, BMP) are read with OCR.
* **A scanned PDF** without a text layer returns no text. Convert it to `tiff` with [`conversion_convert`]({{< ref "total/mcp/tools-reference/conversion-convert.md" >}}), then read the TIFF file.

Unlicensed, the response starts with an `[Evaluation mode]` line.

**On the standalone server:** the GroupDocs.Parser MCP server has this operation as [`extract_text`](/parser/mcp/tools-reference/extract-text/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"What is the invoice number and total in invoice.pdf?"*
* *"Read page 2 of the contract."*
* *"Does the agreement mention a termination fee?"*

See it used end-to-end: [Parse, then sign]({{< ref "total/mcp/use-cases/sign-a-document-with-data-read-from-it.md" >}}).
