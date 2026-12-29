---
id: mcp
url: total/mcp
title: GroupDocs.Total MCP Server
weight: 6
description: "GroupDocs.Total MCP server gives AI agents like Claude, Cursor, and Copilot the combined GroupDocs toolset in one server — convert, compare, redact, sign, watermark, merge, parse and annotate documents locally, and chain the steps in one conversation."
keywords: GroupDocs Total MCP server, all-in-one document MCP server, document processing for AI agents, convert and watermark with Claude, compare and redact locally
productName: GroupDocs.Total MCP Server
hideChildren: True
toc: True
---

**GroupDocs.Total MCP server** is **one MCP server with the combined GroupDocs toolset**: AI agents like Claude, Cursor, and Copilot convert, compare, redact, sign, watermark, merge, split, parse, annotate and preview documents — PDF, Word, Excel, PowerPoint and 170+ formats — **locally on your machine**, and chain those steps in one conversation: convert a contract, watermark it, show page 1. One container, one license, thirty-nine tools. Nothing is uploaded. Run it with one command:

```bash
docker run --rm -i -v $(pwd)/documents:/data \
  ghcr.io/groupdocs-total/total-net-mcp:latest
```

On **Linux**, add `--user "$(id -u):$(id -g)"` before the image name — the container runs as a non-root user, and without it the tools cannot write their output into a folder you own ([why]({{< ref "total/net/mcp/linux-installation.md" >}}#run-the-container-as-your-user)).

{{< alert style="info" >}}
**This product ships via Docker only.** The packed .NET tool, with every bundled engine, is about 524 MiB — over nuget.org's 250 MB package limit — so Total ships **as a Docker image on GHCR only**, and there is no `dnx` command for it. Every command in these pages reflects that. Details: [MCP server for .NET]({{< ref "total/net/mcp/_index.md" >}}).
{{< /alert >}}

Then ask your agent, in plain language:

> Convert contract.docx to PDF, watermark it with CONFIDENTIAL, and show me page 1.

## One conversation, several engines

The pattern behind every scenario — each tool writes its result next to the input, and the agent passes that file to the next tool:

```text
user              agent                               Total MCP server
 | "Convert contract.docx to PDF, watermark it CONFIDENTIAL,       |
 |  and show me page 1"                                            |
 |---------------->|                                               |
 |                 |-- conversion_convert ----------------------->|  Conversion
 |                 |   {"file":{"filePath":"contract.docx"},       |  engine
 |                 |    "format":"pdf"}                            |
 |                 |<- Saved to: /data/contract.pdf --------------|
 |                 |-- watermark_add_watermark ------------------>|  Watermark
 |                 |   {"file":{"filePath":"contract.pdf"},        |  engine
 |                 |    "text":"CONFIDENTIAL"}                     |
 |                 |<- Saved to: /data/contract_watermarked.pdf --|
 |                 |-- get_document_page_image ------------------>|  Viewer
 |                 |   {"file":{"filePath":                        |  engine
 |                 |     "contract_watermarked.pdf"}}              |
 |                 |<- [PNG of page 1] ---------------------------|
 |<- "Done: contract_watermarked.pdf, page 1 shown above." -------|
```

With single-product servers the same request needs three servers, each registered and licensed. With Total it is one server, and the agent never leaves it.

## The tools by product

Total's tool names carry the product they come from — `redaction_redact_text`, `watermark_add_watermark` — and each description starts with the product name, so the agent can tell them apart. The operations are those of each product's own MCP server; that server's tools reference has the worked examples, and Total's [tools reference]({{< ref "total/mcp/tools-reference/_index.md" >}}) has the exact parameters of every tool here.

| Product | Tools in Total | The product's own MCP server |
|---|---|---|
| Every format (Parser and Viewer engines, licensing) | [`get_document_info`]({{< ref "total/mcp/tools-reference/get-document-info.md" >}}) · [`get_document_page_image`]({{< ref "total/mcp/tools-reference/get-document-page-image.md" >}}) · [`get_license_status`]({{< ref "total/mcp/tools-reference/get-license-status.md" >}}) | — |
| GroupDocs.Annotation (8) | [`annotation_add_annotation`]({{< ref "total/mcp/tools-reference/annotation-add-annotation.md" >}}) · [`annotation_get_annotations`]({{< ref "total/mcp/tools-reference/annotation-get-annotations.md" >}}) · [`annotation_update_annotation`]({{< ref "total/mcp/tools-reference/annotation-update-annotation.md" >}}) · [`annotation_remove_annotations`]({{< ref "total/mcp/tools-reference/annotation-remove-annotations.md" >}}) · [`annotation_add_reply`]({{< ref "total/mcp/tools-reference/annotation-add-reply.md" >}}) · [`annotation_remove_replies`]({{< ref "total/mcp/tools-reference/annotation-remove-replies.md" >}}) · [`annotation_import_annotations`]({{< ref "total/mcp/tools-reference/annotation-import-annotations.md" >}}) · [`annotation_export_annotations`]({{< ref "total/mcp/tools-reference/annotation-export-annotations.md" >}}) | [tools reference](/annotation/mcp/tools-reference/) |
| GroupDocs.Comparison (1) | [`comparison_compare`]({{< ref "total/mcp/tools-reference/comparison-compare.md" >}}) | [tools reference](/comparison/mcp/tools-reference/) |
| GroupDocs.Conversion (2) | [`conversion_convert`]({{< ref "total/mcp/tools-reference/conversion-convert.md" >}}) · [`conversion_get_supported_formats`]({{< ref "total/mcp/tools-reference/conversion-get-supported-formats.md" >}}) | [tools reference](/conversion/mcp/tools-reference/) |
| GroupDocs.Markdown (2) | [`markdown_convert_to_markdown`]({{< ref "total/mcp/tools-reference/markdown-convert-to-markdown.md" >}}) · [`markdown_compose_from_markdown`]({{< ref "total/mcp/tools-reference/markdown-compose-from-markdown.md" >}}) | [tools reference](/markdown/mcp/tools-reference/) |
| GroupDocs.Merger (2) | [`merger_merge`]({{< ref "total/mcp/tools-reference/merger-merge.md" >}}) · [`merger_split`]({{< ref "total/mcp/tools-reference/merger-split.md" >}}) | [tools reference](/merger/mcp/tools-reference/) |
| GroupDocs.Metadata (2) | [`metadata_read_metadata`]({{< ref "total/mcp/tools-reference/metadata-read-metadata.md" >}}) · [`metadata_remove_metadata`]({{< ref "total/mcp/tools-reference/metadata-remove-metadata.md" >}}) | [tools reference](/metadata/mcp/tools-reference/) |
| GroupDocs.Parser (5) | [`parser_extract_text`]({{< ref "total/mcp/tools-reference/parser-extract-text.md" >}}) · [`parser_extract_tables`]({{< ref "total/mcp/tools-reference/parser-extract-tables.md" >}}) · [`parser_extract_images`]({{< ref "total/mcp/tools-reference/parser-extract-images.md" >}}) · [`parser_extract_metadata`]({{< ref "total/mcp/tools-reference/parser-extract-metadata.md" >}}) · [`parser_extract_barcodes`]({{< ref "total/mcp/tools-reference/parser-extract-barcodes.md" >}}) | [tools reference](/parser/mcp/tools-reference/) |
| GroupDocs.Redaction (4) | [`redaction_redact_text`]({{< ref "total/mcp/tools-reference/redaction-redact-text.md" >}}) · [`redaction_redact_image_area`]({{< ref "total/mcp/tools-reference/redaction-redact-image-area.md" >}}) · [`redaction_redact_annotations`]({{< ref "total/mcp/tools-reference/redaction-redact-annotations.md" >}}) · [`redaction_erase_metadata`]({{< ref "total/mcp/tools-reference/redaction-erase-metadata.md" >}}) | [tools reference](/redaction/mcp/tools-reference/) |
| GroupDocs.Signature (7) | [`signature_sign`]({{< ref "total/mcp/tools-reference/signature-sign.md" >}}) · [`signature_verify`]({{< ref "total/mcp/tools-reference/signature-verify.md" >}}) · [`signature_search_text_signatures`]({{< ref "total/mcp/tools-reference/signature-search-text-signatures.md" >}}) · [`signature_search_barcodes`]({{< ref "total/mcp/tools-reference/signature-search-barcodes.md" >}}) · [`signature_search_qr_codes`]({{< ref "total/mcp/tools-reference/signature-search-qr-codes.md" >}}) · [`signature_search_digital_signatures`]({{< ref "total/mcp/tools-reference/signature-search-digital-signatures.md" >}}) · [`signature_search_image_signatures`]({{< ref "total/mcp/tools-reference/signature-search-image-signatures.md" >}}) | [tools reference](/signature/mcp/tools-reference/) |
| GroupDocs.Watermark (3) | [`watermark_add_watermark`]({{< ref "total/mcp/tools-reference/watermark-add-watermark.md" >}}) · [`watermark_search_watermarks`]({{< ref "total/mcp/tools-reference/watermark-search-watermarks.md" >}}) · [`watermark_remove_watermarks`]({{< ref "total/mcp/tools-reference/watermark-remove-watermarks.md" >}}) | [tools reference](/watermark/mcp/tools-reference/) |
| GroupDocs.Viewer | page images through [`get_document_page_image`]({{< ref "total/mcp/tools-reference/get-document-page-image.md" >}}) | [tools reference](/viewer/mcp/tools-reference/) |
| GroupDocs.Assembly | **not in Total** — run its own server next to it | [tools reference](/assembly/mcp/tools-reference/) |
| GroupDocs.Editor | **not in Total** — run its own server next to it | [tools reference](/editor/mcp/tools-reference/) |
| GroupDocs.Search | **not in Total** — run its own server next to it | [tools reference](/search/mcp/tools-reference/) |

## Total or a single-product server

| You need | Run |
|---|---|
| Several products in one conversation — convert then watermark, compare then redact, parse then sign | **Total** |
| One license for everything: a `GroupDocs.Total.lic`, or one metered key pair | **Total** |
| One product only, the smallest download, or a run without Docker (`dnx` works for most single-product servers) | **The product's own server** |
| The newest engine release of one product — Total runs the engines of the GroupDocs.Total package it is built on | **The product's own server** |
| An operation Total does not have: [`analyze_changes`](/comparison/mcp/tools-reference/analyze-changes/) (GroupDocs.Comparison); [`write_metadata`](/metadata/mcp/tools-reference/write-metadata/), [`search_metadata`](/metadata/mcp/tools-reference/search-metadata/) (GroupDocs.Metadata); [`get_view_info`](/viewer/mcp/tools-reference/get-view-info/) (GroupDocs.Viewer); [`add_image_watermark`](/watermark/mcp/tools-reference/add-image-watermark/) (GroupDocs.Watermark) | **The product's own server** |
| GroupDocs.Search, GroupDocs.Editor or GroupDocs.Assembly | **Their own servers** — next to Total is fine |
| As few tool descriptions in the model's context as possible | **The product's own server**, or switch off unused tools in your client |

Do not register Total **and** the single-product servers it contains in one client: the agent would see two tools for each job. Every server, with its install command: [all GroupDocs MCP servers]({{< ref "total/mcp/servers.md" >}}).

## Scenarios

* [Convert, then watermark]({{< ref "total/mcp/use-cases/convert-and-watermark-in-one-conversation.md" >}}) — a PDF with CONFIDENTIAL on every page, from a Word file, in one prompt.
* [Compare, then redact]({{< ref "total/mcp/use-cases/compare-then-redact-before-sharing.md" >}}) — share what changed between two versions without the personal data in them.
* [Parse, then sign]({{< ref "total/mcp/use-cases/sign-a-document-with-data-read-from-it.md" >}}) — a QR code signature that carries the invoice number and total read from the invoice.
* [Build a disclosure pack]({{< ref "total/mcp/use-cases/build-a-disclosure-pack-with-one-server.md" >}}) — convert, merge, redact, watermark and strip metadata, in order.
* [On-premise architecture]({{< ref "total/mcp/use-cases/on-premise-document-processing.md" >}}) — what stays on the machine, and what travels.

## Install for your platform

Installation, prerequisites, and client configuration are platform-specific; the tools and licensing model are the same everywhere.

| Platform | Status | Install and setup |
|---|---|---|
| .NET | **Available** (Docker only) | [MCP server for .NET]({{< ref "total/net/mcp/_index.md" >}}) |
| Java | Planned | [Tell us you need it](https://forum.groupdocs.com/c/total/) |
| Python | Planned | [Tell us you need it](https://forum.groupdocs.com/c/total/) |
| Node.js | Planned | [Tell us you need it](https://forum.groupdocs.com/c/total/) |

## Supported AI clients

| Client | How it connects |
|---|---|
| Claude Desktop | `claude_desktop_config.json` |
| Claude Code | `claude mcp add` CLI |
| VS Code / GitHub Copilot | user-level or workspace `mcp.json` |
| Visual Studio 2022 (17.14+) | `.mcp.json` in the solution root |
| Cursor | `~/.cursor/mcp.json` |
| Windsurf | `~/.codeium/windsurf/mcp_config.json` |
| Cline | Cline MCP settings |
| Codex CLI | `codex mcp add` CLI |
| JetBrains Rider | manual registration (Settings → AI Assistant → MCP) |

Exact config blocks for every client: [Register in AI clients]({{< ref "total/net/mcp/install-in-ai-clients.md" >}}). The [GroupDocs MCP Installer](https://github.com/groupdocs/GroupDocs.Mcp.Installer) registers Total in several clients at once with `-Products total -Channel docker`.

## How it works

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

The server uses MCP's **local stdio transport**: your AI client starts the container as a child process and talks to it over standard input/output. Every engine runs **in that one process** — no inbound ports, no external endpoints, no telemetry. What stays local and what reaches your model provider: [On-premise architecture]({{< ref "total/mcp/use-cases/on-premise-document-processing.md" >}}).

## Delivery channel

| | Docker (the only channel) |
|---|---|
| Prerequisites | Docker. No .NET SDK — the runtime is in the image |
| Image | `ghcr.io/groupdocs-total/total-net-mcp` on [GHCR](https://github.com/orgs/groupdocs-total/packages/container/package/total-net-mcp) |
| Architectures | linux/amd64 + linux/arm64 (Apple Silicon native) |
| Size | about 645 MiB to download — pull it once, deliberately |
| MCP Registry | [`io.github.groupdocs-total/groupdocs-total-mcp`](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.groupdocs-total/groupdocs-total-mcp) |

## Resources

* [Product page](https://products.groupdocs.com/total/mcp/) · [Quick start]({{< ref "total/mcp/getting-started/_index.md" >}}) · [Use cases]({{< ref "total/mcp/use-cases/_index.md" >}}) · [Supported formats]({{< ref "total/mcp/supported-formats.md" >}}) · [Troubleshooting & FAQ]({{< ref "total/mcp/troubleshooting-faq.md" >}}) · [What's new]({{< ref "total/mcp/whats-new.md" >}})
* GitHub: [server source](https://github.com/groupdocs-total/GroupDocs.Total.Mcp) · [integration tests](https://github.com/groupdocs-total/GroupDocs.Total.Mcp.Tests)
* [Docker image](https://github.com/orgs/groupdocs-total/packages/container/package/total-net-mcp) · [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.groupdocs-total/groupdocs-total-mcp) · [All GroupDocs MCP servers]({{< ref "total/mcp/servers.md" >}})
* The library behind it: [GroupDocs.Total for .NET]({{< ref "total/net/_index.md" >}})
* Questions: [Total forum](https://forum.groupdocs.com/c/total/)
