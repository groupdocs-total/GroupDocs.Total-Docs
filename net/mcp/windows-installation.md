---
id: mcp-windows-installation
url: total/net/mcp/windows-installation
title: Install on Windows
weight: 2
description: "Install the GroupDocs.Total MCP server on Windows with Docker Desktop and register it in Claude Desktop, VS Code, Cursor and other clients."
keywords: install MCP server Windows, MCP server Docker Desktop Windows, Claude Desktop MCP Windows config location, GroupDocs Total MCP Windows
productName: GroupDocs.Total MCP Server for .NET
toc: True
---

Install the GroupDocs.Total MCP server on **Windows** with Docker Desktop:

```powershell
winget install --id Docker.DockerDesktop
docker pull ghcr.io/groupdocs-total/total-net-mcp:latest
docker run --rm -i -v C:/Docs:/data `
  ghcr.io/groupdocs-total/total-net-mcp:latest
```

Then register it in your AI client — [Register in AI clients]({{< ref "total/net/mcp/install-in-ai-clients.md" >}}) has the exact block per client — and restart the client.

{{< alert style="info" >}}
**Docker is the only channel for this product.** The packed .NET tool, with every bundled engine, is about 524 MiB — over nuget.org's 250 MB package limit — so Total ships as a Docker image on GHCR, and `dnx` and `dotnet tool install` are not available for it.
{{< /alert >}}

## Prerequisites

Docker Desktop. **Start it once** after installing so it finishes its WSL2 first-run setup. No .NET SDK is required: the runtime and every native dependency live inside the image (about 645 MiB to download for 26.12.3 (648 MiB amd64, 644 MiB arm64) — pull it before your client first needs it).

## Guided install

The [GroupDocs MCP Installer](https://github.com/groupdocs/GroupDocs.Mcp.Installer) registers Total in several clients at once — select the Docker channel:

```powershell
git clone https://github.com/groupdocs/GroupDocs.Mcp.Installer.git
cd GroupDocs.Mcp.Installer
./install-groupdocs-mcp.ps1 -Products total -Channel docker -DryRun
./install-groupdocs-mcp.ps1 -Products total -Channel docker -Verify
```

Client config locations on Windows: Claude Desktop `%APPDATA%\Claude\claude_desktop_config.json`, VS Code user-level `%APPDATA%\Code\User\mcp.json` — full list with JSON blocks in [Register in AI clients]({{< ref "total/net/mcp/install-in-ai-clients.md" >}}).

## Verify

Ask your agent *"list your GroupDocs Total tools and the license status"* — it should report thirty-nine tools. A scripted check: [verifying an installation]({{< ref "total/net/mcp/troubleshooting.md" >}}#verifying-an-installation-end-to-end).

## Windows-specific troubleshooting

* **"docker daemon not reachable"** — start Docker Desktop.
* **Drive sharing** — Docker Desktop must be allowed to mount the drive your documents live on (Settings → Resources → File sharing), or the container starts with an empty `/data`.
* **Path form** — use forward slashes in the volume argument (`C:/Docs:/data`); backslashes confuse the Docker CLI on Windows.

Installing on a different OS? [Linux]({{< ref "total/net/mcp/linux-installation.md" >}}) · [macOS]({{< ref "total/net/mcp/macos-installation.md" >}})
