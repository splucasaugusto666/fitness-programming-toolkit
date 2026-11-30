# Repository discoverability and evidence

FPTK is an offline Python toolkit for structural validation of strength-training
workout plans expressed as JSON, deterministic planned set/repetition summaries,
and streaming JSON-to-CSV exports. Its default branch also documents a versioned
JSON Schema and optional local AI tool/MCP interfaces.

GitHub repository search documentation:
https://docs.github.com/en/search-github/searching-on-github/searching-for-repositories

GitHub topics documentation:
https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/classifying-your-repository-with-topics

## Recommended GitHub About metadata

Description (apply through the repository's About settings):

> Offline Python workout plan validation, fitness JSON Schema, training volume analytics, CSV export and optional AI agent tools.

Topic candidates (apply only when each is still accurate):

`python`, `fitness`, `strength-training`, `workout-plans`,
`json-schema`, `data-validation`, `csv-export`, `gym-software`,
`fitness-data`, `streaming`, `mcp`.

The core is offline; the MCP functionality is optional and should not be
confused with an always-on hosted service. Repository metadata cannot be
changed by a documentation pull request; an authorized maintainer must edit
About and topics separately.

## Search intent and honest landing pages

| User intent / query | Existing documentation | Important boundary |
| --- | --- | --- |
| workout plan validation | [README](../README.md), [format](FORMAT.md) | Structural data validation, not workout prescription |
| fitness JSON Schema | [Versioned schema](../schemas/program-1.0.schema.json), [format](FORMAT.md) | Schema alone does not enforce every runtime invariant |
| training volume calculator Python | [Python API](API.md), [quick start](QUICKSTART.md) | Planned set/repetition counts, not physiological training load |
| workout JSON to CSV | [Quick start](QUICKSTART.md), [format](FORMAT.md) | Validate untrusted inputs; CSV formula-injection mitigation has limits |
| gym software integration | [Python API](API.md), [Português](pt-BR.md) | No direct import from proprietary fitness app formats |
| fitness MCP / AI tools | [AI integrations](AI_INTEGRATIONS.md) | Optional local interfaces; no hosted provider certification |
| workout interoperability | [Competitive baseline](COMPETITIVE_BASELINE.md) | Research direction, not a claim of universal compatibility |

Avoid unimplemented keywords or promises such as a full workout generator,
clinical training validation, native Hevy imports or verified vendor-native AI
integrations.

## Reproducible discovery measurement

1. Record UTC date, search interface, exact query and filter/sort selection
   before any change. A navigational search for the exact repository name is
   **not** a competitive ranking result.
2. Capture the first 20 results for each relevant repository search query.
   If FPTK is absent, record `not in first 20`; do not assign rank 21.
3. Record actual metadata (description/topics), commit SHA, release status and
   star/fork baseline with date. Preserve evidence URLs where available.
4. Change only accurate descriptions, topics, documentation or examples; do
   not manipulate stars, commit frequency, tags, forks or issue activity.
5. Re-run identical queries later, recognizing that indexing, popularity and
   other projects may change independently. Do not infer causation from a
   single before/after rank.
6. Keep traffic (visitors, clones, referring sites) separate from stars,
   forks, contributors and verified integrations. Do not invent inaccessible
   traffic data or claim a GitHub Trending placement without observation.

### Observed baseline — 2026-11-30

- Main revision when this documentation change was planned:
  `9d3f972490861811d7372a987ce7f0e1f8211f83`.
- Public repository API: description `null`, topics `[]`, one star, one fork.
- Repository search through the connected GitHub interface:
  `workout plan validation` and `fitness data schema` did not show FPTK
  among the first 20 results; `workout interoperability` returned another
  repository and did not show FPTK. These are observations of that interface,
  not proof of global ranking or search-volume data.
- Exact repository-name lookup found FPTK; this is not a competitive win.
- No search-position improvement has yet been measured.

## Quality gate

- Keep searchable claims aligned with implemented, verifiable behavior.
- Use executable synthetic examples for integration documentation.
- Document benchmark workloads, environments and negative findings.
- Do not infer GitHub's proprietary recommendation weights from observations.
- Never buy stars, seek reciprocal stars, automate spam or manufacture adoption.
- Judge success by genuine developer utility and verified integrations, not
  solely stars or a particular search rank.
