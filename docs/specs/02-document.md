# 02  UbiquiIR document format

## UD1  Data contract

Use UbiquiIR for each document that UbiquiDB passes to a UbiquiQL plan.
Store the interchange format in schemas/ubiquiir.v1.json. Use JSON Schema 2020-12.
Use these TypeScript types for the required data.

```ts
type Json = null | boolean | string | number | Json[] | { [k: string]: Json }
type Anchor =
  | { kind: "bytes", start: number, end: number }
  | { kind: "grid", row: number, column: number }
  | { kind: "pointer", path: string }
  | { kind: "pdf", page: number, box: [number, number, number, number] }
type DocNode = {
  id: string
  kind: string
  children: string[]
  attrs: Record<string, Json>
  raw?: string
  value?: Json
  anchors: Anchor[]
}
type UbiquiIRDocumentV1 = {
  version: 1
  source: { sha256: string, size: number, format: string, adapter: string }
  root: string
  nodes: DocNode[]
  edges: { from: string, to: string, relation: string }[]
  annotations: { target: string, producer: string, value: Json }[]
}
```

Use lowercase hexadecimal for SHA-256. Calculate the digest from the original bytes.
Include the adapter version in adapter. Preserve the original bytes during extraction.
The document contains references to the file. It does not contain a copy of the file.

## UD2  Structure

Assign IDs n0, n1, and subsequent numbers in depth-first order. Visit the parent before its children.
Use n0 for the document root. Give each other node one parent.
Keep children in source order. Permit cycles only in additional links.
Reject duplicate IDs, missing targets, unreachable nodes, and invalid anchors with E_DOCUMENT.
Use the same IDs for repeated reads with the same adapter version.

Use document, page, section, heading, paragraph, property, object, array, table, row, cell, value, and unknown as standard kinds.
Use a vendor prefix and a colon for other kinds.
Keep observations separate from model annotations. An annotation must never change a source value.

## UD3  Location rules

Use zero-based byte offsets. Include start and exclude end. Keep end within the source size.
Use one-based grid positions. Count the header as row 1.
Use RFC 6901 for JSON locations. Use an empty pointer for the root value.
Use one-based PDF pages. Measure x, y, width, and height in points from the upper left after page rotation.
Reject negative dimensions. Each source value must have at least one anchor.

## UD4  Access and evidence

Build indexes for node ID, parent, and kind. Build a label index on first use.
Use an iterator for children. Permit the adapter to construct row nodes on demand.
Keep IDs and order identical in both access modes.

Use a JSON Pointer into the records array as each evidence key.
Store an ordered list of node IDs and anchors for each scalar value.
Keep the source digest in the result. A conversion must retain its input references.
Resolve every reference against the original document in test V02.

## UD5  Table transfer

Use the same document and source order for both backends.
Assign a one-based position to each data row. Exclude the header from this count.
Keep the original grid position for evidence. Data position 1 corresponds to grid row 2 in a CSV file.
Keep the mapping from position and column to node ID in the core. Never derive an anchor from a query result.

## UD6  Prose evidence

Use a paragraph node for each nonempty line of prose. Assign n1 to the first such line.
Keep internal spaces, punctuation, and original Unicode characters. Exclude line terminators from node text.
Keep global byte offsets across line breaks and a leading byte order mark.
Resolve a quote within one node. Add the UTF-8 byte length of the preceding text to the node start.
Use the quote byte length to calculate the exclusive end. Verify the original byte slice.
Store this smaller bytes anchor in evidence with the original node ID. Preserve the full node anchor.
Use unmodified source bytes for each check. Never use JavaScript string indices as byte offsets.
