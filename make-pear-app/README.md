# Make Pear Apps :pear:

`holepunchto/actions/make-pear-app@v1` runs your app's npm build script and uploads the requested artifacts. It does not import certificates, sign files or notarize builds.

Call `holepunchto/actions/.github/workflows/make-pear-app.yml@v1` at the job level to build Linux, macOS or Windows releases. It uploads Linux packages directly and signs macOS and Windows builds on separate runners. See [Sign Pear App](../sign-pear-app/README.md) for examples and credential setup.

## Migrating existing v1 builds

**Breaking change.** The `make-pear-app@v1` step no longer signs artifacts. Existing callers that pass signing inputs can produce unsigned files.

- **Build only** — Remove `signed` and all signing inputs. Configure the app's build script to produce unsigned files. Run it on a GitHub-hosted runner without signing credentials.
- **Build and sign** — Replace the build job with a call to the reusable workflow and [configure signing credentials](../sign-pear-app/README.md#signing-credentials).
- **Custom builds** — Use `holepunchto/actions/sign-pear-app@v1` in a separate signing job that downloads the unsigned artifact.

If your default npm script signs during packaging, set `script` to an npm script that builds unsigned artifacts.

## Build example

```yaml
jobs:
  build:
    runs-on: macos-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: holepunchto/actions/node-base-extended@v1
        with:
          version: 24
          clean-install: true
      - uses: holepunchto/actions/make-pear-app@v1
        with:
          channel: dev
          script: package
          macos_app: unsigned-macos-app.zip
```

## Inputs

Only `channel` is required. The build runs with `NODE_ENV=production`. For private npm packages, pass `node-auth-token` or set `NODE_AUTH_TOKEN`.

| Input            | Description                                                                 |
| ---------------- | --------------------------------------------------------------------------- |
| `channel`        | Release channel passed as `CHANNEL`.                                        |
| `script`         | npm script to run, defaults to `make`.                                      |
| `host`           | Target passed as `HOST`.                                                    |
| `upgrade_key`    | Pear upgrade link passed as `UPGRADE_KEY`.                                  |
| `sfw`            | Run npm through Socket Firewall, defaults to `true`.                        |
| `macos_app`      | ZIP filename and artifact name for the app bundle.                          |
| `macos_platform` | Selects `out/*-darwin-*/*.app` (default) or `out/*-mas-*/*.app` with `mas`. |

For other artifacts, specify the filename under `out/make/` or a subdirectory. With `script: package`, the action reuses the ZIP named by `windows_zip` if present. Otherwise, it creates the ZIP from a single `out/*-win32-*/` directory. The artifact name defaults to the filename. Set the corresponding name input to override it.

| File             | Artifact name                  |
| ---------------- | ------------------------------ |
| `standalone`     | `standalone_artifact_name`     |
| `linux_appimage` | `linux_appimage_artifact_name` |
| `linux_snap`     | `linux_snap_artifact_name`     |
| `linux_flatpak`  | `linux_flatpak_artifact_name`  |
| `macos_dmg`      | `macos_dmg_artifact_name`      |
| `macos_mas_pkg`  | `macos_mas_pkg_artifact_name`  |
| `windows_msix`   | `windows_msix_artifact_name`   |
| `windows_zip`    | `windows_zip_artifact_name`    |
