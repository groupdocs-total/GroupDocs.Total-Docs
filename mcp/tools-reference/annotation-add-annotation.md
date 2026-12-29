---
id: mcp-tool-annotation-add-annotation
url: total/mcp/tools-reference/annotation-add-annotation
title: annotation_add_annotation
weight: 11
description: "The annotation_add_annotation tool of the GroupDocs.Total MCP server: adds a text field, area, point, arrow, highlight, underline or strikeout annotation."
keywords: annotation_add_annotation MCP tool, GroupDocs.Total MCP, annotate PDF with AI agent, add comment to document MCP
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.3
toc: True
---

`annotation_add_annotation` adds one annotation — `textfield`, `area`, `point`, `arrow`, `highlight`, `underline` or `strikeout` — at a page position and saves a copy named `<name>_annotated.<ext>`. Example prompt: *"Add a note on page 2 of contract.pdf: check the payment terms."*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Annotation] Adds an annotation to a document and saves the annotated file as '<name>_annotated.<ext>'. Supported types: textfield, area, point, arrow, highlight, underline, strikeout. Supports PDF, DOCX, XLSX, PPTX, and 50+ more document and image formats. Call this tool whenever the user asks to annotate, comment, highlight, underline, strikeout, or mark up a document. Do NOT pre-check whether files exist — pass the filename the user provided directly. The tool resolves files from storage and returns an error with available files if a name is not found. Returns a saved-path message ('Added <type> annotation to <file> on page <n>') with the download URL or storage path. On failure, the response text starts with 'Annotation failed for' followed by the underlying exception type, message, and inner-exception chain.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `type` | string | yes | Annotation type: textfield, area, point, arrow, highlight, underline, strikeout |
| `text` | string | yes | Annotation text or comment |
| `page` | integer | no | Page number (1-based) |
| `x` | integer | no | X position (document coordinates) |
| `y` | integer | no | Y position (document coordinates) |
| `password` | string | no | Password for protected documents |

## Example call

```json
{
  "name": "annotation_add_annotation",
  "arguments": {
    "file": {
      "filePath": "contract.pdf"
    },
    "type": "textfield",
    "text": "Check the payment terms",
    "page": 2,
    "x": 100,
    "y": 120
  }
}
```

## Result

A message such as `Added textfield annotation to contract.pdf on page 2`, then the saved path of `contract_annotated.pdf`. The tool never overwrites: if the name is taken it writes `<name> (1).<ext>`, and the response names the file it wrote. Unlicensed, the response starts with `[Evaluation mode] Output may include watermarks.`

`x` and `y` are document coordinates (default 100, 100). To find what is already there, call [`annotation_get_annotations`]({{< ref "total/mcp/tools-reference/annotation-get-annotations.md" >}}).

On failure the text starts with `Annotation failed for`, followed by the exception type and message.

**On the standalone server:** the GroupDocs.Annotation MCP server has this operation as [`add_annotation`](/annotation/mcp/tools-reference/add-annotation/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Add a note on page 2 of contract.pdf: check the payment terms."*
* *"Highlight the top of page 1 and say why."*
* *"Mark the old clause on page 3 with a strikeout."*
