---
id: mcp-tool-merger-split
url: total/mcp/tools-reference/merger-split
title: merger_split
weight: 52
description: "The merger_split tool of the GroupDocs.Total MCP server: extracts the pages you name, each as its own document."
keywords: merger_split MCP tool, GroupDocs.Total MCP, split PDF AI agent, extract pages MCP
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.1
toc: True
---

`merger_split` extracts the pages you name — `pages: "3,6,8"` — and saves **each as its own document**. Example prompt: *"Pull pages 3 and 6 out of report.pdf."*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Merger] Splits a document into separate files by extracting specific pages, saving each as an individual document to storage. Call this tool immediately whenever the user asks to split, extract pages, or separate a document into parts. Do NOT pre-check whether files exist — just pass the filename the user provided. The tool resolves files from storage and returns an error with available files if a name is not found.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `pages` | string | yes | Page numbers to extract as separate documents (1-based), e.g. '3,6,8' |
| `password` | string | no | Password for protected documents |

## Example call

```json
{
  "name": "merger_split",
  "arguments": {
    "file": {
      "filePath": "report.pdf"
    },
    "pages": "3,6"
  }
}
```

## Result

`Split 'report.pdf' into 2 file(s):` followed by one saved path per page. Unlicensed, the response starts with `[Evaluation mode] Output may include watermarks.`

Page extraction, not range splitting: three numbers give three single-page files. Check the page count first with [`get_document_info`]({{< ref "total/mcp/tools-reference/get-document-info.md" >}}).

**On the standalone server:** the GroupDocs.Merger MCP server has this operation as [`split`](/merger/mcp/tools-reference/split/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Pull pages 3 and 6 out of report.pdf."*
* *"Extract the signature page of the contract."*
* *"Split out the first page of each file."*
