---
id: mcp-tool-conversion-get-supported-formats
url: total/mcp/tools-reference/conversion-get-supported-formats
title: conversion_get_supported_formats
weight: 32
description: "The conversion_get_supported_formats tool of the GroupDocs.Total MCP server: lists every format a document can be converted to."
keywords: conversion_get_supported_formats MCP tool, GroupDocs.Total MCP, supported conversion formats MCP, what can I convert to
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.0
toc: True
---

`conversion_get_supported_formats` lists every format a given document can be converted to, so the agent checks before it converts. Example prompt: *"What can I convert drawing.dwg to?"*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Conversion] Lists every output format the document can be converted TO via ConversionConvert. Returns the source format plus the full list of viable target extensions (pdf, docx, xlsx, pptx, html, jpg, png, …). Use BEFORE ConversionConvert when the user asks 'what can I convert this to?' or to validate a target extension is supported. Do NOT pre-check whether files exist — pass the filename the user provided directly. Returns a JSON object with `source` (extension), `count`, and `targets` (array of supported target extensions). On failure, the response text starts with 'Supported-formats lookup failed for' followed by the underlying exception type, message, and inner-exception chain.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |

## Example call

```json
{
  "name": "conversion_get_supported_formats",
  "arguments": {
    "file": {
      "filePath": "contract.docx"
    }
  }
}
```

## Result

A JSON object with `source` (the input extension), `count` and `targets` — the target extensions, such as `pdf`, `docx`, `html`, `png`.

It is the same list [`conversion_convert`]({{< ref "total/mcp/tools-reference/conversion-convert.md" >}}) checks `format` against, so a target that is not in it fails.

On failure the text starts with `Supported-formats lookup failed for`, followed by the exception type and message.

**On the standalone server:** the GroupDocs.Conversion MCP server has this operation as [`get_supported_formats`](/conversion/mcp/tools-reference/get-supported-formats/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"What can I convert drawing.dwg to?"*
* *"Can this spreadsheet become a PDF?"*
