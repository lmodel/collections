---
type: Service
id: https://w3id.org/lmodel/collections/knowledge/services/documentation-site
genre: reference
title: Documentation website
description: The knowledge website at `https://lmodel.github.io/collections`, a Hugo site in `website/` built from the README, `docs/`, the schema's pages and the bundle, which redirects every class and slot address of the 2023 mkdocs site, and `/about`, to their successors.
resource: website/site.toml
sources:
  - id: site.toml
    resource: website/site.toml
    title: the site's address, title and redirects
  - id: website-readme.md
    resource: website/README.md
    title: the build and the deploy
  - resource: website
generated:
  by: process:ktl-librarian
  at: "2027-01-01T13:49:38Z"
status: draft
verified:
  - by: process:ktl-librarian
    at: "2026-11-01T00:01:52Z"
---

# Documentation website

`website/` is the ktl-website site, a Hugo site served at `https://lmodel.github.io/collections`.[^site.toml] It shows:

- the README as its home page;
- the pages in `docs/`;
- a page per class, slot, enumeration and type of `src/collections/schema/collections.yaml`, written by LinkML's `gen-doc`, each also at `elements/<Name>/`;
- a page per concept of the bundle, with its trust label.[^website-readme.md]

`scripts/build.sh`, run in `website/`, writes the site to `dist/` with its search index and then checks every link between its pages. Hugo and Pagefind come from PyPI through uv, so the build needs bash, git and uv. `scripts/build.sh serve` serves the site at `http://localhost:1313/collections/` and rebuilds it as you edit.[^website-readme.md]

The redirects in `website/site.toml` keep the addresses of the retired mkdocs site of 2023, which served each class and slot at the site root: every class and every slot under its CO name, including `size` for `co_size`, leads to its generated page, except `index`, which the site's own index page would collide with. `Thing`, `PositiveInteger`, `types`, `collections` and their `/elements/` forms lead to the schema's index, and `about` leads to `docs/about.md`.[^site.toml]

[^site.toml]: website/site.toml, the site's address, title and redirects
[^website-readme.md]: website/README.md, the build and the deploy
