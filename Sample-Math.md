The Math sample parses arithmetic expressions into an expression tree and evaluates them. It exercises operator precedence and unary minus. It lives in [samples/Math](https://github.com/marklauter/lexi/tree/main/samples/Math): the `Math.Parsing` library, its tests, and the `Math.REPL` console app.

## Grammar

```ebnf
(* Whitespace and line breaks are ignored. *)
expression = term ;
term       = factor , { ( "+" | "-" ) , factor } ;
factor     = value , { ( "*" | "/" | "%" ) , value } ;
value      = { "-" } , ( number | "(" , term , ")" ) ;
number     = integer | float | scientific ;

integer    = digit , { digit } ;
float      = integer , "." , integer ;
scientific = integer , [ "." , integer ] , ( "e" | "E" ) , [ "+" | "-" ] , integer ;
digit      = "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9" ;
```

`*`, `/`, and `%` bind tighter than `+` and `-`; both levels associate left. After the expression the parser requires end of source.

## Running the REPL

From the repository root:

```console
dotnet run --project samples/Math/Math.REPL
```

The REPL echoes each line with its tokens colored by kind: operators cyan, numbers yellow, parentheses gray, and an unmatched character red. It then draws the tree, each node labeled with its kind, and prints the result. An empty line exits.

```console
math:> 2 * -(3 + 4)
       2 * -(3 + 4)
*  Multiply
├─ 2  Integer
└─ -  Negation
   └─ ( )  Group
      └─ +  Add
         ├─ 3  Integer
         └─ 4  Integer
= -14
```

`:tokens` toggles a token list, printed after the echo:

```console
math:> :tokens
token list on
math:> 1 + 2.5
       1 + 2.5
  offset  length  token                         text
       0       1  INTEGER_LITERAL               1
       2       1  ADD                           +
       4       3  FLOATING_POINT_LITERAL        2.5
+  Add
├─ 1  Integer
└─ 2.5  FloatingPoint
= 3.5
```

### Errors

`UnexpectedTokenException` and `UnexpectedEndOfSourceException` derive from `ParseException`. The message quotes the token's text from the source span and its offset, and `ParseException.Offset` carries the offset (-1 when unknown). A [lex error](Lexing#lex-errors) reports the offending character. The REPL echoes the line and puts a caret under the offset:

```console
math:> 1 - 2 @
       1 - 2 @
             ^
       unexpected token '@' at 6. expected operator or end of source.

math:> 1e999
       1e999
       ^
       numeric literal '1e999' at 0 is out of range.
```

## Vocabulary

From [ServiceCollectionExtensions.cs](https://github.com/marklauter/lexi/blob/main/samples/Math/Math.Parsing/ServiceCollectionExtensions.cs):

```csharp
var builder = VocabularyBuilder
    .Create(RegexOptions.CultureInvariant)
    // Unsigned literals: CommonPatterns' numeric literals take a leading minus, which would lex "1-2" as
    // "1" and "-2". Here minus is always an operator, and the parser handles unary minus.
    .Regex(@"\d+", TokenIds.INTEGER_LITERAL)
    .Regex(@"\d+\.\d+", TokenIds.FLOATING_POINT_LITERAL)
    .Regex(@"\d+(?:\.\d+)?[eE][+\-]?\d+", TokenIds.SCIENTIFIC_NOTATION_LITERAL)
    .Literal("+", TokenIds.ADD)
    .Literal("-", TokenIds.SUBTRACT)
    .Literal("*", TokenIds.MULTIPLY)
    .Literal("/", TokenIds.DIVIDE)
    .Literal("%", TokenIds.MODULUS)
    .Literal("(", TokenIds.OPEN_PARENTHESIS)
    .Literal(")", TokenIds.CLOSE_PARENTHESIS)
    .Ignore(CommonPatterns.Whitespace())
    .Ignore(CommonPatterns.NewLine());
```

- `1.5` matches both the integer pattern (`1`) and the floating-point pattern (`1.5`); the longer match wins ([Vocabulary](Vocabulary#choosing-between-matches)).
- Operators and parentheses are [literals](Vocabulary#literal-patterns), so they need no escaping.
- Operator and parenthesis token ids are their character codes, such as `ADD = '+'` (source: [TokenIds.cs](https://github.com/marklauter/lexi/blob/main/samples/Math/Math.Parsing/TokenIds.cs)).

`AddParser` registers the `Lexer` as a singleton and `Parser` as transient.

## Parser

`Parser` is recursive descent, one method per grammar rule. `ParseTerm`, `ParseFactor`, and `ParseValue` take the `Source` to start from and return a `ParseResult`, a ref struct that pairs the parsed `Expression` with the [`MatchResult`](Lexing#matchresult) of its last token. `Parse` returns the `Expression`, and `ParseNumber` returns a `Number`. `ParseTerm` and `ParseFactor` read one token ahead to find an operator. When the token is not one they handle, they return the earlier `MatchResult`, and the caller lexes that token again. `ParseTerm` builds a left-associative chain of `+` and `-`:

```csharp
private ParseResult ParseTerm(Source script)
{
    var left = ParseFactor(script);

    var matchResult = left.MatchResult;
    matchResult = lexer.NextMatch(matchResult);

    while (matchResult.Symbol.IsOperator()
        && matchResult.Symbol.IsTerm())
    {
        var right = ParseFactor(matchResult.Source);

        left = new(
            new BinaryOperation(
            left.Expression,
            right.Expression,
            matchResult.Symbol.TokenId),
            right.MatchResult);

        matchResult = lexer.NextMatch(right.MatchResult);
    }

    return left;
}
```

`ParseFactor` has the same shape for `*`, `/`, and `%`.

`ParseValue` handles unary minus. It folds a run of `-` into one flag in a loop, applies the sign to a number literal, and wraps a negated group in `Negation`:

```csharp
private ParseResult ParseValue(Source source)
{
    var matchResult = lexer.NextMatch(source);

    // Unary minus: fold a run of signs into one, in a loop, so a long run can't exhaust the stack.
    var negative = false;
    while (matchResult.Symbol.TokenId == TokenIds.SUBTRACT)
    {
        negative = !negative;
        matchResult = lexer.NextMatch(matchResult);
    }

    if (matchResult.Symbol.IsNumericLiteral())
    {
        return new(ParseNumber(in matchResult, negative), matchResult);
    }

    if (matchResult.Symbol.IsOpenCircumfixDelimiter())
    {
        var term = ParseTerm(matchResult.Source);

        matchResult = lexer.NextMatch(term.MatchResult);
        if (matchResult.Symbol.IsCloseCircumfixDelimiter())
        {
            Expression group = new Group(term.Expression);
            return new(negative ? new Negation(group) : group, matchResult);
        }

        throw Unexpected(in matchResult, "close parenthesis");
    }

    throw Unexpected(in matchResult, "number, minus or open parenthesis");
}
```

An integer literal is parsed as a `long` magnitude before the sign is applied, so `-2147483648` fits in an `int` and `2147483648` throws `ParseException`. A floating-point or scientific literal that overflows to infinity, such as `1e999`, also throws `ParseException`.

## Expression tree

The tree is built from records deriving from `Expression`: `Number`, `BinaryOperation`, `Group`, and `Negation` (source: [Expressions](https://github.com/marklauter/lexi/tree/main/samples/Math/Math.Parsing/Expressions)). `Evaluate()` returns a `double`. The records hold no console code; the REPL draws the tree.
