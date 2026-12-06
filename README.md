# slk-rs

Parser, table model, editor and highlighter for SYLK (`.slk`), the game's
data tables (`Units\UnitBalance.slk`, `Units\AbilityData.slk`, the
`*MetaData.slk` World Editor reads fields from, …). Structured like the
other language crates; everything not SYLK-specific is
[parser-rs](../parser-rs/README.md)'s. Reference:
[SheetJS's notes](https://oss.sheetjs.com/notes/sylk/), checked on the
game's 63 tables.

## At a glance

- **Code:** `src/lexer.rs` (`scan`, `tokenize`), `parser.rs`, `ast.rs`,
  `table.rs` (`Table`: `get`, `text`, `cells`, `rows`, `cols`, `bounds`;
  1-based), `edit.rs` (`set_cell`, `apply`, `parse_input`), `lint.rs`,
  `semantic.rs`, `html.rs`, `printer.rs`, `main.rs`.
- **Build / test:** `cargo test`; `SLK_CORPUS=<game files> cargo test
  --release --test corpus -- --ignored` (every `.slk` parses with no
  problem or lint; writing and clearing cells changes only them);
  `UPDATE_SNAPSHOTS=1 cargo test --test html_snapshot` after an intended
  change; `cargo run --release --example bench -- file.slk` times stages.
- **CLI:** `slk-rs file` (problems); `--ast`, `--dot`, `--html`, `--table`
  (tab-separated).

## Rules

- **Never fails as a whole:** a bad line is read as far as it goes, the
  problem in `Document::errors`. All 63 game tables: no problems, no lint.
- **Edits change only what they must** (`set_cell(&doc, row, col,
  Some|None)` → text edits): an existing cell's `K` replaced or added; a
  new cell gets a `C` record in reading order before the first cell after
  it (or `E`), naming its row only when the cursor is elsewhere; clearing
  drops `K`, or the record if that was all; the next cursor-moving record
  gets the `X`/`Y` it relied on when a record before it is added or
  dropped; a cell past `B` grows it. Checked: 4,890 cells written and
  cleared on the game's tables.
- `parse_input(text, previous)`: `TRUE`/`FALSE`, `#ERROR`, number, or text;
  a text cell stays text; `"quoted"` is always text.
- **Fast:** the scanner walks once and copies nothing (`&str` pieces;
  columns counted only on non-ASCII lines); highlighter and parser read the
  pieces. `UnitBalance.slk` (565 KB, 51,000 cells, release): tokens 28 ms,
  parse 31, table 18, lint 16, highlighting 9 (19 encoded).
- Highlighting straight from the scanner (any file, broken or not): record
  types and `TRUE`/`FALSE` `keyword`, `;` `operator`, field letters
  `property`, numbers `number`, strings and values `string`, errors
  `enumMember`, formulas `function`, comments `comment`.
- **Not supported:** evaluating formulas (`E` kept as text); formats and
  styles (`F`, `P` read as records, nothing uses them); `ESC N` code page
  escapes (kept as written; the game's files are UTF-8).

## Reference: format

```text
ID;PWXL;N;E                 header: the program that wrote it
B;X61;Y837;D0               size: 61 columns, 837 rows
C;X1;Y1;K"unitBalanceID"    a cell
C;X2;K"sortBalance"
F;P0;FG0R;X3                a format, which moves the cursor too
C;K425;ER[-1]C+0            a value and the formula it came from
C;X4;AA comment\x1B :line 2 a comment
E                           the end
```

- Lines are records: type, then `;`-separated fields (a letter and a
  value). `;;` is `;` inside a value. `\r\n` or `\n`, written as the file
  has them.
- First record `ID`, last `E`, nothing after. Types: `ID`, `B`, `C`, `F`,
  `P`, `O`, `NN`, `W`, `NE`, `NU`, `NL`, `E`; others kept, not checked.
- **Cursor:** starts at row 1, column 1; `Y` and `X` of `C` and `F` move
  it; a field left out keeps its value (`C;X2;K5` is in the previous
  record's row). `C` sets the cell under the cursor, so adding or dropping
  a record can move every later cell.
- `B;Y..;X..` the sheet size: Excel ignores it, the game may not —
  `cell-outside-bounds`.
- Values `C;K`: `K"text"` string, `K12` / `K-0.5` / `K1E+3` number (kept as
  written), `KTRUE`/`KFALSE`, `K#VALUE!`/`K#N/A` error. `C;E` the formula
  (R1C1: `CONCATENATE(RC[-1],".mp3")`), kept as text. `C;A` a comment;
  Excel writes it as its own record at the same cell — one cell.
- **Escapes** in strings and comments: `ESC [\x20-\x2F][\x30-\x3F]` is one
  byte (high bits first char − 0x20, low second − 0x30); `ESC :` a line
  break. Decoded in values, written for control characters.
- **Checked:** `ID` first, `E` last with nothing after; a record has a
  type; `X`/`Y` of `C`, `F`, `B` whole numbers, of `C`, `F` ≥ 1; a value is
  a number, closed string, `TRUE`, `FALSE` or an error.
- **Lint:** `duplicate-cell` (two records set a value or formula; the
  later wins), `cell-outside-bounds`.
