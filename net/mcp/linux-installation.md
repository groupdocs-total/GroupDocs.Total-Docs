---
id: mcp-linux-installation
url: total/net/mcp/linux-installation
title: Install on Linux
weight: 3
description: "Install the GroupDocs.Total MCP server on Linux with the Docker engine — run the container as your user so it can write its output files, and register it in your AI client."
keywords: install MCP server Linux, MCP server docker Ubuntu, docker --user MCP server, MCP output not written docker, self-hosted document processing Linux
productName: GroupDocs.Total MCP Server for .NET
toc: True
---

Install the GroupDocs.Total MCP server on **Linux** with the Docker engine, and run the container **as your user** so it can write the files it produces:

```bash
sudo apt-get install -y docker.io
docker pull ghcr.io/groupdocs-total/total-net-mcp:latest
docker run --rm -i --user "$(id -u):$(id -g)" \
  -v $(pwd)/documents:/data \
  ghcr.io/groupdocs-total/total-net-mcp:latest
```

Then register it in your AI client — [Register in AI clients]({{< ref "total/net/mcp/install-in-ai-clients.md" >}}) has the exact block per client — and restart the client.

{{< alert style="info" >}}
**Docker is the only channel for this product.** The packed .NET tool, with every bundled engine, is about 393 MiB — over nuget.org's 250 MB package limit — so Total ships as a Docker image on GHCR, and `dnx` and `dotnet tool install` are not available for it. That also means there are no native libraries to install — everything is inside the image.
{{< /alert >}}

## Prerequisites

* **Docker engine.** Add yourself to the `docker` group (`sudo usermod -aG docker $USER`) and **log out and in** (or `newgrp docker`) before the first run.
* Disk for the image — about 515 MiB to download for 26.12.0 (517 MiB amd64, 513 MiB arm64).

## Run the container as your user

The image runs as a non-root user (uid 1654). On Linux a mounted folder keeps its host owner, so a folder you own is **read-only inside the container**: the tools can read your documents but cannot write the converted, signed or watermarked files next to them. Run the container as your user. Docker Desktop on Windows and macOS does not enforce this.

```bash
docker run --rm -i --user "$(id -u):$(id -g)" \
  -v /path/to/documents:/data \
  ghcr.io/groupdocs-total/total-net-mcp:latest
```

MCP client configs are JSON and run no shell, so `$(id -u)` is not expanded there. Put the numbers in directly — `id -u` and `id -g` print them, typically `1000`:

```json
"args": [ "run", "--rm", "-i", "--user", "1000:1000",
          "-v", "/path/to/documents:/data",
          "ghcr.io/groupdocs-total/total-net-mcp:latest" ]
```

Client config locations on Linux: Claude Desktop `~/.config/Claude/claude_desktop_config.json`, VS Code user-level `~/.config/Code/User/mcp.json` — full list in [Register in AI clients]({{< ref "total/net/mcp/install-in-ai-clients.md" >}}).

## Verify

Ask your agent *"list your GroupDocs Total tools and the license status"*. A scripted check: [verifying an installation]({{< ref "total/net/mcp/troubleshooting.md" >}}#verifying-an-installation-end-to-end).

## Linux-specific troubleshooting

* **`docker: permission denied`** — you are not in the `docker` group yet; `newgrp docker` or re-login.
* **Output files are not written** — the container is not running as you; add `--user` as above.
* **Empty `/data` in the container** — the host path did not exist, so Docker created an empty directory. Create the folder first.
* **SELinux hosts** — add `:z` to the volume (`-v $(pwd)/documents:/data:z`) if the container cannot read mounted files.

Installing on a different OS? [Windows]({{< ref "total/net/mcp/windows-installation.md" >}}) · [macOS]({{< ref "total/net/mcp/macos-installation.md" >}})
