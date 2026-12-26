# DocxMathType — user guide

Documented version: **1.0.0.7**. [Repository home](../README.md) · [Русский](guide.ru.md).

The instructions refer to controls by their displayed names. Open the image separately to view it at its full size.

## Contents

- [MathType equations turn into Word equations when pasting: how to edit them in MathType again](#dxmt-word-paste-omml)
- [Try your first conversion](#dxmt-section-1)
- [First launch and interface language](#dxmt-section-2)
- [Buttons and settings](#dxmt-section-3)
- [File paths, progress and timing](#dxmt-section-4)
- [Example of preparing an article for typesetting](#dxmt-section-5)
- [Checking equations and restoring missing symbols](#dxmt-section-6)
- [Stopping a conversion and reading the log](#dxmt-section-7)
- [Troubleshooting and placing the document in InDesign](#dxmt-section-8)
- [Updating the application](#dxmt-section-9)

<a name="docxmathtype"></a>

<a name="docxmathtype-download"></a>

[Download ↓](https://mtscript.ru/documents/item/en/docxmathtype#docxmathtype-download)

**DocxMathType is free to download and use.**

DocxMathType converts Word’s built-in equations (OMML) into editable MathType objects. It creates a copy of the document that you can send to an editor for corrections or prepare for typesetting in Adobe InDesign.

<a name="dxmt-word-paste-omml"></a>

## MathType equations turn into Word equations when pasting: how to edit them in MathType again

After updating Microsoft Word to version 2605, copying an equation from desktop MathType into Word may insert a native Word equation in OMML format instead of a MathType OLE object. Double-clicking it invokes Word’s own equation editor instead of MathType, even when the MathType copy preferences are correct. This change affects pasting; existing intact MathType objects already embedded in the document are not affected.

The MathType developer confirms the issue in its official support article, [WIRIS — MathType Equations Are Converted to Microsoft Word Equations When Pasting](https://docs.wiris.com/en_US/interface-and-usability/mathtype-equations-converted-to-omml-when-pasting).

### How to avoid conversion when pasting

WIRIS recommends creating an equation from the MathType tab in Word (Inline or Display) and closing the MathType editor when finished to insert a MathType object. Other workarounds include dragging an equation from the editor or pasting as MathML and choosing to create a MathType equation in the paste dialog. The MathML route may alter some formatting.

### How to convert Word equations back to MathType

If the document has already been saved with OMML equations, use the free DocxMathType application. It reads the DOCX structure and batch-converts supported Word equations into editable MathType OLE objects without overwriting the original document. There is no need to retype the equations or open them individually. Save and close the DOCX, run DocxMathType and follow the [instructions below](#dxmt-section-1). Review the result and the conversion log: original MathType formatting that is no longer represented in OMML cannot be guaranteed to return.

This is different from MathType equations that have become ordinary pictures. If only images with retained equation data remain in the DOCX, use [MTDocxRecovery](https://mtscript.ru/documents/item/en/mtdocxrecovery).

<a name="dxmt-window"></a>

![DocxMathType: main window in English](images/docxmathtype-en.png)

<a name="dxmt-section-1"></a>

## Try your first conversion

Save and close the Word document. Finish editing any open equations in MathType. Enable equation conversion [Convert OMML to MathType](#dxmt-control-15) and saving on stop [Save partial result on stop](#dxmt-control-5). For a first check without typesetting tags, clear [Add tags for InDesign (DMT 5)](#dxmt-control-16). Leave forced MathType restarts [Allow a forced restart of the MathType API server after a failure](#dxmt-control-6) disabled. Click [Select DOCX and convert](#dxmt-control-1) and select one DOCX file. When the conversion finishes, open the copy shown in [Converted DOCX](#dxmt-control-8) and double-click an equation in Word. It should open in MathType.

<a name="dxmt-section-2"></a>

## First launch and interface language

Extract the archive to a separate folder in Windows and run `DocxMathType.exe`. The window title is **OMML → MathType**. English is the default on first launch. If the interface is in Russian, choose **English** from the **Язык** (Language) list [Language](#dxmt-control-4).

### What you need

| Component | How to prepare |
| --- | --- |
| **MathType 7** | For equation conversion, install the desktop version of MathType. DocxMathType and MT6.dll must have the same architecture. Use the Win32 build with a 32-bit DLL and the Win64 build with a 64-bit DLL. |
| **Microsoft Word** | DocxMathType reads the DOCX file directly. To check and edit the converted objects, open the copy in desktop Word on a computer where MathType is registered. |
| **Working folder** | Keep the standard Word document (.docx) in a folder where you can write files. Make sure there is enough free space for the copy and the logs. |

<a name="dxmt-section-3"></a>

## Buttons and settings

<a name="dxmt-control-1"></a>

### Select DOCX and convert

First choose [Convert OMML to MathType](#dxmt-control-15) and, when needed, the text-preparation settings: [Add tags for InDesign (DMT 5)](#dxmt-control-16) and [Use Regular, remove indices, keep tags](#dxmt-control-17). Then select one file and click Open. DocxMathType starts processing the entire document immediately. If a copy ending in `_processed.docx` already exists, the program asks whether to replace it. To keep both versions, decline and rename the previous copy before starting again.

<a name="dxmt-control-2"></a>

### Stop

Use this button to interrupt a long conversion. Check [Save partial result on stop](#dxmt-control-5) first. After clicking Stop, wait for a message in [Status area](#dxmt-control-14). The button may be unavailable while the program finishes writing the file. You can close the window once processing has ended.

<a name="dxmt-control-3"></a>

### About

Opens a dialog with the developer’s name, phone number, email address and website. Click the web address to open it in your browser. Click OK to return to the main window. The button reads About in both languages.

<a name="dxmt-control-4"></a>

### Language

Choose English or Русский. You can switch languages even during conversion. The window labels and messages change. The document text and the codes in the log stay the same.

<a name="dxmt-control-5"></a>

### Save partial result on stop

This box is checked when you launch the program. Leave it checked to save a separate copy with completed equation changes and, when enabled, text changes. Clear it to stop without saving. You can change this setting while the job is running, up to the moment you click [Stop](#dxmt-control-2). It has no effect when the job finishes normally.

<a name="dxmt-control-6"></a>

### Allow a forced restart of the MathType API server after a failure

Usually, you can leave this box unchecked. If MathType fails repeatedly, save your work in MathType, check the box and confirm. This allows the converter to force the MathType API server to close and then restart it. **You may lose unsaved changes.** Your permission applies to one job only.

<a name="dxmt-control-15"></a>

### Convert OMML to MathType

Enables the program’s main task: converting Word’s native equations into editable MathType objects. Leave it checked when you need MathType equations in the output document. If you only need to prepare text for InDesign using [Add tags for InDesign (DMT 5)](#dxmt-control-16), turn equation conversion off.

<a name="dxmt-control-16"></a>

### Add tags for InDesign (DMT 5)

The program preserves text formatting in tags: italic, bold, bold italic, superscript and subscript. You can then restore the required formatting after placing the document in InDesign.

Within the text being processed, runs of ordinary spaces are reduced to one space and tabs are replaced with spaces. Check any passages that used spaces or tabs for manual alignment. This is a separate text preparation task; equation conversion is controlled by [Convert OMML to MathType](#dxmt-control-15).

Check the processed DOCX in Word, then place it in InDesign using File → Place (`Ctrl+D`). To restore formatting from the tags, run the compatible `ChangeFirst_BEST.jsx` script from the DocxMathType package using InDesign’s Scripts panel.

For an ordinary Word document that only needs editable MathType equations, leave this option unchecked. No additional typesetting tags will then appear in the text.

<a name="dxmt-control-17"></a>

### Use Regular, remove indices, keep tags

Available only when the tagging option is enabled [Add tags for InDesign (DMT 5)](#dxmt-control-16). It changes the text to a regular face at the normal baseline while preserving the original formatting information in tags. Use it when you want to restore italics, bold, superscripts and subscripts in InDesign according to your own rules. Leave it unchecked if you also want to see the formatting in the Word document.

This clears bold, italic, superscript and subscript formatting. Other properties, such as font family, size, color and underlining, are retained. The option does not change font styles inside MathType graphic objects.

### Combining the tasks

- **Equations only:** enable [Convert OMML to MathType](#dxmt-control-15) and disable [Add tags for InDesign (DMT 5)](#dxmt-control-16).

- **Equations and text for InDesign:** enable [Convert OMML to MathType](#dxmt-control-15) and [Add tags for InDesign (DMT 5)](#dxmt-control-16); select [Use Regular, remove indices, keep tags](#dxmt-control-17) if you want to clear the Word formatting and restore it from tags in InDesign.

- **Tagged text only:** disable [Convert OMML to MathType](#dxmt-control-15) and enable [Add tags for InDesign (DMT 5)](#dxmt-control-16). Equations are not converted and MathType is not invoked for this task.

If both tasks [Convert OMML to MathType](#dxmt-control-15) and [Add tags for InDesign (DMT 5)](#dxmt-control-16) are disabled, the DOCX selection button is unavailable. Set these options before starting a job. The program remembers them between launches; on the first launch, equation conversion is enabled and tagging and clearing formatting are disabled.

<a name="dxmt-section-4"></a>

## File paths, progress and timing

Fields [Source DOCX](#dxmt-control-7), [Converted DOCX](#dxmt-control-8) and [Conversion log](#dxmt-control-9) are read-only. To open a file, copy the path from the field and paste it into the address bar in Windows File Explorer.

<a name="dxmt-control-7"></a>

### Source DOCX

Shows the full path to the document you selected. Check the file name and folder if you have several versions of the article. The source file remains unchanged.

<a name="dxmt-control-8"></a>

### Converted DOCX

Once the program saves the copy, its path appears here. If you stop and save a partial result, the label changes to “Partial DOCX”. If the field is empty, check the message in [Status area](#dxmt-control-14). A file from a previous run may still be in the folder.

<a name="dxmt-control-9"></a>

### Conversion log

Shows the path to the `.log` file. Open it in a text editor. Search for `SKIPPED` to find skipped equations, `FAILED` to find errors and `manual_repair` to find equations with placeholder characters.

<a name="dxmt-control-10"></a>

### Progress and percentage

While the program scans the document, the bar moves without showing a percentage. It then displays equations processed, paragraphs reviewed or “Paragraphs and formulas”, depending on the selected tasks. Skips and errors are also included in progress. The indicator may stay at 99% while the program assembles the DOCX file. At 100%, processing has ended. Check the outcome in [Status area](#dxmt-control-14).

<a name="dxmt-control-11"></a>

### Elapsed

Shows the time since the job started in hours, minutes and seconds. This includes reading the file, converting the equations and writing the result.

<a name="dxmt-control-12"></a>

### Estimated total

Shows how long the whole job is likely to take. The estimate becomes available after the first progress measurements. When the job finishes or stops, the label changes to “Total time”.

<a name="dxmt-control-13"></a>

### Estimated remaining

Shows how much longer processing is likely to take. Complex equations can change the estimate. A dash or “Estimating…” means the program needs more data to calculate it.

<a name="dxmt-control-14"></a>

### Status area

The area at the bottom of the window shows the current stage, the outcome of a stop request or a summary. Scroll down if the message does not fit. For details about individual equations, see [Conversion log](#dxmt-control-9).

<a name="dxmt-section-5"></a>

## Example of preparing an article for typesetting

Suppose the folder `D:\Journal\Ivanov` contains an article named `Ivanov.docx`. It has twelve Word equations, including an inline fraction, a sum with limits and a system of equations. The typesetter needs a document with editable MathType equations.

### Prepare the document

1. Save the original. If the author sent an older DOC file, open it in Word and save it as a standard Word Document (\*.docx). Changing the file extension alone will not convert the document.

2. Click an equation in Word. If Word’s equation editing tools appear, the equation is in a form DocxMathType can process. An image or a manually typed expression such as “x² + y²” will remain unchanged.

3. Close the document and save any open equations in MathType. Run just one instance of DocxMathType. Choose the interface language [Language](#dxmt-control-4), enable [Convert OMML to MathType](#dxmt-control-15) and check the settings in [Save partial result on stop](#dxmt-control-5) and [Allow a forced restart of the MathType API server after a failure](#dxmt-control-6). Leave the tagging option [Add tags for InDesign (DMT 5)](#dxmt-control-16) off for this example.

### Convert the article

1. Click [Select DOCX and convert](#dxmt-control-1), open the article folder and select `Ivanov.docx`. You do not need to select anything in Word. Confirm that [Source DOCX](#dxmt-control-7) shows the version you intended to use.

2. The “MathType is in use” warning appears. Click the notification to dismiss it. Conversion continues. **Do not use MathType until processing is complete**, either directly or through another application.

3. Wait for the final message in [Status area](#dxmt-control-14). Check the document name in [Converted DOCX](#dxmt-control-8) and the log path in [Conversion log](#dxmt-control-9). Both files are in the same folder as the original.

| File name | What to do with it |
| --- | --- |
| **Ivanov.docx** | Keep the original for comparison and for any future runs. |
| **Ivanov\_processed.docx** | Check the equations in Word. Send the verified copy to the typesetter. |
| **Ivanov\_processed.log** | Review the log. Save a copy under a different name if you will need it after the next run. |

### Read the summary

Suppose [Status area](#dxmt-control-14) shows “MathType 10 of 12. Skipped 1. Errors 1.” The next line reads “Marked OMML 2. MathType objects with placeholders 1.” The program created ten objects. One of them contains a character you need to check manually. The other two equations remain in Word’s native format. **Three equations need your attention.** The two additional counts are already included in the total of twelve.

<a name="dxmt-section-6"></a>

## Checking equations and restoring missing symbols

Open `Ivanov_processed.docx` and the original article side by side. Double-click the fraction in the copy. Check the numerator and denominator in MathType, then return to Word. Compare the limits of the sum, subscripts and superscripts, Greek letters and the alignment of the lines in the system of equations.

### What the markers mean

| What you see | What to do |
| --- | --- |
| **\[\[MT-SKIP-7\]\]** | The program found protected Word markup in the seventh equation. Find this marker in the log [Conversion log](#dxmt-control-9). In the working copy, check the equation for tracked changes, bookmarks, comments and editing restrictions. |
| **\[\[MT-ERROR-9\]\]** | The program could not create a reliable MathType object and kept the original Word equation. Find this marker in the log, check the reason and retype the equation if necessary. |
| **♦ or ? in MathType** | A character may have been lost during conversion. Look for a manual\_repair entry in the log. Open the object in MathType and restore the character using the original as a guide. Equations can also contain genuine ♦ and ? symbols. |

The program inserts a text marker after the equation or the block containing it if a suitable Word paragraph is available. If the log shows `marker=unavailable`, use the log to locate the equation.

### Check the example with twelve equations

1. Search Word for `[[MT-`. Match both occurrences to the log entries. If an equation contains a tracked change by the author, agree on the correction first. Preserve any bookmarks and comments you need.

2. Search [Conversion log](#dxmt-control-9) for `manual_repair`. Use the document part name and equation number to locate the object. Compare the symbol with the original and correct it. Word’s regular text search cannot find a symbol inside an image.

3. Delete each text marker only after checking the corresponding equation. For a new full conversion, prepare a separate copy of the original document with the agreed corrections.

### What changes during conversion

The converted document stores each editable MathType equation with a WMF vector preview. New equations print in process black, CMYK 0/0/0/100. The original character colors and background are removed. If color distinguishes one quantity from another, restore it manually. Existing MathType objects and any equations left in Word format retain their formatting.

<a name="dxmt-section-7"></a>

## Stopping a conversion and reading the log

### Example of stopping partway through a long chapter

Suppose a chapter contains 800 equations and you want to check the first few results before the job finishes. Check [Save partial result on stop](#dxmt-control-5), click [Stop](#dxmt-control-2) and wait for confirmation in [Status area](#dxmt-control-14). If the program has already created at least one object or inserted a text marker, [Converted DOCX](#dxmt-control-8) will show `Ivanov_partial.docx`. If that name is taken, the next copies are named `Ivanov_partial_2.docx`, `Ivanov_partial_3.docx` and so on.

The remaining equations stay in OMML without new markers. The program processes a multiline group as a unit. If one line is incomplete, the entire group may stay in OMML. If you stop with [Save partial result on stop](#dxmt-control-5) unchecked or before the first change, the program creates no new copy. Any existing `_processed.docx` file remains in place.

Clicking [Stop](#dxmt-control-2) does not itself restart the MathType server. Wait for the program to finish assembling the file. For a full conversion, select the original file again using [Select DOCX and convert](#dxmt-control-1). There is no option to resume from where you stopped.

### How to read the last entry in the .log file

| Status | What it means |
| --- | --- |
| **COMPLETED** | Processing finished without errors or skips. Check for any formatting warnings. |
| **COMPLETED\_WITH\_SKIPS** | Processing finished with omissions: some equations remain in OMML or some text was not tagged. Review the reasons in the log. |
| **PARTIAL** | There were conversion errors, placeholder characters or text preparation problems. The regular output file may contain equations in more than one format; also review the text summary if tagging is enabled. |
| **SKIPPED\_ONLY / FAILED** | The program created no MathType objects. The committed stage means that it saved a document with markers. If the stage is finished and no file was saved, check [Converted DOCX](#dxmt-control-8). |
| **NO\_OMML** | With text tagging disabled, the program found no native Word equations and created an unchanged copy. |
| **STOPPED\_SAVED / STOPPED** | The program stopped with or without saving a separate copy, respectively. If the initial count was complete, the remaining field shows how many equations were left to process. |
| **ERROR** | An error interrupted processing. Check the stage and message against the paths in the window. Make sure you can access the folder and files. |

When tagging [Add tags for InDesign (DMT 5)](#dxmt-control-16) is enabled, also review `TEXT_SUMMARY` for changed, skipped and partially processed paragraphs. Text tagging errors are separate from equation conversion errors.

In the log, `part` identifies the part of the Word document and `formula` gives the equation number within that part. Text markers use a single numbering sequence across the document. For example, the first equation in the footnotes may have a different number in its marker. Search for the entire marker, including the brackets.

<a name="dxmt-section-8"></a>

## Troubleshooting and placing the document in InDesign

### What to check if something goes wrong

| Problem | What to check and how to proceed |
| --- | --- |
| **Expected equations are missing** | DocxMathType looks for OMML in the main text and related document parts, including headers, footers, footnotes, endnotes and comments. Scans, images, LaTeX source text and existing MathType objects do not count as native Word equations. |
| **The file cannot be read** | Save the file as a standard DOCX, close it in Word and check your write permissions. The maximum file size is 512 MiB. Each XML part processed is limited to 64 MiB. |
| **Equations remain in Word format** | If the document uses the Strict format, save a copy as a standard Word Document (\*.docx). If a display equation shares its paragraph with other visible content, move that content outside the equation group and try again. |
| **MathType fails** | Make sure the program and MT6.dll are both 32-bit or both 64-bit. Close any MathType dialogs, save your changes and try again on a copy. If the problem persists, consider enabling [Allow a forced restart of the MathType API server after a failure](#dxmt-control-6). |
| **The layout has changed** | Look for STYLE\_REVIEW and LAYOUT\_REVIEW entries. Check font styles, spacing, matrix borders and the position of limits. The program may center each line of a multiline equation separately. |

### What to keep for troubleshooting

The program creates a fresh `.log` file on each run. When needed, it appends details to `Ivanov_processed_failed_mathml.jsonl` and `Ivanov_processed_replacements.jsonl`. The first records unsuccessful conversions. The second records accepted replacements and recovery attempts that succeeded. Find the `run_id` in the `STARTED` entry and use it to select records from the current run. To find placeholders, search for `"manual_repair":true`.

The interface language, most recent folder and options [Convert OMML to MathType](#dxmt-control-15), [Add tags for InDesign (DMT 5)](#dxmt-control-16) and [Use Regular, remove indices, keep tags](#dxmt-control-17) are saved in `%LOCALAPPDATA%\DocxMathType\DocxMathType.ini`. Permission to restart the server [Allow a forced restart of the MathType API server after a failure](#dxmt-control-6) is never stored in this file. Before contacting the developer through [About](#dxmt-control-3), remove confidential information from the sample and the log.

### Placing the document in Adobe InDesign

After checking the converted DOCX in Word, place it in InDesign. Choose Unembed equations from the MT-Script menu and save the linked files alongside the publication. To find any remaining text markers, use InDesign’s GREP search with the expression `\[\[MT-(?:ERROR|SKIP)-[0-9]+\]\]`. Check for placeholders inside WMF previews using the log before importing the document.

[How to place the Word document and its equations in InDesign](https://mtscript.ru/documents/item/en/how-to-import-word-document-with-mathtype-equations-into-indesign-publication)

<a name="dxmt-section-9"></a>

## Updating the application

<a name="dxmt-control-18"></a>

### Check for updates

The button is at the bottom of the main window. The current DocxMathType version appears in the title after **OMML → MathType**.

### How a new version is announced

After launch, the program checks automatically if at least 24 hours have passed since its last attempt, or if it has never checked. While the application remains open, checks repeat at 24-hour intervals. Checking runs in the background without interrupting document conversion.

When a newer version is available, button [Check for updates](#dxmt-control-18) changes to **“Update to v…”**. The release date and a description of the changes appear in the selected language. **The automatic check only offers the update; installation starts after you click.**

### Checking manually and installing

1. Click [**Check for updates**](#dxmt-control-18) to check the website without waiting for the next daily interval. The button displays “Checking for updates…” while the check runs. If there is no newer release, the program reports “Your version is up to date. No updates available.”

2. Read the release description, then click **“Update to v…”**. If a DOCX is being processed, the program displays “Waiting for conversion to finish…”. The current job continues, and starting a new job is disabled until the update finishes.

3. Once the job ends and open dialogs are closed, downloading, package verification and installation begin. The lower panel shows the current stage and download percentage. Wait for the application to close and reopen automatically; you do not need to close it manually for installation.

4. After restart, check the version in the title. Following a successful installation, the previous executable is kept alongside the application as `DocxMathType.old.exe`.

**Automatic updates replace only `DocxMathType.exe`.** The companion `ChangeFirst_BEST.jsx` script is installed and updated separately. User documents and processing preferences are retained.

### If an update fails

Check your internet connection and write access to the application folder. “Check failed” and “Update failed” refer to the application update. Details are written to `DocxMathType.log` beside the EXE; this is separate from the document conversion log [Conversion log](#dxmt-control-9). The updater provides a recovery path to the previous EXE if the new version fails to start. If you see “Release changed. Review the new version”, review the offer again and click the update button once more.

[Back to the DocxMathType download](#docxmathtype-download)

## About this documentation and the application

This guide is published by [mt-script](https://github.com/mt-script). The application is free to download and use. MathType and Adobe InDesign are separate products with their own installation and licensing requirements. See the [rights and trademark notice](../NOTICE.md).

[Website](https://mtscript.ru) · [YouTube](https://www.youtube.com/@mt-script)
