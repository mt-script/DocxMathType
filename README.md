# DocxMathType

## Convert Word equations to editable MathType objects

**Version: 1.0.0.7 · Windows · Free to download and use**

[Русский](README.ru.md) · [User guide](docs/guide.en.md) · [Website](https://mtscript.ru/documents/item/en/docxmathtype) · [YouTube](https://www.youtube.com/@mt-script)

DocxMathType converts Microsoft Word’s built-in equations, stored as **OMML**, into editable **MathType OLE objects**. It processes the document as a batch and saves a separate DOCX copy. The result can be edited in Word with MathType or prepared for scientific typesetting in Adobe InDesign.

**[Download the application from mtscript.ru](https://mtscript.ru/documents/item/en/docxmathtype#docxmathtype-download)**

This repository contains documentation and screenshots. GitHub’s **Code → Download ZIP** downloads these materials; use the link above to obtain the Windows application. Application source code is not published here.

![DocxMathType main window](docs/images/docxmathtype-en.png)

## When to use it

- An author has supplied a DOCX with native Word equations, but the editor needs MathType objects.
- Pasting from MathType into Word has produced OMML equations instead of editable MathType objects.
- A document needs preparation for an InDesign workflow with linked equation graphics and preserved text formatting.

WIRIS documents the Word-pasting issue in [MathType Equations Are Converted to Microsoft Word Equations When Pasting](https://docs.wiris.com/en_US/interface-and-usability/mathtype-equations-converted-to-omml-when-pasting). DocxMathType offers a batch conversion workflow for documents that already contain OMML. Review the converted equations: formatting that is no longer present in the source cannot be guaranteed to return.

If equations have become ordinary **pictures**, use [MTDocxRecovery](https://mtscript.ru/documents/item/en/mtdocxrecovery) where recoverable equation data remains. DocxMathType does not recognize equations from image pixels.

## Main features

| Feature | What it does |
| --- | --- |
| OMML → MathType | Converts supported Word equations into editable MathType objects. |
| Separate result | Keeps the source document and writes a processed DOCX copy. |
| Partial result | Can save completed work when you stop a long job. |
| InDesign text preparation | Stores italic, bold, bold italic, superscript and subscript formatting in tags for restoration in InDesign. |
| Independent tasks | Equation conversion and text preparation can run separately or together. |
| Review information | Provides progress, estimated time, a processing log and markers for equations that need attention. |
| English and Russian | Changes interface language from the main window. |
| Update checking | Checks for updates automatically and offers installation when you choose it. |

## Requirements

Use Windows and a writable application/document folder. **Equation conversion requires desktop MathType 7**; DocxMathType and MathType’s `MT6.dll` must have matching architectures. The converter reads DOCX directly. To inspect and edit the resulting objects, use desktop Word on a computer with registered MathType.

Text preparation alone does not call MathType. Adobe InDesign is needed for the later typesetting workflow. These third-party applications have their own installation and licensing requirements.

## First conversion

1. Download the complete application archive from the website and extract it to a separate writable folder. Run `DocxMathType.exe`.
2. Save and close the source DOCX in Word. Finish editing open equations in MathType.
3. Enable **Convert OMML to MathType** and **Save partial result on stop**. For the first trial, leave **Add tags for InDesign (DMT 5)** and the forced MathType restart option unchecked.
4. Click **Select DOCX and convert**, then select the document. Processing starts immediately.
5. Open the result shown in **Converted DOCX**. Compare it with the source, inspect the log and double-click several equations to check that they open in MathType.

The [complete guide](docs/guide.en.md) explains every control, the InDesign workflow, result markers, partial saving, troubleshooting and updates.

## Updating

The application checks for updates on first launch and thereafter at approximately 24-hour intervals from the previous attempt. You can also click **Check for updates**. When a newer version is found, the button offers **Update to v…** with release information.

Installation starts after you click the update offer. It waits for any running conversion and open dialogs, then downloads, checks and installs the package and restarts the program. In this version, the updater replaces `DocxMathType.exe`; the companion `ChangeFirst_BEST.jsx` script is installed and updated separately. See [update instructions](docs/guide.en.md#dxmt-section-9).

## Result review and limitations

Conversion is not a guarantee of identical layout or full support for every expression. Review fractions, limits, matrices, scripts and special symbols. Unsupported or protected equations can remain in Word format with a log entry; some symbol substitutions require manual repair. New MathType graphics are black (CMYK 0/0/0/100), so color information may require restoration. Keep the source document for comparison.

## Documentation, support and related tools

- [English user guide](docs/guide.en.md)
- [Руководство на русском](docs/guide.ru.md)
- [Official product page and download](https://mtscript.ru/documents/item/en/docxmathtype)
- [MT-Script organization](https://github.com/mt-script)
- [MT-Script | Scientific Publishing Tools on YouTube](https://www.youtube.com/@mt-script)

Use the developer’s contact information on the website or in **About** for support. Prepare a short reproducible example and the relevant log; remove confidential material before sending it.

DocxMathType is an independent product of **mt-script**. MathType and Adobe InDesign are separate products. See [NOTICE.md](NOTICE.md) for rights and trademark information.
