---
id: mcp-tool-signature-search-text-signatures
url: total/mcp/tools-reference/signature-search-text-signatures
title: signature_search_text_signatures
weight: 93
description: "The signature_search_text_signatures tool of the GroupDocs.Total MCP server: finds text signatures, optionally filtered by their text."
keywords: signature_search_text_signatures MCP tool, GroupDocs.Total MCP, find text signature PDF AI agent
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.1
toc: True
---

`signature_search_text_signatures` finds text signatures in a document, optionally only those that contain `text`. Example prompt: *"Who approved this document?"*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Signature] Searches a document for embedded text signatures (stamps, labels, native text annotations) and returns each signature's text content, page, position, and implementation type. Supports PDF, DOCX, XLSX, PPTX, and 30+ more document formats. Optionally filters to signatures whose text contains a specific string. Note: this searches for signature objects — to search for arbitrary text inside document content use a text-extraction tool instead. Do NOT pre-check whether the file exists — pass the filename the user provided directly. Returns a JSON object with `found` (count) and `signatures` (array with `page`, `text`, `implementation`, `left`, `top`, `width`, `height` per signature). On failure, the response text starts with 'Text signature search failed for' followed by the underlying exception type, message, and inner-exception chain.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `text` | string | no | Return only text signatures whose content contains this string. Omit to return all text signatures. |
| `password` | string | no | Password for protected documents. |

## Example call

```json
{
  "name": "signature_search_text_signatures",
  "arguments": {
    "file": {
      "filePath": "contract_signed.pdf"
    },
    "text": "Approved"
  }
}
```

## Result

A JSON object with `found` and `signatures` — page, text and position of each. `No text signatures matching '<text>' found in '<file>'.` when there are none.

On failure the text starts with `Text signature search failed for`.

**On the standalone server:** the GroupDocs.Signature MCP server has this operation as [`search_text_signatures`](/signature/mcp/tools-reference/search-text-signatures/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Who approved this document?"*
* *"Find text signatures that mention Alice."*
