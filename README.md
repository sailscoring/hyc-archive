# HYC results → Sail Scoring

A maintained **capture** of Howth Yacht Club's published results site, and the
**as-published ingest pipeline** that feeds that history into
[Sail Scoring](https://app.sailscoring.ie) — kept out of the app repo, where
`reference/data/` is for small illustrative fixtures.

It is the HYC counterpart of the sibling [`dbsc-archive`](https://github.com/sailscoring/dbsc-archive)
and [`iodai-archive`](https://github.com/sailscoring/iodai-archive) repos, and
the first archive built natively on the **as-published** model (app ADR-010,
`docs/design/decisions/010-as-published-archives.md`): the originally-published
results are ingested and displayed faithfully — structured ranks plus verbatim
display cells — never re-scored.

> 📋 **[CLARIFICATIONS.md](CLARIFICATIONS.md)** — known coverage gaps and
> approximations between the archive and the original published record.

## Why

The payoff is the **cross-series identity and ranking** work on the Sail Scoring
horizon (`docs/design/horizon.md` in the app repo — the competitor-identity
spine, the workspace season ladder, the per-competitor multi-year career-arc
page). Those features only come alive with *years of real history* in one
workspace, and HYC's multi-season club racing — Howth 17s, Puppeteers, Squibs,
cruisers under HPH/IRC, dinghies — is exactly that fuel.

It also keeps a bulky scraped corpus (~70 MB of published HTML and PDFs) out of
the app repo.

## What's here

```
scripts/
  emit-as-published-config.ts  admin CSVs + capture → as-published.config.json
  admin/                  hyc.ie admin scrapers (the capture tooling, from reshyc)
sources/
  reshyc/                 the published results-site capture (see SOURCES.md)
    results.hyc.ie/reshyc/  the FTP-site backup, seasons 2011–2026
    admin/                  per-year (event, class) → page catalogues, with the
                            display names the club published under
    summaries/              yearly prize-winner summary PDFs, 1996–
published/                what the club publishes on Sail Scoring, mirrored daily
                          by mirror-published.yml (its first run creates it)
Makefile                  the capture targets: backup / admin-backup / summaries-backup
as-published.config.json  generated ingest config (committed; input to the app's
                          archive-generate)
as-published-skips.json   series the archive-kit can't ingest yet, with reasons
                          (empty since app #355)
as-published-race-results.json  one-off events published as a race result, not
                          a series table (app #347) — curated, see CLARIFICATIONS
as-published-race-sections.json  race-only pages whose race tables are several
                          fleets, not several races (app #355) — curated
as-published-display-only.json  pages re-presenting racing another page of the
                          same event already carries (app #363) — curated
.github/workflows/
  backup-ftp.yml          daily FTP-site capture → PR → auto-merge
  backup-admin.yml        daily admin-DB capture → PR → auto-merge
  backup-summaries.yml    on-demand summaries capture → PR → auto-merge
  as-published.yml        emit → generate → push to the hyc workspace
  mirror-published.yml    daily copy of the workspace's publications → PR →
                          auto-merge (the app's reusable workflow)
```

The capture automation moved here from [`markmc/reshyc`](https://github.com/markmc/reshyc)
(which pre-dates Sail Scoring); the origin repo retains the pre-2026 history.

## The pipeline

1. **Capture** — daily workflows mirror the FTP results site and the admin DB
   into `sources/reshyc/` (verbatim, third-party, never edited).
2. **Emit** — `pnpm emit-as-published` joins the admin catalogues (display
   names) to the captured pages: one as-published series per (year, club/open,
   event), one fleet page per class at `/p/hyc/{year}/{event}/{class}`, with
   deterministic UUIDv5 series ids that can never re-mint. Coverage gaps are
   reported, never papered over. The URL shape is the app's publication tree
   (app ADR-011): each year slug is a season folder — the public workspace
   index shows the current season expanded, earlier ones collapsed, split
   Open Events / Club Racing — each event segment resolves to its own folder
   index, and every page carries the navigation cascade (season → event →
   class). Where title-casing the event segment would mangle the club's own
   name ("1720's Easterns", "Tue + Sat Series 1"), the config pins a
   `folders` label with the admin DB's display name, re-asserted on every
   ingest like the slugs.
3. **Ingest** — CI checks out the app repo, runs `pnpm archive-generate` over
   the config (parsing the Sailwave HTML), and pushes the documents with
   `pnpm cli as-published push … --workspace hyc`, authenticated by a
   workspace- and capability-scoped archivist token. Ingest is idempotent —
   unchanged documents are no-ops by content hash. **Armed**: every change to
   `main` re-ingests, including the backups' automated merges.

The other direction is the **mirror**: a daily job copies what the club
publishes on Sail Scoring (each page as stored, and its `.sailscoring.json`
data file) into `published/`, laid out as below `/p/hyc/`, with a
`manifest.json` of every publication. It leaves out the as-published series,
whose source is already here, and keeps the files of anything later taken
down. It is a record, never ingest input, which is why it isn't under
`sources/`. The FTP capture carries on beside it. The app's
`docs/design/as-published-archives.md` describes the job.

Currently: **429 series / 1,578 fleet pages / ~21,200 competitor rows** across
2013–2025 plus the finished 2026 club series and open events emit and generate
cleanly; see
[CLARIFICATIONS.md](CLARIFICATIONS.md) for what doesn't (and why).

## Relationship to the app repo

This repo assumes the sibling app checkout exists at `../sailscoring`. Two
things deliberately stay **in the app**, next to the code they document:

- the **Sailwave importer behaviour** reference
  (`../sailscoring/docs/notes/sailwave/import-behaviour.md`) — it documents
  shipped behaviour of `lib/sailwave-import.ts`;
- the **NHC1 reverse-engineering** write-up
  (`../sailscoring/docs/notes/sailwave/nhc1-reverse-engineering.md`) — distilled
  docs. Its sources (HYC's NHC1 spreadsheet and the reverse-engineering script)
  were in `2026-club-racing/` here, removed in 2026-11; restore them from git
  history if they're needed again.

The as-published toolkit (parsers, generator, ingest client) lives in the app's
`lib/archive-kit/` and is driven from here via config.

## Status

- ✅ Reference data + reshyc capture vendored (this extraction, app issue #233).
- ✅ Capture automation (FTP, admin DB, summaries) moved here from reshyc.
- ✅ As-published config emission + clean `archive-generate` run over 2013–2025
  and the finished 2026 club series.
- ✅ Ingest armed: the archivist token and CI secrets are configured, and
  every change to `main` re-ingests — human pushes directly, and the daily
  backups by dispatching `as-published` after they merge (a `GITHUB_TOKEN`
  merge fires no `push` event; until 2026-11 that left ingest silent after
  every automated capture since early August).
- ⬜ Extend coverage: single-race pages (the skip-list); the ~1,170 captured
  pages the admin catalogue never linked (all of 2011–2014 plus later
  revision/overall pages), which need display names sourced some other way;
  the identity manifest; prize-winner (summaries/) data — mirror
  dbsc-archive's `yearbook/`. Nothing extra is needed to draft it: 12,874 of
  this corpus's 20,662 rows leave the club blank because members were assumed,
  and the app's matcher reads that shape for itself — where most rows state no
  club, a blank means the club's own members rather than "unknown" (app #356).
  On this corpus that takes the draft from 6,312 clusters and 4,199 review
  suggestions to 5,714 and 1,019.
- ✅ 2026 as-published: every finished event the club published from
  Sailwave — all three series of each club racing group (the dinghies sailed
  two), the Tuesday Puppeteer Overall, and ten open events: Fireball
  Nationals, Dinghy F'bite Spring, Brass Monkeys, New Year's Day Dinghies,
  Round the Island, Fingal Cruiser Challenge, Howth 17 Nationals, and the
  Lambay, Gibney and Double-Handed races — emit and generate cleanly
  alongside 2013–2025. The season's other events were scored in Sail Scoring
  itself and are live series in the workspace, not archive entries (see
  CLARIFICATIONS, "2026 season").
- ⬜ Add to `CURRENT_SEASON_EVENTS` as it finishes: Brass Monkeys – Winter
  (racing since November).
- ✅ The 2026 club-racing blocked demo (full-fidelity sub-series built from
  the club's `.blw` files, imported under a separate `manage-series` key, app
  #370) is withdrawn: 2026 club racing is as-published only, like every other
  season, and the archivist key is the only credential that writes to the
  workspace.

## Licensing

Our own code and derived artifacts are MIT ([`LICENSE`](LICENSE)); normalised
data we produce is CC0 ([`LICENSE-DATA`](LICENSE-DATA)). The verbatim captured
pages and PDFs under `sources/reshyc/`, and the club's published results under
`published/`, are third-party HYC output, kept for reproducibility and not
relicensed.
