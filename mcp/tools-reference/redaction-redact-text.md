---
id: mcp-tool-redaction-redact-text
url: total/mcp/tools-reference/redaction-redact-text
title: redaction_redact_text
weight: 81
description: "The redaction_redact_text tool of the GroupDocs.Total MCP server: replaces text that matches a regular expression."
keywords: redaction_redact_text MCP tool, GroupDocs.Total MCP, redact text AI agent, regex redaction PDF Word MCP
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.3
toc: True
---

`redaction_redact_text` replaces every match of a regular expression with `[REDACTED]` (or your `replacement`) and saves `<name>_redacted.<ext>`. Example prompt: *"Redact every email address in the compared contract."*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Redaction] Redacts text matching a regex pattern from a document and saves the redacted file to storage. Use to permanently hide sensitive data like SSNs, emails, phone numbers, or any custom pattern. Call this tool immediately whenever the user asks to redact, hide, remove, or black out text in a document. Do NOT pre-check whether files exist — just pass the filename the user provided. The tool resolves files from storage and returns an error with available files if a name is not found.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `pattern` | string | yes | Regex pattern to match text for redaction, e.g. '\d{3}-\d{2}-\d{4}' for SSN |
| `replacement` | string | no | Replacement text (default: '[REDACTED]') |
| `password` | string | no | Password for protected documents |

## Example call

```json
{
  "name": "redaction_redact_text",
  "arguments": {
    "file": {
      "filePath": "contract-v1_compared.docx"
    },
    "pattern": "[\\w.+-]+@[\\w-]+\\.[\\w.]+"
  }
}
```

## Result

`Redacted document (status: Applied)`, then the saved path of `contract-v1_compared_redacted.docx`. **The redacted file is replaced** if it exists — the source never is. Unlicensed, the response starts with `[Evaluation mode] Output may include watermarks.`

The pattern is a .NET regular expression. Phrase the prompt as what to find (*"email addresses"*, *"IBANs"*); the agent writes the pattern. Check the result: [`parser_extract_text`]({{< ref "total/mcp/tools-reference/parser-extract-text.md" >}}) on the output should no longer find the value.

On failure the text starts with `Redaction failed:`.

**On the standalone server:** the GroupDocs.Redaction MCP server has this operation as [`redact_text`](/redaction/mcp/tools-reference/redact-text/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Redact every email address in the compared contract."*
* *"Remove all IBANs from the statement."*
* *"Replace the client's name with [CLIENT] everywhere."*

See it used end-to-end: [Compare, then redact]({{< ref "total/mcp/use-cases/compare-then-redact-before-sharing.md" >}}) · [Build a disclosure pack]({{< ref "total/mcp/use-cases/build-a-disclosure-pack-with-one-server.md" >}}).
