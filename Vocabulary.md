A vocabulary is the set of match patterns and ignore patterns a `Lexer` uses. `VocabularyBuilder` collects them and builds the lexer (source: [VocabularyBuilder.cs](https://github.com/marklauter/lexi/blob/main/src/Lexi/VocabularyBuilder.cs), [Pattern.cs](https://github.com/marklauter/lexi/blob/main/src/Lexi/Pattern.cs)).

```csharp
var lexer = VocabularyBuilder
    .Create(RegexOptions.CultureInvariant)
    .Match(@"\d+", TokenIds.INTEGER_LITERAL)
    .Match(@"\+", TokenIds.ADD)
    .Match("-", TokenIds.SUBTRACT)
    .Ignore(CommonPatterns.Whitespace())
    .Build();
```

## Registering the lexer

A `Lexer` keeps no position between calls, so one instance can serve every parse. Both samples build the vocabulary in an `AddParser` extension, register the `Lexer` as a singleton, and inject it into a transient `Parser` (source: [Math ServiceCollectionExtensions.cs](https://github.com/marklauter/lexi/blob/main/samples/Math/Math.Parsing/ServiceCollectionExtensions.cs)):

```csharp
public static IServiceCollection AddParser(this IServiceCollection services)
{
    var builder = VocabularyBuilder
        .Create(RegexOptions.CultureInvariant)
        .Match(@"\d+", TokenIds.INTEGER_LITERAL)
        // ...
        .Ignore(CommonPatterns.Whitespace())
        .Ignore(CommonPatterns.NewLine());

    services.TryAddSingleton(serviceProvider => builder.Build());
    services.TryAddTransient<Parser>();

    return services;
}
```

The full vocabularies are in the [Math sample](Sample-Math#vocabulary) and the [Predicate sample](Sample-Predicate#vocabulary).

## Creating a builder

- `Create()` uses the default options.
- `Create(RegexOptions regexOptions)` adds `regexOptions` to the default options.
- `Create(RegexOptions regexOptions, TimeSpan matchTimeout)` also sets a timeout per match attempt. The timeout must be positive and at most `int.MaxValue - 1` milliseconds, or `Regex.InfiniteMatchTimeout`; any other value throws `ArgumentOutOfRangeException`. The default is `Regex.InfiniteMatchTimeout`. A match attempt that exceeds the timeout throws `RegexMatchTimeoutException` from `NextMatch`.

The default options are `ExplicitCapture | Compiled | Singleline`. Options and timeout apply only to patterns given as strings; a `Regex` you supply keeps its own.

`Build()` returns a `Lexer` over the patterns added so far. The lexer copies the pattern lists, so later calls on the builder do not change it. `new Lexer(Pattern[] matchPatterns, Pattern[] ignorePatterns)` builds one directly.

## Match and Ignore

- `Match(string pattern, uint tokenId)` and `Match(Regex regex, uint tokenId)` add a pattern that produces a token.
- `Ignore(string pattern)` and `Ignore(Regex regex)` add a pattern for text skipped between tokens, such as whitespace or comments.
- `Match(Pattern[] patterns)` and `Ignore(Pattern[] patterns)` append prebuilt patterns. `Pattern.New` builds them from a string, a string with `RegexOptions`, a string with `RegexOptions` and a timeout, or a `Regex`.
- `Ignore(string, uint)` and `Ignore(Regex, uint)` are `[Obsolete]`; the token id is unused.

Before each token, the lexer runs every ignore pattern at the current offset and repeats until a full pass skips nothing, so interleaved runs such as whitespace, a comment, and more whitespace are all skipped.

## Anchoring

A match counts only if it starts at the current offset. A string pattern is wrapped in `\G(?:…)`, which pins the regex to that offset. Start a `Regex` you supply with `\G` as well:

```csharp
[GeneratedRegex(@"\G//[^\n]*")]
private static partial Regex LineComment();
```

An unanchored `Regex` produces the same tokens, but on a miss it scans ahead through the rest of the source before the lexer discards the match. Every `CommonPatterns` regex is anchored.

## Regex options

- `RegexOptions.RightToLeft` throws `ArgumentException`. With a builder created with it, the throw comes from `Match` and `Ignore`. `Pattern.New` throws when passed it, or when given a `Regex` that uses it.
- `RegexOptions.NonBacktracking` does not support `\G`, so a string pattern with it throws `NotSupportedException`.
- `RegexOptions.IgnoreCase` makes string patterns case-insensitive; the [Predicate sample](Sample-Predicate) uses it for keywords.

## Token ids

`Pattern` reserves two token ids: `Pattern.EndOfSource` (`1U << 31`) and `Pattern.NoMatch` (`1U << 30`). A token id at or above `Pattern.NoMatch` throws `ArgumentOutOfRangeException` with `ParamName` `"tokenId"`. Every lower value, including 0, is available.

## Choosing between matches

The lexer runs every match pattern at the current offset. The longest match wins; a tie goes to the pattern registered first. Register keywords before an identifier pattern, since a keyword and an identifier match the same length:

```csharp
.Match(nameof(TokenIds.TRUE), TokenIds.TRUE)
.Match(nameof(TokenIds.FALSE), TokenIds.FALSE)
.Match(CommonPatterns.Identifier(), TokenIds.IDENTIFIER)
```

Separate patterns such as `">"` and `">="` can be registered in any order. Within one pattern, alternation follows regex rules and takes the first alternative that matches: `==|=` matches `==`, but `=|==` matches only `=`.

## CommonPatterns

`CommonPatterns` holds source-generated regexes, each anchored with `\G` and built with `ExplicitCapture | Compiled | Singleline | CultureInvariant` (source: [CommonPatterns.cs](https://github.com/marklauter/lexi/blob/main/src/Lexi/CommonPatterns.cs)).

- `Identifier()`: an ASCII letter or underscore, then word characters.
- `IntegerLiteral()`: `-?\d+`.
- `FloatingPointLiteral()`: `-?\d+\.\d+`.
- `ScientificNotationLiteral()`: `-?\d+(?:\.\d+)?[eE][+\-]?\d+`.
- `QuotedStringLiteral()`: a double-quoted string with backslash escapes; a line break must be escaped.
- `CharacterLiteral()`: a single-quoted UTF-16 code unit, an escape (`\b \t \n \r \f \' \" \\`), or `\uXXXX`.
- `Whitespace()`: one or more whitespace characters.
- `NewLine()`: CR-LF, CR, or LF.

The three numeric patterns accept a leading minus, so `1-2` lexes as `1` and `-2`. Where minus is an operator, register unsigned patterns instead, as the [Math sample](Sample-Math) does.
