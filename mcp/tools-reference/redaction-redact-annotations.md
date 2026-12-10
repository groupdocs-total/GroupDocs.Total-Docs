---
id: mcp-tool-redaction-redact-annotations
url: total/mcp/tools-reference/redaction-redact-annotations
title: redaction_redact_annotations
weight: 83
description: "The redaction_redact_annotations tool of the GroupDocs.Total MCP server: redacts or deletes annotations that match a regular expression."
keywords: redaction_redact_annotations MCP tool, GroupDocs.Total MCP, redact PDF comments AI agent, remove annotation text MCP
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.1
toc: True
---

`redaction_redact_annotations` replaces the text of annotations that match a pattern — or, with `deleteAll: true`, deletes them — and saves `<name>_redacted.<ext>`. Example prompt: *"Redact every reviewer comment that names a person."*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Redaction] Redacts or deletes annotations (comments, sticky notes, highlights) in a document and saves the result to storage. Can replace matching annotation text with a placeholder, or delete annotations entirely. Call this tool whenever the user asks to redact, remove, hide, or clean up comments or annotations in a document. Do NOT pre-check whether files exist — just pass the filename the user provided. The tool resolves files from storage and returns an error with available files if a name is not found.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `pattern` | string | no | Regex pattern to match annotations. Omit to target all annotations. |
| `replacement` | string | no | Replacement text for matched annotation content. Ignored when deleteAll is true (default: '[REDACTED]') |
| `deleteAll` | boolean | no | When true, deletes matched annotations entirely instead of replacing their text (default: false) |
| `password` | string | no | Password for protected documents |

## Example call

```json
{
  "name": "redaction_redact_annotations",
  "arguments": {
    "file": {
      "filePath": "contract_annotated.pdf"
    },
    "pattern": "Alice|Bob",
    "replacement": "[REDACTED]"
  }
}
```

## Result

`Annotations ... (status: Applied)`, then the saved path. Without `pattern` every annotation is targeted. Unlicensed, the response starts with `[Evaluation mode] Output may include watermarks.`

On failure the text starts with `Annotation redaction failed:`.

**On the standalone server:** the GroupDocs.Redaction MCP server has this operation as [`redact_annotations`](/redaction/mcp/tools-reference/redact-annotations/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Redact every reviewer comment that names a person."*
* *"Delete all annotations from the copy we send out."*
