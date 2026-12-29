---
id: mcp-getting-started
url: total/mcp/getting-started
title: Quick start
weight: 1
description: "Run the GroupDocs.Total MCP server with Docker, register it in Claude Desktop, Claude Code, VS Code or Cursor, and chain convert, watermark and preview in your first prompt — in five minutes."
keywords: how to install MCP server, GroupDocs Total MCP quick start, add MCP server to Claude Desktop, docker MCP server setup
productName: GroupDocs.Total MCP Server
hideChildren: True
toc: True
---

{{< alert style="info" >}}
These steps run the **.NET** build of the server, which ships as a Docker image — the only platform available today. Platform-independent material (tools, use cases, licensing) lives here and applies to every future platform.
{{< /alert >}}

Run the GroupDocs.Total MCP server with Docker, register it in your AI client, and ask for a pipeline in your first prompt — locally, in five minutes.

## 1. Pull the image

```bash
docker pull ghcr.io/groupdocs-total/total-net-mcp:latest
```

About 645 MiB. Pulling it once now means your client does not time out waiting for it on the first call.

## 2. Register it in your AI client

**Claude Code:**

```bash
claude mcp add groupdocs-total -- docker run --rm -i \
  -v /path/to/documents:/data ghcr.io/groupdocs-total/total-net-mcp:latest
```

**Claude Desktop, Cursor, Windsurf** — add under `mcpServers` in the client's config file:

```json
{
  "mcpServers": {
    "groupdocs-total": {
      "command": "docker",
      "args": [
        "run", "--rm", "-i",
        "-v", "/path/to/documents:/data",
        "ghcr.io/groupdocs-total/total-net-mcp:latest"
      ]
    }
  }
}
```

Replace `/path/to/documents` with the folder the agent may work in — inputs are read from it and outputs are written into it. **On Linux**, add `"--user", "1000:1000"` (your numbers from `id -u` and `id -g`) after `"-i"` — [why]({{< ref "total/net/mcp/linux-installation.md" >}}#run-the-container-as-your-user). VS Code, Visual Studio, Cline, Codex and one-click install links: [Register in AI clients]({{< ref "total/net/mcp/install-in-ai-clients.md" >}}).

**Several clients at once** — the guided [installer](https://github.com/groupdocs/GroupDocs.Mcp.Installer), Docker channel:

```powershell
git clone https://github.com/groupdocs/GroupDocs.Mcp.Installer.git
cd GroupDocs.Mcp.Installer
./install-groupdocs-mcp.ps1 -Products total -Channel docker -Verify
```

Then **restart your AI client** so it picks up the new server.

## 3. Your first prompt

Put a Word document (say `contract.docx`) into the documents folder, then ask:

> Convert contract.docx to PDF, watermark it with CONFIDENTIAL, and show me page 1

The agent calls `conversion_convert`, then `watermark_add_watermark` on the PDF it just wrote, then `get_document_page_image` — three engines, one server, one conversation. `contract.pdf` and `contract_watermarked.pdf` appear in your documents folder; nothing is uploaded.

## Where to go next

* **The pattern in detail:** [Convert, then watermark]({{< ref "total/mcp/use-cases/convert-and-watermark-in-one-conversation.md" >}})
* **Which tool comes from which product:** [the tools by product]({{< ref "total/mcp/_index.md" >}}#the-tools-by-product)
* **Your OS:** [Windows]({{< ref "total/net/mcp/windows-installation.md" >}}) · [Linux]({{< ref "total/net/mcp/linux-installation.md" >}}) · [macOS]({{< ref "total/net/mcp/macos-installation.md" >}})
* **Licensing:** each engine applies its own evaluation limits until you add a license — [Licensing]({{< ref "total/mcp/getting-started/licensing.md" >}}).
