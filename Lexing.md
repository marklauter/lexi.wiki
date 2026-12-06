`NextMatch` reads one token per call. `Lexer` and `DfaLexer` both implement it through `ILexer`, and everything on this page applies to both. A lexer keeps no offset between calls, so one instance can serve every parse, from any number of threads. Each call takes a `Source` and returns the next one (source: [ILexer.cs](https://github.com/msl-armory/lexi/blob/main/src/Lexi/ILexer.cs)).

## NextMatch

- `NextMatch(string source)` lexes from offset 0. A null string throws `ArgumentNullException`.
- `NextMatch(Source source)` lexes from `source.Offset`.
- `NextMatch(MatchResult matchResult)` continues from `matchResult.Source`.

Each call returns the longest match at the offset; see [Vocabulary](Vocabulary#choosing-between-matches). Whitespace and comments come back as tokens like any other, and the caller skips the ones it does not need; see [Vocabulary](Vocabulary#whitespace-and-comments).

## MatchResult

`MatchResult` is a `readonly ref struct` with two fields (source: [MatchResult.cs](https://github.com/msl-armory/lexi/blob/main/src/Lexi/MatchResult.cs)):

- `Symbol`: the symbol read.
- `Source`: past the token on a match, at the offending character on a lex error, at the end on end of source.

As a ref struct, it cannot be stored in a class field, boxed, or held across `await`. Keep the `Symbol` instead.

## Symbol

`Symbol` is a `readonly record struct` of `Offset`, `Length`, and `TokenId` (source: [Symbol.cs](https://github.com/msl-armory/lexi/blob/main/src/Lexi/Symbol.cs)). It holds no text, so symbols can be collected in a `List<Symbol>`, streamed, and compared by value.

- `IsMatch`: true for a token: not `NoMatch`, not end of source, and `Length > 0`.
- `IsEndOfSource`: true at the end of the source.
- `Is(uint tokenId)`: true if `TokenId` equals `tokenId`.

The constructor throws `ArgumentOutOfRangeException` for a negative offset or length.

## Source

`Source` is a `readonly ref struct` over a `ReadOnlySpan<char>` and an offset (source: [Source.cs](https://github.com/msl-armory/lexi/blob/main/src/Lexi/Source.cs)).

- Constructors take a `string` or a `ReadOnlySpan<char>`, with an optional offset. A negative offset clamps to 0; a null string throws `ArgumentNullException`. `Source.FromString(string)` creates one at offset 0.
- `Offset`: the current offset.
- `Span`: the full text.
- `IsEndOfSource`: true when `Offset` is at or past the end.
- `Remaining()`: the text from `Offset` on, as a new string; empty past the end.
- `ToString()`: the full text.
- `ReadSymbol(ref readonly Symbol symbol)`: the symbol's text.

## ReadSymbol

`ReadSymbol` returns a `ReadOnlySpan<char>`:

- For a match, a slice of the source text. Nothing is allocated.
- At end of source, `"EOF"`.
- For a `NoMatch` symbol, a message such as `lexer error at offset 6: unexpected '@'`.

The text lives only in the source, so read collected symbols back through a `Source` over the same input:

```csharp
var symbols = new List<Symbol>();
var result = lexer.NextMatch(input);
while (result.Symbol.IsMatch)
{
    symbols.Add(result.Symbol);
    result = lexer.NextMatch(result);
}

var source = new Source(input);
foreach (var symbol in symbols)
{
    Console.WriteLine(source.ReadSymbol(in symbol).ToString());
}
```

## End of source

At the end, the symbol's `TokenId` is `Pattern.EndOfSource`, its `Length` is 0, and its `Offset` is the end offset, or the source's offset if that is already past the end. Trailing whitespace is a token of its own, returned before end of source. Calling `NextMatch` again returns end of source again.

## Lex errors

A lex error occurs when no pattern matches at the offset. The lexer returns a `NoMatch` symbol: its `TokenId` is `Pattern.NoMatch`, its `Length` is 1, and its `Offset` is the offending character. The returned `Source` stays on that character, so the next `NextMatch` returns the same error. To skip the character and continue:

```csharp
if (result.Symbol.Is(Pattern.NoMatch))
{
    result = lexer.NextMatch(new Source(result.Source.Span, result.Symbol.Offset + 1));
}
```
