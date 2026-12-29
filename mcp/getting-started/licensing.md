---
id: mcp-licensing
url: total/mcp/getting-started/licensing
title: Licensing
weight: 7
description: "The GroupDocs.Total MCP server runs in evaluation mode out of the box; one GroupDocs.Total license file or one metered key pair unlocks every bundled engine. Check the mode with get_license_status."
keywords: GroupDocs Total MCP license, MCP server evaluation mode, one license all GroupDocs engines, metered license MCP, GROUPDOCS_METERED_PUBLIC_KEY, get_license_status
productName: GroupDocs.Total MCP Server
toc: True
---

The GroupDocs.Total MCP server runs in **evaluation mode out of the box** — no sign-up, no key. **One license covers every bundled engine**: mount your `GroupDocs.Total.lic` into the container and point `GROUPDOCS_LICENSE_PATH` at it, or set one metered key pair.

**The MCP server itself is open source (MIT); the underlying GroupDocs engines require a license for production use.**

There are three modes. The server takes the first one that is configured:

| Mode | Configure | Result |
|---|---|---|
| **Metered** (pay-per-use) | `GROUPDOCS_METERED_PUBLIC_KEY` **and** `GROUPDOCS_METERED_PRIVATE_KEY` | Billed for what you process; no evaluation limits |
| **License file** | `GROUPDOCS_LICENSE_PATH` | Fully licensed; works offline |
| **Evaluation** | nothing | Each bundled engine applies its own limits — watermarks or notices in output, page limits, caps on documents per process |

{{< alert style="info" >}}
**Metered wins.** If both metered keys and a license file are configured, the server uses metered licensing and ignores the file — and says so in its startup log.
{{< /alert >}}

## Evaluation mode limitations

Without a license:

* **Each bundled engine applies its own evaluation limits**: output files can carry evaluation watermarks or notices, some engines process only the first pages, and some cap how many documents one server process may open: Conversion 10, Metadata 15, Redaction 25. Restarting the server resets the count.
* Responses of the tools that write files start with an `[Evaluation mode]` line, so an agent can tell you.
* A pipeline compounds the limits: a document that passes through a converter, a redactor and a watermarker in evaluation mode can carry a notice from each.
* The engines' own evaluation terms: [licensing and evaluation]({{< ref "total/net/getting-started/licensing-and-subscription.md" >}}).

An **empty** license path is always safe — the server continues in evaluation mode; it never errors because a license is absent.

## Applying a license file

Mount the license folder read-only and point the variable at the file **inside** the container:

```bash
docker run --rm -i -v /path/to/documents:/data \
  -v /path/to/license-folder:/license:ro \
  -e GROUPDOCS_LICENSE_PATH=/license/GroupDocs.Total.lic \
  ghcr.io/groupdocs-total/total-net-mcp:latest
```

In a client config, the same three arguments go into `args` before the image name. The file is applied to the whole bundle in one call, so every engine the tools use is licensed. Like your documents, **it never leaves your machine**.

## Metered (pay-per-use) licensing

Metered licensing bills you for what you actually process, which suits AI agents: their usage is bursty and hard to size in advance. **One key pair covers every GroupDocs product and platform**; the server hands it to each engine it has tools for, and the consumption it reports is account-wide. Forward the two variables to the container **by name** — `-e VAR` with no value copies it from the launching process, so the key never appears in a config file:

```bash
docker run --rm -i -v /path/to/documents:/data \
  -e GROUPDOCS_METERED_PUBLIC_KEY -e GROUPDOCS_METERED_PRIVATE_KEY \
  ghcr.io/groupdocs-total/total-net-mcp:latest
```

Set both variables in your OS environment (a stdio server inherits its client's environment). Never commit a literal private key in a project-scoped `.mcp.json`.

{{< alert style="warning" >}}
**Both keys are required, and metered mode needs outbound connectivity.** With only one key set the server ignores the metered configuration and says so. Usage — never document content — is reported to GroupDocs servers, so firewalled deployments must allow that egress or use a license file.
{{< /alert >}}

## Confirming which mode is active

Ask your agent *"is the Total server licensed?"*. The [`get_license_status`]({{< ref "total/mcp/tools-reference/get-license-status.md" >}}) tool answers without opening a document:

```json
{
  "mode": "evaluation",
  "licensed": false,
  "server": { "name": "GroupDocs.Total.Mcp", "version": "26.12.3" },
  "engine": { "name": "GroupDocs.Total", "version": "26.12" },
  "note": "No license configured — output may carry evaluation limitations. ..."
}
```

`engine` is the GroupDocs.Total package the server is built on, which carries every bundled engine. If a key pair is rejected, the mode falls back and `note` says why — so a mistyped key surfaces here instead of as an evaluation notice in every document the pipeline produced.

## Getting a license

* [Free 30-day temporary license](https://purchase.groupdocs.com/temporary-license/) — full functionality for evaluation.
* [Purchase GroupDocs.Total](https://purchase.groupdocs.com/pricing/total/net) · [Product page](https://products.groupdocs.com/total/mcp/)
* The library's licensing terms: [licensing and evaluation]({{< ref "total/net/getting-started/licensing-and-subscription.md" >}})
