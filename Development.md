For contributors: building Lexi, the analyzer gates, and releases.

## Building

`global.json` pins the .NET SDK to 10.0.404 with roll-forward disabled. Every project targets `net10.0` with C# 14. `Lexi.slnx` holds the library ([src/Lexi](https://github.com/msl-armory/lexi/tree/main/src/Lexi)), its tests ([tests/Lexi.Tests](https://github.com/msl-armory/lexi/tree/main/tests/Lexi.Tests)), and both samples with their tests.

```console
dotnet build Lexi.slnx
dotnet test Lexi.slnx
dotnet format Lexi.slnx --severity info --verify-no-changes
```

The library sets `IsAotCompatible` and `IsTrimmable`.

## Analyzers

[Directory.Build.props](https://github.com/msl-armory/lexi/blob/main/Directory.Build.props) applies to every project, samples included:

- `TreatWarningsAsErrors`, `EnforceCodeStyleInBuild`, and `Nullable` enabled.
- `AnalysisMode` `All` and `AnalysisLevel` `latest-all`.
- `NoWarn` CA1028 and CA1008. CA1028 asks for `int` enum storage, but token ids are `uint` and `Pattern.EndOfSource` is the sign bit. CA1008 asks enums for a zero value, which the samples' token enums do not have.
- Test projects also suppress CA1707 and IDE1006 (underscored test names), IDE0079, and CA1515 (xUnit requires public test classes).

## Tests

[Testing](Testing) covers the test layers, the fuzz properties, long fuzz runs, and the coverage floors.

## Releases

[dotnet.publish.yml](https://github.com/msl-armory/lexi/blob/main/.github/workflows/dotnet.publish.yml) runs when a GitHub release is published. It tests, then packs with the version from the release tag, a leading `v` removed. It pushes to nuget.org through NuGet trusted publishing (OIDC), so no API key is stored.
