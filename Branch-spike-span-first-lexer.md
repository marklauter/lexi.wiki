# The `spike/span-first-lexer` branch

`spike/span-first-lexer` carried the span-first rework of the lexer core. It was squash-merged into [[Branch-main]] by PR [#29](https://github.com/marklauter/lexi/pull/29) on 2026-07-16 and shipped as the breaking v3.0.0 release; the branch is deleted from the remote, and this page is kept as history. The public `VocabularyBuilder` and `MatchResult` surfaces were unchanged; the rework was in the scanning types and the hot path.

## What it changed

- `Source` becomes a readonly ref struct over a `ReadOnlySpan<char>` instead of a `string`. It constructs from a span or a string, exposes the span via `Span`, and `ReadSymbol` returns a slice of the span — no substring allocated.
- `Symbol` becomes a plain `readonly record struct` (it was a ref struct on `main`). It holds no span, so symbols are freely collectible and streamable (`List<Symbol>`, `IEnumerable<Symbol>`, across `await`) and get value equality for free. The span lives only in `Source`; decoupling the token's position from its text is what removes the ref-struct restriction.
- `Pattern` matches through `Regex.EnumerateMatches`, which yields `ValueMatch` structs and allocates no `Match` object.
- `Lexer` ignore-skipping loops until a full pass advances nothing, so interleaved runs of different ignorables (whitespace, then a comment, then whitespace) are all skipped. If skipping consumes the rest of the input, the lexer reports end-of-source rather than a phantom error token. Maximal-munch selection is inlined into `NextMatch`; the `CompareAndSwap` helper is gone.

The branch also fixes the predicate sample's skip-take clause to reject stray trailing tokens, and pins the lexer's behavioral safety invariants in tests. The promotion is recorded in the repo's decision note (source: [docs/notes/enumeratematches-swap-now-span-first-for-v3.md](https://github.com/marklauter/lexi/blob/main/docs/notes/enumeratematches-swap-now-span-first-for-v3.md)).

## State

Merged and deleted. Before the merge it built clean with the installed .NET SDK (`dotnet build`, net10.0, no warnings or errors) and `dotnet test` passed all 253 tests with 100% line coverage on the core library.

## Related

- [[Branch-main]] — the branch this work forked from and merged into.
- [[Architecture]] — the `main` pipeline, which now carries this design.
