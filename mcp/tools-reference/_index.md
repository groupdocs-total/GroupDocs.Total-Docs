---
id: mcp-tools-reference
url: total/mcp/tools-reference
title: Tools reference
weight: 2
description: "Complete reference of every tool the GroupDocs.Total MCP server exposes to AI agents, with parameters, example prompts, and results."
keywords: GroupDocs Total MCP tools, combined document tools for AI agents, convert watermark redact sign MCP tools, MCP tools reference
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.1
toc: True
---

Complete reference of every tool the GroupDocs.Total MCP server exposes to AI agents, with parameters, example prompts, and results. Captured from a live `tools/list` call against server version **26.12.1** (raw capture: `tools-list.generated.json` in this section's source).

| Tool | What it does |
|---|---|
| [`get_document_info`]({{< ref "total/mcp/tools-reference/get-document-info.md" >}}) | Returns file type, page count and size of any document (Parser engine, 170+ formats) |
| [`get_document_page_image`]({{< ref "total/mcp/tools-reference/get-document-page-image.md" >}}) | Renders up to 5 pages as PNG images returned inline (Viewer engine) |
| [`get_license_status`]({{< ref "total/mcp/tools-reference/get-license-status.md" >}}) | Reports the active licensing mode and, under metered licensing, consumption |
| [`annotation_add_annotation`]({{< ref "total/mcp/tools-reference/annotation-add-annotation.md" >}}) | Adds a text field, area, point, arrow, highlight, underline or strikeout annotation |
| [`annotation_get_annotations`]({{< ref "total/mcp/tools-reference/annotation-get-annotations.md" >}}) | Lists annotations as JSON - id, type, message, page, box, user, replies |
| [`annotation_update_annotation`]({{< ref "total/mcp/tools-reference/annotation-update-annotation.md" >}}) | Changes an annotation's message or box by id |
| [`annotation_remove_annotations`]({{< ref "total/mcp/tools-reference/annotation-remove-annotations.md" >}}) | Removes annotations by id, or all of them |
| [`annotation_add_reply`]({{< ref "total/mcp/tools-reference/annotation-add-reply.md" >}}) | Adds a reply to an annotation's comment thread |
| [`annotation_remove_replies`]({{< ref "total/mcp/tools-reference/annotation-remove-replies.md" >}}) | Removes replies by id, by author, or all of them |
| [`annotation_import_annotations`]({{< ref "total/mcp/tools-reference/annotation-import-annotations.md" >}}) | Imports annotations from an XML export or another annotated document |
| [`annotation_export_annotations`]({{< ref "total/mcp/tools-reference/annotation-export-annotations.md" >}}) | Exports a document's annotations to an XML file |
| [`comparison_compare`]({{< ref "total/mcp/tools-reference/comparison-compare.md" >}}) | Compares two documents and saves a marked-up result with the change count |
| [`conversion_convert`]({{< ref "total/mcp/tools-reference/conversion-convert.md" >}}) | Converts a document to another format - PDF, DOCX, XLSX, PPTX, HTML, PNG and more |
| [`conversion_get_supported_formats`]({{< ref "total/mcp/tools-reference/conversion-get-supported-formats.md" >}}) | Lists every format a document can be converted to |
| [`markdown_convert_to_markdown`]({{< ref "total/mcp/tools-reference/markdown-convert-to-markdown.md" >}}) | Converts a document to Markdown, saved to storage and returned inline |
| [`markdown_compose_from_markdown`]({{< ref "total/mcp/tools-reference/markdown-compose-from-markdown.md" >}}) | Composes DOCX, PDF, HTML and other documents from Markdown |
| [`merger_merge`]({{< ref "total/mcp/tools-reference/merger-merge.md" >}}) | Merges 2-4 documents of the same format into one |
| [`merger_split`]({{< ref "total/mcp/tools-reference/merger-split.md" >}}) | Extracts the pages you name, each as its own document |
| [`metadata_read_metadata`]({{< ref "total/mcp/tools-reference/metadata-read-metadata.md" >}}) | Reads all metadata properties as JSON, grouped by package |
| [`metadata_remove_metadata`]({{< ref "total/mcp/tools-reference/metadata-remove-metadata.md" >}}) | Removes all metadata and saves a clean copy |
| [`parser_extract_text`]({{< ref "total/mcp/tools-reference/parser-extract-text.md" >}}) | Extracts plain text, from one page or the whole document |
| [`parser_extract_tables`]({{< ref "total/mcp/tools-reference/parser-extract-tables.md" >}}) | Extracts tables as Markdown or JSON |
| [`parser_extract_images`]({{< ref "total/mcp/tools-reference/parser-extract-images.md" >}}) | Extracts embedded images and saves them to storage |
| [`parser_extract_metadata`]({{< ref "total/mcp/tools-reference/parser-extract-metadata.md" >}}) | Extracts document properties as a flat JSON object |
| [`parser_extract_barcodes`]({{< ref "total/mcp/tools-reference/parser-extract-barcodes.md" >}}) | Finds and decodes barcodes and QR codes on document pages |
| [`redaction_redact_text`]({{< ref "total/mcp/tools-reference/redaction-redact-text.md" >}}) | Replaces text that matches a regular expression |
| [`redaction_redact_image_area`]({{< ref "total/mcp/tools-reference/redaction-redact-image-area.md" >}}) | Blacks out a rectangle on a page |
| [`redaction_redact_annotations`]({{< ref "total/mcp/tools-reference/redaction-redact-annotations.md" >}}) | Redacts or deletes annotations that match a regular expression |
| [`redaction_erase_metadata`]({{< ref "total/mcp/tools-reference/redaction-erase-metadata.md" >}}) | Erases all metadata or the fields you name |
| [`signature_sign`]({{< ref "total/mcp/tools-reference/signature-sign.md" >}}) | Signs with a text, QR code, barcode or digital certificate signature |
| [`signature_verify`]({{< ref "total/mcp/tools-reference/signature-verify.md" >}}) | Verifies the signatures in a document and returns a JSON report |
| [`signature_search_text_signatures`]({{< ref "total/mcp/tools-reference/signature-search-text-signatures.md" >}}) | Finds text signatures, optionally filtered by their text |
| [`signature_search_barcodes`]({{< ref "total/mcp/tools-reference/signature-search-barcodes.md" >}}) | Finds barcode signatures, optionally filtered by decoded text |
| [`signature_search_qr_codes`]({{< ref "total/mcp/tools-reference/signature-search-qr-codes.md" >}}) | Finds QR code signatures, optionally filtered by decoded text |
| [`signature_search_digital_signatures`]({{< ref "total/mcp/tools-reference/signature-search-digital-signatures.md" >}}) | Finds digital certificate signatures - signer, issuer, validity |
| [`signature_search_image_signatures`]({{< ref "total/mcp/tools-reference/signature-search-image-signatures.md" >}}) | Finds image signatures and returns them as base64 PNGs |
| [`watermark_add_watermark`]({{< ref "total/mcp/tools-reference/watermark-add-watermark.md" >}}) | Adds a text watermark with font size and rotation |
| [`watermark_search_watermarks`]({{< ref "total/mcp/tools-reference/watermark-search-watermarks.md" >}}) | Lists the watermarks in a document as JSON |
| [`watermark_remove_watermarks`]({{< ref "total/mcp/tools-reference/watermark-remove-watermarks.md" >}}) | Removes watermarks by text, or all of them |

## The FileInput shape

Every tool takes its document through the same `file` object — pass **either** a name from your storage folder **or** inline content:

```json
{ "file": { "filePath": "contract.pdf" } }
```

| Field | Type | Description |
|---|---|---|
| `filePath` | string | File path or name in the configured storage folder |
| `fileContent` | string | Base64-encoded file content (alternative to `filePath`) |
| `fileName` | string | Original filename with extension — required with `fileContent`. It also works on its own, resolved from the storage folder exactly like `filePath` |

You rarely write this JSON yourself: the AI agent does, from your plain-language prompt. Missing files are not an error to fear — the tool responds with the list of available files so the agent can correct itself.
