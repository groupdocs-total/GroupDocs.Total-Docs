---
id: mcp-system-requirements
url: total/net/mcp/system-requirements
title: System requirements
weight: 8
description: "The GroupDocs.Total MCP server runs anywhere Docker runs — image size, architectures, memory, and what the host needs."
keywords: MCP server requirements, does MCP server need Docker, GroupDocs Total MCP docker requirements, MCP image size
productName: GroupDocs.Total MCP Server for .NET
toc: True
---

The GroupDocs.Total MCP server runs **anywhere Docker runs**. There is no NuGet channel for this product. The packed .NET tool, with every bundled engine, is about 524 MiB — over nuget.org's 250 MB package limit — so Total ships as a Docker image on GHCR, and `dnx` and `dotnet tool install` are not available for it.

| | Docker channel (the only channel) |
|---|---|
| Runtime | Docker Desktop / Docker engine |
| .NET SDK | **not required** — the runtime is inside the image |
| Native dependencies | bundled in the image (libgdiplus, fontconfig, Microsoft core fonts) |
| Architectures | linux/amd64 + linux/arm64 (Apple Silicon native) |
| Image | about 645 MiB to download for 26.12.3 (648 MiB amd64, 644 MiB arm64) |
| Memory | one process hosts every bundled engine; plan memory for the largest document you process, as you would for the library |
| Network | pull from ghcr.io at install only — none needed at runtime (metered licensing reports usage) |
| Linux | the container user must be able to write the documents folder — `--user "$(id -u):$(id -g)"` |

Pull the image deliberately (`docker pull ghcr.io/groupdocs-total/total-net-mcp:latest`) rather than letting a client hit it on the first tool call and time out.

Per-OS setup: [Windows]({{< ref "total/net/mcp/windows-installation.md" >}}) · [Linux]({{< ref "total/net/mcp/linux-installation.md" >}}) · [macOS]({{< ref "total/net/mcp/macos-installation.md" >}})

AI client requirements: any MCP-compatible client (Claude Desktop, Claude Code, VS Code / GitHub Copilot, Visual Studio 2022 17.14+, Cursor, Windsurf, Cline, Codex CLI) — see [Register in AI clients]({{< ref "total/net/mcp/install-in-ai-clients.md" >}}).

The engines' own platform requirements are those of the library: [GroupDocs.Total system requirements]({{< ref "total/net/getting-started/system-requirements.md" >}}).
