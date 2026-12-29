---
id: mcp-tool-annotation-import-annotations
url: total/mcp/tools-reference/annotation-import-annotations
title: annotation_import_annotations
weight: 17
description: "The annotation_import_annotations tool of the GroupDocs.Total MCP server: imports annotations from an XML export or another annotated document."
keywords: annotation_import_annotations MCP tool, GroupDocs.Total MCP, import annotations XML AI agent, copy comments between documents MCP
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.3
toc: True
---

`annotation_import_annotations` copies annotations into a document from `source` — an XML file written by [`annotation_export_annotations`]({{< ref "total/mcp/tools-reference/annotation-export-annotations.md" >}}) or another annotated document — and saves the target in place. Example prompt: *"Apply the review comments from draft.annotations.xml to final.pdf."*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Annotation] Imports annotations from another source (an XML annotations file or an annotated document) and saves the merged document back to storage. Supports PDF, DOCX, XLSX, PPTX, and 50+ more document and image formats for the target. Source must be either an XML file produced by export_annotations, or another annotated document of the same engine format. Call this tool whenever the user asks to import, merge, or apply annotations from one document to another. Do NOT pre-check whether files exist — pass the filenames the user provided directly. Returns a saved-path message ('Imported annotations from <source> into <file>'). On failure, the response text starts with 'Annotation import failed for' followed by the underlying exception type, message, and inner-exception chain.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `source` | object | yes | Source file containing annotations to import — an XML file (.xml) or an annotated document (.pdf, .docx, etc.). — [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `password` | string | no | Password for protected target documents |

## Example call

```json
{
  "name": "annotation_import_annotations",
  "arguments": {
    "file": {
      "filePath": "final.pdf"
    },
    "source": {
      "filePath": "draft.annotations.xml"
    }
  }
}
```

## Result

`Imported annotations from draft.annotations.xml into final.pdf`, then the saved path — the target, overwritten. Unlicensed, the response starts with `[Evaluation mode] Output may include watermarks.`

On failure the text starts with `Annotation import failed for`, followed by the exception type and message.

**On the standalone server:** the GroupDocs.Annotation MCP server has this operation as [`import_annotations`](/annotation/mcp/tools-reference/import-annotations/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Apply the review comments from draft.annotations.xml to final.pdf."*
* *"Copy the annotations from the reviewed copy into the clean one."*
