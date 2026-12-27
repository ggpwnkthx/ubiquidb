# 03  UbiquiDB input adapters

## IN1  Selection

Convert each input to UbiquiIR before UbiquiQL execution.
Read one local file or byte array per call. Select an explicit format first.
Otherwise check the PDF signature, the file extension, and the text prefix in that order.
Use .pdf, .json, .csv, .html, .htm, and .txt.
For an unknown extension, detect JSON objects, JSON arrays, or an HTML document element.
Use text for other valid UTF-8 input. Require an explicit CSV format for unnamed CSV data.

Reject a conflict between a PDF signature and a text format.
Reject invalid UTF-8 in text formats. Remove a leading UTF-8 byte order mark from the parsed text only.
Preserve offsets in the original bytes. Reject empty files with E_INPUT.
Do not change to a different adapter after a parse error.

## IN2  Required mappings

| Format | Input unit | UbiquiIR output and anchor |
|---|---|---|
| Text | Line with a label under IN4 | property with attrs.key and trimmed value, byte range of value |
| Text | Other nonempty line | paragraph with original text and byte range |
| CSV | Header and records | table with attrs.headers, data rows, cells with attrs.key and grid location |
| JSON | Object member | property with attrs.key and pointer |
| JSON | Array | array with one child per item and pointers |
| HTML | h1 to h6, p, table | heading, paragraph, or table with byte ranges |
| PDF | Page and text lines | page with line nodes and PDF boxes |

Use one root child for a JSON value. Put a scalar member value on its property.
Put a container under its property as a child. Use value nodes for other JSON scalars.
Preserve JSON null. Reject duplicate keys and numbers that lose precision during conversion.
Keep the original text of numeric tokens in raw.

Support commas, double quotes, doubled quotes, embedded newlines, LF, and CRLF in CSV.
Keep leading zeros. Ignore one final line terminator. Reject unequal row widths.
Reject blank or duplicate header names after normalization. Use E_INPUT for these errors.

Use a static HTML parser with source positions. Ignore scripts, styles, and hidden template content.
Use the first header row for an HTML table. Apply the CSV table structure.
Use byte ranges for HTML cells. Keep an irregular table as unknown with W_LAYOUT.

Use a local PDF reader. Disable external resources and active content.
Group text on the same page by baseline within two points. Sort each line from left to right.
Apply the text label rule to each line. Keep a box for each value.
Return E_OCR_REQUIRED if no page has text. Mark empty pages with W_PAGE_EMPTY in mixed files.
Return E_INPUT for encrypted or damaged files.

## IN3  Adapter tests

Read each sample twice. Compare the complete documents.
Check the byte range after a multibyte character. Check each cell after a quoted newline.
Check rotated PDF pages with a known text position. Allow a difference of two points per coordinate.

## IN4  Prose selection

Apply this rule before splitting a text line at a colon.
A label must start with a Unicode letter. Permit letters, digits, spaces, underscores, and hyphens.
Limit the label to six words and 48 characters. Require whitespace and a nonempty value after the colon.
A time such as 14:30 and a URL do not qualify. Keep a line without a qualifying label as a paragraph.

Use structural discovery when at least one qualifying label exists. Otherwise use NL2 for discover and extract.
Use mode prose to keep all nonempty lines as paragraphs, even when a sentence resembles a label.
An explicit semantic plan selects this mode automatically. Keep the PDF rules separate.
