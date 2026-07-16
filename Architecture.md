---
title: Architecture
summary: "The tokenization pipeline on main — a Source over the input, a Lexer that applies match and ignore Patterns with maximal-munch selection, the Symbol it emits, and the fluent VocabularyBuilder."
tags: [lexi, concept, architecture, lexer, tokenizer, regex, csharp]
created: 2026-06-24
status: draft
---

# Architecture

`lexi` scans an input string into tokens one match at a time. Everything is built around `ref struct` value types, so scanning stays allocation-light. The pipeline is direct: the input string becomes a `Source`, the `Lexer` tests its patterns at the current offset and picks the best match, and it returns a `Symbol` wrapped in a `MatchResult` that carries the post-match `Source` for the next call. This page describes `main`; the span-first rework in flight on [[Branch-spike-span-first-lexer]] changes the internals of `Source`, `Symbol`, `Pattern`, and `Lexer`, and that page carries the delta.

## The source

`Source` is a readonly ref struct holding the input string and the current offset (source: [Source.cs](https://github.com/marklauter/lexi/blob/main/src/Lexi/Source.cs)). It constructs from a string (or `Source.FromString`), reports `IsEndOfSource` and `Remaining()`, and extracts a token's text with `ReadSymbol`.

## The lexer

`Lexer` is the scanner (source: [Lexer.cs](https://github.com/marklauter/lexi/blob/main/src/Lexi/Lexer.cs)). It holds match patterns and ignore patterns. `NextMatch` first advances past any ignored span — whitespace, comments — with a single pass over the ignore patterns, then applies the Dragon-book maximal-munch rule: it runs every match pattern at the offset and picks the best with `CompareAndSwap`, where the longest match wins and ties break to the lowest pattern index.

## Patterns and tokens

- `Pattern` wraps a `Regex` anchored with `\G` at the scan offset, paired with its `uint` token id (source: [Pattern.cs](https://github.com/marklauter/lexi/blob/main/src/Lexi/Pattern.cs)). It reserves the token ids `EndOfSource` (`1U << 31`) and `NoMatch` (`1U << 30`); user token ids must stay below `NoMatch`.
- `Symbol` is a readonly ref struct token of `Offset`, `Length`, and `TokenId`, with `IsMatch`, `IsEndOfSource`, and `Is(tokenId)` predicates (source: [Symbol.cs](https://github.com/marklauter/lexi/blob/main/src/Lexi/Symbol.cs)).
- `MatchResult` is a readonly ref struct pairing a `Symbol` with the post-match `Source`, threading position through successive `NextMatch` calls (source: [MatchResult.cs](https://github.com/marklauter/lexi/blob/main/src/Lexi/MatchResult.cs)).

## Building a vocabulary

`VocabularyBuilder` is the fluent entry point (source: [VocabularyBuilder.cs](https://github.com/marklauter/lexi/blob/main/src/Lexi/VocabularyBuilder.cs)). `.Match(...)` and `.Ignore(...)` register patterns from a string, a `Regex`, or a prebuilt `Pattern[]`, and `.Build()` produces a configured `Lexer`. Reusable regexes — identifier, integer, float, scientific, string and char literals, whitespace, newline — live in `CommonPatterns`, all source-generated with `[GeneratedRegex]` (source: [CommonPatterns.cs](https://github.com/marklauter/lexi/blob/main/src/Lexi/CommonPatterns.cs)).
