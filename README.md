# doctext

[![BloodPkg](https://bloodpkg.org/badge/xxcreepz/blood-doctext.svg)](https://bloodpkg.org/pkg/xxcreepz/blood-doctext/)

Plain text from documents, in pure [Blood](https://github.com/anomalyco/blood). No C, no FFI and no `needs`: bytes in, text out.

| Format | Call | What you get |
|---|---|---|
| PDF | `doctext.pdf` | Pages, with lines and spaces rebuilt from where each piece is drawn |
| Word `.docx` | `doctext.docx` | A line per paragraph |
| Excel `.xlsx` | `doctext.xlsx` | A heading per sheet and a line per row; gaps keep their column |
| PowerPoint `.pptx` | `doctext.pptx` | Slides in order |
| OpenDocument `.odt` `.ods` `.odp` | `doctext.open_document` | Paragraphs and cells |
| RTF | `doctext.rtf` | Text with its escapes decoded |
| HTML | `doctext.html` | Text without scripts or styles |

```blood
let data = std.sys.Fs.read("report.pdf")?
let text = doctext.text(data, doctext.Limits {})?   // detects the format from the content
```

```
blood pkg add github:Xxcreepz/blood-doctext@v0.1.0 --name doctext
```

It fails with `Malformed`, `Encrypted` or `Empty` (a scanned PDF holds pictures, not text).

## How well it reads PDF

It finds objects by scanning, so a broken cross-reference table does not matter. It handles object streams, Flate and ASCII85 (with PNG predictors), `ToUnicode` tables, `Differences`, WinAnsi, MacRoman and Standard encodings, CID widths and form XObjects.

On ten PDFs (up to about 13,000 words) the word sequence matched Apple's PDFKit between 97.1 % and 100 %, over the first 5,000 words of each. The largest took about 30 ms on an M1.

Not supported: encrypted files, LZW streams, predefined CJK encodings without a `ToUnicode` table, right-to-left reordering and OCR.

## Hostile input

`Limits` bounds the text, pages, rows and size of any decompressed part. The tests damage small files 4,000 times. `tool/hammer.blood` does the same to files you give it; about 6,000 damaged copies of real documents gave no trap, the slowest in 32 ms.

`tool/main.blood` is a small command: `blood build doctext.tool.main -o doctext && ./doctext report.pdf`.

MIT licensed.
