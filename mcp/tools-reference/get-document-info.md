---
id: mcp-tool-get-document-info
url: total/mcp/tools-reference/get-document-info
title: get_document_info
weight: 1
description: "The get_document_info tool of the GroupDocs.Total MCP server: returns file type, page count and size of any document (Parser engine, 170+ formats)."
keywords: get_document_info MCP tool, GroupDocs.Total MCP, document info MCP, page count AI agent, file type check
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.1
toc: True
---

`get_document_info` answers *what is this file and how many pages does it have* for any of 170+ formats, without changing anything. It is backed by the GroupDocs.Parser engine and replaces the per-product document-info tools. Example prompt: *"How many pages does contract.docx have?"*

**Tool description (as the AI agent sees it):**

> Returns basic information about ANY document: file type, page count, and size as JSON. Backed by GroupDocs.Parser — supports 170+ formats including PDF, DOCX, XLSX, PPTX, ODT, JPEG, PNG, TIFF, CAD, EPUB, EML, MSG, and more. Use this as the first call when the user asks 'what is this file?' or 'how many pages?' before invoking format-specific tools. Do NOT pre-check whether files exist — pass the filename the user provided directly. Returns a JSON object with `fileName`, `fileType` (extension), `fileTypeName` (human-readable), `pageCount`, `size`. On failure, the response text starts with 'Document-info lookup failed for' followed by the underlying exception type, message, and inner-exception chain.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `password` | string | no | Password for protected documents |

## Example call

```json
{
  "name": "get_document_info",
  "arguments": {
    "file": {
      "filePath": "contract.docx"
    }
  }
}
```

## Result

A JSON object:

```json
{
  "fileName": "contract.docx",
  "fileType": ".docx",
  "fileTypeName": "...",
  "pageCount": 4,
  "size": 48213
}
```

`size` is in bytes. Use it before a split, a page-image call or a redaction by coordinates, so the agent never asks for page 12 of a four-page file.

On failure the text starts with `Document-info lookup failed for`, followed by the exception type and message.

**On the standalone server:** the GroupDocs.Parser MCP server has this operation as [`get_document_info`](/parser/mcp/tools-reference/get-document-info/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"How many pages does contract.docx have?"*
* *"What kind of file is scan-0042?"*
* *"Check these three files before you merge them."*
