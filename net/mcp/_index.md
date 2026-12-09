---
id: mcp-net
url: total/net/mcp
title: MCP server for .NET
linkTitle: MCP Server
weight: 7
description: "Install and configure the GroupDocs.Total MCP server for .NET — a Docker-only product on GHCR: per-OS Docker setup, one-click client links, and the environment-variable reference."
keywords: GroupDocs.Total MCP .NET, MCP server Docker image, GroupDocs Total MCP install, Model Context Protocol .NET, all-in-one document MCP server docker
productName: GroupDocs.Total MCP Server for .NET
hideChildren: True
toc: True
---

Everything needed to **install and run** the GroupDocs.Total MCP server on the .NET platform. What the server *does* — its tools, use cases, and licensing model — is platform-independent and lives in the [MCP server section]({{< ref "total/mcp/_index.md" >}}).

{{< alert style="info" >}}
**This product ships via Docker only.** The packed .NET tool, with every bundled engine, is about 393 MiB — over nuget.org's 250 MB package limit — so Total ships as a Docker image on GHCR, and `dnx` and `dotnet tool install` are not available for it.
{{< /alert >}}

| The .NET build at a glance | |
|---|---|
| Container image | `ghcr.io/groupdocs-total/total-net-mcp` ([GHCR](https://github.com/orgs/groupdocs-total/packages/container/package/total-net-mcp)) |
| One-command run | `docker run --rm -i -v $(pwd)/documents:/data ghcr.io/groupdocs-total/total-net-mcp:latest` |
| Current version | **26.12.0** (tagged `:latest` and `:26.12.0`) |
| Prerequisites | Docker. No .NET SDK — the runtime and every native library are inside the image |
| Architectures | linux/amd64 + linux/arm64 (Apple Silicon native) |
| Tools | thirty-nine, from the GroupDocs products the image bundles — [tools reference]({{< ref "total/mcp/tools-reference/_index.md" >}}) |
| MCP Registry | [`io.github.groupdocs-total/groupdocs-total-mcp`](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.groupdocs-total/groupdocs-total-mcp) |
| Source | [GroupDocs.Total.Mcp on GitHub](https://github.com/groupdocs-total/GroupDocs.Total.Mcp) |
| Release notes | [changelog](https://github.com/groupdocs-total/GroupDocs.Total.Mcp/tree/main/changelog) · [GitHub releases](https://github.com/groupdocs-total/GroupDocs.Total.Mcp/releases) |

## Start here

1. **Install Docker** for your operating system — [Windows]({{< ref "total/net/mcp/windows-installation.md" >}}) · [Linux]({{< ref "total/net/mcp/linux-installation.md" >}}) · [macOS]({{< ref "total/net/mcp/macos-installation.md" >}})
2. **Register it in your AI client** — [one-click links and per-client configs]({{< ref "total/net/mcp/install-in-ai-clients.md" >}})
3. **Point it at your documents** — [configuration]({{< ref "total/net/mcp/configuration.md" >}})
4. **License it** — evaluation, a license file, or metered keys: [Licensing]({{< ref "total/mcp/getting-started/licensing.md" >}})

## In this section

* [Install on Windows]({{< ref "total/net/mcp/windows-installation.md" >}})
* [Install on Linux]({{< ref "total/net/mcp/linux-installation.md" >}}) — including running the container as your user
* [Install on macOS]({{< ref "total/net/mcp/macos-installation.md" >}})
* [Register in AI clients]({{< ref "total/net/mcp/install-in-ai-clients.md" >}}) — VS Code, Cursor, Claude, Visual Studio, Windsurf, Cline, Codex, Rider
* [Configuration]({{< ref "total/net/mcp/configuration.md" >}}) — volumes, output folder, license, metered keys
* [System requirements]({{< ref "total/net/mcp/system-requirements.md" >}})
* [Troubleshooting (.NET)]({{< ref "total/net/mcp/troubleshooting.md" >}}) — Docker daemon, volumes, file ownership, image pulls

## Platform-independent reference

* [Tools reference]({{< ref "total/mcp/tools-reference/_index.md" >}}) — grouped by product on the [hub]({{< ref "total/mcp/_index.md" >}}#the-tools-by-product)
* [Use cases]({{< ref "total/mcp/use-cases/_index.md" >}}) · [Supported formats]({{< ref "total/mcp/supported-formats.md" >}}) · [Troubleshooting & FAQ]({{< ref "total/mcp/troubleshooting-faq.md" >}})
* [All GroupDocs MCP servers]({{< ref "total/mcp/servers.md" >}})
