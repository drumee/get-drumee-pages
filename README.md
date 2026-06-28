# get.drumee.io

> The install host for **[Drumee](https://drumee.github.io)** self-hosting.
> A static [GitHub Pages](https://pages.github.com/) site that serves the
> one-command installers, the standalone config renderer, and the signed APT
> repository.

**Live site:** <https://get.drumee.io> · **Docs:** <https://drumee.github.io/docs/self-hosting/overview>

```bash
# Docker Compose (recommended)
curl -fsSL https://get.drumee.io/install | bash

# Debian / Ubuntu (native packages)
curl -fsSL https://get.drumee.io/native | sudo bash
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
  - [3. Sign the APT repository](#3-sign-the-apt-repository)
  - [4. Make the container images public](#4-make-the-container-images-public)
- [Updating on each release](#updating-on-each-release)
- [Verifying the site](#verifying-the-site)
- [Troubleshooting](#troubleshooting)
- [Conventions & constraints](#conventions--constraints)
- [Related repositories](#related-repositories)

---

## What this repo is

This repository **is** the website published at `https://get.drumee.io`. It exists
so that the install commands in the Drumee documentation resolve to real,
versioned, signed artifacts:

| Channel | Command | What it pulls |
|---|---|---|
| **Docker Compose** | `curl … /install \| bash` | `install` script → renders the stack, pulls images from `ghcr.io/drumee` |
| **Debian / Ubuntu** | `curl … /native \| sudo bash` | `native` script → adds the `/apt` repo, runs `apt install drumee` |

It contains **no application source** — only the bootstrap scripts, the config
renderer, and the APT package index. All of it is generated from
[`drumee/debian`](https://github.com/drumee/debian).

## Site map

| Path | Purpose |
|---|---|
| `/` | Landing page (`index.html`) — links + copy-paste install commands |
| `/install` | Docker Compose bootstrap (`curl … /install \| bash`) |
| `/native` | Debian/Ubuntu bootstrap (`curl … /native \| sudo bash`) |
| `/config/render.mjs` | Standalone config renderer, fetched by `/install` at runtime |
| `/config/drumee.example.yaml` | Annotated example configuration |
| `/apt/` | Signed flat APT repository (`deb https://get.drumee.io/apt stable main`) |
| `/apt/drumee-archive-keyring.asc` | Repository signing public key |
| `CNAME` | Binds the Pages site to `get.drumee.io` |
| `.nojekyll` | Disables Jekyll so files like `install` are served verbatim |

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
| `apt/**` | output of `scripts/publish-apt.sh` |

## Architecture

```
                         ┌─────────────────────────────┐
   user $ curl …/install │  get.drumee.io (this repo)  │
   user $ curl …/native  │  GitHub Pages · master /    │
            ───────────► │                             │
                         │   /install   /native        │
                         │   /config/render.mjs        │
                         │   /apt/  (signed index)     │
                         └──────────────┬──────────────┘
                                        │
              Docker path ──────────────┤────────────── Debian path
                                        │
          pulls images from             │          adds APT repo, then
          ghcr.io/drumee  ◄─────────────┘          apt install drumee ◄── /apt
```

- **Docker path** needs the public container registry (`ghcr.io/drumee`); this
  site only ships the *installer*, not the images.
- **Debian path** is fully self-contained in this site: the `native` script adds
  `/apt` and installs from it. No registry required.

## Deployment

> One-time, performed by a maintainer. Steps 1–2 bring the site online; steps 3–4
> make both install paths fully functional for end users.

### 1. Publish the site

Push this directory to the default branch and enable Pages from it:

```bash
git push origin master
```

In the GitHub UI: **Settings → Pages → Build and deployment →
Deploy from a branch → `master` / `/ (root)`.**

> The repository, Pages, and the `CNAME` are already configured for
> `get.drumee.io`. If you are bootstrapping a fresh fork, also create the repo and
> set the custom domain to `get.drumee.io` in Pages settings.

### 2. Custom domain (DNS)

The `CNAME` file pins the site to `get.drumee.io`. Add a matching DNS record at the
domain's DNS provider (drumee.io is hosted at **OVH**):

```
get.drumee.io.   CNAME   drumee.github.io.
```

OVH: **Web Cloud → Domain names → drumee.io → DNS zone → Add an entry → CNAME**,
sub-domain `get`, target `drumee.github.io.` (trailing dot). Propagation takes a
few minutes. Once the certificate is issued, tick **Enforce HTTPS** in Pages
settings.

### 3. Sign the APT repository

> ⚠️ The `/apt` tree committed here is signed with a **throwaway key** from a
> dry-run. Replace it with the project signing key before announcing the native
> channel — otherwise clients import an untrusted key.

From a `drumee/debian` checkout, with the project GPG **secret** key imported:

```bash
scripts/publish-apt.sh --debs=out-debs --out=/tmp/apt --key=release@drumee.org

rm -rf apt && cp -r /tmp/apt apt
git add apt && git commit -m "apt: re-sign with project key" && git push
```

Clients then trust `/apt/drumee-archive-keyring.asc` automatically via the `native`
bootstrap.

### 4. Make the container images public

The Docker path pulls from `ghcr.io/drumee`. Those packages must be **public**:

GitHub → `drumee` org → **Packages** → for each image (`server-pod`, `ui-build`,
`schemas`, …) → **Package settings → Change visibility → Public.**

The Debian path does **not** need this.

## Updating on each release

The served files are snapshots; refresh them whenever the upstream sources change:

```bash
DEBIAN=../debian   # path to your drumee/debian checkout

cp "$DEBIAN/scripts/get-drumee.sh"          install
cp "$DEBIAN/scripts/install-native.sh"      native
cp "$DEBIAN/config/render.mjs"              config/render.mjs
cp "$DEBIAN/config/drumee.example.yaml"     config/drumee.example.yaml
# rebuild + re-sign the APT index for the new .debs (see step 3)

git add -A && git commit -m "sync installers + apt for vX.Y.Z" && git push
```

> **Recommended:** wire this into `drumee/debian`'s `release.yml` as a Pages deploy
> step so a tagged release republishes the installers and a freshly signed `/apt`
> automatically.

## Verifying the site

```bash
# domain resolves to GitHub Pages
curl -s "https://dns.google/resolve?name=get.drumee.io&type=CNAME"

# installers are served verbatim (shebang on line 1, not HTML)
curl -fsSL https://get.drumee.io/install | head -1     # -> #!/bin/bash
curl -fsSL https://get.drumee.io/native  | head -1     # -> #!/bin/bash

# APT metadata is reachable and signed
curl -fsSL https://get.drumee.io/apt/dists/stable/InRelease | head -5
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `curl …/install` returns HTML | Hitting `/` (the landing page) instead of `/install` | Use the full path `…/install` — Pages serves `index.html` at `/` |
| `install`/`native` downloads instead of executes | normal — `\| bash` pipes it; opening in a browser downloads it | Run via `curl … \| bash`, not the browser |
| `apt update` fails on signature | `/apt` still signed with the throwaway key | Complete [step 3](#3-sign-the-apt-repository) |
| Docker path can't pull images | `ghcr.io/drumee` packages are private | Complete [step 4](#4-make-the-container-images-public) |
| Domain shows GitHub 404 | DNS not propagated, or Pages custom domain unset | Recheck the CNAME record and Pages **Custom domain** |

## Conventions & constraints

- **Pages serves `index.html` at `/`.** The installers therefore live at *paths*
  (`/install`, `/native`), not the domain root.
- **`.nojekyll` is required** so extensionless files (`install`, `native`) and
  `apt/` are served byte-for-byte.
- **Don't edit served files here** — edit the upstream source in `drumee/debian`
  and re-sync, so the site never drifts from what's tested.
- **Large binaries:** the `.deb`s in `/apt/pool` are committed for simplicity.
  GitHub warns above 50 MB; if this becomes unwieldy, move the `.deb`s to GitHub
  Releases and point the APT `pool` at those URLs.

## Related repositories

| Repo | Role |
|---|---|
| [`drumee/debian`](https://github.com/drumee/debian) | Source of the installers, renderer, and package builders |
| [`drumee/drumee.github.io`](https://github.com/drumee/drumee.github.io) | Documentation site, incl. the [self-hosting guides](https://drumee.github.io/docs/self-hosting/overview) |
| **`drumee/get-drumee-pages`** | This repo — the `get.drumee.io` install host |
