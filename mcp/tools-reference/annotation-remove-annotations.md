---
id: mcp-tool-annotation-remove-annotations
url: total/mcp/tools-reference/annotation-remove-annotations
title: annotation_remove_annotations
weight: 14
description: "The annotation_remove_annotations tool of the GroupDocs.Total MCP server: removes annotations by id, or all of them."
keywords: annotation_remove_annotations MCP tool, GroupDocs.Total MCP, remove PDF annotations AI agent, delete comments MCP
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.3
toc: True
---

`annotation_remove_annotations` removes annotations by id — `ids: "1,3,5"` — or **all of them** when `ids` is left out, and saves the document in place. Example prompt: *"Remove every review comment before we send this out."*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Annotation] Removes annotations from a document by ID and saves the result back to storage. Supports PDF, DOCX, XLSX, PPTX, and 50+ more document and image formats. Call get_annotations first to retrieve annotation IDs, then pass them here. Omit 'ids' to remove every annotation in the document. Call this tool whenever the user asks to delete, remove, or clear annotations. Do NOT pre-check whether files exist — pass the filename the user provided directly. Returns a saved-path message ('Removed N annotation(s) from <file>'). On failure, the response text starts with 'Annotation removal failed for' followed by the underlying exception type, message, and inner-exception chain.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `ids` | string | no | Comma-separated annotation IDs to remove, e.g. '1,3,5'. Omit to remove all. |
| `password` | string | no | Password for protected documents |

## Example call

```json
{
  "name": "annotation_remove_annotations",
  "arguments": {
    "file": {
      "filePath": "contract_annotated.pdf"
    },
    "ids": "1,3"
  }
}
```

## Result

`Removed 2 annotation(s) from contract_annotated.pdf`, then the saved path — the same file, overwritten. Unknown ids answer `IDs not found: ...` and nothing is removed. Unlicensed, the response starts with `[Evaluation mode] Output may include watermarks.`

Removing comments is not redaction: to blank annotation text in a copy and keep the original, use [`redaction_redact_annotations`]({{< ref "total/mcp/tools-reference/redaction-redact-annotations.md" >}}).

On failure the text starts with `Annotation removal failed for`, followed by the exception type and message.

**On the standalone server:** the GroupDocs.Annotation MCP server has this operation as [`remove_annotations`](/annotation/mcp/tools-reference/remove-annotations/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Remove every review comment before we send this out."*
* *"Delete annotations 1 and 3."*
* *"Clear the annotations from the draft."*
