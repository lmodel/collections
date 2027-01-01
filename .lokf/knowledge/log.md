# Change Log

## 2027-01-01

* **Changed**: the validate job now also checks run records under `runs/` with `scripts/knowledge-runs.py check`, and the KTL sidecar pin is named as v0.80.0 (`.lokf/pyproject.toml`), not the stale v0.59.0.
* **Changed**: Knowledge Release's `pack` job also writes an evidence table of each concept's `generated` and `verified` events, which the concept now names beside the schema copy and the bundle zip.
* **Changed**: `knowledge-sync.yaml` now runs daily at 04:10 UTC (`cron: "10 4 * * *"`), not only on Mondays.
* **Changed**: `website/site.toml` now redirects every class and slot address of the retired mkdocs site, not just four `/elements/` addresses; the concept's list of redirects follows.
* **Changed**: the adapt copy's notes now say `lokf adapt` dropped `iri` for LOKF's own identifier slot, which the concept did not state.
* **Rewrite**: the workflow now runs six jobs, not four - `apply` separates from `publish`, and `record`/`keep` write a run record to the `knowledge-run-records` branch - and fires daily at 05:17 UTC on the repository's own weekday, gated by `KNOWLEDGE_LIBRARIAN_DAY`, rather than only Mondays at 05:00 UTC; the skill pin is `.lokf/pyproject.toml`'s `ktl` version, not a `TRUST_LADDER_SKILLS_REF` of v0.59.0.

## 2026-11-15

* **Changed**: sources and text follow the move of `.github/release` to `.release`.
* **Changed**: The concepts that state the project's Python floor or its test matrix say 3.11, since the project no longer supports Python 3.10.
* **Changed**: The documentation website and the security policy describe the Hugo build that replaced the Astro one.
* **Changed**: The concepts that cite the knowledge website describe the Hugo site that replaced the Astro one, set by `website/site.toml`.

## 2026-11-06

* **Changed**: `lokf.yaml` and `collections.yaml` moved into `.lokf/schema/`, where KTL v0.62.0 keeps a sidecar's schema files, and the concepts that name them follow.

## 2026-11-01

* **Changed**: Scope and rules now gives monotonic inheritance as the reason the single-valued narrower-property axioms are left out, as the README and docs/about.md now say.
* **Changed**: Validate data now states its link to Scope and rules as a typed reference, so the graph draws it.
* **Changed**: Knowledge Website now states its link to the documentation website as a typed reference.
* **Changed**: Upstream watch now states its link to Update the upstream pins as a typed reference.
* **Changed**: Collection now links to the schema concept and to the element, bag and item terms, and says that an element is a `CoElement` and which classes CO's alignment matches it with.
* **Changed**: Bag now links to the schema concept and to the collection, item and list terms.
* **Changed**: List now links to the schema concept and to the bag and item terms, and names the transitive forms and the schema.org mappings.
* **Changed**: Item now links to the schema concept and to the bag, element and list terms, and says that what it wraps is a `CoElement`.
* **Added**: Element, the schema's `CoElement`, from `src/collections/schema/collections.yaml` and `docs/about.md`.
* **Added**: Copy of CO's alignment file, from `src/collections/schema/upstream/alignment.owl`, NOTICE and the tests.
* **Changed**: the schema concept now counts seven classes with `CoElement`, gives the mappings from CO's alignment, the stated inverses, narrower slots and path rules, and the two adapt roots, and links to the alignment copy and the two explanations.
* **Changed**: Scope and rules now says what `CoElement` adds, that the mappings come from CO's alignment file and schema.org, and that only the SWRL rules, the single-valued narrower-property axioms and the examples are left out.
* **Changed**: Names and IRIs now says that `CoElement` has an IRI of the schema's own, that the generated ontology describes CO's IRIs, and that the three renamed terms carry CO's names as aliases.
* **Changed**: Generated artefacts now says that gen-owl writes the ontology under CO's IRIs, as `config.public.mk` and `.linkml/generators.yaml` set it.
* **Changed**: Tests and example data now counts 13 examples and 12 counter-examples, with the `CoElement` pair, and names the check of the mappings against CO's alignment file.
* **Changed**: Licence and attribution now names the copied alignment file, which NOTICE puts under the same terms as CO's OWL file.
* **Changed**: The Collections Ontology reference now says that the repository copies CO's alignment file as well as its OWL file.
* **Changed**: the source map now names CO's alignment file and its concept, and counts five glossary terms.

## 2026-10-31

* **Changed**: the README now says `uco_co` keeps the same names but `index`, which is `co_index` here, and the schema gives its naming reasons in the header notes.
* **Prose**: reworded 7 concept bodies in plain English. No fact, link, number or frontmatter changed.
* **Changed**: NOTICE now says the copied OWL file falls under CO's code licence, Apache-2.0, and that CC BY 3.0 covers CO's other content.
* **Changed**: SECURITY.md now says the watch's token can also write issues, and that the watch follows a redirect only to GitHub.
* **Changed**: `tests/data/valid/` now holds 12 examples, two of them lists whose items are written only as a first, a last or a next item.
* **Prose**: reworded 11 concept bodies in plain English. No fact, link, number or frontmatter changed.
* **Added**: collections LinkML schema, from `src/collections/schema/collections.yaml` and its adapt copy.
* **Added**: Copy of CO's OWL file, from `src/collections/schema/upstream/collections.owl` and NOTICE.
* **Added**: Generated artefacts, from the justfile, `.linkml/generators.yaml` and `config.public.mk`.
* **Added**: Tests and example data, from `tests/`.
* **Added**: The Collections Ontology (CO) 2.0, from its repository, its paper's record and its Google Code archive.
* **Added**: Collection, from the schema.
* **Added**: Bag, from the schema.
* **Added**: List, from the schema.
* **Added**: Item, from the schema.
* **Added**: Names and IRIs, from `docs/about.md`, the README and the schema's comments.
* **Added**: Scope and rules, from `docs/index.md`, `docs/about.md` and the README.
* **Added**: Regenerate and test, from CONTRIBUTING.md and the justfile.
* **Added**: Validate data, from `docs/index.md`.
* **Added**: Update the upstream pins, from the watch script.
* **Added**: Release, from CONTRIBUTING.md, `.releaserc.json` and CHANGELOG.md.
* **Added**: Licence and attribution, from NOTICE and the README.
* **Added**: Security policy, from SECURITY.md and the Dependabot settings.
* **Added**: AI covenant, from AI_COVENANT.md.
* **Added**: Documentation website, from `website/site.config.mjs` and `website/README.md`.
* **Added**: Build and test (main.yaml).
* **Added**: Lint & docs (lint-and-docs.yaml).
* **Added**: Upstream watch (upstream-watch.yaml).
* **Added**: Semantic release (semantic-release.yml).
* **Added**: Knowledge website (knowledge-website.yaml).
* **Added**: Knowledge Registrar (knowledge-registrar.yaml).
* **Added**: Knowledge Librarian (knowledge-librarian.yaml).
* **Added**: Knowledge Release (knowledge-release.yaml).
* **Added**: Knowledge sync (knowledge-sync.yaml).
* **Added**: Knowledge sources map, with each source, what it yields and how to re-check it.
* **Removal**: the sidecar's example service A, which the real concepts replace.
* **Removal**: the sidecar's example service B, which the real concepts replace.
* **Initialization**: Scaffolded the LOKF bundle for collections with placeholder
  services. Real concepts to follow.
