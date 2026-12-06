For contributors: how one `NextMatch` call runs through the lexer, and how the lex path stays free of heap allocations.

## Pipeline

`NextMatch(Source)` in [Lexer.cs](https://github.com/msl-armory/lexi/blob/main/src/Lexi/Lexer.cs) runs four steps:

1. If `source.IsEndOfSource`, return an end-of-source symbol.
2. `NextOffset` runs the ignore patterns at the offset, advancing past each match, and repeats until a full pass advances nothing. Each match advances at least one character, because `Symbol.IsMatch` requires `Length > 0`, so the loop terminates. If skipping reaches the end, return end of source.
3. Run every match pattern at the offset. Keep the longest match; on a tie keep the lower pattern index.
4. On a match, return the symbol with a `Source` advanced past it. Otherwise return a `NoMatch` symbol of length 1 over the offending character, with the `Source` left at that offset.

`Pattern` in [Pattern.cs](https://github.com/msl-armory/lexi/blob/main/src/Lexi/Pattern.cs) is abstract, with a private sealed subclass for each kind. A literal pattern tests `StartsWith` on the span at the offset, ordinally, and matches its text's length or misses. A regex pattern calls `Regex.EnumerateMatches(span, offset)` and takes the first match. It counts only if `match.Index == offset`; any other result returns a miss, a symbol with `tokenId | Pattern.NoMatch` and length 0. A string pattern is wrapped in `\G(?:…)`, so its regex stops at the offset. An unanchored supplied `Regex` may find a later match, which is discarded.

## Zero allocation

After the regexes warm up, lexing a token allocates nothing on the heap.

- `Source` is a `readonly ref struct` over the caller's `ReadOnlySpan<char>`. Advancing creates a new `Source` on the stack.
- `MatchResult` is a `readonly ref struct` pairing a `Source` and a `Symbol`.
- `Symbol` is a `readonly record struct` of two `int`s and a `uint`.
- `Regex.EnumerateMatches` yields `ValueMatch` structs; `Regex.Match` would allocate a `Match` object per call.
- `ReadSymbol` returns a slice of the span for a match.

`ReadSymbol` allocates only for a `NoMatch` symbol, to build its message. `Remaining()` and `ToString()` return new strings; the lexer does not call them. Building a vocabulary allocates `Regex` and `Pattern` objects once, outside the lex path.

The `Lexer_LexesWithoutAllocating` property in [LexerFuzzTests.cs](https://github.com/msl-armory/lexi/blob/main/tests/Lexi.Tests/Fuzz/LexerFuzzTests.cs) enforces this: it lexes a random input once to warm up, lexes it again, and asserts that `GC.GetAllocatedBytesForCurrentThread` did not move. A `Regex` caches one runner; when another thread uses the same `Regex` concurrently, `EnumerateMatches` allocates a fresh runner. The property therefore runs single-threaded, in a collection with parallelization disabled.
