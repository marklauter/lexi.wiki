---
title: spike/span-first-lexer branch
summary: "The span-first rework in flight: Source over ReadOnlySpan<char>, Symbol as a plain record struct, allocation-free matching via Regex.EnumerateMatches, and a hardened ignore-skipping loop."
tags: [lexi, branch, spike, span-first, lexer, tokenizer, regex, csharp]
created: 2026-07-16
status: draft
dotnet: [net10.0]
build-status: builds
---

# The `spike/span-first-lexer` branch

`spike/span-first-lexer` carries the span-first rework of the lexer core, 13 commits ahead of [[Branch-main]]. The commit history promotes it out of prototype — "span-first earns v3" — so it is slated to land on `main` as the next breaking change. The public `VocabularyBuilder` and `MatchResult` surfaces are unchanged; the rework is in the scanning types and the hot path.

## What changes against main

- `Source` becomes a readonly ref struct over a `ReadOnlySpan<char>` instead of a `string`. It constructs from a span or a string, exposes the span via `Span`, and `ReadSymbol` returns a slice of the span — no substring allocated.
- `Symbol` becomes a plain `readonly record struct` (it was a ref struct on `main`). It holds no span, so symbols are freely collectible and streamable — `List<Symbol>`, `IEnumerable<Symbol>`, across `await` — and get value equality for free. The span lives only in `Source`; decoupling "where the token is" from "what the text is" is what dissolves the ref-struct wall.
- `Pattern` matches through `Regex.EnumerateMatches`, which yields `ValueMatch` structs and allocates no `Match` object.
- `Lexer` ignore-skipping loops until a full pass advances nothing, so interleaved runs of different ignorables — whitespace, then a comment, then whitespace — are all skipped; and if skipping consumes the rest of the input it reports end-of-source rather than a phantom error token. Maximal-munch selection is inlined into `NextMatch` (the `CompareAndSwap` helper is gone).

The branch also fixes the predicate sample's skip-take clause to reject stray trailing tokens, and pins the lexer's behavioral safety invariants in tests. The promotion is recorded in the repo's decision note (source: [docs/notes](https://github.com/marklauter/lexi/tree/spike/span-first-lexer/docs/notes)).

## State

Active — this is the working branch. Builds clean with the installed .NET SDK (`dotnet build`, net10.0, no warnings or errors) and `dotnet test` passes with ~99% line coverage on the core library.

## Related

- [[Branch-main]] — the branch this work forks from and will land on.
- [[Architecture]] — the `main` pipeline this branch reworks.
