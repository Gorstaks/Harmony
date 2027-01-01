# Harmony

Harmony plays background tones alongside other audio on a Windows PC. Choose a preset, adjust the volume and start playback. The app can minimize to the tray.

**The preset names describe the interface.** Names such as “Body Healing” and “Anti-Anxiety” do not establish any medical effect. This repository provides no clinical evidence of healing, pain relief, better sleep or improved concentration.

## Install

Download the latest version from [GitHub Releases](https://github.com/Gorstaks/Harmony/releases/latest).

Choose one installation method in PowerShell. Add the Gorstaks bucket once per Windows account, then run the install command.

**WinGet**

```powershell
winget install --id Gorstaks.Harmony --exact --source winget
```

**Scoop**

```powershell
scoop bucket add gorstaks https://github.com/Gorstaks/scoop-bucket
scoop install gorstaks/harmony
```

**Chocolatey** (administrator PowerShell)

```powershell
choco install gorstaks-harmony
```

Use the same manager for updates.

- `winget upgrade --id Gorstaks.Harmony --exact --source winget`
- `scoop update gorstaks/harmony`
- `choco upgrade gorstaks-harmony`

## Listening and building

1. Run `Harmony.exe`, select a preset and start with the volume low.
2. Select **Play**. Some presets send different frequencies to the left and right channels. Headphones keep those channels separate.
3. Stop playback when you are done. Minimizing the window can leave the tones playing.

The [tone generator](ToneGenerator.cs) lists the frequencies and layers for each preset. On Windows x64, [build.bat](build.bat) builds the .NET Framework 4.8 executable under `bin\Release\net48`.

## Release and build dependencies

- **Dependencies:** Windows, the .NET SDK with .NET Framework 4.8 targeting support, and .NET Framework 4.8 runtime on machines running the framework-dependent executable. The project has no third-party NuGet packages.
- **Version:** update `<Version>` in `Harmony.csproj`.
- **Build:** run `dotnet build Harmony.csproj -c Release`; the executable is `bin\Release\net48\Harmony.exe`.
- **Publish manually:** authenticate `gh` with `gh auth login`, then run `gh release create v<VERSION> bin\Release\net48\Harmony.exe --title "Harmony <VERSION>" --generate-notes`; alternatively create the tag/release in GitHub and upload the executable. Check workflow triggers before publishing manually.

## Code signing policy

Original project code is available under the [MIT license](LICENSE). Third-party components and artwork retain their own terms. See the [Code signing policy](SIGNING.md) for the proposed signing process, privacy information and removal instructions. No application has been submitted by this workflow. Existing downloads have not been signed through this workflow.

## Legal disclaimer

Preset names describe intended listening experiences. No healing, sleep or concentration benefit is guaranteed. This audio tool is not a medical treatment or a substitute for professional care.

This project is provided as is. To the extent permitted by law, the authors and contributors disclaim warranties and liability for harm arising from its use. This notice does not change any applicable license or limit rights that the law protects.
