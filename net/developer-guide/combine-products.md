---
id: combine-products
url: total/net/developer-guide/combine-products
title: Combine products in one C# file
linkTitle: Combine products
weight: 14
description: "Products in GroupDocs.Total for .NET share type names such as Font, LoadOptions and License. Fix the compiler error CS0104 (ambiguous reference) with a using alias or the full type name."
keywords: CS0104, ambiguous reference, using alias, type name conflict, combine products, convert and watermark, Font, LoadOptions, License, .NET, C#
productName: GroupDocs.Total for .NET
hideChildren: False
toc: True
---

GroupDocs.Total contains 14 products, and you can use several of them in the same code. For example, convert a document with GroupDocs.Conversion and add a watermark to the result with GroupDocs.Watermark.

Each product has its own namespaces, but the products share many type names. For example, GroupDocs.Conversion, GroupDocs.Redaction and GroupDocs.Watermark each have a `Font` class. If a C# file imports the namespaces of two products and uses a name that exists in both, the file does not compile:

```text
error CS0104: 'Font' is an ambiguous reference between
'GroupDocs.Conversion.Options.Convert.Font' and 'GroupDocs.Watermark.Watermarks.Font'
```

To fix the error, tell the compiler which type you mean: add [an alias](#use-an-alias) or write [the full type name](#use-the-full-type-name). You can also keep the code for each product in its own C# file, because the error occurs only in a file that imports both namespaces.

## Use an alias

A `using` alias sets the meaning of a name for the whole file. The following example converts a Word document to PDF and adds a watermark to the PDF. The last `using` directive makes `Font` the font class of GroupDocs.Watermark:

{{< tabs "convert-and-watermark" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Conversion;
using GroupDocs.Conversion.Options.Convert;
using GroupDocs.Watermark;
using GroupDocs.Watermark.Common;
using GroupDocs.Watermark.Watermarks;
using Font = GroupDocs.Watermark.Watermarks.Font;

// Convert the Word document to PDF
using (Converter converter = new Converter("contract.docx"))
{
    converter.Convert("convert-and-watermark.pdf", new PdfConvertOptions());
}

// Add a watermark to the PDF
using (Watermarker watermarker = new Watermarker("convert-and-watermark.pdf"))
{
    TextWatermark watermark = new TextWatermark("CONFIDENTIAL", new Font("Arial", 42));

    watermark.ForegroundColor = Color.Red;
    watermark.Opacity = 0.4;
    watermark.RotateAngle = -45;
    watermark.HorizontalAlignment = HorizontalAlignment.Center;
    watermark.VerticalAlignment = VerticalAlignment.Center;

    watermarker.Add(watermark);
    watermarker.Save();
}
```
{{< /tab >}}
{{< tab "contract.docx" >}}
{{< tab-text >}}
`contract.docx` is the sample file used in this example. Click [here](/total/net/_sample_files/contract.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "convert-and-watermark.pdf" >}}  
```text
Binary file (PDF, 211 KB)
```
[Download full output](/total/net/_output_files/developer-guide/combine-products/ConvertAndWatermark/convert-and-watermark.pdf)
{{< /tab >}}
{{< /tabs >}}

If the file needs both types, give each one its own name:

```csharp
using ConversionFont = GroupDocs.Conversion.Options.Convert.Font;
using WatermarkFont = GroupDocs.Watermark.Watermarks.Font;
```

Types with the same name are not interchangeable. For example, GroupDocs.Watermark accepts only its own `Font`.

## Use the full type name

If you use the type only once, you can write its full name instead of adding an alias:

```csharp
TextWatermark watermark = new TextWatermark(
    "CONFIDENTIAL",
    new GroupDocs.Watermark.Watermarks.Font("Arial", 42));
```

## Set the license

Every product has a `License` class, so `new License()` causes the same error in a file that imports two products. Use `GroupDocs.Total.License` instead, which sets the license for all products with one call. Write its full name:

```csharp
GroupDocs.Total.License.SetLicense("GroupDocs.Total.lic");
```

For other ways to set a license, see [Licensing and evaluation]({{< ref "/total/net/getting-started/licensing-and-subscription.md" >}}).

## Common shared names

In version 26.12, more than 100 type names exist in two or more products. The following table lists the names you are most likely to use:

| Type name | Products |
|:--|:--|
| `License`, `Metered` | All products |
| `FileType` | Annotation, Comparison, Conversion, Merger, Metadata, Parser, Redaction, Search, Signature, Viewer, Watermark |
| `LoadOptions` | Annotation, Comparison, Conversion, Markdown, Merger, Metadata, Parser, Redaction, Signature, Viewer, Watermark |
| `PdfLoadOptions`, `WordProcessingLoadOptions`, `SpreadsheetLoadOptions`, `PresentationLoadOptions` | Conversion, Editor, Watermark |
| `SaveOptions` | Annotation, Comparison, Merger, Redaction, Signature, Watermark |
| `PdfSaveOptions` | Editor, Merger, Signature, Watermark |
| `PreviewOptions` | Annotation, Assembly, Comparison, Merger, Metadata, Parser, Redaction, Signature, Watermark |
| `Font` | Conversion, Redaction, Watermark |
| `Color` | Redaction, Search, Watermark |
| `Rectangle` | Annotation, Comparison, Conversion, Metadata, Parser, Redaction, Watermark |
| `HorizontalAlignment`, `VerticalAlignment` | Annotation, Signature, Watermark |
| `SearchOptions`, `SearchResult` | Parser, Search, Signature |
| `IncorrectPasswordException`, `PasswordRequiredException` | Conversion, Editor, Merger, Redaction, Signature, Viewer |
