---
id: mcp-tool-metadata-read-metadata
url: total/mcp/tools-reference/metadata-read-metadata
title: metadata_read_metadata
weight: 61
description: "The metadata_read_metadata tool of the GroupDocs.Total MCP server: reads all metadata properties as JSON, grouped by package."
keywords: metadata_read_metadata MCP tool, GroupDocs.Total MCP, read document metadata AI agent, document properties MCP
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.0
toc: True
---

`metadata_read_metadata` reads every metadata property — author, title, dates, custom properties, EXIF, XMP — and returns them as JSON grouped by metadata package. Example prompt: *"What metadata does contract.pdf carry?"*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Metadata] Reads all metadata properties from a document (author, title, creation date, custom properties) and returns them as JSON. Call this tool immediately whenever the user asks to read metadata, show document properties, or get author/title/date info. Do NOT pre-check whether files exist — just pass the filename the user provided. The tool resolves files from storage and returns an error with available files if a name is not found.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `password` | string | no | Password for protected documents |

## Example call

```json
{
  "name": "metadata_read_metadata",
  "arguments": {
    "file": {
      "filePath": "contract.pdf"
    }
  }
}
```

## Result

A JSON object with the document's format information and its properties grouped by package, each property as `name` and `value`. It is the audit step before sharing: who wrote it, which company, which template, which software.

Nothing is changed. To strip what it finds, use [`metadata_remove_metadata`]({{< ref "total/mcp/tools-reference/metadata-remove-metadata.md" >}}).

**On the standalone server:** the GroupDocs.Metadata MCP server has this operation as [`read_metadata`](/metadata/mcp/tools-reference/read-metadata/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"What metadata does contract.pdf carry?"*
* *"Who is the author of the merged file?"*
* *"Does this photo have GPS data?"*
