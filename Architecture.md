# Architecture

`lexi` scans an input string into tokens one match at a time. The lex path allocates nothing: `Source` is a ref struct over a `ReadOnlySpan<char>`, `MatchResult` is a ref struct that carries it, `Symbol` is a plain value type, and patterns match through `Regex.EnumerateMatches`, which yields `ValueMatch` structs instead of `Match` objects. The pipeline is direct: the input becomes a `Source`, the `Lexer` skips ignorable text, tests its patterns at the current offset, picks the best match, and returns a `Symbol` wrapped in a `MatchResult` that carries the post-match `Source` for the next call. This page describes `main`, whose span-first design arrived from [[Branch-spike-span-first-lexer]] in v3.0.0.

## The source

`Source` is a readonly ref struct holding a `ReadOnlySpan<char>` and the current offset (source: [Source.cs](https://github.com/marklauter/lexi/blob/main/src/Lexi/Source.cs)). It constructs from a span or a string (or `Source.FromString`), exposes the span as `Span`, and reports `IsEndOfSource` and `Remaining()`. `ReadSymbol` returns a matched token's text as a slice of the span, with no substring allocated; only the lexer-error text for a `NoMatch` symbol is built as a string.

## The lexer

`Lexer` is the scanner (source: [Lexer.cs](https://github.com/marklauter/lexi/blob/main/src/Lexi/Lexer.cs)). It holds match patterns and ignore patterns. `NextMatch` first advances past ignorable text (whitespace, comments) in `NextOffset`, which loops over the ignore patterns until a full pass advances nothing, so interleaved runs of different ignorables, such as whitespace then a comment then whitespace, are all skipped. If skipping consumes the rest of the input, `NextMatch` reports end-of-source rather than a no-match token.

It then applies the Dragon-book maximal-munch rule inline: every match pattern runs at the offset, the longest match wins, and ties break to the lowest pattern index. When no pattern matches, the symbol carries `NoMatch`, spans the single offending character, and the returned `Source` stays at that offset; recovery is the caller's choice.

## Patterns and tokens

- `Pattern` pairs a `Regex` with its `uint` token id (source: [Pattern.cs](https://github.com/marklauter/lexi/blob/main/src/Lexi/Pattern.cs)). It reserves the token ids `EndOfSource` (`1U << 31`) and `NoMatch` (`1U << 30`); user token ids must stay below `NoMatch`. `Pattern.Match` counts a match only if it starts at the current offset. A pattern built from a string is wrapped in `\G(?:…)`, so the regex stops looking at that offset. A caller-supplied `Regex` without `\G` is still correct, but a failed match scans ahead to the next match or the end of the source. `RegexOptions.RightToLeft` is rejected with `ArgumentException`, and `RegexOptions.NonBacktracking` does not support `\G`, so a string pattern with that option throws `NotSupportedException`.
- `Symbol` is a `readonly record struct` of `Offset`, `Length`, and `TokenId`, with `IsMatch`, `IsEndOfSource`, and `Is(tokenId)` predicates (source: [Symbol.cs](https://github.com/marklauter/lexi/blob/main/src/Lexi/Symbol.cs)). It holds no span, so symbols are collectible and streamable (`List<Symbol>`, `IEnumerable<Symbol>`, across `await`) and carry value equality.
- `MatchResult` is a readonly ref struct pairing a `Symbol` with the post-match `Source`, threading position through successive `NextMatch` calls (source: [MatchResult.cs](https://github.com/marklauter/lexi/blob/main/src/Lexi/MatchResult.cs)). It is a ref struct because it carries the `Source`.

## Building a vocabulary

`VocabularyBuilder` is the fluent entry point (source: [VocabularyBuilder.cs](https://github.com/marklauter/lexi/blob/main/src/Lexi/VocabularyBuilder.cs)). `.Match(...)` and `.Ignore(...)` register patterns from a string, a `Regex`, or a prebuilt `Pattern[]`, and `.Build()` produces a configured `Lexer`. `Ignore` takes no token id (the old overloads that take one are obsolete), and `Create(RegexOptions, TimeSpan)` sets a match timeout for string patterns, infinite by default. Reusable regexes live in `CommonPatterns`, all source-generated with `[GeneratedRegex]`: identifier, integer, float, scientific, string and char literals, whitespace, newline (source: [CommonPatterns.cs](https://github.com/marklauter/lexi/blob/main/src/Lexi/CommonPatterns.cs)).
