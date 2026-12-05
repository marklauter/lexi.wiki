# The `main` branch

`main` is the default branch. It is a regex-driven, zero-allocation lexer for .NET. You declare `Match` patterns, each mapped to a `uint` token id, and `Ignore` patterns with `VocabularyBuilder`, then call `Lexer.NextMatch` to pull tokens left to right using maximal-munch — longest match, lowest index on a tie. It is built to feed simple recursive-descent parsers, demonstrated by the bundled math and predicate sample parsers and their REPLs.

## What it holds

The tokenization pipeline described in [[Architecture]] (source: [src/Lexi](https://github.com/marklauter/lexi/tree/main/src/Lexi)):

- `Lexer` and `VocabularyBuilder` — the scanner and its fluent configuration.
- `Pattern`, `Symbol`, `Source`, `MatchResult` — the pattern, the `readonly record struct` token, and the ref-struct scanning types.
- `CommonPatterns` — the reusable identifier, literal, and whitespace regexes, all `[GeneratedRegex]`.

## State

Active. The branch was modernized to the analyzer-strict library pattern in v3.0.0: `src/` layout, single-target net10.0 with C# 14, `TreatWarningsAsErrors` with all analyzers on except CA1028 and CA1008. The modernization and the merged span-first rework shipped together as the breaking v3.0.0; the published NuGet package is `MSL.Lexi` v3.0.1. Main carries unreleased changes since then.

Builds clean with the installed .NET SDK — `dotnet build` compiled net10.0 with no warnings or errors, and `dotnet test` passes with 100% line coverage on the core library. The package is AOT-compatible and trimmable.

## Related

- [[Architecture]] — the tokenization pipeline this branch implements.
- [[Branch-spike-span-first-lexer]] — the span-first rework, merged into `main` for v3.0.0.
