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
| [Forge](https://github.com/0xtlt/forge) | Compiler backend and shared build cache for Rust, C, C++, Zig, Go, Swift, Blood, and Objective-C/C++ |
| [Genshin FPS Unlock](https://github.com/34736384/genshin-fps-unlock) | Genshin Impact FPS unlocker that removes the 60 FPS cap |

## Updating

Update the bucket and installed applications:

```powershell
scoop update
scoop update *
```

## License

Individual applications retain their respective licenses. This repository only distributes their Scoop manifests.
