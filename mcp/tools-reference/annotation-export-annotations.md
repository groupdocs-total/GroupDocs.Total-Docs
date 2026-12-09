---
id: mcp-tool-annotation-export-annotations
url: total/mcp/tools-reference/annotation-export-annotations
title: annotation_export_annotations
weight: 18
description: "The annotation_export_annotations tool of the GroupDocs.Total MCP server: exports a document's annotations to an XML file."
keywords: annotation_export_annotations MCP tool, GroupDocs.Total MCP, export PDF annotations XML, archive review comments MCP
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.0
toc: True
---

`annotation_export_annotations` writes a document's annotations to `<name>.annotations.xml` — an archive of the review, or the input for [`annotation_import_annotations`]({{< ref "total/mcp/tools-reference/annotation-import-annotations.md" >}}). Example prompt: *"Export the comments of contract_annotated.pdf."*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Annotation] Extracts annotations from a document and saves them as an XML file (suitable for re-import via import_annotations). Supports PDF, DOCX, XLSX, PPTX, and 50+ more document and image formats. Call this tool whenever the user asks to export, extract, serialize, or save annotations to XML. Do NOT pre-check whether files exist — pass the filename the user provided directly. Returns a saved-path message ('Exported N annotation(s) from <file> to <name>.annotations.xml'). On failure, the response text starts with 'Annotation export failed for' followed by the underlying exception type, message, and inner-exception chain.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `password` | string | no | Password for protected documents |

## Example call

```json
{
  "name": "annotation_export_annotations",
  "arguments": {
    "file": {
      "filePath": "contract_annotated.pdf"
    }
  }
}
```

## Result

`Exported N annotation(s) from contract_annotated.pdf to contract_annotated.annotations.xml`, then the saved path. An existing XML of that name is replaced. `No annotations found in '<file>'.` when there is nothing to export.

On failure the text starts with `Annotation export failed for`, followed by the exception type and message.

**On the standalone server:** the GroupDocs.Annotation MCP server has this operation as [`export_annotations`](/annotation/mcp/tools-reference/export-annotations/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Export the comments of contract_annotated.pdf."*
* *"Save the review annotations as XML before we clean the file."*
