---
id: mcp-tool-watermark-add-watermark
url: total/mcp/tools-reference/watermark-add-watermark
title: watermark_add_watermark
weight: 101
description: "The watermark_add_watermark tool of the GroupDocs.Total MCP server: adds a text watermark with font size and rotation."
keywords: watermark_add_watermark MCP tool, GroupDocs.Total MCP, add watermark AI agent, watermark PDF MCP
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.1
toc: True
---

`watermark_add_watermark` stamps a text watermark — `CONFIDENTIAL`, `DRAFT`, a case number — across the pages and saves `<name>_watermarked.<ext>`. `fontSize` defaults to 36 and `rotation` to -45 degrees. Example prompt: *"Watermark contract.pdf with CONFIDENTIAL."*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Watermark] Adds a text watermark to a document and saves the watermarked file to storage. Call this tool immediately whenever the user asks to add a watermark, stamp text onto a document, or mark a document as draft/confidential. Do NOT pre-check whether files exist — just pass the filename the user provided. The tool resolves files from storage and returns an error with available files if a name is not found.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `text` | string | yes | Watermark text to add |
| `fontSize` | integer | no | Font size (default 36) |
| `rotation` | integer | no | Rotation angle in degrees (default -45) |
| `password` | string | no | Password for protected documents |

## Example call

```json
{
  "name": "watermark_add_watermark",
  "arguments": {
    "file": {
      "filePath": "contract.pdf"
    },
    "text": "CONFIDENTIAL"
  }
}
```

## Result

`Added text watermark 'CONFIDENTIAL' to 'contract.pdf'`, then the saved path of `contract_watermarked.pdf`. The tool never overwrites: if the name is taken it writes `<name> (1).<ext>`, and the response names the file it wrote. Unlicensed, the response starts with `[Evaluation mode] Output may include watermarks.`

Check it visually with [`get_document_page_image`]({{< ref "total/mcp/tools-reference/get-document-page-image.md" >}}).

**On the standalone server:** the GroupDocs.Watermark MCP server has this operation as [`add_watermark`](/watermark/mcp/tools-reference/add-watermark/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Watermark contract.pdf with CONFIDENTIAL."*
* *"Add DRAFT across every page, smaller and horizontal."*
* *"Stamp the case number on the disclosure pack."*

See it used end-to-end: [Convert, then watermark]({{< ref "total/mcp/use-cases/convert-and-watermark-in-one-conversation.md" >}}) · [Build a disclosure pack]({{< ref "total/mcp/use-cases/build-a-disclosure-pack-with-one-server.md" >}}).
