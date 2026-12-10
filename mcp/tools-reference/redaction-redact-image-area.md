---
id: mcp-tool-redaction-redact-image-area
url: total/mcp/tools-reference/redaction-redact-image-area
title: redaction_redact_image_area
weight: 82
description: "The redaction_redact_image_area tool of the GroupDocs.Total MCP server: blacks out a rectangle on a page."
keywords: redaction_redact_image_area MCP tool, GroupDocs.Total MCP, redact area of PDF AI agent, black out region MCP
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.1
toc: True
---

`redaction_redact_image_area` paints a filled box over a rectangle — a signature, a photo, a stamp — and saves `<name>_redacted.<ext>`. Example prompt: *"Black out the signature block at the bottom of page 1."*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Redaction] Covers a rectangular area of a document page with a solid-color box, permanently hiding image content (e.g. faces, signatures, stamps). Coordinates are in pixels from the top-left corner of the page. Call this tool whenever the user asks to hide, cover, or black out an image area or region in a document. Do NOT pre-check whether files exist — just pass the filename the user provided. The tool resolves files from storage and returns an error with available files if a name is not found.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `x` | integer | yes | X coordinate (pixels) of the top-left corner of the area to redact |
| `y` | integer | yes | Y coordinate (pixels) of the top-left corner of the area to redact |
| `width` | integer | yes | Width (pixels) of the area to redact |
| `height` | integer | yes | Height (pixels) of the area to redact |
| `color` | string | no | Fill color for the redaction box — named color (e.g. 'Black', 'Red') or hex (e.g. '#FF0000'). Default: 'Black' |
| `password` | string | no | Password for protected documents |

## Example call

```json
{
  "name": "redaction_redact_image_area",
  "arguments": {
    "file": {
      "filePath": "scan.pdf"
    },
    "x": 50,
    "y": 700,
    "width": 220,
    "height": 60
  }
}
```

## Result

`Image area redacted at (50,700) size 220×60 with Black (status: Applied)`, then the saved path of `scan_redacted.pdf`. `color` takes a name (`Black`, `Red`) or hex (`#FF0000`). Unlicensed, the response starts with `[Evaluation mode] Output may include watermarks.`

Coordinates are pixels from the top-left corner. Render the page with [`get_document_page_image`]({{< ref "total/mcp/tools-reference/get-document-page-image.md" >}}) first so the agent can see where the box goes, and again afterwards to check it.

On failure the text starts with `Image area redaction failed:`.

**On the standalone server:** the GroupDocs.Redaction MCP server has this operation as [`redact_image_area`](/redaction/mcp/tools-reference/redact-image-area/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Black out the signature block at the bottom of page 1."*
* *"Cover the photo on the ID scan."*
