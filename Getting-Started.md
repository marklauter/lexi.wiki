Install Lexi, declare a three-token vocabulary, and lex a string to the end.

## Install

Lexi targets `net10.0` and is published on NuGet as [MSL.Lexi](https://www.nuget.org/packages/MSL.Lexi/). Add the package to your project:

```console
dotnet add package MSL.Lexi
```

## Declare a vocabulary

A [token id](Vocabulary#token-ids) is a `uint` you choose. Give each token a constant:

```csharp
using Lexi;

const uint Space = 0;
const uint Number = 1;
const uint Identifier = 2;
const uint Plus = 3;
```

Register a pattern for each token with `VocabularyBuilder`. Whitespace is a token too:

```csharp
var lexer = VocabularyBuilder
    .Create()
    .Regex(@"\d+", Number)
    .Regex(CommonPatterns.Identifier(), Identifier)
    .Literal("+", Plus)
    .Regex(CommonPatterns.Whitespace(), Space)
    .Build();
```

`Regex` takes a regex string or a `Regex`. `Literal` matches its text exactly. [`CommonPatterns`](Vocabulary#commonpatterns) supplies ready-made regexes for identifiers, numbers, strings, and whitespace. `Build` returns a `Lexer`. `BuildDfa` returns a `DfaLexer`, which compiles the vocabulary into one state machine; see [Vocabulary](Vocabulary#building-a-lexer).

## Lex to end of source

`NextMatch` returns a `MatchResult`: the `Symbol` it read and the `Source` to continue from. Pass the result back to `NextMatch` to read the next token:

```csharp
var result = lexer.NextMatch("total + 42");
while (!result.Symbol.IsEndOfSource)
{
    if (!result.Symbol.IsMatch)
    {
        Console.WriteLine(result.Source.ReadSymbol(in result.Symbol).ToString());
        break;
    }

    if (result.Symbol.TokenId != Space)
    {
        Console.WriteLine($"{result.Symbol.TokenId} '{result.Source.ReadSymbol(in result.Symbol)}'");
    }

    result = lexer.NextMatch(result);
}
```

Run it:

```console
2 'total'
3 '+'
1 '42'
```

The lexer returns every match, whitespace included, and the loop skips the `Space` tokens. Which tokens to skip is the caller's choice. A [`Symbol`](Lexing#symbol) holds the token's offset, length, and token id. `ReadSymbol` returns the token's text as a slice of the input.

## See a lex error

Change the input to `"total @ 42"` and run it again. No pattern matches `@`, so the lexer returns a [`NoMatch` symbol](Lexing#lex-errors), and `ReadSymbol` describes it:

```console
2 'total'
lexer error at offset 6: unexpected '@'
```

## Next

[Vocabulary](Vocabulary) covers patterns, regex options, and how the lexer picks between overlapping matches. [Lexing](Lexing) covers `NextMatch`, `Symbol`, `Source`, and lex errors.
