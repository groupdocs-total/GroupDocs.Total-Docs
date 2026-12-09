---
id: mcp-use-cases
url: total/mcp/use-cases
title: Use cases
weight: 3
description: "Step-by-step scenarios for document pipelines with AI agents over MCP that need more than one GroupDocs product: convert then watermark, compare then redact, parse then sign, a disclosure pack, and on-premise deployment."
keywords: MCP document pipeline use cases, convert and watermark with AI, compare and redact with Claude, sign document from extracted data, disclosure pack AI agent
productName: GroupDocs.Total MCP Server
hideChildren: True
toc: False
---

Step-by-step scenarios that need **more than one GroupDocs product** in one conversation — the reason to run Total. Each page answers one real question completely, with the setup, the calls the agent makes, what each call returns, and the exact prompt:

* [How to convert a document to PDF and watermark it in one AI conversation]({{< ref "total/mcp/use-cases/convert-and-watermark-in-one-conversation.md" >}}) — start here: a Word file becomes a PDF with CONFIDENTIAL on every page — two engines, one prompt, one server.
* [How to compare two contract versions and redact the result before sharing it]({{< ref "total/mcp/use-cases/compare-then-redact-before-sharing.md" >}}) — a marked-up comparison of two versions, with email addresses and phone numbers redacted, ready to send.
* [How to sign a document with a QR code built from data the agent read from it]({{< ref "total/mcp/use-cases/sign-a-document-with-data-read-from-it.md" >}}) — the agent reads the invoice number and total, signs the invoice with a QR code that carries them, and reads the code back.
* [How to build a redacted, watermarked disclosure pack with an AI agent]({{< ref "total/mcp/use-cases/build-a-disclosure-pack-with-one-server.md" >}}) — convert, merge, redact, watermark and strip metadata — five products, in the order that makes the pack safe.
* [Running the GroupDocs.Total MCP server on-premise: architecture and security model]({{< ref "total/mcp/use-cases/on-premise-document-processing.md" >}}) — architecture and security model — one container for every engine, and exactly what reaches the model.

New to the server? [Quick start]({{< ref "total/mcp/getting-started/_index.md" >}}) first.
