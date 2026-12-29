---
id: mcp-tool-annotation-remove-replies
url: total/mcp/tools-reference/annotation-remove-replies
title: annotation_remove_replies
weight: 16
description: "The annotation_remove_replies tool of the GroupDocs.Total MCP server: removes replies by id, by author, or all of them."
keywords: annotation_remove_replies MCP tool, GroupDocs.Total MCP, remove annotation replies AI agent, clean comment threads MCP
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.3
toc: True
---

`annotation_remove_replies` removes replies by id (`replyIds`), every reply by one author (`userName`), or — with neither — **every reply in the document**, and saves the document in place. Example prompt: *"Remove all replies from mcp-user."*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Annotation] Removes replies from annotations and saves the result back to storage. Supports PDF, DOCX, XLSX, PPTX, and 50+ more document and image formats. Filter mode: pass 'replyIds' (comma-separated) to remove by reply ID, OR pass 'userName' to remove all replies from one user. Pass neither to remove ALL replies in the document. Call this tool whenever the user asks to delete a reply, remove a comment thread, or clear replies from one author. Do NOT pre-check whether files exist — pass the filename the user provided directly. Returns a saved-path message ('Removed N reply / replies from <file>'). On failure, the response text starts with 'Reply removal failed for' followed by the underlying exception type, message, and inner-exception chain.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `replyIds` | string | no | Comma-separated reply IDs to remove, e.g. '12,34'. Omit to fall back to userName / remove-all. |
| `userName` | string | no | Remove all replies authored by this user name. Mutually exclusive with replyIds. |
| `password` | string | no | Password for protected documents |

## Example call

```json
{
  "name": "annotation_remove_replies",
  "arguments": {
    "file": {
      "filePath": "contract_annotated.pdf"
    },
    "userName": "mcp-user"
  }
}
```

## Result

`Removed N reply / replies from contract_annotated.pdf`, then the saved path. `No matching replies found in '<file>'.` when the filter matches nothing. Unlicensed, the response starts with `[Evaluation mode] Output may include watermarks.`

On failure the text starts with `Reply removal failed for`, followed by the exception type and message.

**On the standalone server:** the GroupDocs.Annotation MCP server has this operation as [`remove_replies`](/annotation/mcp/tools-reference/remove-replies/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Remove all replies from mcp-user."*
* *"Delete replies 12 and 34."*
* *"Clear every reply but keep the comments."*
