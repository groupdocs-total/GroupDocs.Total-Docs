---
id: mcp-tool-annotation-get-annotations
url: total/mcp/tools-reference/annotation-get-annotations
title: annotation_get_annotations
weight: 12
description: "The annotation_get_annotations tool of the GroupDocs.Total MCP server: lists annotations as JSON - id, type, message, page, box, user, replies."
keywords: annotation_get_annotations MCP tool, GroupDocs.Total MCP, list PDF annotations AI agent, read document comments MCP
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.3
toc: True
---

`annotation_get_annotations` lists every annotation in a document — the `id` you need for updates, removals and replies, plus type, message, page, box, author and replies. Example prompt: *"List the review comments in contract_annotated.pdf."*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Annotation] Lists all annotations in a document as JSON. Supports PDF, DOCX, XLSX, PPTX, and 50+ more document and image formats. Each entry includes 'id' (use this with remove_annotations / update_annotation / add_reply), 'type', 'message', 'page' (1-based), bounding box, user, and replies. Call this tool first whenever the user asks to list, show, inspect, or review annotations or comments. Do NOT pre-check whether files exist — pass the filename the user provided directly. Returns a JSON object with `found` (count) and `annotations` (array). On failure, the response text starts with 'Annotation lookup failed for' followed by the underlying exception type, message, and inner-exception chain.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `password` | string | no | Password for protected documents |

## Example call

```json
{
  "name": "annotation_get_annotations",
  "arguments": {
    "file": {
      "filePath": "contract_annotated.pdf"
    }
  }
}
```

## Result

A JSON object with `found` (the count) and `annotations` (an array). Each entry carries `id`, `type`, `message`, `page` (1-based), the bounding box, the user and its replies. A document without annotations answers `No annotations found in '<file>'.`

On failure the text starts with `Annotation lookup failed for`, followed by the exception type and message.

**On the standalone server:** the GroupDocs.Annotation MCP server has this operation as [`get_annotations`](/annotation/mcp/tools-reference/get-annotations/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"List the review comments in contract_annotated.pdf."*
* *"Who commented on page 3?"*
* *"Are there any annotations left in the final version?"*
