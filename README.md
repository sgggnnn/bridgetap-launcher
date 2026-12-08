# BridgeTap Launcher

Unofficial edition of [Polyfrost OneLauncher](https://github.com/Polyfrost/OneLauncher) (OneClient) with [BridgeTap](https://github.com/sgggnnn/bridgetap) bundled for Minecraft **1.8.9 Ornithe** profiles.

**Download:** [latest release](https://github.com/sgggnnn/bridgetap-launcher/releases/latest) → `BridgeTapLauncher.exe` (Windows x64).

## What it does

- Installs BridgeTap on every compatible 1.8.9 Ornithe profile, with a per-profile opt-out on the **BridgeTap** page.
- **Automatic updates are on by default**: each time Minecraft starts, the launcher reads the latest release of `sgggnnn/bridgetap`, downloads its `-OneClient.jar`, verifies its SHA-256 and installs it. Offline or failed checks keep the current version; development builds are never downgraded.
- Choosing a local JAR or restoring the bundled build pins that version and turns automatic updates off until you turn them back on.
- Previous BridgeTap JARs are moved to `.oneclient/bridgetap-backups`; replays, islands and settings are preserved.

## Source layout

| Path | Role |
| --- | --- |
| `upstream.txt` | Pinned upstream OneLauncher commit |
| `launcher.patch` | Small changes to upstream files |
| `launcher/` | New BridgeTap modules, branding and icons copied over the upstream tree |
| `prepare-launcher.py` | Clones upstream, applies the patch and overlay, embeds a BridgeTap OneClient JAR as offline fallback |

## Build

GitHub Actions builds the Windows executable on every push (artifact) and publishes a release for `v*` tags, embedding the latest BridgeTap OneClient release as the offline fallback.

Local build (Rust stable, Visual C++ Build Tools and Windows SDK):

```powershell
gh release download --repo sgggnnn/bridgetap --pattern '*-OneClient.jar' --dir payload
python prepare-launcher.py --jar (Get-Item payload/*-OneClient.jar).FullName --destination build/BridgeTapClient
cd build/BridgeTapClient
cargo build --locked --release -p oneclient_app
```

## License

GPL-3.0, like upstream OneLauncher (see `LICENSE`). BridgeTap itself is licensed separately in its own repository.
