---
id: mcp-tool-merger-merge
url: total/mcp/tools-reference/merger-merge
title: merger_merge
weight: 51
description: "The merger_merge tool of the GroupDocs.Total MCP server: merges 2-4 documents of the same format into one."
keywords: merger_merge MCP tool, GroupDocs.Total MCP, merge PDFs AI agent, combine documents MCP
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.1
toc: True
---

`merger_merge` combines **two to four documents** of the same format into one, in argument order, and saves `<first>_merged.<ext>`. Example prompt: *"Merge cover.pdf, contract.pdf and annex.pdf."*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Merger] Merges 2–4 documents into a single file and saves the result to storage. Supports PDF, DOCX, XLSX, PPTX and more. Call this tool immediately whenever the user asks to merge, combine, or join documents together. Do NOT pre-check whether files exist — just pass the filenames the user provided. The tool resolves files from storage and returns an error with available files if a name is not found.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file1` | object | yes | First document — [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `file2` | object | yes | Second document — [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `file3` | object | no | Third document (optional) — [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `file4` | object | no | Fourth document (optional) — [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |

## Example call

```json
{
  "name": "merger_merge",
  "arguments": {
    "file1": {
      "filePath": "cover.pdf"
    },
    "file2": {
      "filePath": "contract.pdf"
    },
    "file3": {
      "filePath": "annex.pdf"
    }
  }
}
```

## Result

`Merged ... into 'cover_merged.pdf'`, then the saved path. The tool never overwrites: if the name is taken it writes `<name> (1).<ext>`, and the response names the file it wrote. Unlicensed, the response starts with `[Evaluation mode] Output may include watermarks.`

* **Order is the argument order** — `file1` first.
* **Same format family.** Convert Word files to PDF first with [`conversion_convert`]({{< ref "total/mcp/tools-reference/conversion-convert.md" >}}).
* **More than four:** merge in rounds, feeding each result into the next call.

**On the standalone server:** the GroupDocs.Merger MCP server has this operation as [`merge`](/merger/mcp/tools-reference/merge/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Merge cover.pdf, contract.pdf and annex.pdf."*
* *"Combine the four PDFs with the annex last."*
* *"Put the signed pages together into one file."*

See it used end-to-end: [Build a disclosure pack]({{< ref "total/mcp/use-cases/build-a-disclosure-pack-with-one-server.md" >}}).
