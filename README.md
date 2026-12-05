# ARM64 Docker image downloader

A tiny GitHub Actions setup that exports any container image as a `linux/arm64`
tarball and publishes it to a rolling GitHub Release. Download the tarball on
your ARM machine (Raspberry Pi, ARM VPS, Apple Silicon VM, ...) and
`docker load` it. No registry login and no emulation on your side.

Each run does a normal `docker pull --platform linux/arm64`, so a tag like
`:latest` is always resolved to the current upstream digest.

## Files

| File | Purpose |
| --- | --- |
| `.github/workflows/download-arm64-images.yml` | The UI: preset dropdown, free-text image list, daily refresh. |
| `.github/workflows/arm64-image-downloader.yml` | Reusable core (`workflow_call`). Pull, save, publish. |

## Quick start

1. Push this folder to a new GitHub repository.
2. If your account/org restricts the default token: **Settings → Actions →
   General → Workflow permissions → Read and write permissions**. The workflow
   needs that to create releases.
3. Go to **Actions → Download ARM64 Docker images → Run workflow**, pick a
   preset (or type image refs in the text box), and run it.
4. Open the **Releases** page. Everything lands in the `arm64-latest` release,
   which is always marked as the repository's *Latest* release.

Stable download links (they always serve the newest run):

```text
https://github.com/abd3-13/arm64-docker-images/releases/latest/download/<image>-<tag>-arm64.tar.gz
https://github.com/abd3-13/arm64-docker-images/releases/latest/download/SHA256SUMS
https://github.com/abd3-13/arm64-docker-images/releases/latest/download/manifest.txt
```

## Download and load

```bash
base=https://github.com/abd3-13/arm64-docker-images/releases/latest/download

curl -LO "$base/nginx-latest-arm64.tar.gz"
curl -LO "$base/SHA256SUMS"

sha256sum -c SHA256SUMS --ignore-missing
gunzip -c nginx-latest-arm64.tar.gz | docker load
```

The loaded image keeps its original name, so `docker run nginx:latest` works
right away. `docker load -i file.tar.gz` also works if you prefer.

## Multiple images in one run

Use **custom_images** (the text box): one reference per line, or comma
separated. It is combined with the dropdown selection. Set the dropdown to
`custom (use the text box below)` to use only the text box.

```text
ghcr.io/you/app:latest
postgres:17-alpine
docker.io/library/redis:7-alpine@sha256:0123...
```

Digest-pinned references are supported; the asset gets a short `sha-...` tag in
its filename.

## Add your own presets

Edit the `options:` list in `download-arm64-images.yml`:

```yaml
        options:
          - alpine:latest
          - ghcr.io/you/app:latest
```

Every entry is passed to `docker pull` verbatim. If you keep the daily refresh,
also update `SCHEDULE_IMAGES` in the `select` job.

## Reuse from another repo

The core workflow is self-contained, so other repositories can call it
directly. The release is created in the **calling** repository.

```yaml
name: Refresh ARM64 images

on:
  workflow_dispatch:
  schedule:
    - cron: "0 4 * * *"

jobs:
  arm64:
    permissions:
      contents: write
    uses: your-user/arm64-image-downloader/.github/workflows/arm64-image-downloader.yml@main
    with:
      images: |
        ghcr.io/you/app:latest
        nginx:latest
      release_tag: arm64-latest
      release_name: ARM64 image tarballs
      platform: linux/arm64
```

Output: `release_url`.

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `images` | required | Image references, newline or comma separated. |
| `release_tag` | `arm64-latest` | Rolling release tag. Assets are replaced on every run. |
| `release_name` | `ARM64 Docker image tarballs` | Release title. |
| `platform` | `linux/arm64` | Target platform to export (e.g. `linux/arm/v7`). |
| `prerelease` | `false` | Publish as pre-release (never becomes *Latest*). |
| `dry_run` | `false` | Skip the release; upload tarballs as a workflow artifact instead. |

## How it works

- Runs on `ubuntu-latest` (amd64). `docker pull --platform linux/arm64` fetches
  the arm64 variant; nothing is executed, so no QEMU/emulation is needed.
- The architecture of the pulled image is verified before saving.
- `docker save <ref> | gzip -6` → `<repo>-<tag>-arm64.tar.gz`.
- The release is created/updated with `gh release`, assets are uploaded with
  `--clobber`, and stale assets from earlier runs are removed.
- `manifest.txt` records image, digest, file, sha256 and size; `SHA256SUMS` is
  generated for offline verification.
- Runs writing to the same tag are serialized with `concurrency`.

## Limits and caveats

- **2 GiB per asset** is GitHub's release-asset limit. The workflow fails with a
  clear message if a tarball goes over it — use a smaller tag or split the image.
- The image must be published for the requested platform (multi-arch or
  arm64-only). Otherwise the pull fails with a clear error.
- The rolling release and its tag are reused on every run; only the assets
  change. If you want history, pass a unique `release_tag` per run
  (e.g. `arm64-2026.12.05`).
- Private images need a `docker login` step; public images work out of the box.
- No signature verification is done. The upstream digest is recorded in
  `manifest.txt` and the tarball's sha256 in `SHA256SUMS`.

## Local alternative

Without Actions:

```bash
docker pull --platform linux/arm64 nginx:latest
docker save nginx:latest | gzip > nginx-latest-arm64.tar.gz
```

Or with [skopeo](https://github.com/containers/skopeo):

```bash
skopeo copy --override-arch arm64 \
  docker://nginx:latest \
  docker-archive:nginx-latest-arm64.tar:nginx:latest
```
