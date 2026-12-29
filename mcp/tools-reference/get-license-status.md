---
id: mcp-tool-get-license-status
url: total/mcp/tools-reference/get-license-status
title: get_license_status
weight: 3
description: "The get_license_status tool of the GroupDocs.Total MCP server: reports the active licensing mode and, under metered licensing, consumption."
keywords: get_license_status MCP tool, GroupDocs.Total MCP, check MCP server license, metered consumption MCP, evaluation mode check
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.3
toc: True
---

`get_license_status` reports how the server is licensed and, under metered licensing, how much has been consumed. **One license covers every bundled engine** — a `GroupDocs.Total.lic` file, or one metered key pair handed to each engine the server has tools for. Example prompt: *"Is the Total server licensed?"*

**Tool description (as the AI agent sees it):**

> Returns how this MCP server is licensed, and — under metered licensing — how much has been consumed. Call this when the user asks about licensing, evaluation limitations, metered usage, remaining credit, or which product engine version is running. Returns a JSON object with `mode` ("evaluation", "licensed" or "metered"), `licensed` (true for both licensed and metered), `consumption` (null unless metered; otherwise `quantity` and `credit`, or `error` if the reading failed), and `server` / `engine` name and version. Takes no arguments and never modifies anything.

## Parameters

None.

## Example call

```json
{
  "name": "get_license_status",
  "arguments": {}
}
```

## Result

A JSON object describing the active licensing mode.

Evaluation mode — nothing configured:

```json
{
  "mode": "evaluation",
  "licensed": false,
  "server": { "name": "GroupDocs.Total.Mcp", "version": "26.12.3" },
  "engine": { "name": "GroupDocs.Total", "version": "26.12" },
  "note": "No license configured — output may carry evaluation limitations. ..."
}
```

The full `note` text names the variables to set: `GROUPDOCS_METERED_PUBLIC_KEY` and `GROUPDOCS_METERED_PRIVATE_KEY` for metered licensing, or `GROUPDOCS_LICENSE_PATH` for a license file.

Metered mode — both keys accepted:

```json
{
  "mode": "metered",
  "licensed": true,
  "source": "metered-keys",
  "consumption": { "quantity": 1234.5678, "credit": 9642.0 },
  "server": { "name": "GroupDocs.Total.Mcp", "version": "26.12.3" },
  "engine": { "name": "GroupDocs.Total", "version": "26.12" }
}
```

| Field | Meaning |
|---|---|
| `mode` | `evaluation`, `licensed`, or `metered` |
| `licensed` | `true` for both licensed and metered |
| `source` | `metered-keys` or `license-file`; absent in evaluation mode |
| `consumption.quantity` | Amount consumed — account-wide, `null` outside metered mode |
| `consumption.credit` | Credits consumed so far |
| `server` / `engine` | MCP server version and the underlying GroupDocs.Total engine version |
| `note` | Why licensing did not end up where you asked — present only when something needs attention |

**`"mode": "evaluation"` changes output across the board:** each bundled engine applies its own evaluation limits — watermarks or notices in output files, page limits, and caps on how many documents one process may open. Responses then start with an `[Evaluation mode]` line.

A rejected key pair does not fail silently: the mode reverts to `evaluation` and `note` carries the reason. See [Licensing]({{< ref "total/mcp/getting-started/licensing.md" >}}).

## Example prompts

* *"Is the Total server licensed?"*
* *"Which GroupDocs.Total engine version is running?"*
* *"How much metered credit have I used?"*
