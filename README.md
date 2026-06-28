# get.drumee.io — install host (GitHub Pages)

This repo is the static site served at **https://get.drumee.io**. It hosts the
one-command installers and the signed APT repository for self-hosting Drumee.

```
/                       landing page (index.html)
/install                Docker Compose bootstrap   (curl … /install | bash)
/native                 Debian/Ubuntu bootstrap    (curl … /native  | sudo bash)
/config/render.mjs      standalone config renderer (fetched by /install)
/config/drumee.example.yaml
/apt/                   signed APT repository       (deb https://get.drumee.io/apt stable main)
```

The files are generated from the `drumee/debian` repo — do not hand-edit:
`install` ← `scripts/get-drumee.sh`, `native` ← `scripts/install-native.sh`,
`config/render.mjs` ← `config/render.mjs`, `apt/` ← `scripts/publish-apt.sh`.

## One-time setup (maintainer)

1. **Create the repo** `drumee/get-drumee-pages` (or any name) on GitHub and push
   this directory to its default branch:
   ```bash
   cd ~/drumee-get-pages
   git init && git add -A && git commit -m "get.drumee.io site"
   git branch -M main
   git remote add origin git@github.com:drumee/get-drumee-pages.git
   git push -u origin main
   ```
2. **Enable Pages**: repo → Settings → Pages → *Build and deployment* →
   **Deploy from a branch** → branch `main` / folder `/ (root)`.
3. **Custom domain**: the `CNAME` file already contains `get.drumee.io`. In your
   DNS, add a record:
   ```
   get.drumee.io.  CNAME  drumee.github.io.
   ```
   Then in Pages settings tick **Enforce HTTPS** (after the cert is issued).
4. **APT repo — sign with the real key** (the bundled `/apt` is signed with a
   throwaway key from a dry-run; replace it):
   ```bash
   # in the drumee/debian checkout, with the project GPG secret key imported:
   scripts/publish-apt.sh --debs=out-debs --out=/tmp/apt --key=release@drumee.org
   rm -rf ~/drumee-get-pages/apt && cp -r /tmp/apt ~/drumee-get-pages/apt
   cd ~/drumee-get-pages && git add -A && git commit -m "apt: sign with project key" && git push
   ```

## Keeping it updated

On each release, refresh the four inputs and the APT repo (this can be wired into
`drumee/debian`'s `release.yml` as a Pages deploy step). Until then, re-copy from
the `debian` checkout and push.

> **Prerequisite for the Docker path:** the `ghcr.io/drumee/*` images must be
> **public** (org → Packages → each → Make public). The native path needs no
> registry — only this APT repo.
