A vocabulary is the set of patterns a lexer uses, each mapped to a token id. `VocabularyBuilder` collects them and builds the lexer (source: [VocabularyBuilder.cs](https://github.com/msl-armory/lexi/blob/main/src/Lexi/VocabularyBuilder.cs), [Pattern.cs](https://github.com/msl-armory/lexi/blob/main/src/Lexi/Pattern.cs)).

```csharp
var lexer = VocabularyBuilder
    .Create(RegexOptions.CultureInvariant)
    .Regex(@"\d+", TokenIds.INTEGER_LITERAL)
    .Literal("+", TokenIds.ADD)
    .Literal("-", TokenIds.SUBTRACT)
    .Regex(CommonPatterns.Whitespace(), TokenIds.WHITE_SPACE)
    .Build();
```

## Creating a builder

- `Create()` uses the default options.
- `Create(RegexOptions regexOptions)` adds `regexOptions` to the default options.
- `Create(RegexOptions regexOptions, TimeSpan matchTimeout)` also sets a timeout per match attempt. The timeout must be positive and at most `int.MaxValue - 1` milliseconds, or `Regex.InfiniteMatchTimeout`; any other value throws `ArgumentOutOfRangeException`. The default is `Regex.InfiniteMatchTimeout`. A match attempt that exceeds the timeout throws `RegexMatchTimeoutException` from `NextMatch`.

The default options are `ExplicitCapture | Compiled | Singleline`. Options and timeout apply only to regex patterns given as strings; a `Regex` you supply keeps its own. [Literals](#literal-patterns) use only `IgnoreCase`.

The full vocabularies are in the [Math sample](Sample-Math#vocabulary) and the [Predicate sample](Sample-Predicate#vocabulary).

## Building a lexer

- `Build()` returns a `Lexer`, which tries every pattern at each offset. `new Lexer(Pattern[] patterns)` builds one directly.
- `BuildDfa()` returns a `DfaLexer`, which compiles every pattern into one state machine, so the time per token follows the token's length, not the vocabulary size. `new DfaLexer(Pattern[] patterns)` builds one directly.

Both copy the pattern list, so later calls on the builder do not change the lexer. Both implement `ILexer` and return the same tokens for the same vocabulary, with one exception: within one pattern, `DfaLexer` takes the longest match; see [Choosing between matches](#choosing-between-matches).

`DfaLexer` accepts literals and regex strings in the regular subset of regex syntax. A `Regex` object, including every `CommonPatterns` regex, and syntax a state machine cannot express, such as anchors, lookaround and backreferences, throw `NotSupportedException` from `BuildDfa`. [Architecture](Architecture#the-regular-subset) lists the subset. A vocabulary that needs more than 65,536 states during construction also throws `NotSupportedException`.

[Benchmarks](Benchmarks) compares the two.

## Regex and Literal

- `Regex(string pattern, uint tokenId)` and `Regex(Regex regex, uint tokenId)` add a regex pattern.
- `Literal(string text, uint tokenId)` adds a [literal pattern](#literal-patterns).
- `Match(Pattern[] patterns)` appends prebuilt patterns. `Pattern.New` builds a regex pattern from a string, a string with `RegexOptions`, a string with `RegexOptions` and a timeout, or a `Regex`. `Pattern.Literal` builds a literal pattern from text, optionally ignoring case.
- `Match(string, uint)` and `Match(Regex, uint)` are `[Obsolete]`; they were renamed to `Regex`.

## Whitespace and comments

The lexer has no notion of ignored text: whitespace and comments are tokens like any other, and the lexer returns every match. Give them a token id of your choosing, and have the parser step over that id:

```csharp
.Regex(CommonPatterns.Whitespace(), TokenIds.WHITE_SPACE)
.Regex(@"--[^\n]*", TokenIds.WHITE_SPACE)
```

Both [samples](Sample-Math#parser) read tokens through a small `Next` helper that loops past `WHITE_SPACE`.

## Literal patterns

A literal pattern matches its text exactly, with an ordinal comparison and no regex, so operators and punctuation need no escaping:

```csharp
.Literal("(", TokenIds.OPEN_PARENTHESIS)
.Literal("==", TokenIds.EQUAL)
```

- A builder created with `RegexOptions.IgnoreCase` makes its literals compare with `StringComparison.OrdinalIgnoreCase`. No other option applies to a literal, including `CultureInvariant`, so a literal folds case ordinally where a regex under the same builder may fold by culture.
- Empty text throws `ArgumentException`, and null text throws `ArgumentNullException`.
- Literals and regex patterns compete on equal terms: the longest match wins and a tie goes to the pattern registered first.

## Anchoring

A match counts only if it starts at the current offset. A string pattern is wrapped in `\G(?:…)`, which pins the regex to that offset. Start a `Regex` you supply with `\G` as well:

```csharp
[GeneratedRegex(@"\G//[^\n]*")]
private static partial Regex LineComment();
```

An unanchored `Regex` produces the same tokens, but on a miss it scans ahead through the rest of the source before the lexer discards the match. Every `CommonPatterns` regex is anchored.

## Regex options

- `RegexOptions.RightToLeft` throws `ArgumentException`. A builder created with it throws from `Regex` with a string pattern; a literal ignores it. `Pattern.New` throws when its `RegexOptions` include it. `Pattern.New(Regex, uint)` throws for a `Regex` that uses it, and so does `Regex` given that `Regex`.
- `RegexOptions.NonBacktracking` does not support `\G`, so a string pattern with it throws `NotSupportedException`.
- `RegexOptions.IgnoreCase` makes string patterns case-insensitive; the [Predicate sample](Sample-Predicate) uses it for keywords.

## Token ids

`Pattern` reserves two token ids: `Pattern.EndOfSource` (`1U << 31`) and `Pattern.NoMatch` (`1U << 30`). A token id at or above `Pattern.NoMatch` throws `ArgumentOutOfRangeException` with `ParamName` `"tokenId"`. Every lower value, including 0, is available.

## Choosing between matches

The lexer considers every pattern at the current offset. The longest match wins; a tie goes to the pattern registered first. Register keywords before an identifier pattern, since a keyword and an identifier match the same length:

```csharp
.Regex(nameof(TokenIds.TRUE), TokenIds.TRUE)
.Regex(nameof(TokenIds.FALSE), TokenIds.FALSE)
.Regex(CommonPatterns.Identifier(), TokenIds.IDENTIFIER)
```

Separate patterns such as `">"` and `">="` can be registered in any order. Within one pattern, `Lexer` follows regex rules and takes the first alternative that matches: `==|=` matches `==`, but `=|==` matches only `=`. `DfaLexer` takes the longest match within a pattern too, so `=|==` matches `==`.

## CommonPatterns

`CommonPatterns` holds source-generated regexes, each anchored with `\G` and built with `ExplicitCapture | Compiled | Singleline | CultureInvariant` (source: [CommonPatterns.cs](https://github.com/msl-armory/lexi/blob/main/src/Lexi/CommonPatterns.cs)).

- `Identifier()`: an ASCII letter or underscore, then word characters.
- `IntegerLiteral()`: `-?\d+`.
- `FloatingPointLiteral()`: `-?\d+\.\d+`.
- `ScientificNotationLiteral()`: `-?\d+(?:\.\d+)?[eE][+\-]?\d+`.
- `QuotedStringLiteral()`: a double-quoted string with backslash escapes; a line break must be escaped.
- `CharacterLiteral()`: a single-quoted UTF-16 code unit, an escape (`\b \t \n \r \f \' \" \\`), or `\uXXXX`.
- `Whitespace()`: one or more whitespace characters.
- `NewLine()`: CR-LF, CR, or LF.

`DfaLexer` cannot compile these `Regex` objects; pass the same pattern as a string, without `\G`, such as `.Regex(@"\s+", TokenIds.WHITE_SPACE)`.

The three numeric patterns accept a leading minus, so `1-2` lexes as `1` and `-2`. Where minus is an operator, register unsigned patterns instead, as the [Math sample](Sample-Math) does.
