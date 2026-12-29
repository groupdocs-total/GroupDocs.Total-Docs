---
id: mcp-uc-build-a-disclosure-pack-with-one-server
url: total/mcp/use-cases/build-a-disclosure-pack-with-one-server
title: How to build a redacted, watermarked disclosure pack with an AI agent
linkTitle: Build a disclosure pack
weight: 4
description: "Build a disclosure pack with an AI agent over MCP, locally: convert, merge, redact, watermark and strip metadata in one conversation with the GroupDocs.Total server."
keywords: disclosure pack AI agent, merge redact watermark PDF MCP, prepare documents for disclosure Claude, document pipeline locally
productName: GroupDocs.Total MCP Server
toc: True
structuredData:
    showOrganization: True
    howTo:
        name: "How to build a redacted, watermarked disclosure pack with an AI agent"
        description: "Build a disclosure pack with an AI agent over MCP, locally: convert, merge, redact, watermark and strip metadata in one conversation with the GroupDocs.Total server."
        steps:
        - name: "Install the server"
          text: "Run the GroupDocs.Total MCP server with Docker and register it in your AI client."
        - name: "Put the documents in the storage folder"
          text: "Point GROUPDOCS_MCP_STORAGE_PATH at the folder that holds the files the agent should use."
        - name: "Ask the agent"
          text: "Build a disclosure pack for case 2026-117: convert letter.docx to PDF, merge cover.pdf, letter.pdf and statement.pdf in that order, redact every IBAN and email address, watermark it with DISCLOSED - CASE 2026-117, remove all metadata, and show me page 1."
---

Run the GroupDocs.Total MCP server locally and give your agent the whole job in one prompt: it converts the Word letter to PDF with [`conversion_convert`]({{< ref "total/mcp/tools-reference/conversion-convert.md" >}}), merges the pack with [`merger_merge`]({{< ref "total/mcp/tools-reference/merger-merge.md" >}}), redacts it with [`redaction_redact_text`]({{< ref "total/mcp/tools-reference/redaction-redact-text.md" >}}), stamps it with [`watermark_add_watermark`]({{< ref "total/mcp/tools-reference/watermark-add-watermark.md" >}}), strips the properties with [`metadata_remove_metadata`]({{< ref "total/mcp/tools-reference/metadata-remove-metadata.md" >}}), and shows you page 1 — five products in one server, in the order that makes the pack safe, without uploading a page:

```bash
docker run --rm -i -v $(pwd)/documents:/data \
  ghcr.io/groupdocs-total/total-net-mcp:latest
```

> Build a disclosure pack for case 2026-117: convert letter.docx to PDF, merge cover.pdf, letter.pdf and statement.pdf in that order, redact every IBAN and email address, watermark it with DISCLOSED - CASE 2026-117, remove all metadata, and show me page 1.

{{< alert style="info" >}}
The commands and config snippets on this page are for the **.NET** build of the server, which ships as a Docker image only. Installation and client setup: [MCP server for .NET]({{< ref "total/net/mcp/_index.md" >}}). Other platforms will expose the same tools with their own launch command; everything else on this page applies unchanged.
{{< /alert >}}

## Prerequisites

* Docker, and the server registered in your AI client — [quick start]({{< ref "total/mcp/getting-started/_index.md" >}}).
* `cover.pdf`, `letter.docx` and `statement.pdf` in the folder mounted at `/data`.
* A license for real cases: in evaluation mode each step can add its own notice — [Licensing]({{< ref "total/mcp/getting-started/licensing.md" >}}).

## The pipeline

```text
cover.pdf ----+
letter.docx --+-- conversion_convert --> letter.pdf
              |                              |
statement.pdf-+------------------------------+
              v
        merger_merge ---------------> cover_merged.pdf
        redaction_redact_text ------> cover_merged_redacted.pdf
        watermark_add_watermark ----> ..._redacted_watermarked.pdf
        metadata_remove_metadata ---> ..._watermarked_clean.pdf
        get_document_page_image ----> page 1, to check by eye
```

## Why this order

1. **Convert first** — [`merger_merge`]({{< ref "total/mcp/tools-reference/merger-merge.md" >}}) needs one format family; the Word letter becomes a PDF.
2. **Merge before redacting** — one redaction pass covers every page, and nothing is redacted in one file and missed in another.
3. **Redact before watermarking** — the pattern cannot hit the watermark text, and the mark sits on top of the redacted page.
4. **Metadata last** — so nothing an earlier step wrote into the file properties survives. Check with [`metadata_read_metadata`]({{< ref "total/mcp/tools-reference/metadata-read-metadata.md" >}}).
5. **Look** — [`get_document_page_image`]({{< ref "total/mcp/tools-reference/get-document-page-image.md" >}}) renders page 1, or the pages you name (five per call).

## What the agent does

The responses are worded as the tools word them; file names, values and counts are examples.

```text
-> conversion_convert      letter.docx -> letter.pdf
-> merger_merge            cover.pdf + letter.pdf + statement.pdf
<- Merged ... into 'cover_merged.pdf'
-> redaction_redact_text   cover_merged.pdf, pattern: IBANs and emails
<- Saved to: /data/cover_merged_redacted.pdf
-> watermark_add_watermark text: "DISCLOSED - CASE 2026-117"
<- Saved to: /data/cover_merged_redacted_watermarked.pdf
-> metadata_remove_metadata
<- Removed 2 metadata package(s) from 'cover_merged_redacted_watermarked.pdf'
   Saved to: /data/cover_merged_redacted_watermarked_clean.pdf
-> get_document_page_image  page 1, for you to check
```

Every step writes a new file and leaves its input alone, so the name records the pipeline — rename the last one when you send it. If a step fails, the agent restarts from the last good file rather than from the beginning.

## Expected result

`cover_merged_redacted_watermarked_clean.pdf`: three documents in order, no IBAN or email address, *DISCLOSED - CASE 2026-117* on every page, no author, company or software in the properties.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| the merge fails or mixes formats | a DOCX among PDFs | convert first |
| more than four documents | [`merger_merge`]({{< ref "total/mcp/tools-reference/merger-merge.md" >}}) takes `file1`–`file4` | merge in rounds — the first result plus the next three |
| the redaction missed a value | written across a line break, or in an image | redact again with a wider pattern; for images and scans, [`redaction_redact_image_area`]({{< ref "total/mcp/tools-reference/redaction-redact-image-area.md" >}}) |

## FAQ

**Can the agent do this for every case folder?** Yes — give it the rule once (*"for each case folder, build the pack the same way"*) and it repeats the calls. Keep `GROUPDOCS_MCP_OUTPUT_PATH` unset so each output stays where the next step reads it.

**Is the redaction permanent?** The matched text is replaced in the saved file, not covered. Check with [`parser_extract_text`]({{< ref "total/mcp/tools-reference/parser-extract-text.md" >}}) that the values are gone.

## Honest limits

* **Evaluation mode:** each bundled engine applies its own limits, and a pipeline collects them — a converted, redacted and watermarked file can carry a notice from each step. [Licensing]({{< ref "total/mcp/getting-started/licensing.md" >}}).
* **Scanned PDFs** without a text layer have no text for the parser or the redactor to find. The parser reads pictures with OCR: convert the scan to `tiff` with [`conversion_convert`]({{< ref "total/mcp/tools-reference/conversion-convert.md" >}}) first.
* **Docker only:** there is no `dnx` channel for Total ([why]({{< ref "total/net/mcp/_index.md" >}})).

## Related

* [Convert, then watermark]({{< ref "total/mcp/use-cases/convert-and-watermark-in-one-conversation.md" >}})
* [Compare, then redact]({{< ref "total/mcp/use-cases/compare-then-redact-before-sharing.md" >}})
* [Parse, then sign]({{< ref "total/mcp/use-cases/sign-a-document-with-data-read-from-it.md" >}})
* [On-premise deployment]({{< ref "total/mcp/use-cases/on-premise-document-processing.md" >}})
* [Tools reference]({{< ref "total/mcp/tools-reference/_index.md" >}}) · [Licensing]({{< ref "total/mcp/getting-started/licensing.md" >}}) · [Troubleshooting & FAQ]({{< ref "total/mcp/troubleshooting-faq.md" >}}) · [All GroupDocs MCP servers]({{< ref "total/mcp/servers.md" >}})
* Questions: [Total forum](https://forum.groupdocs.com/c/total/)
