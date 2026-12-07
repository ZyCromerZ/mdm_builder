# MisterDownloadManager Builder

Builder for [anefzaoui/misterdownloadmanager](https://github.com/anefzaoui/misterdownloadmanager) - personal use.

Default version: `0.6.0-pre.1` from [Cargo.toml#L8](https://github.com/anefzaoui/misterdownloadmanager/blob/main/Cargo.toml#L8)

## Workflows

### Release (`release.yml`)
Builds Windows, Linux, macOS, and browser extension releases.

**Triggers:**
- Push tag `v*` (e.g., `v0.6.0-pre.1`)
- Manual (`workflow_dispatch`) with inputs:
  - `upstream_ref`: Git ref from anefzaoui/misterdownloadmanager (default: `main`)
  - `release_tag`: Release tag to use (default: `0.6.0-pre.1`)

**Publish:** Creates/edits GitHub Release at the tag with:
- Title: `Mister Download Manager vX.Y.Z (<commit>)`
- Notes: `build from: https://github.com/anefzaoui/misterdownloadmanager/commits/<commit>`

### Android Release (`android-release.yml`)
Builds unsigned AAB (Play) and APKs (Full) for Android.

**Triggers:**
- Push tag `v*` or branch `android-release/**`
- Manual (`workflow_dispatch`) with inputs:
  - `upstream_ref`: Git ref from anefzaoui/misterdownloadmanager (default: `main`)
  - `release_tag`: Release tag to use (default: `0.6.0-pre.1`)
  - `version_name`: Android versionName (optional)

**Publish:** Creates/edits GitHub Release at `<tag>-android` with:
- Title: `Mister Download Manager vX.Y.Z Android (<commit>)`
- Notes: `build from: https://github.com/anefzaoui/misterdownloadmanager/commits/<commit>`

**Note:** APKs are unsigned. You can use [MorpheApp](https://github.com/MorpheApp) for signing APKs.

## Usage

```bash
# Manual release build from specific commit
gh workflow run release.yml -f upstream_ref=abc123 -f release_tag=0.6.0-pre.1

# Manual Android release
gh workflow run android-release.yml -f upstream_ref=main -f release_tag=0.6.0-pre.1
```