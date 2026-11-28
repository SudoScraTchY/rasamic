# Release guide

Current release state (2026-11-28): the public repository has **no tags and no
GitHub Releases**. Dispatch [45946455576](https://github.com/SudoScraTchY/rasamic/actions/runs/45946455576)
predates public release publishing and is packaging evidence only. The updated
workflow accepts a manual version or computes the next patch version, then creates
a public GitHub Release after all packages succeed. Driver dispatch
[45946452255](https://github.com/SudoScraTchY/rasamic/actions/runs/45946452255)
builds unsigned x64/ARM64 packages; it is not driver-install approval.

## Release gates

Do not tag a release until all applicable gates are green and the evidence is
attached to the release issue/PR:

- [ ] `dotnet test RasaMic.slnx -c Release` — 184/184 on the release commit.
- [ ] Native builds pass for every shipped server RID and mobile ABI.
- [ ] `perf` workflow passes: zero-allocation gate, p95 <50 ms, benchmarks, enforced
      per-runner baseline with uncertainty-aware regression checks, and published step summary.
- [ ] `native.yml` Android app job builds the Release APK with zero warnings/errors,
      and the candidate APK is smoke-tested on a real device.
- [ ] iOS unsigned compile passes on macOS; device signing is separately verified
      when an Apple account is available.
- [ ] macOS HAL compiles and its factory/property self-test passes; hosted enumeration
      and ring spikes remain advisory until verified on a supported Mac.
- [ ] Windows driver workflow runs for x64 and ARM64; Driver Verifier/install test
      is recorded for the chosen signing path.
- [ ] README, user guide, HANDOFF, third-party notices, and platform status match
      the release.
- [x] `main` branch protection requires one review and 14 stable CI/native/perf/mobile
      checks; path-filtered driver and tag-only release checks remain manual gates.
- [ ] No secrets, certificates, model archives, build output, or `.tools/` files
      are staged.
- [ ] Release artifacts are downloaded and inspected, not only workflow-green.

The macOS device, driver-install, signing, hardware, and publication gates remain
open until their evidence is recorded.

## Version and tag

Versions use stable `vMAJOR.MINOR.PATCH` tags. To publish from GitHub, open
**Actions → release → Run workflow** and either:

- enter a version such as `0.1.0` (a leading `v` is optional), or
- leave the version blank to select the next patch from the latest published
  stable release; the first automatic release is `0.1.0`.

Manual dispatch creates the tag at the selected commit. Existing published
versions are rejected, and an existing tag must point at that same commit.
Pushing a tag is the alternative path:

```sh
git status
git log -1 --oneline
git tag v0.1.0
git push origin v0.1.0
```

For either path, all six package jobs must succeed. The publish job then creates a
draft release, uploads the server ZIPs and architecture-specific Windows assets,
and publishes the release so the files are downloadable without signing in.
Only create a tag or dispatch a release when the user explicitly authorizes it.
Never force-push `main` or move a published tag without a documented recovery plan.

## CI artifact matrix

`.github/workflows/release.yml` packages six server RIDs:

| RID | Native artifact | Managed payload |
|---|---|---|
| win-x64 | `rasamic_native.dll` | Self-contained `rasamicd` zip + Velopack GUI installer |
| win-arm64 | `rasamic_native.dll` | Self-contained `rasamicd` zip + Velopack GUI installer |
| linux-x64 | `librasamic_native.so` | Self-contained `rasamicd` zip |
| linux-arm64 | `librasamic_native.so` | Self-contained `rasamicd` zip |
| osx-x64 | `librasamic_native.dylib` | Self-contained `rasamicd` zip |
| osx-arm64 | `librasamic_native.dylib` | Self-contained `rasamicd` zip |

The workflow uses `macos-26` for arm64 and `macos-15-intel` for x64. The retired
`macos-14` jobs were cancelled before executing any steps.

Dispatch [45946455576](https://github.com/SudoScraTchY/rasamic/actions/runs/45946455576)
passed on `abf3dea`. All six archives were downloaded and checked for the CLI, native
library, license, README, and third-party notices. Windows x64/ARM64 CLI and native
DLL PE headers were also verified as `8664`/`AA64`.

| Archive | SHA-256 |
|---|---|
| `rasamic-0.1.0-linux-x64.zip` | `9c43cd03978027ee33b60abb7d7fd28c9fbf6ff542525fdb48211d732e5aa5cc` |
| `rasamic-0.1.0-linux-arm64.zip` | `288a79cb728c1820990395f2e71dbeb3a477dbf45eb18d5c8dc426cec3d58068` |
| `rasamic-0.1.0-osx-x64.zip` | `386f0e1a00db7da060b4f09a157c58b0bcfc27cf55260fdc9c3b3bdf949af7a9` |
| `rasamic-0.1.0-osx-arm64.zip` | `2fd199aa3444b65823f03e5972dadcf0c6553c7a6cbe096ac2dff358ff505df8` |
| `rasamic-0.1.0-win-x64.zip` | `9d5f775bdf9009ea3ddabf173d21341bf1db44a7186acf327a84107d121f305e` |
| `rasamic-0.1.0-win-arm64.zip` | `76dbd4ff6c5e8d6be157c66bac0b8b1f4f13da9e07a4df1166fbf4b678bd65e4` |

## Local packaging

Build the matching native library first, then:

```sh
tools/scripts/package-release.sh win-x64 native/rasamic-native/build-win-x64/rasamic_native.dll 0.1.0
```

The zip contains the self-contained CLI, native library, MIT license,
third-party notices, and README.

Windows GUI installer:

```sh
dotnet tool install -g vpk
tools/scripts/package-velopack.sh win-x64 native/rasamic-native/build-win-x64/rasamic_native.dll 0.1.0
```

Output is under `dist/velopack-out-win-x64/` (or `win-arm64`). The Velopack
channel and runtime match the RID, so both architectures can coexist in one
release without filename collisions. Each directory contains a uniquely named
Setup executable, portable ZIP, full/delta packages, and a matching `RELEASES`
feed. `RASA_UPDATE_FEED` points installed builds at the architecture-specific
feed; updates download in the background and apply on the next clean exit.

## Platform signing

### Android

The project currently has no committed release-signing configuration. Create and
protect a release keystore outside the repository, configure CI secrets, and
record the signing certificate fingerprint. Never commit the keystore or passwords.

### iOS

An Apple Developer account, provisioning profiles, and a macOS runner are required.
The existing workflow proves only an unsigned build.

### Windows driver

CI builds unsigned x64/ARM64 packages and skips package verification because the
hosted WDK lacks a usable x86 `InfVerif.dll`. Test signing, installation on a
test-signing VM, and Driver Verifier are separate gates. Production users need a
valid production signature, normally WHQL/WHCP through the Hardware Dev Center. A
self-signed certificate trusted on one development PC is not a production signing
path and does not bypass Secure Boot.

## Post-release verification

1. Download every attached artifact and compute SHA-256 checksums.
2. Inspect archive paths and confirm the native library and licenses are present.
3. Install the Windows GUI package on a clean VM; verify update feed and uninstall.
4. Run the CLI from each server zip on its target OS/architecture.
5. Smoke-test pairing, stereo, reconnect, mute, and the advertised backend.
6. Verify the driver package separately on a test-signing VM and with Driver Verifier.
7. Publish release notes that distinguish verified platforms from compile-only or
   pending platforms.

## Rollback

- Keep the previous release and Velopack feed available.
- Do not delete old tags or artifacts as part of a normal release.
- If a release is bad, stop promoting the feed, publish a fixed patch release, and
  document the rollback/upgrade path. Driver rollback may require removing the
  device/driver package and reinstalling the previous signed package.
