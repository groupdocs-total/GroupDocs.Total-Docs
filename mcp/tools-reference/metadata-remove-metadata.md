---
id: mcp-tool-metadata-remove-metadata
url: total/mcp/tools-reference/metadata-remove-metadata
title: metadata_remove_metadata
weight: 62
description: "The metadata_remove_metadata tool of the GroupDocs.Total MCP server: removes all metadata and saves a clean copy."
keywords: metadata_remove_metadata MCP tool, GroupDocs.Total MCP, remove metadata AI agent, strip document properties MCP
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.0
toc: True
---

`metadata_remove_metadata` removes **all** metadata and saves a clean copy, `<name>_clean.<ext>` — the last step before a document leaves the building. Example prompt: *"Strip the metadata from the disclosure pack."*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Metadata] Removes all metadata from a document and saves the cleaned file to storage. Call this tool immediately whenever the user asks to remove metadata, strip properties, or clean a document before sharing. Do NOT pre-check whether files exist — just pass the filename the user provided. The tool resolves files from storage and returns an error with available files if a name is not found.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `password` | string | no | Password for protected documents |

## Example call

```json
{
  "name": "metadata_remove_metadata",
  "arguments": {
    "file": {
      "filePath": "pack.pdf"
    }
  }
}
```

## Result

`Removed N metadata package(s) from 'pack.pdf'`, then the saved path of `pack_clean.pdf`. The tool never overwrites: if the name is taken it writes `<name> (1).<ext>`, and the response names the file it wrote. Unlicensed, the response starts with `[Evaluation mode] Output may include watermarks.`

To erase only some fields (`Author`, `Company`), use [`redaction_erase_metadata`]({{< ref "total/mcp/tools-reference/redaction-erase-metadata.md" >}}).

**On the standalone server:** the GroupDocs.Metadata MCP server has this operation as [`remove_metadata`](/metadata/mcp/tools-reference/remove-metadata/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Strip the metadata from the disclosure pack."*
* *"Remove author and company info before I send this."*
* *"Clean all metadata from the photos."*

See it used end-to-end: [Build a disclosure pack]({{< ref "total/mcp/use-cases/build-a-disclosure-pack-with-one-server.md" >}}).
