Breaking and behavior changes between major versions, oldest first.

## v2 to v3

### Target framework

- `net6.0`, `net7.0`, and `net8.0` are dropped; v3 targets `net10.0` only.

### `Symbol`

- `Symbol` is a `readonly record struct`, no longer a `ref struct`. Symbols can be stored in collections and fields, held across `await`, and compared by value.
- `Offset`, `Length`, and `TokenId` are properties, no longer fields. Reads compile unchanged; recompile against v3.
- A `Symbol` holds no text. Read a token's text from the `Source` it came from; to resolve collected symbols, keep one `Source` over the same input. See [Lexing](Lexing#readsymbol).

### `Source`

- The implicit conversions between `string` and `Source` are removed.

  ```csharp
  // v2
  Source source = "1 + 2";
  string text = source;

  // v3
  var source = new Source("1 + 2");   // or Source.FromString("1 + 2")
  var text = source.ToString();
  ```

- `Lexer.NextMatch(string)` is new, so `lexer.NextMatch("1 + 2")` still compiles.
- `ReadSymbol` returns `ReadOnlySpan<char>`, no longer `string`.

  ```csharp
  // v2
  string text = source.ReadSymbol(in symbol);

  // v3
  string text = source.ReadSymbol(in symbol).ToString();
  ```

- `ToString()` returns the source text, no longer the type name.
- `Offset` is a property, no longer a field.
- New: constructors over `ReadOnlySpan<char>`, the `Span` property, and `Source.FromString`.

### Sealed and static types

- `VocabularyBuilder` is `sealed`; subclassing it no longer compiles.
- `CommonPatterns` is `static`; `new CommonPatterns()` and subclassing no longer compile. Calls such as `CommonPatterns.Identifier()` are unchanged.

### Packaging

- The package ships with a `.snupkg` symbols package.

### Lexer behavior

- Ignore patterns repeat until a full pass skips nothing. v2 made one pass and could stop on interleaved ignored text.
- When only ignored text remains, `NextMatch` returns end of source. v2 returned a `NoMatch` symbol.
- A `NoMatch` symbol has `Length` 1, covering the offending character. v2 returned `Length` 0.
- `ReadSymbol` for a `NoMatch` symbol returns `lexer error at offset 6: unexpected '@'`. v2 returned `lexer error at offset: 6`.

### `CommonPatterns`

- `ScientificNotationLiteral` accepts `+` in the exponent, as in `1e+5`.
- `CharacterLiteral` accepts escapes (`\b \t \n \r \f \' \" \\`) and `\uXXXX`. A lone backslash, `'\'`, no longer matches; write `'\\'`.

## v3 to v4

### `Match` renamed to `Regex`

- `VocabularyBuilder.Match(string, uint)` and `Match(Regex, uint)` are now `Regex`. The old names remain, `[Obsolete]`, and forward to `Regex`; a build that treats warnings as errors fails until they are renamed. `Match(Pattern[])` is unchanged.

  ```csharp
  // v3
  .Match(@"\d+", TokenIds.INTEGER_LITERAL)

  // v4
  .Regex(@"\d+", TokenIds.INTEGER_LITERAL)
  ```

### Literal patterns

- New: `VocabularyBuilder.Literal(string, uint)`, `VocabularyBuilder.IgnoreLiteral(string)`, and `Pattern.Literal` match text exactly without a regex. An escaped operator such as `.Match(@"\+", ADD)` can become `.Literal("+", ADD)`; see [Vocabulary](Vocabulary#literal-patterns).

### Matching

- A match counts only if it starts at the current offset. In v3, an unanchored `Regex` could match text further ahead, and the lexer returned that match. Start a supplied `Regex` with `\G`; see [Vocabulary](Vocabulary#anchoring).

### `RightToLeft`

- New in v4: `RegexOptions.RightToLeft` throws `ArgumentException`; see [Vocabulary](Vocabulary#regex-options).

### Match timeout

- New: `VocabularyBuilder.Create(RegexOptions, TimeSpan)` and `Pattern.New(string, uint, RegexOptions, TimeSpan)` set a timeout per match attempt for string patterns. An invalid timeout passed to `Create` throws `ArgumentOutOfRangeException`. The default stays `Regex.InfiniteMatchTimeout`.

### `Ignore`

- `Ignore(string)` and `Ignore(Regex)` take no token id. `Ignore(string, uint)` and `Ignore(Regex, uint)` are `[Obsolete]`, which fails a build that treats warnings as errors.

  ```csharp
  // v3
  .Ignore(CommonPatterns.Whitespace(), 0)

  // v4
  .Ignore(CommonPatterns.Whitespace())
  ```

### Exceptions and edge cases

- A reserved token id throws `ArgumentOutOfRangeException` with `ParamName` `"tokenId"`. In v3 the message text was passed as the parameter name.
- `Source.Remaining()` returns an empty string when `Offset` is past the end. v3 threw `ArgumentOutOfRangeException`.
