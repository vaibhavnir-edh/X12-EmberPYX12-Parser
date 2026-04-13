## X12 Parser

This project provides an X12 Parser for reading ANSI X12 EDI documents and converting them into a structured, machine-readable format.

### What it does

- Parses raw X12 interchange text into segments, elements, and sub-elements
- Handles standard X12 delimiters and envelope headers (`ISA`, `GS`, `ST`)
- Preserves segment order and hierarchy for accurate downstream processing
- Supports extraction of key data from common X12 transaction sets

### Why it matters

X12 is a widely used EDI standard for supply chain, logistics, healthcare, finance, and trading partner communications. A dedicated X12 Parser helps applications:
- validate document structure
- normalize EDI data
- integrate with modern systems
- automate business document handling

### Core concepts

- `ISA` / `GS` / `ST` envelopes
- segments like `N1`, `REF`, `DTM`, `HL`, `SE`
- element separators, component separators, and segment terminators
- loops and repeated segment groups

### Example usage

1. Load an X12 document
2. Detect the delimiters from the `ISA` segment
3. Split into segments and elements
4. Build a parsed model for each transaction set

### Benefits

- faster integration with EDI workflows
- easier mapping to JSON or database records
- better traceability of segment-level data
- simplified error handling for malformed X12 input