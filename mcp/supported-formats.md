---
id: mcp-supported-formats
url: total/mcp/supported-formats
title: Supported formats
weight: 4
description: "The GroupDocs.Total MCP server opens 170+ formats — PDF, Word, Excel, PowerPoint, OpenDocument, images, e-books, email and more; which formats a tool accepts depends on the engine behind it."
keywords: MCP server supported formats, GroupDocs Total formats, convert PDF Word Excel MCP, which formats can AI agent process
productName: GroupDocs.Total MCP Server
toc: True
---

The server opens **170+ formats** — PDF, Word, Excel, PowerPoint, OpenDocument, images, e-books, email, CAD and more. **Each tool accepts the formats of the engine behind it**: the converter reads more than the redactor, and a watermark goes where the Watermark engine can put one. The library's canonical matrix: [supported document formats]({{< ref "total/net/getting-started/supported-document-formats.md" >}}).

| Tools | First tool of the family | Formats | Full list |
|---|---|---|---|
| Document info | [`get_document_info`]({{< ref "total/mcp/tools-reference/get-document-info.md" >}}) | 170+ — PDF, Office, OpenDocument, images, e-books, CAD, email | [parser formats](/parser/mcp/supported-formats/) |
| Page images | [`get_document_page_image`]({{< ref "total/mcp/tools-reference/get-document-page-image.md" >}}) | 170+ — the same families, rendered to PNG | [viewer formats](/viewer/mcp/supported-formats/) |
| Annotation | [`annotation_add_annotation`]({{< ref "total/mcp/tools-reference/annotation-add-annotation.md" >}}) | see the product's list | [annotation formats](/annotation/mcp/supported-formats/) |
| Comparison | [`comparison_compare`]({{< ref "total/mcp/tools-reference/comparison-compare.md" >}}) | see the product's list | [comparison formats](/comparison/mcp/supported-formats/) |
| Conversion | [`conversion_convert`]({{< ref "total/mcp/tools-reference/conversion-convert.md" >}}) | see the product's list | [conversion formats](/conversion/mcp/supported-formats/) |
| Markdown | [`markdown_convert_to_markdown`]({{< ref "total/mcp/tools-reference/markdown-convert-to-markdown.md" >}}) | see the product's list | [markdown formats](/markdown/mcp/supported-formats/) |
| Merger | [`merger_merge`]({{< ref "total/mcp/tools-reference/merger-merge.md" >}}) | see the product's list | [merger formats](/merger/mcp/supported-formats/) |
| Metadata | [`metadata_read_metadata`]({{< ref "total/mcp/tools-reference/metadata-read-metadata.md" >}}) | see the product's list | [metadata formats](/metadata/mcp/supported-formats/) |
| Parser | [`parser_extract_text`]({{< ref "total/mcp/tools-reference/parser-extract-text.md" >}}) | see the product's list | [parser formats](/parser/mcp/supported-formats/) |
| Redaction | [`redaction_redact_text`]({{< ref "total/mcp/tools-reference/redaction-redact-text.md" >}}) | see the product's list | [redaction formats](/redaction/mcp/supported-formats/) |
| Signature | [`signature_sign`]({{< ref "total/mcp/tools-reference/signature-sign.md" >}}) | see the product's list | [signature formats](/signature/mcp/supported-formats/) |
| Watermark | [`watermark_add_watermark`]({{< ref "total/mcp/tools-reference/watermark-add-watermark.md" >}}) | see the product's list | [watermark formats](/watermark/mcp/supported-formats/) |

The "Full list" pages belong to each product's own MCP server, which runs the same engine family.

**Three rules that explain most results**

* **When in doubt, convert to PDF first.** Every engine reads PDF; a pipeline that starts with [`conversion_convert`]({{< ref "total/mcp/tools-reference/conversion-convert.md" >}}) to `pdf` avoids a format one later step cannot open.
* **Ask before converting.** [`conversion_get_supported_formats`]({{< ref "total/mcp/tools-reference/conversion-get-supported-formats.md" >}}) lists the targets for a given file, so the agent does not guess.
* **A scanned PDF has no text.** Text tools read born-digital documents; a scanned PDF without a text layer has no text to extract, search or redact by pattern. [`parser_extract_text`]({{< ref "total/mcp/tools-reference/parser-extract-text.md" >}}) does read pictures (PNG, JPG, TIFF, BMP) with OCR, so convert the scan to `tiff` first and read that file. [`redaction_redact_image_area`]({{< ref "total/mcp/tools-reference/redaction-redact-image-area.md" >}}) still covers an area of a scan.
