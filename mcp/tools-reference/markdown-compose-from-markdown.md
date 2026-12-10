---
id: mcp-tool-markdown-compose-from-markdown
url: total/mcp/tools-reference/markdown-compose-from-markdown
title: markdown_compose_from_markdown
weight: 42
description: "The markdown_compose_from_markdown tool of the GroupDocs.Total MCP server: composes DOCX, PDF, HTML and other documents from Markdown."
keywords: markdown_compose_from_markdown MCP tool, GroupDocs.Total MCP, Markdown to Word AI agent, Markdown to PDF MCP
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.1
toc: True
---

`markdown_compose_from_markdown` goes the other way: it writes a document — the format comes from the extension of `outputFileName` (`.docx`, `.pdf`, `.html`, `.rtf`, `.odt`, …) — from inline `markdown` or from a `.md` file in storage. Example prompt: *"Write this summary to summary.docx."*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Markdown] Composes a document (DOCX, PDF, HTML, RTF, ODT, etc.) FROM Markdown. Provide the Markdown either as inline text ('markdown' parameter) OR as a file from storage ('sourceFile' parameter — pointing to an existing .md). The target format is inferred from the extension of 'outputFileName'. Call this tool whenever the user asks to export, render, compose, or convert Markdown to a document format like Word, PDF, or HTML.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `outputFileName` | string | yes | Output filename whose extension determines the target format, e.g. 'report.docx', 'readme.pdf', 'notes.html' |
| `markdown` | string | no | Inline Markdown text. Leave empty when passing 'sourceFile' instead. |
| `sourceFile` | object | no | Source Markdown file from storage (used when 'markdown' is not provided) — [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |

## Example call

```json
{
  "name": "markdown_compose_from_markdown",
  "arguments": {
    "outputFileName": "summary.docx",
    "markdown": "# Summary\n\nThree changes since v1."
  }
}
```

## Result

`Composed 'summary.docx' from Markdown (Docx)`, then the saved path. An existing file of that name is replaced.

{{< alert style="warning" >}}
**Check the response.** Composition depends on the GroupDocs.Markdown engine inside the GroupDocs.Total bundle. Where that engine does not implement it, the tool answers *"Markdown-to-document composition is not yet implemented in this version of GroupDocs.Markdown"* and writes nothing. Then convert a `.md` file with [`conversion_convert`]({{< ref "total/mcp/tools-reference/conversion-convert.md" >}}) instead.
{{< /alert >}}

Other answers: `Provide either 'markdown' (inline text) or 'sourceFile' (existing .md file in storage).` and `Cannot infer output format from '<name>'`.

## Example prompts

* *"Write this summary to summary.docx."*
* *"Turn notes.md into a PDF."*
