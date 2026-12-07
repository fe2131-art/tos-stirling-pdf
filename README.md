# Stirling PDF for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for [Stirling PDF](https://www.stirlingpdf.com/) —
a self-hosted PDF toolbox — for TerraMaster NAS devices running TOS 7.0+.

Stirling PDF is a self-hosted PDF toolbox for your TerraMaster NAS. Merge, split, compress, convert, sign, redact and OCR your PDFs locally — files never leave your NAS. Packaged from the official Stirling PDF Docker image (MIT). On first run, sign in with the default administrator account (admin / stirling) shown on the login page, then change the password immediately in Settings.

## Package contents

The submitted package (`stirling-pdf-fe2131art.tar.gz`, attached to this repository's
Releases) follows the TOS 7 Application Development Guide, Chapter 9
(Docker Development) and contains exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `stirling-pdf-fe2131art.lang` | Multilingual listing text (26 languages) |
| `stirling-pdf-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`stirlingtools/stirling-pdf:3.5.0` (multi-architecture: `linux/amd64` +
`linux/arm64`), pinned to a fixed version tag. It starts as root and the image's own entrypoint drops the server process to the unprivileged `stirlingpdfuser`, uses no privileged mode and no host networking, and stores all
data under the TOS application data root (`DockerAppData/stirling-pdf-fe2131art/`):

- `configs/` — application configuration (`/configs`)
- `logs/` — application logs (`/logs`)
- `pipeline/` — pipeline working files (`/pipeline`)

Web UI port: **18085** (host) → 8080 (container). A health check based on the image's own `curl` probes `/api/v1/info/status` for `UP`.

Separate packages are provided per architecture (the only difference is the
`platform` field in `config.ini`, as required by the TOS Developer Platform):

- `stirling-pdf_x86_64.tar.gz` — for x86_64 TNAS models
- `stirling-pdf_aarch64.tar.gz` — for ARM64 TNAS models (requires the TOS
  built-in Docker Manager / DockerEngine app)

Both packages pass the official `TOSAppSelfTestingTool` v1.0.3-beta
specification check (`-c`) with "check passed" (29/29 rules, 0 warnings).

## Security note

This package keeps the upstream default administrator account (`admin` / `stirling`, shown on the login page itself): **change the password immediately in Settings after the first sign-in.** Do not expose the port to the internet before doing so.

## First run

1. Install **DockerEngine** from the TOS App Center (required dependency).
2. Install this app from the App Center and open it.
3. On first run, sign in with the default administrator account shown on the login page, then change the password immediately in Settings.

## Building the package

```bash
python3 build_packages.py --app stirling-pdf --publisher "<your registered developer name>"
```

This regenerates `dist/stirling-pdf/<platform>/stirling-pdf-fe2131art.tar.gz`
(plus `.sha256`) from the sources in `src/`. The publisher string must
match the developer name registered on the
[TOS Developer Platform](https://developer.terra-master.com).

## Support

Questions and issues about **this package** (not the upstream project):
please open an issue in this repository.

Upstream project: https://github.com/Stirling-Tools/Stirling-PDF

## License & attribution

Stirling PDF is developed by Stirling PDF Inc. and contributors and is licensed
under the **MIT License**. The full upstream license text is included in
this repository as `upstream-LICENSE.txt`; the upstream source code is
available at https://github.com/Stirling-Tools/Stirling-PDF.

This repository contains only the TOS packaging files (metadata, listing
text, icon, compose configuration and the build script), provided under
the MIT License as well. "Stirling PDF" is the name of the upstream
open-source project; this package is a community packaging of it for
TerraMaster TOS and is not an official Stirling PDF project release.
