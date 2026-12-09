---
id: mcp-tool-redaction-erase-metadata
url: total/mcp/tools-reference/redaction-erase-metadata
title: redaction_erase_metadata
weight: 84
description: "The redaction_erase_metadata tool of the GroupDocs.Total MCP server: erases all metadata or the fields you name."
keywords: redaction_erase_metadata MCP tool, GroupDocs.Total MCP, erase metadata fields AI agent, redact document properties MCP
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.0
toc: True
---

`redaction_erase_metadata` erases metadata fields — all of them by default, or the ones you name (`Author,Company,CreatedTime`) — and saves `<name>_redacted.<ext>`. Example prompt: *"Erase the author and company fields."*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Redaction] Erases metadata fields from a document (author, title, company, keywords, dates, etc.) and saves the cleaned file to storage. Use to remove personally identifiable or confidential information embedded in document properties before sharing. Call this tool whenever the user asks to erase, strip, clean, or remove metadata from a document. Accepted fields (comma-separated): All, Author, Title, Subject, Category, Keywords, Description, Creator, Producer, CreatedTime, LastPrinted, LastSavedTime, TotalEditingTime, NameOfApplication, Manager, Company, ContentStatus, Version, Revision, HyperlinkBase, ContentType, Template. Default is All. Do NOT pre-check whether files exist — just pass the filename the user provided. The tool resolves files from storage and returns an error with available files if a name is not found.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `fields` | string | no | Comma-separated metadata fields to erase (default: 'All'). E.g. 'Author,Company,CreatedTime' |
| `password` | string | no | Password for protected documents |

## Example call

```json
{
  "name": "redaction_erase_metadata",
  "arguments": {
    "file": {
      "filePath": "contract.pdf"
    },
    "fields": "Author,Company"
  }
}
```

## Result

`Metadata erased (fields: Author,Company, status: Applied)`, then the saved path. Unlicensed, the response starts with `[Evaluation mode] Output may include watermarks.`

It shares the `_redacted` name with the other redaction tools, so running it after [`redaction_redact_text`]({{< ref "total/mcp/tools-reference/redaction-redact-text.md" >}}) writes `<name>_redacted_redacted.<ext>`. To remove everything in one step, [`metadata_remove_metadata`]({{< ref "total/mcp/tools-reference/metadata-remove-metadata.md" >}}) writes `_clean` instead.

On failure the text starts with `Metadata erasure failed:`.

**On the standalone server:** the GroupDocs.Redaction MCP server has this operation as [`erase_metadata`](/redaction/mcp/tools-reference/erase-metadata/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Erase the author and company fields."*
* *"Remove all metadata with the redaction engine."*
