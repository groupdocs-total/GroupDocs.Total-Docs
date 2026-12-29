---
id: mcp-uc-compare-then-redact-before-sharing
url: total/mcp/use-cases/compare-then-redact-before-sharing
title: How to compare two contract versions and redact the result before sharing it
linkTitle: Compare, then redact
weight: 2
description: "Compare two versions of a contract with an AI agent over MCP and redact personal data from the comparison before you share it — locally, with one GroupDocs.Total server."
keywords: compare and redact documents AI agent, redline then redact MCP, share contract changes without personal data, Claude compare Word documents locally
productName: GroupDocs.Total MCP Server
toc: True
structuredData:
    showOrganization: True
    howTo:
        name: "How to compare two contract versions and redact the result before sharing it"
        description: "Compare two versions of a contract with an AI agent over MCP and redact personal data from the comparison before you share it — locally, with one GroupDocs.Total server."
        steps:
        - name: "Install the server"
          text: "Run the GroupDocs.Total MCP server with Docker and register it in your AI client."
        - name: "Put the documents in the storage folder"
          text: "Point GROUPDOCS_MCP_STORAGE_PATH at the folder that holds the files the agent should use."
        - name: "Ask the agent"
          text: "Compare contract-v1.docx with contract-v2.docx, redact every email address and phone number in the comparison, and check that none is left."
---

Run the GroupDocs.Total MCP server locally and ask your agent to *compare contract-v1.docx with contract-v2.docx and redact every email address and phone number in the comparison*: it calls [`comparison_compare`]({{< ref "total/mcp/tools-reference/comparison-compare.md" >}}), then [`redaction_redact_text`]({{< ref "total/mcp/tools-reference/redaction-redact-text.md" >}}) on the marked-up result, then checks the output with [`parser_extract_text`]({{< ref "total/mcp/tools-reference/parser-extract-text.md" >}}). You get a redline you can send, and neither version is changed:

```bash
docker run --rm -i -v $(pwd)/documents:/data \
  ghcr.io/groupdocs-total/total-net-mcp:latest
```

> Compare contract-v1.docx with contract-v2.docx, redact every email address and phone number in the comparison, and check that none is left.

{{< alert style="info" >}}
The commands and config snippets on this page are for the **.NET** build of the server, which ships as a Docker image only. Installation and client setup: [MCP server for .NET]({{< ref "total/net/mcp/_index.md" >}}). Other platforms will expose the same tools with their own launch command; everything else on this page applies unchanged.
{{< /alert >}}

## Prerequisites

* Docker, and the server registered in your AI client — [quick start]({{< ref "total/mcp/getting-started/_index.md" >}}).
* Both versions in the folder mounted at `/data`, in the same format.

## What the agent does

The responses are worded as the tools word them; file names, values and counts are examples.

```text
-> comparison_compare {"sourceFile":{"filePath":"contract-v1.docx"},
                       "targetFile":{"filePath":"contract-v2.docx"}}
<- Compared 'contract-v1.docx' vs 'contract-v2.docx' — 7 change(s) detected
   Saved to: /data/contract-v1_compared.docx

-> redaction_redact_text {"file":{"filePath":"contract-v1_compared.docx"},
     "pattern":"[\\w.+-]+@[\\w-]+\\.[\\w.]+|\\+?\\d[\\d ()-]{7,}\\d"}
<- Redacted document (status: Applied)
   Saved to: /data/contract-v1_compared_redacted.docx

-> parser_extract_text {"file":{"filePath":"contract-v1_compared_redacted.docx"}}
<- ... notices go to [REDACTED] or [REDACTED] ...
```

1. **Compare** — [`comparison_compare`]({{< ref "total/mcp/tools-reference/comparison-compare.md" >}}) saves `contract-v1_compared.docx`, with insertions, deletions and style changes marked, and tells you how many there are.
2. **Redact the comparison** — [`redaction_redact_text`]({{< ref "total/mcp/tools-reference/redaction-redact-text.md" >}}) replaces every match of the pattern with `[REDACTED]` in a copy, `<name>_redacted.docx`. You describe *what* to remove; the agent writes the regular expression.
3. **Check** — [`parser_extract_text`]({{< ref "total/mcp/tools-reference/parser-extract-text.md" >}}) on the redacted file should find no address or number. An agent that checks is worth the extra call.

## Why redact the comparison, not the versions

Compare the real text first: a changed email address or phone number is a change the reviewer should see happened. Redacting the comparison keeps the fact of the change and removes the value. Redacting both versions first would make the two values identical — `[REDACTED]` on both sides — and the change would disappear from the redline.

## Expected result

`contract-v1_compared_redacted.docx`: every change still marked, every email address and phone number replaced. Render a page with [`get_document_page_image`]({{< ref "total/mcp/tools-reference/get-document-page-image.md" >}}) to see it as the recipient will.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `No changes detected` | the files are identical, or you compared a file with itself | check the names |
| a phone number survived | written in a form the pattern did not cover | ask the agent to widen the pattern and redact again; the redacted file is replaced |
| the comparison opens with a trial notice | evaluation mode | [Licensing]({{< ref "total/mcp/getting-started/licensing.md" >}}) |

## FAQ

**Can I compare PDFs?** Yes; both files in the same format. Convert one first with [`conversion_convert`]({{< ref "total/mcp/tools-reference/conversion-convert.md" >}}) if they differ.

**Does the redaction also remove author names from the file properties?** No — text only. Add [`metadata_remove_metadata`]({{< ref "total/mcp/tools-reference/metadata-remove-metadata.md" >}}) as a last step; see [Build a disclosure pack]({{< ref "total/mcp/use-cases/build-a-disclosure-pack-with-one-server.md" >}}).

**What about names?** A regular expression finds patterns, not people. Give the agent the names to remove — *"redact Alice Brown and Bob Stone"* — and it writes a pattern of literal names.

## Honest limits

* **Evaluation mode:** each bundled engine applies its own limits, and a pipeline collects them — a converted, redacted and watermarked file can carry a notice from each step. [Licensing]({{< ref "total/mcp/getting-started/licensing.md" >}}).
* **Scanned PDFs** without a text layer have no text for the parser or the redactor to find. The parser reads pictures with OCR: convert the scan to `tiff` with [`conversion_convert`]({{< ref "total/mcp/tools-reference/conversion-convert.md" >}}) first.
* **Docker only:** there is no `dnx` channel for Total ([why]({{< ref "total/net/mcp/_index.md" >}})).

## Related

* [Convert, then watermark]({{< ref "total/mcp/use-cases/convert-and-watermark-in-one-conversation.md" >}})
* [Parse, then sign]({{< ref "total/mcp/use-cases/sign-a-document-with-data-read-from-it.md" >}})
* [Build a disclosure pack]({{< ref "total/mcp/use-cases/build-a-disclosure-pack-with-one-server.md" >}})
* [On-premise deployment]({{< ref "total/mcp/use-cases/on-premise-document-processing.md" >}})
* [Tools reference]({{< ref "total/mcp/tools-reference/_index.md" >}}) · [Licensing]({{< ref "total/mcp/getting-started/licensing.md" >}}) · [Troubleshooting & FAQ]({{< ref "total/mcp/troubleshooting-faq.md" >}}) · [All GroupDocs MCP servers]({{< ref "total/mcp/servers.md" >}})
* Questions: [Total forum](https://forum.groupdocs.com/c/total/)
