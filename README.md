<!-- SPDX-FileCopyrightText: Ingo Ruhnke -->

# terraredux.github.io

Deploy-only repository for <https://terraredux.github.io/>. The page sources,
scripts and the Nix outputs that assemble the site live in
[Grumbel/terra-nova-port](https://github.com/Grumbel/terra-nova-port) under
`website/` and `nix/site.nix`.

`.github/workflows/pages.yml` runs

```bash
nix run github:Grumbel/terra-nova-port#site-from-release -- site
```

and deploys `site/` to GitHub Pages (Settings → Pages → Source: GitHub
Actions). It is started by the CI there each time a download has been
published, by page edits there, and nightly.
