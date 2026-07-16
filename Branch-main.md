---
title: main branch
summary: "The default branch: the published MSL.Lexi regex lexer with the VocabularyBuilder API, maximal-munch scanning, and math and predicate sample parsers, freshly modernized to the analyzer-strict library pattern."
tags: [lexi, branch, main, lexer, tokenizer, regex, csharp]
created: 2026-06-24
status: draft
dotnet: [net10.0]
build-status: builds
---

# The `main` branch

`main` is the default branch. It is a regex-driven, allocation-light lexer for .NET. You declare a vocabulary of `Match` and `Ignore` regex patterns mapped to `uint` token ids with `VocabularyBuilder`, then call `Lexer.NextMatch` to pull tokens left to right using maximal-munch — longest match, lowest index on a tie. It is built to feed simple recursive-descent parsers, demonstrated by the bundled math and predicate sample parsers and their REPLs.

## What it holds

The tokenization pipeline described in [[Architecture]] (source: [src/Lexi](https://github.com/marklauter/lexi/tree/main/src/Lexi)):

- `Lexer` and `VocabularyBuilder` — the scanner and its fluent configuration.
- `Pattern`, `Symbol`, `Source`, `MatchResult` — the ref-struct token and scanning types.
- `CommonPatterns` — the reusable identifier, literal, and whitespace regexes, all `[GeneratedRegex]`.

## State

Active. The branch was recently modernized to the analyzer-strict library pattern — `src/` layout, single-target net10.0 with C# 14, `TreatWarningsAsErrors` with all analyzers on — in a change the commit history marks as breaking (v3.0.0). It sits 29 commits past the `2.2.2` tag, so the published NuGet package (`MSL.Lexi` v2.2.2) predates the modernization.

Builds clean with the installed .NET SDK — `dotnet build` compiled net10.0 with no warnings or errors, and `dotnet test` passes with 100% line coverage on the core library. The package is AOT-compatible and trimmable. The one loose end is a `// todo` in `CommonPatterns.CharacterLiteral` noting the char-literal pattern does not yet handle escape sequences.

## Related

- [[Architecture]] — the tokenization pipeline this branch implements.
- [[Branch-spike-span-first-lexer]] — the span-first rework in flight, slated to land on `main` as the next breaking change.
