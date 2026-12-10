---
id: mcp-tool-annotation-add-reply
url: total/mcp/tools-reference/annotation-add-reply
title: annotation_add_reply
weight: 15
description: "The annotation_add_reply tool of the GroupDocs.Total MCP server: adds a reply to an annotation's comment thread."
keywords: annotation_add_reply MCP tool, GroupDocs.Total MCP, reply to PDF comment AI agent, annotation thread MCP
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.1
toc: True
---

`annotation_add_reply` adds a reply to an annotation's thread — the review conversation, kept in the document — and saves the document in place. Example prompt: *"Reply to comment 2: fixed in version 3."*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Annotation] Adds a reply to an existing annotation and saves the result back to storage. Supports PDF, DOCX, XLSX, PPTX, and 50+ more document and image formats. Call get_annotations first to retrieve the target annotation 'id'. Call this tool whenever the user asks to reply to an annotation, add a comment thread, or respond to a review note. Do NOT pre-check whether files exist — pass the filename the user provided directly. Returns a saved-path message ('Added reply to annotation <id> in <file>'). On failure, the response text starts with 'Reply add failed for' followed by the underlying exception type, message, and inner-exception chain.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `annotationId` | integer | yes | Annotation ID to reply to (from get_annotations) |
| `comment` | string | yes | Reply comment text |
| `userName` | string | no | Name of the user posting the reply. Defaults to 'mcp-user'. |
| `password` | string | no | Password for protected documents |

## Example call

```json
{
  "name": "annotation_add_reply",
  "arguments": {
    "file": {
      "filePath": "contract_annotated.pdf"
    },
    "annotationId": 2,
    "comment": "Fixed in version 3",
    "userName": "legal"
  }
}
```

## Result

`Added reply to annotation 2 in contract_annotated.pdf`, then the saved path. `userName` defaults to `mcp-user`. An unknown id answers `Annotation id <n> not found in '<file>'.` Unlicensed, the response starts with `[Evaluation mode] Output may include watermarks.`

On failure the text starts with `Reply add failed for`, followed by the exception type and message.

**On the standalone server:** the GroupDocs.Annotation MCP server has this operation as [`add_reply`](/annotation/mcp/tools-reference/add-reply/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Reply to comment 2: fixed in version 3."*
* *"Answer every open comment on page 1 with: see the new draft."*
* *"Add a reply as legal to the highlight on page 4."*
