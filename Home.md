# lexi

`lexi` is a regex-based lexer, or tokenizer, for .NET, published to NuGet as `MSL.Lexi`. You declare a vocabulary of named regex patterns, each mapped to a `uint` token id, and the lexer scans source text left to right, emitting the next matching token. It is general-purpose; SQL is only one demonstration. It is built to feed simple recursive-descent parsers, and a math expression parser and a SQL-like predicate parser ship as samples.

Unlike most of the projects in this collection, `lexi` is published and actively maintained: it builds clean, carries passing tests and CI, and ships as v4.

## Architecture

[[Architecture]] walks the tokenization pipeline type by type — how input text becomes a `Source`, how the `Lexer` selects the winning pattern, and how the `Symbol` it emits serves as the token. Start there before reading the core.

## Branches

- [[Branch-main]] — the default branch: the `MSL.Lexi` lexer with its `VocabularyBuilder` API and sample parsers, modernized to the analyzer-strict library pattern in v3.0.0.
- [[Branch-spike-span-first-lexer]] — the span-first rework of the scanning core, merged into `main` for v3.0.0; the branch is deleted and the page is kept as history.

## A note on state

`main` builds clean under `dotnet build` (net10.0 with C# 14, no warnings, AOT-compatible and trimmable) with passing test suites, verified 2026-12-05. The published package is `MSL.Lexi` v4.0.0. v4.0.0 matches only at the current offset, rejects `RightToLeft`, adds a match timeout, and drops the token id from `Ignore`. v3.0.0 shipped main's breaking analyzer-strict modernization together with the span-first rework merged from the spike branch.
