---
authorship:
  kind: seat
  process_generation: '1'
  public_key: Is32yTS3iG8TaOk6AwJDoTwlVCahZcLBogala3Dw6+I=
  signer: seat:01MB1P8KZ12P7N1NQAFG2QPV3E
created: 2026-12-29T23:07:00.357Z
created_by: seat:01MB1P8KZ12P7N1NQAFG2QPV3E
id: 01MB20X5N4DSGJD68G536J9V7Z
number: 1794292861629471
title: Verified Den workbook sources for Singularity 0.3.25
type: note
updated: 2026-12-29T23:07:00.357Z
updated_by: seat:01MB1P8KZ12P7N1NQAFG2QPV3E
provenance:
  digest: sha256:98af6d54dc7ab4d7581cc354ad8beeb020638295b8755ad39baece583ff3fa54
  frontmatter_digest: sha256:694f4bc3d04140825e9a10eb5edc47fed1ddd457f5032e48b0d302625279ebba
  signer: seat:01MB1P8KZ12P7N1NQAFG2QPV3E
  sig: wJI0vTTZ2hbyLcufkH/7+vv1uhOoe7sNwpYnVeAGLhkzZh9FaLtt2DwTPvkxJ8HqM6wYn6m9L9B0E2vV+zaeCA==
  log: bboxy://activity/index-93ad8c65834c983167272adcebd708d5016d7d1135673e1090720e78289f698a/12736
  event:
    id: 01MB20X603K9Q5QQBFADTB4A88
    sequence: 12736
    hash: ba794db65516224724eafda50b84aaf274a74ae5d40c78b4c4d5d195afbee19c
---
The [combined source](https://github.com/bboxy450/bboxy450-singularity/commit/754bf29d7978a9d1198d0aa7b473eac490f046c0) passed browser checks, the workbook example and the corpus link check. Native and Java parity held over 1,138 models and 48 crates. Lean proves that a ready dependency has the current revision in the workbook model. The model omits durable external effects.

- [Compile Den workbook dependency graphs](https://github.com/bboxy450/bboxy450-singularity/commit/b0b97ad62868ada38012f035fed1be9019049273) — `cargo nextest run -p bboxy450-den --lib` passed.
- [Execute verified workbook handoffs from Python](https://github.com/bboxy450/bboxy450-singularity/commit/3a6db5c2a2fdae3351360dcbd89c323542aef8d0) — `python3 -B scripts/test-workbook.py` passed.
- [Formalize verified handoff safety in TLA+ and Lean](https://github.com/bboxy450/bboxy450-singularity/commit/78a30b5fbf90b41383149b713c251c9f65543e29) — `make test-lean` passed.
- [Distill evidence into reusable Den principles](https://github.com/bboxy450/bboxy450-singularity/commit/4be564ee2be8e3a52244ad94352d29b8ec0a0671) — `python3 -B scripts/test-distill.py` passed.