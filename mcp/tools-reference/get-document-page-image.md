---
id: mcp-tool-get-document-page-image
url: total/mcp/tools-reference/get-document-page-image
title: get_document_page_image
weight: 2
description: "The get_document_page_image tool of the GroupDocs.Total MCP server: renders up to 5 pages as PNG images returned inline (Viewer engine)."
keywords: get_document_page_image MCP tool, GroupDocs.Total MCP, render document page AI agent, PDF page preview MCP, document page to PNG
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.1
toc: True
---

`get_document_page_image` renders pages as PNG images and returns them **inline**, so a client that shows images (Claude Desktop, VS Code) puts the page in front of you — and a vision-capable model can look at it. Backed by the GroupDocs.Viewer engine. Example prompt: *"Show me page 1 of the watermarked file."*

**Tool description (as the AI agent sees it):**

> Renders one or more document pages as PNG images and returns them INLINE so AI clients can display them directly. Backed by GroupDocs.Viewer — supports 170+ formats including PDF, DOCX, XLSX, PPTX, ODT, JPEG, PNG, TIFF, CAD, EPUB, and more. Pass 'pages' as a comma-separated list (e.g. '1,3,5') or a range ('1-3'); omit to render only page 1. Use whenever the user asks to preview, show, render, view, or visualise document pages. Maximum 5 pages per call to stay under MCP client message size limits; batch further pages in additional calls. Do NOT pre-check whether files exist — pass the filename the user provided directly. Returns a CallToolResult with one TextContentBlock summary followed by one ImageContentBlock per rendered page. On failure, the response contains a single TextContentBlock starting with 'Preview generation failed for' and IsError=true.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `pages` | string | no | Pages to render, e.g. '1,3,5' or '1-3'. Omit for page 1 only. |
| `password` | string | no | Password for protected documents |

## Example call

```json
{
  "name": "get_document_page_image",
  "arguments": {
    "file": {
      "filePath": "contract_watermarked.pdf"
    },
    "pages": "1-2"
  }
}
```

## Result

One text block naming the rendered pages, then one image block (PNG) per page. Nothing is written to storage.

* `pages` takes a list (`"1,3,5"`) or a range (`"1-3"`); omitted, only page 1 is rendered.
* **At most 5 pages per call**, to stay under client message-size limits — ask for more pages in further calls.
* It is the check at the end of every pipeline on this site: did the watermark land, is the black box over the right paragraph.

On failure the response is a single text block starting with `Preview generation failed for`, with `isError: true`.

**On the standalone server:** the GroupDocs.Viewer MCP server has this operation as [`render_page`](/viewer/mcp/tools-reference/render-page/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Show me page 1 of the watermarked file."*
* *"Preview pages 1 to 3 of the redacted contract."*
* *"What does the signature page look like now?"*

See it used end-to-end: [Convert, then watermark]({{< ref "total/mcp/use-cases/convert-and-watermark-in-one-conversation.md" >}}) · [Build a disclosure pack]({{< ref "total/mcp/use-cases/build-a-disclosure-pack-with-one-server.md" >}}).
