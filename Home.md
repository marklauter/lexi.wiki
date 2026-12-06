Lexi is a zero-allocation lexer for .NET 10, published to NuGet as [`MSL.Lexi`](https://www.nuget.org/packages/MSL.Lexi/) at v5.0.0. You register regex and literal patterns, each mapped to a `uint` token id, and the lexer returns one token per call, left to right. `Lexer` tries every pattern at each offset; `DfaLexer` compiles the vocabulary into one state machine, so its time per token does not grow with the vocabulary. It is built to feed hand-written recursive-descent parsers, and the repository includes a math expression parser and a predicate query parser as samples. The package is AOT-compatible and trimmable.

New to Lexi: [Getting started](Getting-Started) installs the package and lexes a string.

Building a parser: the Using Lexi section is the API reference, starting at [Vocabulary](Vocabulary). Moving from an earlier major version: [Upgrading](Upgrading).

Learning from a complete parser: the Samples section walks through both sample parsers, starting at [Math](Sample-Math).

Contributing: the Internals section covers both lexers and the state machine construction in [Architecture](Architecture), the build, analyzers, and tests in [Development](Development), and performance in [Benchmarks](Benchmarks).
