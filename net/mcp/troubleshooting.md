---
id: mcp-net-troubleshooting
url: total/net/mcp/troubleshooting
title: Troubleshooting (.NET)
linkTitle: Troubleshooting
weight: 9
description: "Fixes for problems specific to the Docker build of the GroupDocs.Total MCP server — output not written on Linux, a pipeline step that cannot find the previous output, daemon, slow first pull."
keywords: docker daemon not reachable, MCP output not written docker linux, MCP server read-only file system, docker volume not mounted MCP, MCP server first launch timeout
productName: GroupDocs.Total MCP Server for .NET
toc: True
---

Problems specific to running this server — which means **Docker problems**, since Docker is its only channel. For issues that are the same on every platform (the server not appearing in your client, Total or a single-product server, evaluation limits), see [Troubleshooting & FAQ]({{< ref "total/mcp/troubleshooting-faq.md" >}}).

## Why is there no `dnx` command for Total?

The packed .NET tool, with every bundled engine, is about 393 MiB — over nuget.org's 250 MB package limit — so Total ships as a Docker image on GHCR, and `dnx` and `dotnet tool install` are not available for it. If you have seen `dnx GroupDocs.<Product>.Mcp --yes` in another GroupDocs MCP guide, that is correct for those products and does not apply here — the [list of all GroupDocs MCP servers]({{< ref "total/mcp/servers.md" >}}) shows each one's install command.

## Output files are not written (Linux)

A tool reads your document but fails when it saves the result, with an access-denied or read-only error. The image runs as a non-root user (uid 1654). On Linux a mounted folder keeps its host owner, so a folder you own is **read-only inside the container**: the tools can read your documents but cannot write the converted, signed or watermarked files next to them. Run the container as your user. Docker Desktop on Windows and macOS does not enforce this. Fix: `--user "$(id -u):$(id -g)"` on the command line, or `"--user", "1000:1000"` in a JSON config — [Install on Linux]({{< ref "total/net/mcp/linux-installation.md" >}}#run-the-container-as-your-user).

## A step cannot find the file the previous step wrote

`GROUPDOCS_MCP_OUTPUT_PATH` points somewhere other than the storage folder, so the output is outside what the next tool can read. Leave it unset, or mount the output folder inside `/data` — [Configuration]({{< ref "total/net/mcp/configuration.md" >}}#keep-outputs-where-the-next-step-can-read-them).

## Outputs disappear when the container stops

`/data` was not a mounted host folder, so the files were written inside the container and went away with `--rm`. Mount the documents folder: `-v /path/to/documents:/data`.

## "docker daemon not reachable"

Start Docker Desktop (or `dockerd`).

## The agent says the storage folder is empty

The volume did not mount what you expected:

* **The host path does not exist** — Docker silently creates an empty directory instead of failing.
* **File sharing is not enabled** for that location (Docker Desktop → Settings → Resources → File sharing) on Windows and macOS.
* **Windows path form** — use forward slashes: `-v C:/Docs:/data`.

List the folder from inside the container:

```bash
docker run --rm --entrypoint ls \
  -v /path/to/documents:/data \
  ghcr.io/groupdocs-total/total-net-mcp:latest -la /data
```

## The first tool call is slow, or times out once and then works

The image is about 515 MiB to download for 26.12.0 (517 MiB amd64, 513 MiB arm64), and on first use your client waits while Docker pulls it. Warm it once:

```bash
docker pull ghcr.io/groupdocs-total/total-net-mcp:latest
```

## Pinning a version

`:latest` resolves to the newest release whenever the container starts. For shared or committed configurations, pin the tag — `ghcr.io/groupdocs-total/total-net-mcp:26.12.0`.

## Verifying an installation end-to-end

In your AI client, ask *"list your GroupDocs Total tools and the license status"* — the agent should report thirty-nine tools and the licensing mode. Then a real call through two engines:

> Tell me how many pages contract.pdf has, then show me page 1.

That exercises [`get_document_info`]({{< ref "total/mcp/tools-reference/get-document-info.md" >}}) (Parser engine) and [`get_document_page_image`]({{< ref "total/mcp/tools-reference/get-document-page-image.md" >}}) (Viewer engine).

Every release is also checked by the [integration-test repository](https://github.com/groupdocs-total/GroupDocs.Total.Mcp.Tests), which runs one test per tool against the server.

## Still stuck?

Post your `docker run` arguments (redact license paths) and the client name in the [Total forum](https://forum.groupdocs.com/c/total/). Bugs: [GitHub issues](https://github.com/groupdocs-total/GroupDocs.Total.Mcp/issues).
