For contributors: how Lexi is tested, what the property-based fuzz tests check, and how to run and replay them.

## Running the tests

```console
dotnet test Lexi.slnx
```

One `dotnet test` runs the library's tests ([tests/Lexi.Tests](https://github.com/msl-armory/lexi/tree/main/tests/Lexi.Tests)), both samples' tests, and every fuzz property at its short budget. The tests use xUnit v3 with Xunit.DependencyInjection, CsCheck for the properties, and ArchUnitNET for the architecture rules.

[dotnet.tests.yml](https://github.com/msl-armory/lexi/blob/main/.github/workflows/dotnet.tests.yml) runs on pull requests to `main` and on pushes to `main` that touch code or build files. It builds and tests in Debug and Release, and a formatting job runs `dotnet format --verify-no-changes` alongside.

## Layers

Example tests pin specific behavior: `LexerTests`, `PatternTests`, `SourceTests`, `SymbolTests`, `VocabularyBuilderTests`, `CommonPatternsTests`, `StringLiteralTests`, and `UnanchoredRegexTests`. `SQLiteTest` lexes SQL statement keywords case-insensitively.

`LexerTests` runs every test against both lexers: each test takes a `LexerKind` from theory data and builds its lexer with `kind.Create(patterns)`. `DfaLexerTests` covers what only `DfaLexer` has: the supported regex syntax, each rejected construct, `\d`, `\w`, and `\s` against .NET on all 65,536 code units, and `BuildDfa` lexing a SQL snippet the same as `Build`. `DfaTests` checks state counts after minimization, including a merged start state and a 20,000-state chain.

`ArchitectureTests` checks that every type is in the `Lexi` namespace tree, concrete classes are sealed, instance fields are readonly, and the library does not depend on ASP.NET Core, `Microsoft.Extensions.Hosting`, or `System.Console`.

The fuzz tests generate random vocabularies and inputs and check properties that must hold for all of them. They target pattern collisions, tie-breaking, and input that no pattern matches.

## Lexer properties

[LexerFuzzTests.cs](https://github.com/msl-armory/lexi/blob/main/tests/Lexi.Tests/Fuzz/LexerFuzzTests.cs) holds three properties. Each case draws one to seven patterns from a fixed pool, then an input of up to 24 characters.

The pool is small on purpose, so patterns collide often. It holds overlapping string patterns such as `a`, `ab`, `a+`, `a|ab`, `ab|a`, `=|==`, and `.`, and whitespace patterns such as ` +` and `\n`. It also holds `CommonPatterns` regexes, among them `Whitespace` and `NewLine`, unanchored generated regexes, and literals, one of them case-insensitive.

Each entry carries sample characters it matches. The input is drawn from the chosen entries' characters plus `#` and `?`. Only `.` matches those two, so inputs also reach the error path.

`Lexer_MatchesReferenceLexer` is a differential test. A naive reference lexer in the test applies the rules from [Architecture](Architecture#lexer) directly with `Regex.Match`: keep the longest match, break ties by the lower pattern index, and count a match only if it starts at the offset. The lexer's tokens must equal the reference's in offset, length, and token id, including the final end-of-source or `NoMatch` symbol. On a `NoMatch` or end of source, the returned `Source` must stay at the symbol's offset.

`Lexer_StringPatternsLexLikeAnchoredRegexes` builds the vocabulary twice: once as Lexi builds it from strings and literals, and once from hand-written `\G` regexes. Both lexers must produce the same tokens, which checks how `Pattern` anchors string patterns.

`Lexer_LexesWithoutAllocating` lexes an input once to warm up the regex runners, lexes it again, and asserts that `GC.GetAllocatedBytesForCurrentThread` did not move. Every change under `src/Lexi` must keep it passing. [Architecture](Architecture#zero-allocation) explains why the property runs single-threaded, in a collection with parallelization disabled.

## DfaLexer properties

[DfaLexerFuzzTests.cs](https://github.com/msl-armory/lexi/blob/main/tests/Lexi.Tests/Fuzz/DfaLexerFuzzTests.cs) holds two properties over a pool of string patterns and literals, including `x|xy|xyz`, `(a|b)*c`, `a{2,3}`, `[a-c-[b]]+`, `(?i:a)b`, and case-insensitive entries. Inputs are drawn from a fixed alphabet that includes `#` and `?`.

`DfaLexer_MatchesLongestMatchReference` is a differential test. For each pattern the reference finds the longest prefix that a fully anchored .NET regex, `\A(?:…)\z`, matches whole, so it checks the longest match within a pattern as well as across patterns, with ties to the lower pattern index.

`DfaLexer_LexesWithoutAllocating` lexes once to warm up, then lexes again inside `GC.TryStartNoGCRegion` and asserts that nothing was allocated; [Architecture](Architecture#zero-allocation) explains the no-GC region.

## Sample properties

[MathFuzzTests.cs](https://github.com/msl-armory/lexi/blob/main/samples/Math/Math.Parsing.Tests/MathFuzzTests.cs) generates expressions alongside their expected values:

- `Parse_ParenthesizedTree_EvaluatesLikeTheTree`: fully parenthesized trees up to depth 4, with unary minus and random spacing. The value follows from the tree, whatever the precedence rules.
- `Parse_FlatChain_HonorsPrecedenceAndLeftAssociativity`: unparenthesized chains of up to nine literals. The expected value applies `*`, `/`, and `%` before `+` and `-`, each left to right.
- `Parse_AnyInput_ReturnsOrThrowsParseException`: concatenated token fragments, valid or not, including an overflowing integer and `2e3`. Parsing either succeeds or throws `ParseException`; any other exception fails.

[PredicateFuzzTests.cs](https://github.com/msl-armory/lexi/blob/main/samples/Predicate/Predicate.Parsing.Tests/PredicateFuzzTests.cs) has the same any-input property, over statements built from keywords, operators, literals, and unterminated quotes.

## Long runs and replay

Every property runs on each pull request with a fixed iteration count: 5,000 for most, 2,000 for the allocation property and the Math tree and chain properties. [dotnet.fuzz.yml](https://github.com/msl-armory/lexi/blob/main/.github/workflows/dotnet.fuzz.yml) runs them for longer, weekly on Mondays at 06:00 UTC and on demand. `CsCheck_Time` sets the seconds per property: 120 on the schedule, or 60, 120, 300, or 600 when run by hand.

To run the long fuzz locally:

```console
CsCheck_Time=60 dotnet test Lexi.slnx -c Release --filter "FullyQualifiedName~Fuzz" -p:CollectCoverage=false
```

Coverage is off because a filtered run cannot meet the floors.

A failure prints a seed and the shrunk case, formatted by the property's `print` function. Replay it with `CsCheck_Seed=<seed>` on the same filtered command. For a lexer property the printed case names the patterns and the input. That is enough to write a regression example test.

## Coverage

Test projects collect coverage with coverlet and fail the build below a floor of line, branch, and method coverage (`ThresholdStat` `total`):

- `Lexi.Tests`: 100, 100, 100, scoped to the `Lexi` assembly ([Directory.Build.props](https://github.com/msl-armory/lexi/blob/main/Directory.Build.props)).
- `Math.Parsing.Tests`: 99, 97, 100 ([samples/Directory.Build.props](https://github.com/msl-armory/lexi/blob/main/samples/Directory.Build.props)).
- `Predicate.Parsing.Tests`: 98, 92, 100.

Exception types and source-generated files are excluded. The floors only rise. The Debug test run uploads the Cobertura report as the `coverage-cobertura` artifact.
