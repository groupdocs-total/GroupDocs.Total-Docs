---
id: mcp-configuration
url: total/net/mcp/configuration
title: Configuration
weight: 6
description: "Configure the GroupDocs.Total MCP server: the documents volume, a separate output folder, license path, and metered keys — all on the docker run command line."
keywords: MCP server environment variables, docker volume MCP server, GROUPDOCS_MCP_OUTPUT_PATH, GROUPDOCS_LICENSE_PATH docker, pin MCP server version
productName: GroupDocs.Total MCP Server for .NET
toc: True
---

Configure the GroupDocs.Total MCP server on the `docker run` command line — volumes and `-e` variables **before the image name**:

```bash
docker run --rm -i \
  -v /path/to/documents:/data \
  -v /path/to/license-folder:/license:ro \
  -e GROUPDOCS_LICENSE_PATH=/license/GroupDocs.Total.lic \
  ghcr.io/groupdocs-total/total-net-mcp:latest
```

## Environment variables

| Variable | Description | Default |
|---|---|---|
| `GROUPDOCS_MCP_STORAGE_PATH` | Documents folder **inside the container**; tools take file names relative to it | `/data` in the image |
| `GROUPDOCS_MCP_OUTPUT_PATH` | Optional separate folder for the files the tools write | same as storage |
| `GROUPDOCS_LICENSE_PATH` | Path **inside the container** to a `GroupDocs.Total.lic` file — one license for every bundled engine | empty = evaluation mode |
| `GROUPDOCS_METERED_PUBLIC_KEY` | Metered public key. Requires the private key too; takes precedence over the license file | unset |
| `GROUPDOCS_METERED_PRIVATE_KEY` | Metered private key. **Treat as a secret** — see [Licensing]({{< ref "total/mcp/getting-started/licensing.md" >}}) | unset |

These are **container paths**, not host paths: `/data` is whatever host folder you mounted there.

## Keep outputs where the next step can read them

The use cases on this site chain tools: `conversion_convert` writes `contract.pdf`, and `watermark_add_watermark` reads it. That works because, by default, outputs go **into the storage folder** — the same place inputs are read from.

If you set `GROUPDOCS_MCP_OUTPUT_PATH` to a different folder, each output lands outside storage and the next tool answers that the file does not exist. Use a separate output folder only when no step needs the previous step's file — or mount it inside storage (`-v /path/to/out:/data/out -e GROUPDOCS_MCP_OUTPUT_PATH=/data/out`) and let the agent pass `out/<name>`.

## Linux: run as your user

The image runs as a non-root user (uid 1654). On Linux a mounted folder keeps its host owner, so a folder you own is **read-only inside the container**: the tools can read your documents but cannot write the converted, signed or watermarked files next to them. Run the container as your user. Docker Desktop on Windows and macOS does not enforce this. Add `--user "$(id -u):$(id -g)"` — or the numbers, in a JSON config: [Install on Linux]({{< ref "total/net/mcp/linux-installation.md" >}}#run-the-container-as-your-user).

## Metered keys

Forward the keys **by name** so they never appear in a config file:

```bash
docker run --rm -i -v /path/to/documents:/data \
  -e GROUPDOCS_METERED_PUBLIC_KEY -e GROUPDOCS_METERED_PRIVATE_KEY \
  ghcr.io/groupdocs-total/total-net-mcp:latest
```

## Docker Compose

```yaml
services:
  groupdocs-total:
    image: ghcr.io/groupdocs-total/total-net-mcp:26.12.0
    stdin_open: true
    volumes:
      - ./documents:/data
```

A Compose service suits supervised or shared hosts; most desktop clients start the container themselves per session. The [installer](https://github.com/groupdocs/GroupDocs.Mcp.Installer) writes one with `-Products total -Channel docker -EmitCompose -Clients @()`.
