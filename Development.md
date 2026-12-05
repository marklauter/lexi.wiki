For contributors: building Lexi, the analyzer and coverage gates, and the tests.

## Building

`global.json` pins the .NET SDK to 10.0.404 with roll-forward disabled. Every project targets `net10.0` with C# 14. `Lexi.slnx` holds the library ([src/Lexi](https://github.com/marklauter/lexi/tree/main/src/Lexi)), its tests ([tests/Lexi.Tests](https://github.com/marklauter/lexi/tree/main/tests/Lexi.Tests)), and both samples with their tests.

```console
dotnet build Lexi.slnx
dotnet test Lexi.slnx
dotnet format Lexi.slnx --severity info --verify-no-changes
```

The library sets `IsAotCompatible` and `IsTrimmable`.

## Analyzers

[Directory.Build.props](https://github.com/marklauter/lexi/blob/main/Directory.Build.props) applies to every project, samples included:

- `TreatWarningsAsErrors`, `EnforceCodeStyleInBuild`, and `Nullable` enabled.
- `AnalysisMode` `All` and `AnalysisLevel` `latest-all`.
- `NoWarn` CA1028 and CA1008. CA1028 asks for `int` enum storage, but token ids are `uint` and `Pattern.EndOfSource` is the sign bit. CA1008 asks enums for a zero value, which the samples' token enums do not have.
- Test projects also suppress CA1707 and IDE1006 (underscored test names), IDE0079, and CA1515 (xUnit requires public test classes).

## Coverage

Test projects collect coverage with coverlet and fail the build below a floor of line, branch, and method coverage (`ThresholdStat` `total`):

- `Lexi.Tests`: 100, 100, 100, scoped to the `Lexi` assembly ([Directory.Build.props](https://github.com/marklauter/lexi/blob/main/Directory.Build.props)).
- `Math.Parsing.Tests`: 99, 97, 100 ([samples/Directory.Build.props](https://github.com/marklauter/lexi/blob/main/samples/Directory.Build.props)).
- `Predicate.Parsing.Tests`: 98, 92, 100.

Exception types and source-generated files are excluded. The floors only rise.

## Tests

The tests use xUnit v3 with Xunit.DependencyInjection and CsCheck. `ArchitectureTests` (ArchUnitNET) checks that every type is in the `Lexi` namespace tree, concrete classes are sealed, instance fields are readonly, and the library does not depend on ASP.NET Core, `Microsoft.Extensions.Hosting`, or `System.Console`.

[dotnet.tests.yml](https://github.com/marklauter/lexi/blob/main/.github/workflows/dotnet.tests.yml) runs on pull requests to `main` and on pushes to `main` that touch code or build files. A formatting job runs alongside build and test in Debug and Release.

## Fuzz tests

The CsCheck properties run in every `dotnet test`, so every pull request runs them:

- [LexerFuzzTests.cs](https://github.com/marklauter/lexi/blob/main/tests/Lexi.Tests/Fuzz/LexerFuzzTests.cs): the lexer matches a reference lexer built from the documented rules; string patterns lex like hand-anchored regexes; lexing does not allocate. Every change under `src/Lexi` must keep the lex path allocation-free.
- [MathFuzzTests.cs](https://github.com/marklauter/lexi/blob/main/samples/Math/Math.Parsing.Tests/MathFuzzTests.cs): random expressions evaluate correctly, and any input either parses or throws `ParseException`.
- [PredicateFuzzTests.cs](https://github.com/marklauter/lexi/blob/main/samples/Predicate/Predicate.Parsing.Tests/PredicateFuzzTests.cs): any input either parses or throws `ParseException`.

[dotnet.fuzz.yml](https://github.com/marklauter/lexi/blob/main/.github/workflows/dotnet.fuzz.yml) runs the same properties for longer, weekly on Mondays at 06:00 UTC and on demand. `CsCheck_Time` sets the seconds per property: 120 on the schedule, or 60, 120, 300, or 600 when run by hand. A failure prints a seed; replay it with `CsCheck_Seed=<seed>`. To run the long fuzz locally:

```console
CsCheck_Time=60 dotnet test Lexi.slnx -c Release --filter "FullyQualifiedName~Fuzz" -p:CollectCoverage=false
```

Coverage is off for a filtered run because it cannot meet the floors.

## Releases

[dotnet.publish.yml](https://github.com/marklauter/lexi/blob/main/.github/workflows/dotnet.publish.yml) runs when a GitHub release is published. It tests, then packs with the version from the release tag, a leading `v` removed. It pushes to nuget.org through NuGet trusted publishing (OIDC), so no API key is stored.
