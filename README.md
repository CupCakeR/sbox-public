> [!NOTE]
> **CupCakeR fork.** This branch is Facepunch's `master` plus the changes below, kept on top of upstream.
>
> **Lightmap bake**
> - **Finite ray check:** a ray whose origin or direction isn't finite is left untraced, so a luxel with a zero-length normal can't walk the whole BVH, time out the GPU (TDR) and crash big bakes. `bvh.slangh`. Proposed upstream in [Facepunch/sbox-public#12601](https://github.com/Facepunch/sbox-public/pull/12601).
> - **Channels by visibility:** lights only compete for a lightmap channel if they light the same luxels (counted with shadow rays), not when their range spheres overlap. `lightmap_bake_cs.shader`, `BakedLightmap.Baking.cs`
> - **Visible light wins:** in each luxel a channel holds the brightest light that's actually visible there, not the one with the strongest falloff behind a wall.
> - **Bake Direct Light:** lights without mixed shadows bake their direct light into the irradiance and take no channel, so the 4-lights-per-luxel limit only applies to mixed-shadow lights. Toggle in the Lighting dock.
> - **Emissive and colour again:** the baker reads self illumination (`g_tSelfIllumMask`, tint, brightness, scale, albedo factor) and the colour texture (`g_tColor`) through Borealis materials, as Borealis dropped the material system calls it used, leaving every bake without glow and many materials grey. `BakedLightmap.Baking.cs`
> - **Stable light order:** baked lights are sorted by id, so bakes of different light states use the same numbering.
>
> **Editor**
> - **Hotload:** an assembly a loaded package first gets in a hotload is enrolled, so a project's editor code compiled after the project loaded reaches the editor.
>
> Building the engine restores Facepunch's compiled `lightmap_bake_cs.shader_c`. Recompile the shader after every build, or bakes come out without the changes above.

<div align="center">
  <img src="https://sbox.game/img/sbox-logo-square.svg" width="80px" alt="s&box logo">

  [Website] | [Getting Started] | [Forums] | [Documentation] | [Contributing]
</div>

[Website]: https://sbox.game/
[Getting Started]: https://sbox.game/learn/getting-started
[Forums]: https://sbox.game/f/
[Documentation]: https://sbox.game/dev/doc/
[Contributing]: CONTRIBUTING.md

# s&box

[s&box](https://sbox.game) is a modern game engine, built on Valve's Source 2 and the latest .NET technology, it provides a modern intuitive editor for creating games.

![s&box editor](https://cdn.sbox.game/about/editor.webp)

If your goal is to create games using s&box, please start with [getting started guide](https://sbox.game/learn/getting-started).
This repository is for building the engine from source for those who want to contribute to the development of the engine.

## Getting the engine

### Steam

You can download and install the s&box editor directly from [Steam](https://store.steampowered.com/app/590830/sbox/).

### Compiling from source

This repository contains the C# engine, editor, tooling and game content. The native Source 2 core is
distributed as prebuilt binaries that setup downloads for your platform, so no C++ toolchain is needed.

| Platform | Setup | Notes |
|----------|-------|-------|
| Windows 10 / 11 (x64) | `Setup.bat` | |
| Linux (x64) | `./Setup.sh` | Binaries target the Steam Linux Runtime, most distros should work. |
| macOS (Apple Silicon) | `./Setup.sh` | Intel Macs are not supported. |

#### Prerequisites

* [Git](https://git-scm.com/downloads)
* [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download)
* An IDE for the C# code is recommended: [Visual Studio 2026](https://visualstudio.microsoft.com/) or
  [Rider](https://www.jetbrains.com/rider/) on Windows, Rider or [VS Code](https://code.visualstudio.com/) on Linux and macOS.

#### Setup

```bash
# Clone the repo
git clone https://github.com/Facepunch/sbox-public.git
cd sbox-public

# Windows
Setup.bat

# Linux / macOS
./Setup.sh
```

Once setup completes, the game (sbox) and editor (sbox-dev.exe) run from the `game` folder.

#### Staying up to date

Pulling on Git will run a hook that fetches any new native binaries or content that changed and regenerates the interop bindings. Build the C# code from your IDE as usual, or rerun `Setup.bat` for a full incremental rebuild including shaders and content.

## Contributing

If you would like to contribute to the engine, please see the [contributing guide](CONTRIBUTING.md).

If you want to report bugs or request new features, see [sbox-issues](https://github.com/Facepunch/sbox-public/issues/).

## Documentation

Full documentation, tutorials, and API references are available at [sbox.game/dev/](https://sbox.game/dev/).

## License

The s&box engine source code is licensed under the [MIT License](LICENSE.md).

Certain native binaries in `game/bin` are not covered by the MIT license. These binaries are distributed under the s&box EULA. You must agree to the terms of the EULA to use them.

This project includes third-party components that are separately licensed.
Those components are not covered by the MIT license above and remain subject
to their original licenses as indicated in `game/thirdpartylegalnotices`.
