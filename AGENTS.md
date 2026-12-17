# OpenSKOPE agent guidance

## Scope and decision hierarchy

This repository builds www.openskope.org. Follow the user's request, then the
README, Hugo configuration and authoritative sources, then this file. Keep changes
focused; preserve scientific meaning, publication metadata and published URLs.
Mention unrelated issues without fixing them unless requested. Canonical URLs
should match link labels in slug form; retain legacy WordPress paths as aliases.

## Authoritative sources

- `hugo.yaml`: configuration, menus, theme import and supported Hugo minimum
- `content/`: reviewed site content; prefer Markdown, retaining HTML where semantics, anchors or layout require it
- `static/`: local media and custom-domain declaration
- `go.mod` / `go.sum`: exact Docsy module
- `HUGO_VERSION` and `Dockerfile`: matching Hugo version and official image digest
- `package.json` / `package-lock.json`: frontend and Sass dependencies
- `packages/hugoautogen/`: generated workspace; regenerate with `make deps-pack`
- `docs/migration/`: source checksum, page/media mapping and import review evidence
- `data/fonts.json`, `assets/fonts/`, `static/fonts/`: pinned webfonts and licenses
- `shared/web/`: authoritative shared footer content, CSS and tokens; see [maintenance](docs/footer.md)
- `scripts/`, `Makefile`, `docker-compose.yml`: import, validation and container interface

The original WordPress XML is private migration input, ignored by Git, and must
remain unchanged. Import only published pages/posts: drafts, comments, author
records and WordPress configuration must not enter the public site. Do not copy
WordPress PHP or execute imported scripts. Re-import into a separate directory;
never overwrite reviewed content as part of routine builds.

## Invariants

- Run builds, imports, tests and dependency commands in the container via Make.
- Treat the Docker image as the toolchain; supply source through the Compose mount.
- Edit source, then regenerate; never hand-edit `public/`, `resources/_gen/`,
  `node_modules/`, lockfile entries or Hugo workspace metadata.
- Keep theme changes in targeted `layouts/` and `assets/scss/` overrides. Do not
  vendor Docsy or copy large upstream template blocks.
- Preserve subpath support with Hugo URL helpers and the `siteurl` shortcode.
- Retain `static -> static` if adding module mounts.
- Keep credentials, analytics keys and private export data out of commits and logs.
- Do not rewrite historical claims as current facts. Record uncertain source
  links, dated statements and unavailable media for human review.

## Shared content and styling

- The static website owns reusable, shareable project content and styling in
  `shared/web/`: acknowledgments, citation guidance/metadata, terms, and shared
  design tokens and CSS. Keep one editable source; do not maintain competing
  copies in the app. See [shared footer maintenance](docs/footer.md).
- `skopeui` consumes reviewed bundles pinned to full Git commit SHAs, with local
  checksums. Normal builds and browser rendering use local files, not a moving
  branch, the live website, or another repository's build output.
- The app owns application behavior: state, data interaction, dialogs, and consent
  enforcement. Share content and styles without coupling Vue/Vuetify to Hugo/Docsy.
- Keep dependencies one-way: website source to app bundle. This website must not
  import app source or require an app build to render its shared content.
- Update shared sources here, validate, commit, then advance the app's bundle pin
  through review. Adding shared files requires an explicit bundle-contract update.

## Authored content and provenance

The original private WordPress XML is the canonical migration source. Preserve
its checksum and the WordPress ID/URL mappings in `docs/migration/`; keep a durable
private backup of the XML rather than publishing it or duplicating page archives.
Preserve authored prose and intent. Do not summarize or silently rewrite it during
migration, styling, navigation or maintenance work. Formatting and mechanical
URL/media repairs may preserve intent; record them in the migration review.
Keep added navigation/context distinguishable from original prose. Later deliberate
revisions belong in `content/` and Git history, retaining their source mappings.
For new guides, news posts, and other website copy, follow the
[editorial guidance](docs/editorial-voice.md) drawn from the September 2023 user guide.

## Navigation

Keep the main menu thin: Use SKOPE, Data & tools, Research and About, plus the
application link. Individual pages are linked through those entry points and
search; use Docsy `toc_hide` to avoid a flat global catalog. Aggregate prototype
announcements and documentation through `content/news/`, retaining historical
context and published URLs. The home page reuses the main menu.

## Maintenance and validation

Follow [dependency upgrades](docs/dependency-upgrades.md) and the README. Choose
latest stable mutually compatible releases within scope, keep intentional exact
pins, and update Hugo's version/digest/minimum together. Use `make deps-docsy`,
`make deps-pack`, `make deps-lock` in the documented order.

For content, inspect affected pages and links. For import logic, run
`make content-test`. For layouts, dependencies and publishing, run `make check`,
then render once with a subpath `RENDER_BASE_URL` and run `make site-check`.
Review the home page, guide, media/downloads, search, navigation and mobile layout.
Never run `make render` during this Compose project's preview: stop it or use a
separate checkout. See README for port selection and recovery.

## Publication and questions

With repository Actions variable `PAGES_ENABLED=true`, pushes/merges to `main`
publish through GitHub Actions after validation. Until then, builds upload an
artifact and skip deployment for initial repository seeding. Feature
branch PRs build without deployment. Manual dispatch publishes only on `main`.
Do not push, publish, change DNS or activate repository settings without the
user's authorization. Ask before changing published URLs, scientific claims,
major dependency versions or resolving substantive content ambiguities.

## Coordinated SKOPE releases

Use this sequence when the UI and API ship as a pair. Routine compatible service
and dataset deployments can follow their own runbooks.

1. **Plan.** Name a release owner and use one release issue or PR as the record.
   Agree on the CalVer (`vYYYY.MM`, with a numeric patch suffix when needed),
   intended publication date, scope, QA owners, and rollback pair. Check both
   GitHub repositories for existing tags and releases before reserving a version.
2. **Prepare citations and the guide.** Update `shared/web/CITATION.cff` and run
   `make citation-sync`. Review names and ORCIDs, including Manuela Vanegas Ferro
   (`0000-0002-9165-0783`). Use the planned CalVer and publication date, link the
   matching UI release, and use a verified software concept DOI until a DOI is
   available for the exact version. Make the reviewed citation commit reachable
   on the canonical website remote before the UI imports it. Use a release-prep
   branch while the website's `main` would publish the draft. Preserve the
   pinned commit in `main` history or retain a durable remote ref if the PR is
   squash-merged or rebased. Prepare the guide on the branch and keep the
   current guide pointer on the public site.
3. **Freeze and qualify the candidate.** Follow the
   [API](https://github.com/openskope/skope-api/blob/main/AGENTS.md) and
   [UI](https://github.com/openskope/skopeui/blob/main/AGENTS.md) release steps.
   Record both full source SHAs, CI runs and attempts, runtime image identities,
   dataset release IDs, website bundle SHA, staging QA evidence, and rollback
   artifacts. Run staging QA against the merged revisions and artifacts chosen
   for promotion. Changes to source, images, or dataset pins require a fresh
   decision and validation of the affected checks against the new candidate.
4. **Promote and verify.** With deployment authorization, promote that candidate
   using the retained CI artifacts. Verify deployed revisions and run production
   smoke checks on the paired services. Record staging QA and production checks
   separately, with dates, results, and any approved exceptions. Stop publication
   on failure and use the recorded rollback procedure.
5. **Publish.** After sign-off and publication authorization, tag the exact
   production-verified commits and publish the paired GitHub releases with links
   to each other. If the version or publication date changes
   before tagging, update the citations, refresh the UI pin, and validate the
   replacement artifacts. Keep published tags fixed. Land metadata-only
   corrections as follow-ups or use a new patch release for corrected archives.
6. **Publish the guide.** Pin the verified UI tag's full SHA in `hugo.yaml`,
   verify the guide checksum, and advance `guide_latest_released`. Publish the
   guide and shared citation together. Check the stable and versioned guide URLs
   and the citation download, then link the guide snapshot from both release
   notes and the release record. Keep older guide snapshots available. See
   [guide versioning](docs/user-guide-versioning.md) and
   [shared web assets](docs/footer.md) for the mechanics.

## Commits and handoff

Use Conventional Commits with imperative subjects of at most 72 characters.
Explain non-obvious rationale and operational details in concise lowercase body
bullets. Keep this file policy-focused and link procedures instead of duplicating
them. For incomplete work, report changed files/versions, checks performed,
remaining uncertainty and concrete next steps. A local build is not deployment
or proof that notification delivery works.
