# get.drumee.com

> The install host for **[Drumee](https://drumee.github.io)** self-hosting.
> A static [GitHub Pages](https://pages.github.com/) site that serves the
> one-command installers, the standalone config renderer, and the APT signing key.

**Live site:** <https://get.drumee.com> · **Docs:** <https://drumee.github.io/docs/self-hosting/overview>

```bash
# Docker Compose (recommended)
curl -fsSL https://get.drumee.com/install | bash

# Debian / Ubuntu (native packages)
curl -fsSL https://get.drumee.com/native | sudo bash
```

---

## Table of contents

- [What this repo is](#what-this-repo-is)
- [Site map](#site-map)
- [How the content is generated](#how-the-content-is-generated)
- [Architecture](#architecture)
- [Deployment](#deployment)
  - [1. Publish the site](#1-publish-the-site)
  - [2. Custom domain (DNS)](#2-custom-domain-dns)
  - [3. Publish the APT repository (GitHub Releases)](#3-publish-the-apt-repository-github-releases)
  - [4. Make the container images public](#4-make-the-container-images-public)
- [Updating on each release](#updating-on-each-release)
- [Verifying the site](#verifying-the-site)
- [Troubleshooting](#troubleshooting)
- [Conventions & constraints](#conventions--constraints)
- [Related repositories](#related-repositories)

---

## What this repo is

This repository **is** the website published at `https://get.drumee.com`. It exists
so the install commands in the Drumee documentation resolve to real, signed
artifacts:

| Channel | Command | What it pulls |
|---|---|---|
| **Docker Compose** | `curl … /install \| bash` | `install` script → renders the stack, pulls images from `ghcr.io/drumee` |
| **Debian / Ubuntu** | `curl … /native \| sudo bash` | `native` script → adds the APT repo, runs `apt install drumee` |

It contains **no application source** and **no `.deb` binaries** — only the bootstrap
scripts, the config renderer, and the repository signing key. Everything is
generated from [`drumee/debian`](https://github.com/drumee/debian).

> **Why no `.deb`s here?** The `drumee-static` package alone is ~175 MB, over
> GitHub's 100 MB per-file git limit. The APT packages are hosted as **GitHub
> Release assets** instead (2 GB/file limit) — see
> [the `apt-stable` release](https://github.com/drumee/get-drumee-pages/releases/tag/apt-stable).

## Site map

| Path | Purpose |
|---|---|
| `/` | Landing page (`index.html`) — links + copy-paste install commands |
| `/install` | Docker Compose bootstrap (`curl … /install \| bash`) |
| `/native` | Debian/Ubuntu bootstrap (`curl … /native \| sudo bash`) |
| `/config/render.mjs` | Standalone config renderer, fetched by `/install` at runtime |
| `/config/drumee.example.yaml` | Annotated example configuration |
| `/bin/drumee-ctl`, `/bin/drumee-plugin` | Management CLIs, auto-installed by `/install` onto the host |
| `/drumee-archive-keyring.asc` | APT repository signing **public** key (fetched by `/native`) |
| `CNAME` | Binds the Pages site to `get.drumee.com` |
| `.nojekyll` | Disables Jekyll so files like `install` are served verbatim |

The **APT package pool** lives outside this repo, in the `apt-stable`
[GitHub Release](https://github.com/drumee/get-drumee-pages/releases/tag/apt-stable):

```
releases/download/apt-stable/
  Release  InRelease  Release.gpg  Packages  Packages.gz
  drumee_*.deb  drumee-infra_*.deb  drumee-schemas_*.deb
  drumee-server-pod_*.deb  drumee-ui-pod_*.deb  drumee-static_*.deb
```

Clients use it as a **flat** APT repo:

```
deb [signed-by=/etc/apt/keyrings/drumee.asc] \
  https://github.com/drumee/get-drumee-pages/releases/download/apt-stable/ ./
```

## How the content is generated

Everything here is a **copy of an upstream source of truth** — never hand-edit the
served files; edit them in `drumee/debian` and re-sync (see
[Updating](#updating-on-each-release)).

| Served file | Source in `drumee/debian` |
|---|---|
| `install` | `scripts/get-drumee.sh` |
| `native` | `scripts/install-native.sh` |
| `config/render.mjs` | `config/render.mjs` |
| `config/drumee.example.yaml` | `config/drumee.example.yaml` |
| `drumee-archive-keyring.asc` + release assets | output of `scripts/publish-apt.sh` |

## Architecture

```
                         ┌──────────────────────────────┐
   user $ curl …/install │  get.drumee.com (this repo)  │
   user $ curl …/native  │  GitHub Pages · master /     │
            ───────────► │   /install  /native          │
                         │   /config/render.mjs         │
                         │   /drumee-archive-keyring.asc│
                         └───────┬───────────────┬──────┘
                                 │               │
                   Docker path ──┘               └── Debian path
                                 │               │
                pulls images from│               │ apt fetches packages from
                ghcr.io/drumee   ▼               ▼ the apt-stable GitHub Release
                                              github.com/drumee/get-drumee-pages
                                                /releases/download/apt-stable/
```

- **Docker path** needs the public container registry (`ghcr.io/drumee`); this
  site ships only the *installer*, not the images.
- **Debian path** uses this site for the bootstrap + signing key, and the
  `apt-stable` Release for the packages. No registry required.

## Deployment

> One-time, performed by a maintainer. Steps 1–2 bring the site online; steps 3–4
> make both install paths fully functional for end users.

### 1. Publish the site

Push this directory to the default branch and enable Pages from it:

```bash
git push origin master
```

GitHub UI: **Settings → Pages → Build and deployment → Deploy from a branch →
`master` / `/ (root)`.** (Already configured for this repo.)

### 2. Custom domain (DNS)

The `CNAME` file pins the site to `get.drumee.com`. Add a matching DNS record at the
domain's DNS provider — `drumee.com` is hosted at **OVH**:

```
get.drumee.com.   CNAME   drumee.github.io.
```

OVH: **Web Cloud → Domain names → drumee.com → DNS zone → Add an entry → CNAME**,
sub-domain `get`, target `drumee.github.io.` (trailing dot). Propagation takes a few
minutes. Once the certificate issues, tick **Enforce HTTPS** in Pages settings.

### 3. Publish the APT repository (GitHub Releases)

The packages are hosted as assets of the `apt-stable` release. Rebuild and
re-upload whenever the `.deb`s change:

```bash
# in a drumee/debian checkout, with the project GPG secret key imported:
scripts/publish-apt.sh --debs=out-debs --out=/tmp/apt-flat --key=release@drumee.org

# upload every file in /tmp/apt-flat as assets of the 'apt-stable' release
# (replacing the previous assets), and copy the keyring into this repo:
cp /tmp/apt-flat/drumee-archive-keyring.asc .
git add drumee-archive-keyring.asc && git commit -m "apt: update signing key" && git push
```

The committed keyring is now the key that actually signs `apt.drumee.net`:
`Somanos Sar <somanos@drumee.com>`, fingerprint `ACFE 9371 17EA 4E98 2F47 9115
B595 57C6 E7E3 17D1`. Verify after any re-sign — the two must match, or every
client that imported this file fails `apt update` with `NO_PUBKEY`:

```bash
gpg --show-keys --with-colons drumee-archive-keyring.asc | awk -F: '/^fpr:/{print $10; exit}'
curl -fsSL https://apt.drumee.net/drumee-archive-keyring.asc \
  | gpg --show-keys --with-colons | awk -F: '/^fpr:/{print $10; exit}'
```

> ⚠️ Until 2026-08-03 this file held a throwaway **local build key**
> (`Drumee Local Build`, ed25519 `8BD80AC67B941B17`) — the one
> `scripts/apt-repo-local.sh` generates on the spot and never commits. It could
> not verify anything on `apt.drumee.net`, so following the manual instructions
> below produced `NO_PUBKEY` on the first `apt update`. `/native` was unaffected:
> it fetches the keyring from `apt.drumee.net`, not from here.

### 4. Make the container images public

The Docker path pulls from `ghcr.io/drumee`. Those packages must be **public**:
GitHub → `drumee` org → **Packages** → each (`server-pod`, `ui-build`, `schemas`, …)
→ **Package settings → Change visibility → Public.** The Debian path doesn't need this.

## Updating on each release

Normally you do **not** do this by hand: `scripts/publish-site.sh` in
`drumee/debian` publishes the apt repository and this content in one run, and is
what `release.yml` calls on a tag.

```bash
APT_SSH_HOST=debian@apt.drumee.net GH_TOKEN=<token> \
  scripts/publish-site.sh --debs=out-debs --key=somanos@drumee.com
```

Its `GH_TOKEN` needs **Contents: write** on this repository. A fine-grained PAT
that only *reads* fails at the push with `Permission to
drumee/get-drumee-pages.git denied` — while every read (clone, API) still
succeeds, because this repo is public. The apt half of the run has already
deployed by then, so a failure there leaves apt current and this content stale.

The by-hand equivalent, when the token is the thing that is broken — note the
sources are `containers.sh` and `baremetal.sh`, renamed from the
`get-drumee.sh` / `install-native.sh` this recipe used to name:

```bash
DEBIAN=../debian   # path to your drumee/debian checkout

# 1) refresh the static entry points
cp "$DEBIAN/scripts/containers.sh"       install
cp "$DEBIAN/scripts/baremetal.sh"        native
cp "$DEBIAN/config/render.mjs"           config/render.mjs
cp "$DEBIAN/config/drumee.schema.json"   config/drumee.schema.json
cp "$DEBIAN/config/drumee.example.yaml"  config/drumee.example.yaml
cp "$DEBIAN/bin/drumee-ctl"              bin/drumee-ctl
cp "$DEBIAN/bin/drumee-plugin"           bin/drumee-plugin
chmod +x install native bin/*

# 2) rebuild + re-upload the apt-stable release assets (see step 3)

git add -A && git commit -m "sync installers for vX.Y.Z" && git push
```

`render.mjs` needs `drumee.schema.json` beside it to run standalone, and `/native`
installs the two CLIs from `bin/` — all three are easy to forget by hand, which is
the reason to use `publish-site.sh`.

## Verifying the site

```bash
# domain resolves to GitHub Pages
curl -s "https://dns.google/resolve?name=get.drumee.com&type=CNAME"

# installers served verbatim (shebang on line 1, not HTML)
curl -fsSL https://get.drumee.com/install | head -1     # -> #!/bin/bash
curl -fsSL https://get.drumee.com/native  | head -1     # -> #!/bin/bash

# signing key is served
curl -fsSL https://get.drumee.com/drumee-archive-keyring.asc | head -1

# APT metadata + a package are reachable from the release
BASE=https://github.com/drumee/get-drumee-pages/releases/download/apt-stable
curl -fsSL "$BASE/Release" | head -5
curl -fsSIL "$BASE/drumee-infra_1.2.11_all.deb" | grep -i '^HTTP'
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `curl …/install` returns HTML | Hitting `/` (the landing page) | Use the full path `…/install` — Pages serves `index.html` at `/` |
| `install`/`native` downloads instead of executes | normal — `\| bash` pipes it; a browser downloads it | Run via `curl … \| bash`, not the browser |
| `apt update` fails on signature | keyring still the local build key, or wrong `signed-by` | Re-sign with the project key (step 3); confirm `/etc/apt/keyrings/drumee.asc` |
| `apt` can't find packages | `apt-stable` release assets missing/renamed | Re-run step 3 and re-upload all assets |
| Docker path can't pull images | `ghcr.io/drumee` packages are private | Complete [step 4](#4-make-the-container-images-public) |
| Domain shows GitHub 404 | DNS not propagated, or Pages custom domain unset | Recheck the CNAME record and Pages **Custom domain** |

## Conventions & constraints

- **Pages serves `index.html` at `/`.** The installers live at *paths*
  (`/install`, `/native`), not the domain root.
- **`.nojekyll` is required** so extensionless files (`install`, `native`) are
  served byte-for-byte.
- **No `.deb`s in git** — they exceed GitHub's 100 MB file limit; they live as
  `apt-stable` Release assets (2 GB/file).
- **Don't edit served files here** — edit the upstream source in `drumee/debian`
  and re-sync, so the site never drifts from what's tested.

## Related repositories

| Repo | Role |
|---|---|
| [`drumee/debian`](https://github.com/drumee/debian) | Source of the installers, renderer, and package builders |
| [`drumee/drumee.github.io`](https://github.com/drumee/drumee.github.io) | Documentation site, incl. the [self-hosting guides](https://drumee.github.io/docs/self-hosting/overview) |
| **`drumee/get-drumee-pages`** | This repo — the `get.drumee.com` install host + `apt-stable` release |
