# DocLab — Public Documentation Site

This repo hosts the **public privacy policy** for
[DocLab](https://github.com/alij1991/doclab) (private source repo)
and is published as a static site via GitHub Pages.

The DocLab app itself is closed-source and distributed through the
Microsoft Store + Mac App Store. Their submission forms require
publicly-reachable privacy + support URLs even when the source repo
is private — that's what this repo serves.

## What's here

- `docs/index.md` — landing page that redirects readers to the
  privacy policy
- `docs/privacy.md` — the canonical DocLab privacy policy, kept in
  sync with `docs/privacy.md` in the main DocLab source repo
- `docs/_config.yml` — minimal Jekyll config so GitHub Pages renders
  the markdown with its built-in theme

## Live URL

Privacy policy: <https://alij1991.github.io/doclab-website/privacy>

Both the Microsoft Store and Mac App Store listings link to the
above URL in their privacy-policy field.

## Updating the privacy policy

The source of truth is `docs/privacy.md` in the
[doclab source repo](https://github.com/alij1991/doclab). When that
file changes, copy the new version here, commit, and push — Pages
republishes within ~1 min.

## Why a separate repo

The main `doclab` repo is private (proprietary source). Microsoft
Store + Mac App Store require the privacy URL to be public AND
stable across submission edits, so a public mirror is the cleanest
solution. Putting the mirror in the source repo would require
flipping the source repo public, which would defeat the proprietary
license.

## Issues + contact

Privacy questions: <https://github.com/alij1991/doclab/issues>
(the private repo's issue tracker is publicly reachable; tag
issues with `privacy`).
