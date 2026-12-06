For contributors: what the benchmarks measure, how to run them, and the latest results.

## Running the benchmarks

```console
dotnet run -c Release --project bench/Lexi.Benchmarks -- --filter "*" --job short
```

[bench/Lexi.Benchmarks](https://github.com/msl-armory/lexi/tree/main/bench/Lexi.Benchmarks) uses BenchmarkDotNet with the memory diagnoser. `--filter "*SqlVocabulary*"` runs only the Lexi engines and `--filter "*Superpower*"` only Superpower. [dotnet.tests.yml](https://github.com/msl-armory/lexi/blob/main/.github/workflows/dotnet.tests.yml) builds the benchmark project but does not run it.

## The SQL corpus

`SqlCorpus` holds SQLite's 147 keywords, its 27 operators, and patterns for identifiers, numbers, and single-quoted strings. `Source(200)` builds 200 statements from six templates, with a seeded `Random` so the source is the same on every run, and a `--` comment after each statement. Some identifiers, such as `SELECTED` and `FROMMER`, start with a keyword, so the longest match decides between keyword and identifier.

Whitespace and comments are tokens with the trivia id, and every benchmark counts them. A keyword left out of the vocabulary lexes as an identifier of the same length. Every vocabulary size and every engine reads the same 6,360 tokens.

## SqlVocabularyBenchmarks

`SqlVocabularyBenchmarks.Lex` lexes the source and returns the token count. It throws if lexing stops before end of source. The vocabulary grows with three parameters:

- `KeywordCount`: 0, 20, 60, or 147 keywords. The source uses only the first 20.
- `Kind`: keywords as regex strings (`Regex`) or as literals (`Literal`). Operators are always literals.
- `Engine`: `Lexer` from `Build()`, or `DfaLexer` from `BuildDfa()`. `Lexer` takes whitespace as `CommonPatterns.Whitespace()`. `DfaLexer` cannot compile a `Regex` object, so it takes the string `\s+`.

## SuperpowerBenchmarks

`SuperpowerBenchmarks.Tokenize` runs Superpower's `TokenizerBuilder` on the same source and vocabulary, with the same `KeywordCount` and `Kind` parameters. It counts tokens with `ConsumeToken`, the way a Superpower parser reads them.

Superpower takes the first recognizer that matches, not the longest. The vocabulary is ordered to produce the same tokens: comments before `-`, keywords with `requireDelimiters` before identifiers, and longer operators before shorter ones. Its regexes use `RegexOptions.Compiled`, as Lexi's do.

## Results

One `--job short` run on one development machine, December 2026. Each entry gives the mean time and the memory allocated per lex of the whole source.

| Keywords | Kind | Lexer | Lexer alloc | Superpower | Superpower alloc | DfaLexer | DfaLexer alloc |
|---:|---|---:|---:|---:|---:|---:|---:|
| 0 | - | 964 µs | 0 B | 922 µs | 1.23 MB | 100 µs | 0 B |
| 20 | Literal | 1,211 µs | 0 B | 989 µs | 1.10 MB | 100 µs | 0 B |
| 60 | Literal | 1,686 µs | 0 B | 1,268 µs | 1.12 MB | 101 µs | 0 B |
| 147 | Literal | 2,717 µs | 0 B | 1,985 µs | 1.17 MB | 101 µs | 0 B |
| 20 | Regex | 3,527 µs | 0 B | 2,851 µs | 1.30 MB | 100 µs | 0 B |
| 60 | Regex | 8,638 µs | 0 B | 4,522 µs | 1.30 MB | 100 µs | 0 B |
| 147 | Regex | 20,215 µs | 0 B | 9,799 µs | 1.30 MB | 99 µs | 0 B |

Superpower's allocations trigger Gen2 collections because `Tokenize` builds the whole token list before it returns. `Lexer` and `DfaLexer` allocate nothing while lexing.

## Reading the results

`Lexer` tries every pattern at every offset and keeps the longest match, so its cost grows with the vocabulary. A regex costs more per attempt than a literal, which is why the regex rows grow faster.

Superpower stops at the first recognizer that matches. It also grows with the vocabulary, but a token that matches early skips the rest.

`DfaLexer` compiles the vocabulary into one state machine and takes one table step per character, so its time follows the source length and stays flat as the vocabulary grows.
