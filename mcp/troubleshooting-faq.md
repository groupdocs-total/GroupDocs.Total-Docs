---
id: mcp-troubleshooting-faq
url: total/mcp/troubleshooting-faq
title: Troubleshooting & FAQ
weight: 5
description: "Solutions to the most common GroupDocs.Total MCP server issues — server not appearing in the client, startup failures, missing native dependencies, and first-launch timeouts."
keywords: MCP server not showing up in Claude Desktop, Claude can't see MCP tools, MCP server failed to start, docker daemon not reachable, too many MCP tools, GroupDocs Total MCP or single product server, all-in-one document MCP server
productName: GroupDocs.Total MCP Server
toc: True
---

Solutions to the most common GroupDocs.Total MCP server issues — server not appearing in the client, startup failures, missing native dependencies, and first-launch timeouts.

{{< alert style="info" >}}
**Platform-specific troubleshooting:** this product runs as a Docker container, so runtime problems are Docker problems — the daemon, volume mounts, file ownership on Linux, and the first image pull. See [Troubleshooting (.NET)]({{< ref "total/net/mcp/troubleshooting.md" >}}). The issues on this page apply to every platform.
{{< /alert >}}

## Why is my MCP server not showing up in Claude Desktop?

1. **Restart the client** — every client reads its MCP config only at startup.
2. Check the config file location for your OS ([per-client reference]({{< ref "total/net/mcp/install-in-ai-clients.md" >}})) and that the entry sits under the right root key (`mcpServers` for Claude Desktop/Cursor/Windsurf, `servers` for VS Code/VS 2022).
3. Validate the JSON — a trailing comma silently breaks the whole file. If you used the [installer](https://github.com/groupdocs/GroupDocs.Mcp.Installer), a timestamped `.bak` of your previous config sits next to the file for comparison.

## The first tool call is slow or fails once, then works

A **cold cache**: on the very first use the server's package or image is still downloading while the client is already waiting on the connection. Warming it once fixes it for good — the exact command depends on your build: [.NET]({{< ref "total/net/mcp/troubleshooting.md" >}}#the-first-tool-call-is-slow-or-times-out-once-and-then-works).

## The server fails to start, or a runtime dependency is missing

These are properties of the build you run rather than of MCP, so the fixes live with the platform:

| Symptom | Where the fix is |
|---|---|
| "docker daemon not reachable" | [.NET troubleshooting]({{< ref "total/net/mcp/troubleshooting.md" >}}#docker-daemon-not-reachable) — start Docker Desktop or `dockerd` |
| Output files are not written (Linux) | [.NET troubleshooting]({{< ref "total/net/mcp/troubleshooting.md" >}}#output-files-are-not-written-linux) — run the container with `--user` |
| A step cannot find the file the previous step wrote | [.NET troubleshooting]({{< ref "total/net/mcp/troubleshooting.md" >}}#a-step-cannot-find-the-file-the-previous-step-wrote) — output and storage are different folders |
| You were told to run `dnx` | Total has no .NET tool package — [why]({{< ref "total/net/mcp/troubleshooting.md" >}}#why-is-there-no-dnx-command-for-total) |

## The agent says a file does not exist

Pass the **file name**, as it appears in the storage folder — `contract.pdf`, not `C:/Users/me/contract.pdf`. When a name is not found the tool answers with the files it can see, so the agent can correct itself. In Docker the storage folder is whatever you mounted at `/data` ([configuration]({{< ref "total/net/mcp/configuration.md" >}})).

## Should I use Total or the single-product servers?

Total when one conversation needs **several products** — convert then watermark, compare then redact, parse then sign — and you want one server, one image and one license. A single-product server when you need **one product, its newest engine, or a tool Total does not have** (`analyze_changes`, `write_metadata`, `search_metadata`, `get_view_info`, `add_image_watermark`), or anything from GroupDocs.Search, GroupDocs.Editor or GroupDocs.Assembly, which Total does not contain. The full comparison is on the [hub]({{< ref "total/mcp/_index.md" >}}#total-or-a-single-product-server).

## Can I run Total next to the single-product servers?

You can, but do not register the products Total already contains: the agent then sees two tools for the same job (`watermark_add_watermark` and `add_watermark`) and picks between them on wording. Total **plus** Search, Editor or Assembly is a sensible pair — those are not inside it. The [GroupDocs MCP Installer](https://github.com/groupdocs/GroupDocs.Mcp.Installer) knows which combinations are redundant.

## Are 39 tools too many for my agent?

Every tool description is sent to the model, so a large toolset costs context and gives the agent more to choose from. Total keeps it workable with product-prefixed names (`redaction_redact_text`, `parser_extract_text`) and descriptions that open with the product name. If your client lets you switch tools off per server (VS Code and Cursor do), switch off the families you never use — or run the one or two single-product servers you need instead.

## Why does every step write a new file?

So the source is never lost. Each tool writes next to its input with a suffix — `contract.pdf`, `contract_watermarked.pdf`, `contract_watermarked_redacted.pdf` — and the response names the file it wrote, which the agent passes to the next call. The redaction tools and `markdown_compose_from_markdown` replace an earlier output of the same name; the annotation edits (`annotation_update_annotation`, `annotation_remove_annotations`, the reply tools, `annotation_import_annotations`) save the document **in place**.

## Which engine versions does Total run?

The ones inside the **GroupDocs.Total for .NET** package it is built on — [`get_license_status`]({{< ref "total/mcp/tools-reference/get-license-status.md" >}}) names the version. The single-product servers follow each product's own releases and can be newer.

## Why is there no `dnx` command for Total?

Because there is no .NET tool package: the packed tool, with every bundled engine, is about 393 MiB — over nuget.org's 250 MB limit. Total ships **as a Docker image only**, on GHCR. See [MCP server for .NET]({{< ref "total/net/mcp/_index.md" >}}).

## Verifying an installation end-to-end

Ask your agent *"list your GroupDocs Total tools and the license status"* — it should name `get_document_info`, `get_document_page_image`, `get_license_status`, `annotation_add_annotation`, `annotation_get_annotations`, `annotation_update_annotation`, `annotation_remove_annotations`, `annotation_add_reply`, `annotation_remove_replies`, `annotation_import_annotations`, `annotation_export_annotations`, `comparison_compare`, `conversion_convert`, `conversion_get_supported_formats`, `markdown_convert_to_markdown`, `markdown_compose_from_markdown`, `merger_merge`, `merger_split`, `metadata_read_metadata`, `metadata_remove_metadata`, `parser_extract_text`, `parser_extract_tables`, `parser_extract_images`, `parser_extract_metadata`, `parser_extract_barcodes`, `redaction_redact_text`, `redaction_redact_image_area`, `redaction_redact_annotations`, `redaction_erase_metadata`, `signature_sign`, `signature_verify`, `signature_search_text_signatures`, `signature_search_barcodes`, `signature_search_qr_codes`, `signature_search_digital_signatures`, `signature_search_image_signatures`, `watermark_add_watermark`, `watermark_search_watermarks`, `watermark_remove_watermarks`. For a scripted check that performs the real MCP handshake and a live call through the engine, see [verifying a .NET installation]({{< ref "total/net/mcp/troubleshooting.md" >}}#verifying-an-installation-end-to-end).

## Still stuck?

Post your config (redact license paths) and the client name in the [Total forum](https://forum.groupdocs.com/c/total/). Bugs: [GitHub issues](https://github.com/groupdocs-total/GroupDocs.Total.Mcp/issues).
