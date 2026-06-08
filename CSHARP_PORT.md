# SQLite — Pure C# Port

An exploration project: re-implement the SQLite database engine and SQL terminal
in pure C#, using the original C source as the reference implementation.

**Goals**
- Pure C# — no P/Invoke, no unsafe blocks, no native interop
- One solution, two projects: engine library + terminal app
- Read/write the real SQLite file format (`.db` files compatible with the C build)
- Verify correctness against `sample.db` and other databases created by the C build

---

## Solution layout

```
sqlite-cs/
├── sqlite-cs.sln
├── SQLite.Engine/          # Class library — the database engine
│   ├── SQLite.Engine.csproj
│   ├── IO/
│   │   ├── Pager.cs            # Page cache, file I/O, locking
│   │   ├── Wal.cs              # Write-ahead log
│   │   └── VfsFile.cs          # FileStream wrapper (replaces os_win.c / os_unix.c)
│   ├── BTree/
│   │   ├── BTree.cs            # B-tree open/close/cursor
│   │   ├── BTreeCursor.cs      # Cursor navigation (MoveToFirst, Next, Seek)
│   │   ├── MemPage.cs          # In-memory page representation
│   │   └── Cell.cs             # Cell parsing, varint codec
│   ├── Vdbe/
│   │   ├── Vdbe.cs             # Virtual machine — main dispatch loop
│   │   ├── VdbeOp.cs           # Opcode struct
│   │   ├── Mem.cs              # SQL value type (replaces sqlite3_value / Mem)
│   │   └── Opcodes.cs          # Opcode constants
│   ├── Compiler/
│   │   ├── Tokenizer.cs        # Tokenizer (replaces tokenize.c)
│   │   ├── Parser.cs           # Recursive-descent SQL parser (replaces parse.y + Lemon)
│   │   ├── Expr.cs             # Expression tree nodes
│   │   ├── Select.cs           # SELECT compilation
│   │   ├── Insert.cs           # INSERT compilation
│   │   ├── Update.cs           # UPDATE / DELETE compilation
│   │   └── CodeGen.cs          # VDBE code emitter
│   ├── Schema/
│   │   ├── Schema.cs           # Table / index / column metadata
│   │   ├── Table.cs
│   │   └── Index.cs
│   ├── Func/
│   │   └── BuiltinFunctions.cs # Core SQL functions (count, max, substr, …)
│   ├── Database.cs             # Top-level connection object (replaces sqlite3 struct)
│   └── SqliteException.cs      # Error codes + exception type
└── SQLite.Terminal/        # Console app — the SQL shell
    ├── SQLite.Terminal.csproj
    ├── Program.cs              # Entry point, REPL loop
    ├── Shell.cs                # Command dispatch (.open, .tables, .schema, …)
    └── OutputFormatter.cs      # Table / column formatting
```

---

## Phase tasks

### Phase 1 — File format reader (read-only, no SQL)

Goal: open a `.db` file and print raw page/row data. Verifiable immediately
against `sample.db`.

- [ ] `VfsFile.cs` — wrap `FileStream`; implement shared/exclusive locking via
  `FileStream.Lock` / `Unlock`
- [ ] `Pager.cs` — read the 100-byte file header, validate magic string
  `"SQLite format 3\0"`, parse page size, page count, encoding
- [ ] `Pager.cs` — `GetPage(pgno)` returning a `ReadOnlySpan<byte>` or pooled buffer
- [ ] `MemPage.cs` — parse page header (8 or 12 bytes), cell pointer array
- [ ] `Cell.cs` — varint decoder (1–9 bytes, big-endian MSB-first)
- [ ] `Cell.cs` — cell payload parser: nKey, nData, local payload, overflow chain
- [ ] `BTreeCursor.cs` — `MoveToFirst()`, `Next()`, `GetPayload()` (read-only)
- [ ] `BTree.cs` — open a table by root page number, return a cursor
- [ ] `Database.cs` — open connection, read `sqlite_schema` table, enumerate tables
- [ ] Test: open `sample.db`, walk the `users` table, print all rows to console

### Phase 2 — Tokenizer + parser (no execution yet)

Goal: parse SQL text into an AST. No VDBE yet.

- [ ] `Tokenizer.cs` — keyword recognition, string/number literals, operators;
  produce a `Token` stream (replaces `tokenize.c` + `keywordhash.h`)
- [ ] `Expr.cs` — expression node types: literal, column ref, binary op,
  function call, subquery ref
- [ ] `Parser.cs` — recursive-descent parser for:
  - `SELECT … FROM … WHERE … ORDER BY … LIMIT`
  - `INSERT INTO … VALUES …`
  - `UPDATE … SET … WHERE …`
  - `DELETE FROM … WHERE …`
  - `CREATE TABLE …`
- [ ] AST pretty-printer for debugging

### Phase 3 — VDBE + compiler (read path — SELECT)

Goal: execute `SELECT * FROM users` end-to-end.

- [ ] `Mem.cs` — tagged value struct: Null / Int64 / Double / Text / Blob;
  use `[StructLayout(LayoutKind.Explicit)]` to mirror the C union
- [ ] `Opcodes.cs` — port opcode constants from `opcodes.h`
- [ ] `VdbeOp.cs` — `{Opcode, P1, P2, P3, P4}` instruction struct
- [ ] `CodeGen.cs` — emit VDBE bytecode from parsed AST for SELECT
- [ ] `Vdbe.cs` — main `Step()` dispatch loop; implement opcodes needed for
  basic SELECT: `OpenRead`, `Rewind`, `Column`, `ResultRow`, `Next`, `Close`, `Halt`
- [ ] `Select.cs` — WHERE clause filtering, column projection
- [ ] `Database.cs` — `Prepare(sql)` → `Statement`; `Statement.Step()` → row

### Phase 4 — Write path (INSERT / UPDATE / DELETE)

Goal: write data and read it back; verify file is readable by the C sqlite3.exe.

- [ ] `Pager.cs` — dirty page tracking, rollback journal (`-journal` file)
- [ ] `Pager.cs` — `Begin()` / `Commit()` / `Rollback()`
- [ ] `BTree.cs` — `Insert(key, payload)` 
- [ ] `BTree.cs` — page split / balance (`balance_nonroot` equivalent)
- [ ] `BTree.cs` — `Delete(cursor)`
- [ ] `BTree.cs` — free page management
- [ ] `CodeGen.cs` + `Vdbe.cs` — opcodes for write path:
  `OpenWrite`, `MakeRecord`, `Insert`, `Delete`, `NewRowid`
- [ ] `Insert.cs`, `Update.cs` — compile INSERT/UPDATE/DELETE to VDBE
- [ ] Test: insert rows via C#, open resulting file in `sqlite3.exe`, verify data

### Phase 5 — DDL (CREATE TABLE / CREATE INDEX / DROP)

- [ ] `Schema.cs` — parse and cache schema from `sqlite_schema`
- [ ] `Table.cs`, `Index.cs` — schema objects
- [ ] `CodeGen.cs` — `CREATE TABLE` writes a row to `sqlite_schema` and
  allocates a root page
- [ ] `CodeGen.cs` — `CREATE INDEX` builds a B-tree over existing table data
- [ ] `CodeGen.cs` — `DROP TABLE` / `DROP INDEX`

### Phase 6 — SQL terminal (shell)

Goal: interactive REPL identical in feel to the C `sqlite3.exe`.

- [ ] `Program.cs` — read-eval-print loop; multi-line statement buffering
- [ ] `Shell.cs` — dot-commands: `.open`, `.tables`, `.schema`, `.quit`,
  `.mode` (table / csv / json), `.output`
- [ ] `OutputFormatter.cs` — box-drawing table output (like the C shell already
  produces), CSV mode, JSON mode
- [ ] Error display: error code + message, line/column hint from parser

### Phase 7 — WAL mode (bonus)

- [ ] `Wal.cs` — WAL file reader: `wal-index`, `wal-lock`, frame format
- [ ] `Pager.cs` — integrate WAL read path (check WAL before reading main db)
- [ ] `Pager.cs` — WAL write path and checkpoint

### Phase 8 — Extensions (bonus)

- [ ] `Func/JsonFunctions.cs` — `json()`, `json_extract()`, etc.
- [ ] `Func/MathFunctions.cs` — `sin()`, `cos()`, `log()`, etc.
- [ ] FTS5 full-text search (large — treat as its own sub-project)
- [ ] R-Tree spatial index (large — treat as its own sub-project)

---

## C# implementation notes

| C pattern | C# equivalent |
|---|---|
| `sqlite3Malloc` / `sqlite3Free` | GC — just `new`; use `ArrayPool<byte>` for pages |
| Raw pointer arithmetic `u8 *p` | `Span<byte>`, `Memory<byte>`, `ref` locals |
| Big-endian `get2byte` / `get4byte` | `BinaryPrimitives.ReadUInt16BigEndian` etc. |
| `union { double r; i64 i; }` in `Mem` | `[StructLayout(LayoutKind.Explicit)]` with `[FieldOffset(0)]` |
| `goto` in VDBE dispatch | `goto` (legal in C#) or `switch` in a `while(true)` loop |
| `SQLITE_OK` / error codes | `enum SqliteResult` + `SqliteException` |
| Mutex / `sqlite3_mutex` | `lock` / `Monitor` / `ReaderWriterLockSlim` |
| Varint encoding | `static int ReadVarint(ReadOnlySpan<byte> buf, out long value)` |
| File locking (`LockFile`) | `FileStream.Lock(offset, count)` |

---

## What can be deleted from this repo for the C# work

These are C build artifacts and infrastructure not needed for the C# port.
They are safe to delete (all are generated or Windows/Unix build tooling):

### Generated build artifacts (recreatable by running make)
```
Makefile                  # generated by ./configure
sqlite_cfg.h              # generated by ./configure
sqlite3.h                 # generated by tool/mksqlite3h.tcl
sqlite3.c                 # amalgamation — generated by tool/mksqlite3c.tcl
sqlite3.pc                # pkg-config file — generated by configure
shell.c                   # generated from src/shell.c.in
ctime.c                   # generated by tool/mkctimec.tcl
tclsqlite-ex.c            # generated by tool/mkcombo.tcl
parse.c / parse.h         # generated by lemon from src/parse.y
parse.y / parse.out / parse.sql    # lemon output copies
opcodes.c / opcodes.h     # generated by tool/mkopcodeh.tcl + mkopcodec.tcl
keywordhash.h             # generated by tool/mkkeywordhash.c
pragma.h                  # generated by tool/mkpragmatab.tcl
fts5.c / fts5.h           # amalgamation of ext/fts5/
fts5parse.c / fts5parse.h / fts5parse.y / fts5parse.out / fts5parse.sql
sqlite3ext.h              # copy from src/
sqlite3session.h          # copy from ext/session/
tsrc/                     # entire directory — temporary build staging area
```

### Compiled build tool binaries (Windows, recreatable)
```
sqlite3.exe               # the C CLI we built
sqlite3_out.exe           # leftover test link artifact
lemon.exe                 # parser generator
mkkeywordhash.exe         # keyword hash generator
mksourceid.exe            # source ID generator
src-verify.exe            # source verification tool
conftest__.exe            # autosetup probe binary
```

### Build system files (not needed for C# work)
```
Makefile                  # C build — generated
Makefile.in               # C build template
Makefile.linux-generic    # Linux variant
Makefile.msc              # MSVC variant
make.bat                  # Windows C build helper
main.mk                   # C build core rules
config.log                # configure log
.main.mk.checks           # make sanity check stamp
autoconf/                 # GNU Autoconf distribution tree
autosetup/                # autosetup build system
configure                 # C build configure script
auto.def                  # autosetup definition
```

### TCL test infrastructure (not needed for C# port)
```
test/                     # 1000+ TCL test scripts for the C engine
contrib/                  # TCL console helper
```

### What to KEEP
```
src/                      # The reference C source — read while porting
ext/                      # Extension source — reference for FTS5, R-Tree etc.
doc/                      # Architecture docs, file format notes
AGENTS.md                 # Project guidance
LICENSE.md
README.md
VERSION
manifest / manifest.uuid / manifest.tags   # Fossil version info
sample.db                 # Our test database — use to verify the C# port
art/                      # Icons (harmless)
tool/                     # Reference scripts for understanding code generation
mptest/                   # Multi-process test tool — useful reference
```

---

## First step

Create the solution skeleton, then start with `Phase 1 — File format reader`:
open `sample.db`, read the 100-byte header, parse the `sqlite_schema` table,
and print the table names. That alone validates the pager + B-tree read path.
