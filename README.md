# Own Scoop Bucket

A personal [Scoop](https://scoop.sh) bucket for additional Windows applications.

## Installation

Add this bucket:

```powershell
scoop bucket add lainfall https://github.com/Lainfall/own-scoop-bucket
```

Install an application:

```powershell
scoop install lainfall/jacket
```

## Available applications

| Application | Description |
|---|---|
| [Jacket](https://github.com/matteopolak/jacket) | Jai toolchain manager, compiler, formatter, linter and language server |
| [Blood](https://github.com/anomalyco/blood) | Systems programming language that compiles to native code and WebAssembly |

## Updating

Update the bucket and installed applications:

```powershell
scoop update
scoop update *
```

## License

Individual applications retain their respective licenses. This repository only distributes their Scoop manifests.
