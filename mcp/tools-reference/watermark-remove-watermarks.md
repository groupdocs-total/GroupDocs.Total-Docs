---
id: mcp-tool-watermark-remove-watermarks
url: total/mcp/tools-reference/watermark-remove-watermarks
title: watermark_remove_watermarks
weight: 103
description: "The watermark_remove_watermarks tool of the GroupDocs.Total MCP server: removes watermarks by text, or all of them."
keywords: watermark_remove_watermarks MCP tool, GroupDocs.Total MCP, remove watermark AI agent, delete watermark PDF MCP
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.1
toc: True
---

`watermark_remove_watermarks` removes watermarks whose text contains `text` (case-insensitive) — or every watermark — and saves `<name>_unwatermarked.<ext>`. Example prompt: *"Remove the DRAFT watermark from the final version."*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Watermark] Removes watermarks from a document and saves the cleaned file to storage as '<name>_unwatermarked.<ext>'. Supports PDF, DOCX, XLSX, PPTX, and 50+ more document and image formats. Filter mode: pass 'text' to remove only watermarks whose text contains this string; omit to remove ALL watermarks found by Search(). Call this tool whenever the user asks to remove a watermark, strip watermarks, clean / unstamp a document, or remove a specific tagged watermark. Do NOT pre-check whether files exist — pass the filename the user provided directly. Returns a saved-path message ('Removed N watermark(s) from <file>'). On failure, the response text starts with 'Watermark removal failed for' followed by the underlying exception type, message, and inner-exception chain.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `text` | string | no | Remove only watermarks whose text contains this string (case-insensitive). Omit to remove every watermark in the document. |
| `password` | string | no | Password for protected documents |

## Example call

```json
{
  "name": "watermark_remove_watermarks",
  "arguments": {
    "file": {
      "filePath": "final.pdf"
    },
    "text": "DRAFT"
  }
}
```

## Result

`Removed 1 watermark(s) from 'final.pdf' (filter: 'DRAFT')`, then the saved path of `final_unwatermarked.pdf`. `No watermarks matching 'DRAFT' found in '<file>'.` when nothing matches. The tool never overwrites: if the name is taken it writes `<name> (1).<ext>`, and the response names the file it wrote. Unlicensed, the response starts with `[Evaluation mode] Output may include watermarks.`

On failure the text starts with `Watermark removal failed for`, followed by the exception type and message.

**On the standalone server:** the GroupDocs.Watermark MCP server has this operation as [`remove_watermarks`](/watermark/mcp/tools-reference/remove-watermarks/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Remove the DRAFT watermark from the final version."*
* *"Strip all watermarks from report.pdf."*
