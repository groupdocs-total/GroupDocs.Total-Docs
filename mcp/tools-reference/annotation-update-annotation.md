---
id: mcp-tool-annotation-update-annotation
url: total/mcp/tools-reference/annotation-update-annotation
title: annotation_update_annotation
weight: 13
description: "The annotation_update_annotation tool of the GroupDocs.Total MCP server: changes an annotation's message or box by id."
keywords: annotation_update_annotation MCP tool, GroupDocs.Total MCP, edit PDF annotation AI agent, update document comment MCP
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.3
toc: True
---

`annotation_update_annotation` changes an existing annotation's message, position or size by `id` and **saves the document in place**. Parameters you leave out keep their current value. Example prompt: *"Change comment 2 to say: approved by legal."*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Annotation] Updates an existing annotation's message and/or bounding box, then saves the result back to storage. Supports PDF, DOCX, XLSX, PPTX, and 50+ more document and image formats. Call get_annotations first to retrieve the annotation 'id' and current values. Pass any subset of message/x/y/width/height — omitted parameters keep their current value. Call this tool whenever the user asks to edit, modify, move, or resize an existing annotation. Do NOT pre-check whether files exist — pass the filename the user provided directly. Returns a saved-path message ('Updated annotation <id> in <file>'). On failure, the response text starts with 'Annotation update failed for' followed by the underlying exception type, message, and inner-exception chain.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `id` | integer | yes | Annotation ID to update (from get_annotations) |
| `message` | string | no | New message/comment text. Omit to keep current. |
| `x` | integer | no | New X position. Omit to keep current. |
| `y` | integer | no | New Y position. Omit to keep current. |
| `width` | integer | no | New width. Omit to keep current. |
| `height` | integer | no | New height. Omit to keep current. |
| `password` | string | no | Password for protected documents |

## Example call

```json
{
  "name": "annotation_update_annotation",
  "arguments": {
    "file": {
      "filePath": "contract_annotated.pdf"
    },
    "id": 2,
    "message": "Approved by legal"
  }
}
```

## Result

`Updated annotation 2 in contract_annotated.pdf`, then the saved path — the same file, overwritten. An unknown id answers `Annotation id <n> not found in '<file>'.` with a hint to call [`annotation_get_annotations`]({{< ref "total/mcp/tools-reference/annotation-get-annotations.md" >}}) first. Unlicensed, the response starts with `[Evaluation mode] Output may include watermarks.`

On failure the text starts with `Annotation update failed for`, followed by the exception type and message.

**On the standalone server:** the GroupDocs.Annotation MCP server has this operation as [`update_annotation`](/annotation/mcp/tools-reference/update-annotation/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Change comment 2 to say: approved by legal."*
* *"Move annotation 5 down by 50 points."*
* *"Make the highlight on page 1 wider."*
