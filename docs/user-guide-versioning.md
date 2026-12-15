# Release-specific SKOPE guides

SKOPE uses CalVer. Match real app tags exactly: `vYYYY.MM`, with an optional
numeric release suffix such as `v2026.11.1`. Do not substitute SemVer labels or
turn a Git describe string into a release number.

## Update the current user guide with a coding agent

Use the copy button on the prompt below. Paste it into a coding agent opened
in this repository and replace the bracketed line with your edit.

```text
Update the current SKOPE user guide.

[Paste the section heading and your proposed wording here.]

Find the current guide through guide_latest_released in hugo.yaml. Edit that
version and preserve its section IDs. Keep my wording and scientific meaning.
Check units and recalculate numerical examples. For claims about app limits,
verify what production enforces and identify any approximate examples.
If the evidence conflicts with my text or a correction would change its
scientific meaning, pause before editing. Explain the discrepancy and
suggest wording I can review.

Follow the correction and validation instructions in docs/user-guide-versioning.md
and the commit guidance in AGENTS.md. Check the revised passage at both the
stable and versioned guide URLs in the rendered site. Make one local commit
and report the final wording, checks and commit ID. Leave publication to me.
```

## Reader URLs

- `/users-guide/` always renders the latest **published guide**, from one frozen
  release source. Existing anchors and `/skope-users-guide/` continue working.
- `/users-guide/v2023.10/` is the guide for the October 2023 release.
- `/users-guide/v2026.12/` is the current guide for the December 2026 release.
  The [app](https://github.com/openskope/skopeui/releases/tag/v2026.12) and
  [API](https://github.com/openskope/skope-api/releases/tag/v2026.12) releases
  were published on December 12, 2026, and passed QA in staging and production.
  The guide pins the tagged app commit, `c9fea417016fd705c8fc3c7ba9684cc7830db42d`.
  The former preview URL `/users-guide/next/` redirects to this guide.

On 2026-12-11 the production footer identified UI commit
`93921329e3ce39a4e92d934b38fd1a78e9358ea0`, an untagged descendant of
`v2026.11.1`. Its frozen guide uses `/users-guide/build-9392132/`.
For an untagged deployment, use a deployment entry keyed by the pinned commit.
A newer Git tag alone does not publish or approve a new guide.

A production PaleoCAR V3 annual precipitation request for 1900 with a 500 × 500
cell window centered near 36.8° N completed successfully and reported 250,000
cells over 171,695 km². A 501 × 500 window returned HTTP 422 and a maximum
of 250,000 cells. At 36° N a 30-arc-second cell covers about 0.69 km², giving
roughly 173,000 km² for the maximum window.

## Hugo and Docsy ownership

`hugo.yaml` is the guide catalog. Native Docsy `params.versions`, `version_menu`
and `version_menu_pagelinks` settings provide the version selector; additional
entry metadata pins the app commit, guide page and frozen content checksum.
`guide_latest_released` selects the released source to include at the stable URL.
There is no second hand-maintained version menu. Review the small adapter when
upgrading Docsy, alongside the existing navbar override.

The guide page's version notice calls Docsy's upstream
`navbar-version-selector.html`; the archive index embeds the same selector.
The global navbar stays consistent across guide and project pages. A small adapter resolves local Hugo pages to deployment-aware
URLs, since Docsy expects complete version URLs. The guide archive index uses
Docsy's `simple_list` option to avoid skipped heading levels in its default
summaries. The selector uses explicit guide URLs rather than appending the current
path: only the guide is versioned, not the entire project website. Older released guides use Docsy's upstream
`version-banner.html`; a guide-specific notice identifies the staging build.

`released-guide` uses Hugo's `RenderShortcodes` with Markdown shortcode notation.
This renders the release body once while retaining native section navigation.
The released body lives under `content/guide-versions/`; root content only selects
it. No app checkout, runtime fetch or app build is required by the website.

## Publishing a guide for a release

1. Verify the deployed app commit. Use its exact CalVer tag when available.
   For an untagged production build, use `build-<first seven commit characters>`
   as the version key and set `kind: deployment` in the catalog.
   Check selection/import, metadata, visualization, analysis, downloads, restore,
   responsive navigation, uncertainty caveats and scientific explanations.
2. Copy the reviewed guide into `content/guide-versions/<version>/index.md`, set its
   permanent URL to `/users-guide/<version>/`, and set `guide_version` to the version key.
   Update its title and remove completed draft-review notices. Retain established
   section IDs. Record actual screenshots under dated asset
   names; retain their staging/release provenance and map attribution.
3. Add a Docsy `params.versions` entry with the version key, full `app_revision`,
   permanent URL, `guide_page` and `content_sha256`. The checksum covers the
   Markdown body after front matter, with surrounding whitespace trimmed.
4. After guide review and production verification of the coordinated release,
   advance `guide_latest_released`. The stable URL now renders that frozen body.
   Old snapshot URLs keep their previous content. Update the preview entry for
   the next development build independently.
5. Run `make check`, a subpath render/site check, and desktop/mobile browser
   checks of the native dropdown, deep links and both release/preview content.
6. Keep app help links on the stable guide URL during release promotion. Put the
   exact snapshot URL in the release notes so readers can return to that version.
   If the app needs a version-specific help link, publish and verify the target
   guide before building the app candidate. See the coordinated release protocol
   in [AGENTS.md](../AGENTS.md#coordinated-skope-releases).

The stable entry point rejects preview pointers and release/page mismatches.
Frozen-content checks reject accidental edits to released guide bodies. A
necessary correction requires an explicit checksum update and an errata note
explaining it in Git; do not silently refresh an old screenshot in place.
Scientific changes require scientific review, independently of UI documentation.

The v2026.12 wording revision follows the explanatory style of the September
29, 2023 guide. It clarifies the map, analysis, and download instructions and
links the version notice to the app release notes.

Sources: [Docsy versioning](https://www.docsy.dev/docs/content/versioning/) and
[Hugo RenderShortcodes](https://gohugo.io/methods/page/rendershortcodes/).
