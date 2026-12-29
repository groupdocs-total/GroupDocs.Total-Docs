---
id: mcp-tool-comparison-compare
url: total/mcp/tools-reference/comparison-compare
title: comparison_compare
weight: 21
description: "The comparison_compare tool of the GroupDocs.Total MCP server: compares two documents and saves a marked-up result with the change count."
keywords: comparison_compare MCP tool, GroupDocs.Total MCP, compare documents AI agent, document diff MCP, redline Word PDF
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.3
toc: True
---

`comparison_compare` compares two documents and saves a marked-up result, `<source>_compared.<ext>`, that shows every insertion, deletion and style change. Example prompt: *"Compare contract-v1.docx with contract-v2.docx."*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Comparison] Compares two documents and highlights the differences between them. Call this tool immediately whenever the user asks to compare, diff, or check differences between two files. Do NOT pre-check whether files exist — just pass the filenames the user provided. The tool resolves files from storage and returns an error with available files if a name is not found. Returns a change count summary and saves the marked-up result document to storage.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `sourceFile` | object | yes | Source (original) document — provide the filename as given by the user, e.g. 'source.pdf' — [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `targetFile` | object | yes | Target (modified) document to compare against — provide the filename as given by the user, e.g. 'target.pdf' — [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `sourcePassword` | string | no | Password for source document, if password-protected |
| `targetPassword` | string | no | Password for target document, if password-protected |

## Example call

```json
{
  "name": "comparison_compare",
  "arguments": {
    "sourceFile": {
      "filePath": "contract-v1.docx"
    },
    "targetFile": {
      "filePath": "contract-v2.docx"
    }
  }
}
```

## Result

`Compared 'contract-v1.docx' vs 'contract-v2.docx' — 7 change(s) detected` (or `No changes detected`), then the saved path of `contract-v1_compared.docx`. The tool never overwrites: if the name is taken it writes `<name> (1).<ext>`, and the response names the file it wrote. Unlicensed, the response starts with `[Evaluation mode] Output may include watermarks.`

The result is a document, not a list: to see it, render a page with [`get_document_page_image`]({{< ref "total/mcp/tools-reference/get-document-page-image.md" >}}); to share it without personal data, redact it — [Compare, then redact]({{< ref "total/mcp/use-cases/compare-then-redact-before-sharing.md" >}}).

Each file takes its own password: `sourcePassword`, `targetPassword`.

**On the standalone server:** the GroupDocs.Comparison MCP server has this operation as [`compare`](/comparison/mcp/tools-reference/compare/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Compare contract-v1.docx with contract-v2.docx."*
* *"What changed between the two drafts?"*
* *"Diff old.pdf and new.pdf and show me page 1 of the result."*

See it used end-to-end: [Compare, then redact]({{< ref "total/mcp/use-cases/compare-then-redact-before-sharing.md" >}}).
