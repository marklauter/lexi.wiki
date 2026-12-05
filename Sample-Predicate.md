The Predicate sample parses a small query language, `from <name> where <condition>`, into an expression tree. It lives in [samples/Predicate](https://github.com/marklauter/lexi/tree/main/samples/Predicate): the `Predicate.Parsing` library, its tests, and the `Predicate.REPL` console app. It exercises keywords, string literals, and logical operators; the [Math sample](Sample-Math) exercises operator precedence.

## Grammar

From the comment at the top of [Parser.cs](https://github.com/marklauter/lexi/blob/main/samples/Predicate/Predicate.Parsing/Parser.cs):

```
// Keywords are case-insensitive; whitespace and newlines are ignored.
//
// statement  ::= "from" identifier "where" or_expr [ "skip" count ] [ "take" count ]
// or_expr    ::= and_expr { ( "or" | "||" ) and_expr }
// and_expr   ::= comparison { ( "and" | "&&" ) comparison }
// comparison ::= identifier operator literal | "(" or_expr ")"
// operator   ::= "=" | "==" | "!=" | "<" | "<=" | ">" | ">=" | "startswith" | "sw" | "endswith" | "ew" | "contains"
// literal    ::= integer | float | scientific | string | char | "true" | "false" | "null"
// count      ::= non-negative integer
```

`and` binds tighter than `or`, and both associate left. After the optional `skip` and `take` clauses the parser requires end of source.

## Vocabulary

From [ServiceCollectionExtensions.cs](https://github.com/marklauter/lexi/blob/main/samples/Predicate/Predicate.Parsing/ServiceCollectionExtensions.cs):

```csharp
var builder = VocabularyBuilder
    .Create(RegexOptions.CultureInvariant | RegexOptions.IgnoreCase)
    .Match(nameof(TokenIds.FROM), TokenIds.FROM)
    .Match(nameof(TokenIds.WHERE), TokenIds.WHERE)
    .Match(nameof(TokenIds.SKIP), TokenIds.SKIP)
    .Match(nameof(TokenIds.TAKE), TokenIds.TAKE)
    .Match(nameof(TokenIds.CONTAINS), TokenIds.CONTAINS)
    .Match("startswith|sw", TokenIds.STARTS_WITH)
    .Match("endswith|ew", TokenIds.ENDS_WITH)
    .Match(@"and|&&", TokenIds.LOGICAL_AND)
    .Match(@"or|\|\|", TokenIds.LOGICAL_OR)
    // Keyword literals are registered before Identifier: they tie with the identifier pattern on length,
    // and the lexer breaks length ties by lowest pattern index, so a keyword literal must come first to
    // win. Without this, "true"/"false"/"null" lex as identifiers and never reach their literal arms.
    .Match("null|NULL", TokenIds.NULL_LITERAL)
    .Match(nameof(TokenIds.TRUE), TokenIds.TRUE)
    .Match(nameof(TokenIds.FALSE), TokenIds.FALSE)
    .Match(CommonPatterns.Identifier(), TokenIds.IDENTIFIER)
    .Match(CommonPatterns.IntegerLiteral(), TokenIds.INTEGER_LITERAL)
    .Match(CommonPatterns.FloatingPointLiteral(), TokenIds.FLOATING_POINT_LITERAL)
    .Match(CommonPatterns.ScientificNotationLiteral(), TokenIds.SCIENTIFIC_NOTATION_LITERAL)
    .Match(CommonPatterns.QuotedStringLiteral(), TokenIds.STRING_LITERAL)
    .Match(CommonPatterns.CharacterLiteral(), TokenIds.CHAR_LITERAL)
    .Match(@"\(", TokenIds.OPEN_PARENTHESIS)
    .Match(@"\)", TokenIds.CLOSE_PARENTHESIS)
    .Match("==|=", TokenIds.EQUAL)
    .Match(">", TokenIds.GREATER_THAN)
    .Match(">=", TokenIds.GREATER_THAN_OR_EQUAL)
    .Match("<", TokenIds.LESS_THAN)
    .Match("<=", TokenIds.LESS_THAN_OR_EQUAL)
    .Match("!=", TokenIds.NOT_EQUAL)
    .Ignore(CommonPatterns.Whitespace())
    .Ignore(CommonPatterns.NewLine());
```

- `IgnoreCase` applies to the string patterns, so `nameof(TokenIds.FROM)` (`"FROM"`) matches `from`. The `CommonPatterns` regexes keep their own options.
- Every keyword and keyword literal is registered before `Identifier`. A keyword and an identifier of the same text tie on length, and the tie goes to the pattern registered first. A longer identifier such as `fromage` still wins on length.
- `>` and `>=` are separate patterns; the longer match wins, so their order does not matter.
- The numeric literals come from `CommonPatterns` and keep their leading minus, so `-5` is one literal. The grammar has no arithmetic, so minus never needs to be an operator. A negative `skip` or `take` count lexes as an integer and the parser rejects it.

## Expression tree

`Parse` returns a `Statement`: the `From` identifier, the `Predicate` expression, and `Skip` and `Take` as `int?` (source: [Expressions](https://github.com/marklauter/lexi/tree/main/samples/Predicate/Predicate.Parsing/Expressions)). The predicate is built from:

- `LogicalExpression`: `And` or `Or` over two expressions.
- `ComparisonExpression`: an `Identifier`, a comparison operator, and a literal.
- `ParentheticalExpression`: a parenthesized condition.
- Literals: `NumericLiteral`, `StringLiteral` (quotes removed), `CharacterLiteral`, `BooleanLiteral`, `NullLiteral`.

## Parser

`Parser` is recursive descent. `Parse` reads the `from` and `where` clauses, calls `ParseLogicalOr` for the condition, then reads the optional counts with `ParseCount`. `ParseLogicalOr`, `ParseLogicalAnd`, `ParseComparison`, and `ParseGroup` follow the grammar rules. As in the Math sample, each rule method returns a `ParseResult` that pairs the parsed expression with the `MatchResult` of its last token, and the caller continues from that position.

## Error reporting

`UnexpectedTokenException` and `UnexpectedEndOfSourceException` derive from `ParseException`. One helper, `Unexpected`, builds both. The message gives the token's text and offset, or the end-of-source offset, and what the parser expected. The token text is read from the source span, so a lex error reports the offending character itself. Tokens left over after the statement are an error.

```console
predicate:> from Address where 42 = 5
unexpected token '42' at 19. expected identifier or '('.

predicate:> from Address where City @ 5
unexpected token '@' at 24. expected comparison operator.

predicate:> from Address where City =
unexpected end of source at 25. expected literal.
```

`ParseException` also reports an integer outside the `int` range, a float or scientific literal that overflows to infinity, and a negative count:

```console
predicate:> from Address where City = 1 skip -1
count '-1' at 33 is negative.
```

## Running the REPL

From the repository root:

```console
dotnet run --project samples/Predicate/Predicate.REPL
```

The REPL prints the tree for each line; an empty line exits.

```console
predicate:> from Address where Street startswith "Cypress" and (City = "Tampa" or City = "Miami")
From: Address
LogicalExpression:
|-- L: ComparisonExpression:
|-- L: |-- L: Identifier: Street
|-- L: |-- Operator: StartsWith
|-- L: |-- R: StringLiteral: Cypress
|-- Operator: And
|-- R: ParentheticalExpression:
|-- R: |-- (: LogicalExpression:
|-- R: |-- (: |-- L: ComparisonExpression:
|-- R: |-- (: |-- L: |-- L: Identifier: City
|-- R: |-- (: |-- L: |-- Operator: Equal
|-- R: |-- (: |-- L: |-- R: StringLiteral: Tampa
|-- R: |-- (: |-- Operator: Or
|-- R: |-- (: |-- R: ComparisonExpression:
|-- R: |-- (: |-- R: |-- L: Identifier: City
|-- R: |-- (: |-- R: |-- Operator: Equal
|-- R: |-- (: |-- R: |-- R: StringLiteral: Miami
```

With `skip` and `take`, the counts print before the tree:

```console
predicate:> from Address where City = "Tampa" skip 10 take 5
From: Address
Skip: 10
Take: 5
ComparisonExpression:
|-- L: Identifier: City
|-- Operator: Equal
|-- R: StringLiteral: Tampa
```
