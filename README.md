# Tauri Multi-Platform Build Workflow

A self-contained GitHub Actions workflow ([`.github/workflows/tauri-build.yml`](.github/workflows/tauri-build.yml)) for building **Tauri v2** applications across **Desktop (Linux, macOS, Windows)**, **Android (APK & AAB)**, and **iOS (IPA)**—complete with automatic project/tooling detection, resilient fallbacks, GitHub Releases, and a **GitHub Pages** binary download portal.

---

## Features

- **All Platforms in One Workflow**: Linux (`x64`, `arm64`), macOS (`arm64`, `x64`, `universal`), Windows (`x64`, `arm64`), Android (`.apk`, `.aab`), and iOS (`.ipa` or simulator/archive bundles).
- **Reusable or Standalone**: Run directly in this repo or call from any other repository via `workflow_call`.
- **GitHub Pages Download Portal**: Automatically publishes binaries alongside `SHA256SUMS.txt`, `manifest.json`, and a responsive `index.html` download page with automatic visitor OS detection.
- **Zero-Config Fallbacks**: Auto-detects project path, package manager, Node/Rust versions, auto-initializes Android/iOS projects, falls back to ad-hoc macOS signing and unsigned Android/iOS builds when signing secrets are omitted, and falls back to the `gh-pages` branch if Actions-based Pages is not enabled.

---

## Quick Start

### Option 1: Use as a Reusable Workflow (Recommended)

Add `.github/workflows/build.yml` to your Tauri repository:

```yaml
name: Build & Release

on:
  push:
    tags:
      - 'v*'
  pull_request:
  workflow_dispatch:

permissions:
  contents: write
  pages: write
  id-token: write

jobs:
  build:
    uses: 12ants/auto/.github/workflows/tauri-build.yml@main
    with:
      platforms: 'linux,macos,windows,android,ios'
      publish_release: ${{ startsWith(github.ref, 'refs/tags/v') }}
      publish_pages: ${{ startsWith(github.ref, 'refs/tags/v') }}
    secrets: inherit
```

> **Note:** Make sure workflow permissions allow writes in **Settings → Actions → General → Workflow permissions → Read and write permissions** (or keep the `permissions:` block above in your caller workflow).

### Option 2: Trigger Directly in This Repository

| Trigger | Behavior |
| --- | --- |
| **Push a `v*` tag** (e.g. `git tag v1.0.0 && git push --tags`) | Builds all default platforms, creates/updates a draft GitHub Release with generated release notes, and deploys to GitHub Pages automatically if Pages is enabled. |
| **Pull Request** | Builds all default platforms and uploads downloadable GitHub Actions workflow artifacts (cancels stale runs on new commits). |
| **Manual (`Actions → Build Tauri App → Run workflow`)** | Lets you pick platforms, package manager, custom build flags, Release publishing, and GitHub Pages publishing from the GitHub UI. |

---

## Supported Platforms

Pass any comma-separated combination to the `platforms` input (default: `linux,macos,windows,android,ios`):

| Platform value | Runner | Output Artifacts |
| --- | --- | --- |
| `linux` | `ubuntu-22.04` | `.AppImage`, `.deb`, `.rpm` (`x64`) |
| `linux-arm64` | `ubuntu-22.04-arm` | `.AppImage`, `.deb`, `.rpm` (`arm64`) |
| `macos` | `macos-latest` (2 jobs) | `.dmg`, `.app.tar.gz` for Apple Silicon (`aarch64`) and Intel (`x86_64`) |
| `macos-arm64` | `macos-latest` | `.dmg`, `.app.tar.gz` (Apple Silicon) |
| `macos-x64` | `macos-latest` | `.dmg`, `.app.tar.gz` (Intel) |
| `macos-universal` | `macos-latest` | Universal `.dmg`, `.app.tar.gz` (`arm64` + `x64`) |
| `windows` | `windows-latest` | `.msi`, `-setup.exe` (`x64`) |
| `windows-arm64` | `windows-11-arm` | `.msi`, `-setup.exe` (`arm64`) |
| `android` | `ubuntu-latest` | `.apk`, `.aab` (`arm64`, `armv7`, `x86_64`, `x86`, `universal`) |
| `ios` | `macos-latest` | `.ipa` (signed or `--no-sign` unsigned), or zipped `.app`/`.xcarchive` |

---

## Inputs Reference

### Available in both `workflow_dispatch` and `workflow_call`

| Input | Default | Description |
| --- | --- | --- |
| `project_path` | `''` (auto) | Path to the Tauri project root. If empty, searches the repo for `tauri.conf.json` / `Tauri.toml` and falls back to `.`. |
| `package_manager` | `'auto'` | Frontend package manager: `auto`, `npm`, `pnpm`, `yarn`, `bun`, or `none` (for pure-Rust frontends). |
| `platforms` | `'linux,macos,windows,android,ios'` | Comma-separated list of target platforms from the table above. |
| `desktop_args` | `''` | Extra arguments passed to `tauri build` (e.g. `--debug --verbose`). |
| `android_args` | `''` | Extra arguments passed to `tauri android build` (e.g. `--apk --target aarch64 --split-per-abi`). Omit to build both APK and AAB for all ABIs. |
| `ios_args` | `''` | Extra arguments passed to `tauri ios build` (e.g. `--export-method app-store-connect`, `--no-sign`, `--target aarch64-sim`). |
| `tauri_script` | `''` | Custom Tauri CLI command (e.g. `cargo tauri`). Auto-detected if empty. |
| `publish_release` | `false` | Create/update a GitHub Release and attach built assets (automatically `true` on `v*` tag pushes). |
| `release_draft` | `true` | Create the GitHub Release as a draft. |
| `publish_pages` | `false` | Publish built binaries and the download portal to GitHub Pages (automatically `true` on `v*` tag pushes when Pages is enabled). |

### Additional `workflow_call`-only Inputs

| Input | Default | Description |
| --- | --- | --- |
| `ndk_version` | `'r29'` | Android NDK version (falls back to runner-preinstalled NDK if unavailable). |
| `xcode_version` | `''` | Specific Xcode version for iOS builds (uses runner default if empty). |
| `pages_branch` | `'gh-pages'` | Fallback branch name used when Actions-based GitHub Pages is not enabled. |
| `auto_sign` | `true` | Automatically self-sign / ad-hoc sign builds whenever platform signing secrets are omitted (set `false` to opt out). |

---

## Secrets & Code Signing

All signing secrets are **optional**. By default (`auto_sign: true`), the workflow **automatically signs every platform** using ephemeral self-signed / ad-hoc certificates when production signing secrets are not set:

- **Android**: Generates a 2048-bit RSA PKCS12 release keystore via `keytool`, writes `keystore.properties`, and auto-wires `build.gradle.kts` so `.apk`/`.aab` artifacts are signed and directly installable.
- **Windows**: Generates a self-signed SHA-256 `CodeSigningCert` in `Cert:\CurrentUser\My` and merges its thumbprint into `src-tauri/tauri.windows.conf.json` so `.exe`/`.msi` installers are signed via `signtool.exe`.
- **macOS**: Ad-hoc signs with `APPLE_SIGNING_IDENTITY="-"` so Apple Silicon builds are not rejected as damaged.
- **iOS**: Builds with `--no-sign` and ad-hoc signs `Payload/*.app` inside the `.ipa` using `codesign --force --deep --sign -`.
- **Tauri Updater**: If `bundle.createUpdaterArtifacts` is enabled in `tauri.conf.json` without `TAURI_SIGNING_PRIVATE_KEY`, generates an ephemeral updater keypair automatically.

Configure the secrets below when you are ready for persistent store/distribution signatures:

### Android Signing

| Secret | Required for production signing | Description |
| --- | --- | --- |
| `ANDROID_KEYSTORE_BASE64` | Yes | Base64-encoded `.jks` / `.keystore` file (`base64 -w 0 upload-keystore.jks`). |
| `ANDROID_KEYSTORE_PASSWORD` | Yes | Keystore password. |
| `ANDROID_KEY_ALIAS` | Yes | Alias of the key inside the keystore. |
| `ANDROID_KEY_PASSWORD` | No | Key password (defaults to `ANDROID_KEYSTORE_PASSWORD`). |

> If `src-tauri/gen/android/app/build.gradle.kts` does not already configure `keystore.properties` (for example, when auto-generated by `tauri android init`), the workflow automatically injects the Tauri release `signingConfigs` block before building.

### iOS Signing

Choose **either** App Store Connect API Key signing **or** manual certificate + provisioning profile signing. If neither is set, the workflow builds with `--no-sign` and ad-hoc signs `Payload/*.app` inside the `.ipa`.

**Option A — App Store Connect API Key:**

| Secret | Description |
| --- | --- |
| `APPLE_API_KEY_ID` | App Store Connect API Key ID. |
| `APPLE_API_ISSUER` | App Store Connect Issuer UUID. |
| `APPLE_API_KEY_P8` | Contents of the `AuthKey_*.p8` file (raw PEM or base64-encoded). |
| `APPLE_DEVELOPMENT_TEAM` | Apple Developer Team ID (falls back to `APPLE_TEAM_ID`). |

**Option B — Manual `.p12` Certificate & Provisioning Profile:**

| Secret | Description |
| --- | --- |
| `IOS_CERTIFICATE` | Base64-encoded iOS distribution/development `.p12` certificate. |
| `IOS_CERTIFICATE_PASSWORD` | Password for `IOS_CERTIFICATE`. |
| `IOS_MOBILE_PROVISION` | Base64-encoded `.mobileprovision` file. |
| `APPLE_DEVELOPMENT_TEAM` | Apple Developer Team ID (optional if embedded in project). |

### macOS Signing & Notarization

| Secret | Description |
| --- | --- |
| `APPLE_CERTIFICATE` | Base64-encoded Developer ID Application `.p12` certificate. |
| `APPLE_CERTIFICATE_PASSWORD` | Password for `APPLE_CERTIFICATE`. |
| `APPLE_SIGNING_IDENTITY` | Signing identity (automatically falls back to `"-"` ad-hoc signing when no certificate is provided). |
| `APPLE_ID` | Apple ID for notarization. |
| `APPLE_PASSWORD` | App-specific password for notarization. |
| `APPLE_TEAM_ID` | Apple Developer Team ID. |

### Windows Signing

| Secret | Description |
| --- | --- |
| `WINDOWS_CERTIFICATE` | Base64-encoded `.pfx` code signing certificate (automatically falls back to an ephemeral self-signed SHA-256 certificate when omitted). |
| `WINDOWS_CERTIFICATE_PASSWORD` | Password for `WINDOWS_CERTIFICATE`. |

### Tauri Updater Signing

| Secret | Description |
| --- | --- |
| `TAURI_SIGNING_PRIVATE_KEY` | Private key generated via `tauri signer generate`. |
| `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` | Password for the updater private key (if encrypted). |

---

## Publishing Binaries to GitHub Pages

1. In your repository, go to **Settings → Pages** and set **Source** to **GitHub Actions**.
2. Run the workflow with `publish_pages: true` (or push a `v*` tag once Pages is enabled).
3. The `publish-pages` job collects all built binaries across platforms and deploys:
   - `index.html` — responsive light/dark download portal with automatic visitor OS detection ("Recommended for your device"), grouped platform cards, file sizes, and click-to-copy SHA-256 checksums.
   - `downloads/<binary>` — direct download links for every built `.dmg`, `.app.tar.gz`, `.msi`, `.exe`, `.deb`, `.rpm`, `.AppImage`, `.apk`, `.aab`, `.ipa`, and `.sig` file.
   - `downloads/SHA256SUMS.txt` — SHA-256 checksums for verification.
   - `downloads/manifest.json` — machine-readable JSON metadata (app name, version, commit SHA, build date, file sizes, checksums, and URLs).

**Fallback behavior:** If Actions-based GitHub Pages is not enabled on the repository, the job automatically falls back to pushing the generated site to the `gh-pages` branch (skipping individual files over 95 MB due to GitHub's 100 MB git blob limit) and also saves `_site/` as a `github-pages-site` workflow artifact.

---

## Built-in Automations & Fallbacks

- **Automatic `tauri.conf.json` & scaffold generation**: If no `tauri.conf.json` (or `Tauri.toml`) exists in the repository, `prepare` automatically inspects `package.json`, `Cargo.toml`, framework config files (Vite, Next.js, Nuxt, SvelteKit, Astro, CRA, Trunk, or static HTML), and GitHub repository metadata to generate a repo-tailored `src-tauri/tauri.conf.json` (with an Android/iOS-safe reverse-domain identifier, version, description, build commands, and bundle settings) and initializes `src-tauri/` via `@tauri-apps/cli` if needed, sharing it with all build jobs.
- **Project & tooling auto-detection**: Finds `tauri.conf.json` / `Tauri.toml` in monorepos, detects `pnpm`/`yarn`/`bun`/`npm`/`none` from lockfiles, reads `.nvmrc`/`.node-version` and `rust-toolchain.toml`, and configures `swatinem/rust-cache` for both standard `src-tauri/` layouts and Cargo workspaces.
- **Dependency install resilience**: Attempts frozen lockfile installs (`--frozen-lockfile` / `npm ci`) and falls back to a standard install with a warning if the lockfile is out of date.
- **Linux resilience**: Installs `libayatana-appindicator3-dev` with fallback to `libappindicator3-dev`, and sets `APPIMAGE_EXTRACT_AND_RUN=1` so AppImage bundling works without FUSE.
- **Android resilience**: Auto-runs `tauri android init --ci --skip-targets-install` if `src-tauri/gen/android` is absent, falls back to the runner's preinstalled NDK if `setup-ndk` fails, and auto-wires `build.gradle.kts` when keystore secrets are provided.
- **iOS resilience**: Auto-runs `tauri ios init --ci --skip-targets-install` if `src-tauri/gen/apple` is absent, falls back to `--no-sign` unsigned `.ipa` builds when no Apple credentials exist, and zips `.app`/`.xcarchive` bundles automatically for simulator or `--archive-only` runs.
- **Partial-build Pages publishing**: If one platform fails or is skipped, `publish-pages` still publishes all platforms that succeeded.

---

## Common Recipes

### Build Android APKs Only (ARM64)

```yaml
jobs:
  android:
    uses: 12ants/auto/.github/workflows/tauri-build.yml@main
    with:
      platforms: 'android'
      android_args: '--apk --target aarch64'
      publish_pages: true
    secrets: inherit
```

### Build iOS Simulator Bundle (No Apple Developer Account Needed)

```yaml
jobs:
  ios-sim:
    uses: 12ants/auto/.github/workflows/tauri-build.yml@main
    with:
      platforms: 'ios'
      ios_args: '--target aarch64-sim --debug'
    secrets: inherit
```

### Monorepo App in a Subdirectory

```yaml
jobs:
  build:
    uses: 12ants/auto/.github/workflows/tauri-build.yml@main
    with:
      project_path: 'apps/desktop'
      platforms: 'linux,macos-universal,windows,android,ios'
      publish_release: true
      release_draft: false
      publish_pages: true
    secrets: inherit
```

---

## Starter `tauri.conf.json` Template

A starter Tauri v2 configuration template pre-configured for Desktop, Android, and iOS is available at [`templates/tauri.conf.json`](templates/tauri.conf.json). Copy it to `src-tauri/tauri.conf.json` in your app and update `productName`, `version`, `identifier`, and `build` commands to match your project.

