The Predicate sample parses a small query language, `from <name> where <condition>`, into an expression tree. It lives in [samples/Predicate](https://github.com/msl-armory/lexi/tree/main/samples/Predicate): the `Predicate.Parsing` library, its tests, and the `Predicate.REPL` console app. It exercises keywords, string literals, and logical operators; the [Math sample](Sample-Math) exercises operator precedence.

## Grammar

```ebnf
(* Keywords are case-insensitive. Whitespace and line breaks are trivia: the lexer returns them and the parser skips them. *)
statement   = "from" , identifier , "where" , logical_or ,
              [ "skip" , count ] , [ "take" , count ] ;
logical_or  = logical_and , { ( "or" | "||" ) , logical_and } ;
logical_and = comparison , { ( "and" | "&&" ) , comparison } ;
comparison  = identifier , operator , literal
            | "(" , logical_or , ")" ;
operator    = "=" | "==" | "!=" | "<" | "<=" | ">" | ">="
            | "startswith" | "sw" | "endswith" | "ew" | "contains" ;
literal     = integer | float | scientific | string | char
            | "true" | "false" | "null" ;
count       = integer ;  (* non-negative *)

identifier  = ? CommonPatterns.Identifier ? ;  (* except the keywords above, in any case *)
integer     = ? CommonPatterns.IntegerLiteral ? ;
float       = ? CommonPatterns.FloatingPointLiteral ? ;
scientific  = ? CommonPatterns.ScientificNotationLiteral ? ;
string      = ? CommonPatterns.QuotedStringLiteral ? ;
char        = ? CommonPatterns.CharacterLiteral ? ;
```

`and` binds tighter than `or`, and both associate left. After the optional `skip` and `take` clauses the parser requires end of source. Tokens in `? … ?` are the [CommonPatterns](Vocabulary#commonpatterns) regexes.

## Running the REPL

From the repository root:

```console
dotnet run --project samples/Predicate/Predicate.REPL
```

The REPL echoes each line with its tokens colored by kind: keywords blue, identifiers green, operators cyan, literals yellow, and an unmatched character red. It then draws the tree. Each comparison ends with the literal's type. An empty line exits.

```console
predicate:> from Address where Street startswith "Cypress" and (City = "Tampa" or City = "Miami")
            from Address where Street startswith "Cypress" and (City = "Tampa" or City = "Miami")
from Address
where
└─ and
   ├─ Street startswith "Cypress"  String
   └─ ( )  Group
      └─ or
         ├─ City = "Tampa"  String
         └─ City = "Miami"  String
```

`skip` and `take` print after the tree:

```console
predicate:> from Address where City = "Tampa" skip 10 take 5
            from Address where City = "Tampa" skip 10 take 5
from Address
where
└─ City = "Tampa"  String
skip 10
take 5
```

`:tokens` toggles a token list, printed after the echo:

```console
predicate:> :tokens
token list on
predicate:> from T where x = 1
            from T where x = 1
  offset  length  token                         text
       0       4  FROM                          from
       5       1  IDENTIFIER                    T
       7       5  WHERE                         where
      13       1  IDENTIFIER                    x
      15       1  EQUAL                         =
      17       1  INTEGER_LITERAL               1
from T
where
└─ x = 1  Integer
```

As in the Math sample, the exceptions derive from `ParseException`, and `ParseException.Offset` carries the offset. A [lex error](Lexing#lex-errors) reports the offending character. In the [parser](#parser), one helper, `Unexpected`, builds every token error, including tokens left over after the statement. The REPL echoes the line and puts a caret under the offset:

```console
predicate:> from Address where 42 = 5
            from Address where 42 = 5
                               ^
            unexpected token '42' at 19. expected identifier or '('.

predicate:> from Address where City @ 5
            from Address where City @ 5
                                    ^
            unexpected token '@' at 24. expected comparison operator.

predicate:> from Address where City =
            from Address where City =
                                     ^
            unexpected end of source at 25. expected literal.
```

`ParseException` also reports a negative count:

```console
predicate:> from Address where City = 1 skip -1
            from Address where City = 1 skip -1
                                             ^
            count '-1' at 33 is negative.
```

## Vocabulary

From [ServiceCollectionExtensions.cs](https://github.com/msl-armory/lexi/blob/main/samples/Predicate/Predicate.Parsing/ServiceCollectionExtensions.cs):

```csharp
var builder = VocabularyBuilder
    .Create(RegexOptions.CultureInvariant | RegexOptions.IgnoreCase)
    // Every keyword and operator word is registered before Identifier: it ties with the identifier pattern
    // on length, and the lexer breaks length ties by lowest pattern index, so the keyword must come first
    // to win. Without this, "and", "true", "null" and the rest lex as identifiers.
    .Literal("from", TokenIds.FROM)
    .Literal("where", TokenIds.WHERE)
    .Literal("skip", TokenIds.SKIP)
    .Literal("take", TokenIds.TAKE)
    .Literal("contains", TokenIds.CONTAINS)
    .Literal("startswith", TokenIds.STARTS_WITH)
    .Literal("sw", TokenIds.STARTS_WITH)
    .Literal("endswith", TokenIds.ENDS_WITH)
    .Literal("ew", TokenIds.ENDS_WITH)
    .Literal("and", TokenIds.LOGICAL_AND)
    .Literal("&&", TokenIds.LOGICAL_AND)
    .Literal("or", TokenIds.LOGICAL_OR)
    .Literal("||", TokenIds.LOGICAL_OR)
    .Literal("null", TokenIds.NULL_LITERAL)
    .Literal("true", TokenIds.TRUE)
    .Literal("false", TokenIds.FALSE)
    .Regex(CommonPatterns.Identifier(), TokenIds.IDENTIFIER)
    .Regex(CommonPatterns.IntegerLiteral(), TokenIds.INTEGER_LITERAL)
    .Regex(CommonPatterns.FloatingPointLiteral(), TokenIds.FLOATING_POINT_LITERAL)
    .Regex(CommonPatterns.ScientificNotationLiteral(), TokenIds.SCIENTIFIC_NOTATION_LITERAL)
    .Regex(CommonPatterns.QuotedStringLiteral(), TokenIds.STRING_LITERAL)
    .Regex(CommonPatterns.CharacterLiteral(), TokenIds.CHAR_LITERAL)
    .Literal("(", TokenIds.OPEN_PARENTHESIS)
    .Literal(")", TokenIds.CLOSE_PARENTHESIS)
    .Literal("=", TokenIds.EQUAL)
    .Literal("==", TokenIds.EQUAL)
    .Literal(">", TokenIds.GREATER_THAN)
    .Literal(">=", TokenIds.GREATER_THAN_OR_EQUAL)
    .Literal("<", TokenIds.LESS_THAN)
    .Literal("<=", TokenIds.LESS_THAN_OR_EQUAL)
    .Literal("!=", TokenIds.NOT_EQUAL)
    .Regex(CommonPatterns.Whitespace(), TokenIds.WHITE_SPACE);
```

- Keywords, operators, and parentheses are [literals](Vocabulary#literal-patterns); `and|&&` becomes two literals with one token id. Only identifiers and literal values use regex.
- [`IgnoreCase`](Vocabulary#regex-options) makes the literals case-insensitive, so `"from"` matches `FROM`. The `CommonPatterns` regexes keep their own options.
- Every keyword and operator word is registered before `Identifier`, so it wins a tie on length; see [Vocabulary](Vocabulary#choosing-between-matches).
- Whitespace, line breaks included, is a token, `WHITE_SPACE = 0`, which the parser skips.
- `>` and `>=` are separate patterns; the longer match wins, so their order does not matter.
- The numeric literals come from `CommonPatterns` and keep their leading minus, so `-5` is one literal. The grammar has no arithmetic, so minus never needs to be an operator. A negative `skip` or `take` count lexes as an integer and the parser rejects it.

## Expression tree

`Parse` returns a `Statement`: the `From` identifier, the `Predicate` expression, and `Skip` and `Take` as `int?` (source: [Expressions](https://github.com/msl-armory/lexi/tree/main/samples/Predicate/Predicate.Parsing/Expressions)). The predicate is built from:

- `LogicalExpression`: `And` or `Or` over two expressions.
- `ComparisonExpression`: an `Identifier`, a comparison operator, and a literal.
- `ParentheticalExpression`: a parenthesized condition.
- Literals: `NumericLiteral`, `StringLiteral` (quotes removed), `CharacterLiteral`, `BooleanLiteral`, `NullLiteral`.

## Parser

`Parser` is recursive descent. `Parse` reads the `from` and `where` clauses, calls `ParseLogicalOr` for the condition, then reads the optional counts with `ParseCount`. `ParseLogicalOr`, `ParseLogicalAnd`, `ParseComparison`, and `ParseGroup` follow the grammar rules. As in the Math sample, each rule method returns a `ParseResult` that pairs the parsed expression with the `MatchResult` of its last token, and the caller continues from that `MatchResult`. Every rule reads tokens through `Next`, which steps over `WHITE_SPACE` tokens, as in the [Math sample](Sample-Math#parser).
