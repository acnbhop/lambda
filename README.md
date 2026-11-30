# Lambda

A Rust rewrite of [Crowbar](https://steamcommunity.com/groups/CrowbarTool), the GoldSource and Source engine modding tool.

## Layout

| Crate | Purpose | Crowbar equivalent |
|---|---|---|
| `lambda-io` | Binary reading/writing primitives | `Core/- General/BufferedBinaryReader.vb` |
| `lambda-package` | VPK, GMA, APK, HFS archives | `Core/GamePackage`, `Core/Unpacker` |
| `lambda-mdl` | MDL, VVD, VTX, PHY, ANI parsing | `Core/GameModel` |
| `lambda-decompile` | QC/SMD/VTA/VRD writers | `SourceQcFile*`, `SourceSmdFile*`, ... |
| `lambda-compile` | studiomdl wrapper | `Core/Compiler` |
| `lambda-games` | Game setups and settings | `Core/SteamAppInfos`, `AppSettings` |
| `lambda-steam` | Workshop publish/download | `CrowbarSteamPipe` |
| `lambda-cli` | `lambda` command-line tool | — |
| `lambda-gui` | Desktop GUI | `Widgets/` |

## License

Lambda is a derivative of Crowbar by ZeqMacaw and is distributed under the same
[CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) license. See `LICENSE.txt`.
