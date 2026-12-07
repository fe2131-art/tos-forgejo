# Forgejo for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Forgejo](https://forgejo.org/) — a self-hosted Git forge and community
fork of Gitea: host your own repositories with a web interface, issues,
pull requests, wikis and built-in CI (Forgejo Actions), with
privacy-first defaults — for TerraMaster NAS devices running TOS 7.0+.

Single container, SQLite by default, no external database needed.
Packaged from the official Forgejo Docker image on the Codeberg
container registry (GPL-3.0-or-later license). On first run, create
your administrator account in the web installer; no credentials are
shipped in the package.

## Package contents

The submitted package (`forgejo-fe2131art.tar.gz`, attached to this
repository's Releases) follows the TOS 7 Application Development
Guide, Chapter 9 (Docker Development) and contains exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `forgejo-fe2131art.lang` | Multilingual listing text (26 languages) |
| `forgejo-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`codeberg.org/forgejo/forgejo:17.0.2` (multi-architecture:
`linux/amd64` + `linux/arm64`), pinned to a fixed version tag. There
is no Docker Hub image for Forgejo; the Codeberg container registry
is the project's own and only official source. The image ships no
healthcheck of its own, so the compose adds one: a `curl` probe of
`/api/healthz` (curl and wget are present in the image).

Web UI port: **18106** (host) → 3000 (container). The SSH port (22)
is not mapped: Git over HTTP via the web UI works, SSH stays
container-internal. The compose deliberately has no `user:` line:
the image is designed to start as root and drop the *server process*
to the unprivileged `git` user itself — its entrypoint rewrites
`/etc/passwd` and the s6 service runs the server via `su-exec`
(see the Gitea packaging pattern, same image lineage).

## Rebuilding

`build_packages.py` rebuilds the dual-architecture packages from
`src/forgejo/` (same builder the upstream packaging used):

```sh
python3 build_packages.py [--publisher "Developer Name"]
```

The build is deterministic: rebuilding the same sources reproduces
the same sha256 for both archives.
