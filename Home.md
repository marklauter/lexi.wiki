Lexi is a regex-based lexer for .NET 10, published to NuGet as [`MSL.Lexi`](https://www.nuget.org/packages/MSL.Lexi/) at v4.0.0. You register regex patterns, each mapped to a `uint` token id, and the lexer returns one token per call, left to right, without allocating. It is built to feed hand-written recursive-descent parsers, and the repository includes a math expression parser and a predicate query parser as samples. The package is AOT-compatible and trimmable.

New to Lexi: [Getting started](Getting-Started) installs the package and lexes a string.

Building a parser: the Using Lexi section is the API reference, starting at [Vocabulary](Vocabulary). Moving from an earlier major version: [Upgrading](Upgrading).

Learning from a complete parser: the Samples section walks through both sample parsers, starting at [Math](Sample-Math).

Contributing: the Internals section covers the lex path in [Architecture](Architecture) and the build, analyzers, and tests in [Development](Development).
