---
id: mcp-uc-on-premise-document-processing
url: total/mcp/use-cases/on-premise-document-processing
title: "Running the GroupDocs.Total MCP server on-premise: architecture and security model"
linkTitle: On-premise deployment
weight: 5
description: "Run document conversion, comparison, redaction, signing and watermarking for AI agents fully on-premise with the GroupDocs.Total MCP server: local stdio transport, no external endpoints, no telemetry."
keywords: on-premise MCP server, air-gapped document processing AI, MCP security model, local document processing no upload, self-hosted document AI agent
productName: GroupDocs.Total MCP Server
toc: True
structuredData:
    showOrganization: True
    howTo:
        name: "Running the GroupDocs.Total MCP server on-premise: architecture and security model"
        description: "Run document conversion, comparison, redaction, signing and watermarking for AI agents fully on-premise with the GroupDocs.Total MCP server: local stdio transport, no external endpoints, no telemetry."
        steps:
        - name: "Run the pinned image inside the perimeter"
          text: "Start the GroupDocs.Total MCP server from its versioned Docker image as a child process of the AI client."
        - name: "Mount only the folders the agent may reach"
          text: "Map the document folder read-write and the license folder read-only."
        - name: "Choose the license mode"
          text: "Use a license file for fully offline operation; metered licensing needs outbound egress for usage reports."
---

Run document processing for AI agents **fully on-premise**: the GroupDocs.Total MCP server runs every bundled engine in **one local container** that talks to your AI client over stdio, with **no external endpoints, no inbound ports, and no telemetry**. Documents are read from and written to the folder you mount, locally. This page is the one to send your security reviewer.

{{< alert style="info" >}}
The commands and config snippets on this page are for the **.NET** build of the server, which ships as a Docker image only. Installation and client setup: [MCP server for .NET]({{< ref "total/net/mcp/_index.md" >}}). Other platforms will expose the same tools with their own launch command; everything else on this page applies unchanged.
{{< /alert >}}

## The architecture in one picture

```text
+--------------+        +--------------------------+        +---------------+
|  AI client   | stdio  |  Total MCP server        | reads  | documents     |
| Claude, VS   |<------>|  one Docker container:   |<------>| /data         |
| Code, Cursor |  JSON- |  Conversion, Comparison, | writes | contract.docx |
|              |  RPC   |  Redaction, Signature,   |        | contract.pdf  |
+--------------+        |  Watermark, ... engines  |        | ..._water-    |
                        |  in one process          |        | marked.pdf    |
                        +--------------------------+        +---------------+
  nothing listens on a port; no network needed at runtime (except metered licensing)
```

* **Transport:** stdio to a child process — your AI client runs `docker run --rm -i …`. The server never listens on a network socket.
* **One process, every engine:** conversion, comparison, redaction, signing, watermarking and the rest run inside the same container. A pipeline never hands a file to another service.
* **Data path:** agent → local container → mounted folder. Outputs are written next to the inputs; nothing is transmitted anywhere.
* **Network use:** only to pull the image from ghcr.io. At runtime the server needs no network, but two things can cause outbound calls: metered licensing reports usage, and page images, Markdown conversion and the redaction of HTML files load the pictures a document links to. `--network none` blocks both.
* **Telemetry:** none.

## The part that still travels

The documents do not move, but **what the tools return goes into the conversation**, and from there to your model provider:

```text
stays on the machine                   reaches the model (and its provider)
-----------------------------------    ---------------------------------------
the documents in /data                 the prompt, and every tool argument
every file the tools write             paths and messages of file-writing tools
the license file                       text, tables, JSON the read tools return
the engines and their temp files       page images from get_document_page_image
```

| Returns content to the conversation | Returns a path and a one-line message |
|---|---|
| [`parser_extract_text`]({{< ref "total/mcp/tools-reference/parser-extract-text.md" >}}), [`parser_extract_tables`]({{< ref "total/mcp/tools-reference/parser-extract-tables.md" >}}), [`markdown_convert_to_markdown`]({{< ref "total/mcp/tools-reference/markdown-convert-to-markdown.md" >}}) — document text | [`conversion_convert`]({{< ref "total/mcp/tools-reference/conversion-convert.md" >}}), [`merger_merge`]({{< ref "total/mcp/tools-reference/merger-merge.md" >}}), [`merger_split`]({{< ref "total/mcp/tools-reference/merger-split.md" >}}) |
| [`metadata_read_metadata`]({{< ref "total/mcp/tools-reference/metadata-read-metadata.md" >}}), [`parser_extract_metadata`]({{< ref "total/mcp/tools-reference/parser-extract-metadata.md" >}}), [`annotation_get_annotations`]({{< ref "total/mcp/tools-reference/annotation-get-annotations.md" >}}) — properties and comments | [`redaction_redact_text`]({{< ref "total/mcp/tools-reference/redaction-redact-text.md" >}}) and the other redaction tools |
| [`signature_search_qr_codes`]({{< ref "total/mcp/tools-reference/signature-search-qr-codes.md" >}}) and the other signature searches — what signatures say | [`watermark_add_watermark`]({{< ref "total/mcp/tools-reference/watermark-add-watermark.md" >}}), [`watermark_remove_watermarks`]({{< ref "total/mcp/tools-reference/watermark-remove-watermarks.md" >}}), [`signature_sign`]({{< ref "total/mcp/tools-reference/signature-sign.md" >}}) |
| [`get_document_page_image`]({{< ref "total/mcp/tools-reference/get-document-page-image.md" >}}) — the page itself, as an image | [`metadata_remove_metadata`]({{< ref "total/mcp/tools-reference/metadata-remove-metadata.md" >}}), the annotation edits |

A pipeline made of the right-hand column — convert, merge, redact, watermark, strip metadata — moves **no document content** into the conversation; only file names and one-line messages. The left-hand tools are the ones to think about: ask for *"which files mention it"* rather than *"quote it"*, and for one page image rather than five. For sensitive documents, that is the argument for a locally hosted model.

## A tighter deployment

```bash
docker run --rm -i --network none \
  -v /srv/case-2026-117:/data \
  -v /srv/licenses:/license:ro \
  -e GROUPDOCS_LICENSE_PATH=/license/GroupDocs.Total.lic \
  ghcr.io/groupdocs-total/total-net-mcp:26.12.3
```

* **`--network none`** — the container cannot reach anything. It rules out metered licensing, so use a license file.
* **Mount one folder per job**, not your home directory: the container sees what you give it and nothing else — a tighter boundary than a process running as your user.
* **Pin the tag** (`:26.12.3`, not `:latest`) so a release cannot change behaviour under a running workflow.
* **License read-only** at `/license`.
* On Linux, run with `--user` matching the owner of the folder.

## License management

* **License file** — one `GroupDocs.Total.lic`, read from local disk and applied to every bundled engine. Fully offline; the right answer for air-gapped deployments.
* **Metered (pay-per-use)** — reports *usage* to GroupDocs servers, so it needs outbound egress. Document content is never part of that report.

Both: [Licensing]({{< ref "total/mcp/getting-started/licensing.md" >}}).

## What this fits — honestly

**A good fit:** document pipelines inside a network that does not allow uploads — preparing disclosure packs, redlines for counterparties, signed and watermarked releases — driven by an agent instead of a script.

**Not what this is:** an OCR engine or a document store. Scans without a text layer have no text to redact by pattern, and nothing is kept between sessions except the files the tools wrote.

## FAQ

**Does any document content leave the machine?** Not from the server. What the read tools return — text, tables, metadata, page images — travels in the conversation to your model provider.

**Does it need internet at runtime?** No — only to pull the image, and when metered licensing is enabled.

**Can I run it air-gapped?** Yes: pre-pull the image, use a license file, pin the tag, `--network none`.

**What ports does it open?** None. stdio only.

**Does it keep anything?** Only the output files it writes into the mounted folder. With `--rm`, the container and its temporary files are gone when the session ends.

## Related

* [Convert, then watermark]({{< ref "total/mcp/use-cases/convert-and-watermark-in-one-conversation.md" >}})
* [Compare, then redact]({{< ref "total/mcp/use-cases/compare-then-redact-before-sharing.md" >}})
* [Parse, then sign]({{< ref "total/mcp/use-cases/sign-a-document-with-data-read-from-it.md" >}})
* [Build a disclosure pack]({{< ref "total/mcp/use-cases/build-a-disclosure-pack-with-one-server.md" >}})
* [Tools reference]({{< ref "total/mcp/tools-reference/_index.md" >}}) · [Licensing]({{< ref "total/mcp/getting-started/licensing.md" >}}) · [Troubleshooting & FAQ]({{< ref "total/mcp/troubleshooting-faq.md" >}}) · [All GroupDocs MCP servers]({{< ref "total/mcp/servers.md" >}})
* Questions: [Total forum](https://forum.groupdocs.com/c/total/)

## Read more

* [3 architectures for AI document processing, and the one that keeps files inside your network](https://blog.groupdocs.com/total/on-premise-ai-document-processing-mcp/) — the same scenario on the GroupDocs blog, with worked examples and the trade-offs.

