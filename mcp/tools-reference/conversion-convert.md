---
id: mcp-tool-conversion-convert
url: total/mcp/tools-reference/conversion-convert
title: conversion_convert
weight: 31
description: "The conversion_convert tool of the GroupDocs.Total MCP server: converts a document to another format - PDF, DOCX, XLSX, PPTX, HTML, PNG and more."
keywords: conversion_convert MCP tool, GroupDocs.Total MCP, convert document AI agent, DOCX to PDF MCP, file format conversion
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.0
toc: True
---

`conversion_convert` converts a document to another format — `pdf`, `docx`, `xlsx`, `pptx`, `html`, `png`, `jpg`, `csv`, `txt`, `rtf`, or any other target the engine offers for that input — and saves it next to the source with the new extension. Example prompt: *"Convert contract.docx to PDF."*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Conversion] Converts a document to a different format and saves the result to storage. Supports PDF, DOCX, XLSX, PPTX, HTML, PNG, JPG, and 50+ more formats. Call this tool immediately whenever the user asks to convert, change format, export, or save as a different file type. Do NOT pre-check whether files exist — just pass the filenames the user provided. The tool resolves files from storage and returns an error with available files if a name is not found.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `format` | string | yes | Target format: pdf, docx, xlsx, pptx, html, png, jpg, csv, txt, rtf |
| `password` | string | no | Password for protected documents |

## Example call

```json
{
  "name": "conversion_convert",
  "arguments": {
    "file": {
      "filePath": "contract.docx"
    },
    "format": "pdf"
  }
}
```

## Result

`Converted 'contract.docx' to PDF`, then the saved path of `contract.pdf`. The tool never overwrites: if the name is taken it writes `<name> (1).<ext>`, and the response names the file it wrote. An impossible pair answers `Format 'xyz' is not supported for '.ext' input.` — check first with [`conversion_get_supported_formats`]({{< ref "total/mcp/tools-reference/conversion-get-supported-formats.md" >}}).

Unlicensed, the response starts with `[Evaluation mode] Output may be limited and include watermarks.`

Conversion is usually the first step of a pipeline: most tools work best on PDF — [Convert, then watermark]({{< ref "total/mcp/use-cases/convert-and-watermark-in-one-conversation.md" >}}).

**On the standalone server:** the GroupDocs.Conversion MCP server has this operation as [`convert`](/conversion/mcp/tools-reference/convert/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Convert contract.docx to PDF."*
* *"Save the spreadsheet as CSV."*
* *"Turn every Word file in the folder into PDF, then watermark them."*

See it used end-to-end: [Convert, then watermark]({{< ref "total/mcp/use-cases/convert-and-watermark-in-one-conversation.md" >}}).
