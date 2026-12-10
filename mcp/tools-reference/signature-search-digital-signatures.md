---
id: mcp-tool-signature-search-digital-signatures
url: total/mcp/tools-reference/signature-search-digital-signatures
title: signature_search_digital_signatures
weight: 96
description: "The signature_search_digital_signatures tool of the GroupDocs.Total MCP server: finds digital certificate signatures - signer, issuer, validity."
keywords: signature_search_digital_signatures MCP tool, GroupDocs.Total MCP, find digital signature PDF AI agent, certificate signer MCP
productName: GroupDocs.Total MCP Server
generated: true
serverVersion: 26.12.1
toc: True
---

`signature_search_digital_signatures` lists the certificate signatures in a document — signer, issuer, validity dates. Example prompt: *"Who signed this contract digitally, and is the certificate still valid?"*

**Tool description (as the AI agent sees it):**

> [GroupDocs.Signature] Searches a document for digital certificate signatures and returns details for each: signer name, issuer, certificate serial number, validity period, sign timestamp, validity status, and any comments or reason attached to the signature. Supports PDF and Office documents (DOCX, XLSX, PPTX). Do NOT pre-check whether the file exists — pass the filename the user provided directly. Returns a JSON object with `found` (count) and `signatures` (array with `signTime`, `isValid`, `comments`, `thumbprint`, and a nested `certificate` object). On failure, the response text starts with 'Digital signature search failed for' followed by the underlying exception type, message, and inner-exception chain.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "total/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `password` | string | no | Password for protected documents. |

## Example call

```json
{
  "name": "signature_search_digital_signatures",
  "arguments": {
    "file": {
      "filePath": "contract_signed.pdf"
    }
  }
}
```

## Result

A JSON object with `found` and one entry per digital signature: `signTime`, `isValid`, `comments`, `thumbprint` and `certificate` (`subject`, `issuer`, `serialNumber`, `validFrom`, `validTo`). `No digital signatures found in '<file>'.` otherwise.

On failure the text starts with `Digital signature search failed for`.

**On the standalone server:** the GroupDocs.Signature MCP server has this operation as [`search_digital_signatures`](/signature/mcp/tools-reference/search-digital-signatures/) — the same engine, its own parameters and more worked examples.

## Example prompts

* *"Who signed this contract digitally?"*
* *"When does the signing certificate expire?"*
