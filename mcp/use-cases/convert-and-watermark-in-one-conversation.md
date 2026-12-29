---
id: mcp-uc-convert-and-watermark-in-one-conversation
url: total/mcp/use-cases/convert-and-watermark-in-one-conversation
title: How to convert a document to PDF and watermark it in one AI conversation
linkTitle: Convert, then watermark
weight: 1
description: "Convert a Word document to PDF and watermark every page with an AI agent over MCP, locally, in one prompt: the GroupDocs.Total server chains conversion, watermarking and a page preview."
keywords: convert and watermark with AI agent, DOCX to PDF watermark MCP, Claude watermark PDF locally, document pipeline AI agent
productName: GroupDocs.Total MCP Server
toc: True
structuredData:
    showOrganization: True
    howTo:
        name: "How to convert a document to PDF and watermark it in one AI conversation"
        description: "Convert a Word document to PDF and watermark every page with an AI agent over MCP, locally, in one prompt: the GroupDocs.Total server chains conversion, watermarking and a page preview."
        steps:
        - name: "Install the server"
          text: "Run the GroupDocs.Total MCP server with Docker and register it in your AI client."
        - name: "Put the documents in the storage folder"
          text: "Point GROUPDOCS_MCP_STORAGE_PATH at the folder that holds the files the agent should use."
        - name: "Ask the agent"
          text: "Convert contract.docx to PDF, watermark every page with CONFIDENTIAL, and show me page 1."
---

Run the GroupDocs.Total MCP server locally in Docker and ask your agent to *convert contract.docx to PDF and watermark it with CONFIDENTIAL*: it calls [`conversion_convert`]({{< ref "total/mcp/tools-reference/conversion-convert.md" >}}), then [`watermark_add_watermark`]({{< ref "total/mcp/tools-reference/watermark-add-watermark.md" >}}) on the PDF it just wrote, then shows you page 1 with [`get_document_page_image`]({{< ref "total/mcp/tools-reference/get-document-page-image.md" >}}) — three engines, one server, no upload:

```bash
docker run --rm -i -v $(pwd)/documents:/data \
  ghcr.io/groupdocs-total/total-net-mcp:latest
```

> Convert contract.docx to PDF, watermark every page with CONFIDENTIAL, and show me page 1.

{{< alert style="info" >}}
The commands and config snippets on this page are for the **.NET** build of the server, which ships as a Docker image only. Installation and client setup: [MCP server for .NET]({{< ref "total/net/mcp/_index.md" >}}). Other platforms will expose the same tools with their own launch command; everything else on this page applies unchanged.
{{< /alert >}}

## Prerequisites

* Docker, and the server registered in your AI client — [quick start]({{< ref "total/mcp/getting-started/_index.md" >}}).
* `contract.docx` in the folder mounted at `/data`. On Linux, add `--user "$(id -u):$(id -g)"` so the tools can write their output.

## What the agent does

The responses are worded as the tools word them; file names, values and counts are examples.

```text
-> conversion_convert {"file":{"filePath":"contract.docx"},"format":"pdf"}
<- Converted 'contract.docx' to PDF
   Saved to: /data/contract.pdf

-> watermark_add_watermark {"file":{"filePath":"contract.pdf"},
                            "text":"CONFIDENTIAL"}
<- Added text watermark 'CONFIDENTIAL' to 'contract.pdf'
   Saved to: /data/contract_watermarked.pdf

-> get_document_page_image {"file":{"filePath":"contract_watermarked.pdf"}}
<- Rendered 1 page(s) of 'contract_watermarked.pdf': 1   + one PNG image
```

Each tool writes its result **next to its input** and names it in the response; the agent passes that name to the next call. The source is never changed, and a second run writes `contract_watermarked (1).pdf` instead of overwriting.

## Expected result

`contract.pdf` and `contract_watermarked.pdf` in your documents folder, and page 1 in the chat with *CONFIDENTIAL* across it — Arial, half-transparent, centred, at -45 degrees. Ask for `"rotation": 0` or another `fontSize` in plain words: *"horizontal, smaller"*.

## A folder at a time

> Convert every .docx in the folder to PDF and watermark each one with DRAFT.

The agent loops: one [`conversion_convert`]({{< ref "total/mcp/tools-reference/conversion-convert.md" >}}) and one [`watermark_add_watermark`]({{< ref "total/mcp/tools-reference/watermark-add-watermark.md" >}}) per file. Tell it to show you one page at the end, not every page — images are large.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Format 'pdf' is not supported for '.xyz' input.` | the engine cannot convert that format to PDF | ask *"what can this be converted to?"* — [`conversion_get_supported_formats`]({{< ref "total/mcp/tools-reference/conversion-get-supported-formats.md" >}}) |
| the watermark step cannot find `contract.pdf` | `GROUPDOCS_MCP_OUTPUT_PATH` is a different folder | leave it unset — [configuration]({{< ref "total/net/mcp/configuration.md" >}}#keep-outputs-where-the-next-step-can-read-them) |
| a second watermark or a trial notice in the output | evaluation mode | [Licensing]({{< ref "total/mcp/getting-started/licensing.md" >}}) |

## FAQ

**Can I watermark the Word file without converting?** Yes — [`watermark_add_watermark`]({{< ref "total/mcp/tools-reference/watermark-add-watermark.md" >}}) works on DOCX too. Converting first gives the recipient a PDF with the mark on every page rather than an editable document.

**Can the watermark be a logo?** Not with Total: its watermark tool adds text. The GroupDocs.Watermark MCP server has [`add_image_watermark`](/watermark/mcp/tools-reference/add-image-watermark/).

**Is anything uploaded?** No. Conversion, watermarking and rendering run in the local container; only the page image you asked to see goes to your model.

## Honest limits

* **Evaluation mode:** each bundled engine applies its own limits, and a pipeline collects them — a converted, redacted and watermarked file can carry a notice from each step. [Licensing]({{< ref "total/mcp/getting-started/licensing.md" >}}).
* **Scanned PDFs** without a text layer have no text for the parser or the redactor to find. The parser reads pictures with OCR: convert the scan to `tiff` with [`conversion_convert`]({{< ref "total/mcp/tools-reference/conversion-convert.md" >}}) first.
* **Docker only:** there is no `dnx` channel for Total ([why]({{< ref "total/net/mcp/_index.md" >}})).

## Related

* [Compare, then redact]({{< ref "total/mcp/use-cases/compare-then-redact-before-sharing.md" >}})
* [Parse, then sign]({{< ref "total/mcp/use-cases/sign-a-document-with-data-read-from-it.md" >}})
* [Build a disclosure pack]({{< ref "total/mcp/use-cases/build-a-disclosure-pack-with-one-server.md" >}})
* [On-premise deployment]({{< ref "total/mcp/use-cases/on-premise-document-processing.md" >}})
* [Tools reference]({{< ref "total/mcp/tools-reference/_index.md" >}}) · [Licensing]({{< ref "total/mcp/getting-started/licensing.md" >}}) · [Troubleshooting & FAQ]({{< ref "total/mcp/troubleshooting-faq.md" >}}) · [All GroupDocs MCP servers]({{< ref "total/mcp/servers.md" >}})
* Questions: [Total forum](https://forum.groupdocs.com/c/total/)
