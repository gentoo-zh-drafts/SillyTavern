# SillyTavern node_modules bundle producer (gentoo-zh)

Fork of [SillyTavern/SillyTavern](https://github.com/SillyTavern/SillyTavern).
The `nodejs-dist` orphan branch (this branch, the repository default) carries
the producer workflow only; upstream branches and tags stay untouched.

`node_modules.yml` runs daily and on `workflow_dispatch` (`version` input =
upstream release tag, e.g. `1.19.0`; empty = latest release), builds the
production `node_modules` bundle with `npm ci --omit=dev --ignore-scripts`
on Node 22, and attaches it to a `v<PV>` release in this repository:

```
https://github.com/gentoo-zh-drafts/SillyTavern/releases/download/v<PV>/sillytavern-<PV>-node_modules.tar.xz
```

Consumed by `www-apps/sillytavern` in the gentoo-zh overlay; the overlay's
autobump bundle controller dispatches the workflow for new versions. A
version is built once (the workflow skips existing bundles).
