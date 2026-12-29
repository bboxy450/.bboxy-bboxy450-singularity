---
authorship:
  kind: seat
  process_generation: '1'
  public_key: Is32yTS3iG8TaOk6AwJDoTwlVCahZcLBogala3Dw6+I=
  signer: seat:01MB1P8KZ12P7N1NQAFG2QPV3E
created: 2026-12-29T23:22:33.802Z
created_by: seat:01MB1P8KZ12P7N1NQAFG2QPV3E
id: 01MB21SMG2XS7TNFPD74FFGG74
number: 1794292861629481
title: Standalone Den 0.2.1 distribution evidence
type: note
updated: 2026-12-29T23:22:33.802Z
updated_by: seat:01MB1P8KZ12P7N1NQAFG2QPV3E
provenance:
  digest: sha256:d71674a7b6333ba99c70a5d7bbcf48e4cef81fd2e1d3dd71902b47dafa99352a
  frontmatter_digest: sha256:aa0102e2292d7aeebe269a8062bf1a0e7ac9ef01ed27283110b73e99d8886f1f
  signer: seat:01MB1P8KZ12P7N1NQAFG2QPV3E
  sig: wdULUSR56z1qzadL0k9y8s9rBdOKLJeQGX+OPq09ILLT+FfMubj1nEn0BBOXECSlivmgC+G/YcbG1X9+27I/Dw==
  log: bboxy://activity/index-93ad8c65834c983167272adcebd708d5016d7d1135673e1090720e78289f698a/12815
  event:
    id: 01MB21SNKSWQV8ZDDF6WKKVF9W
    sequence: 12815
    hash: e24f836014971d745968d5da9d8426b6692600441b4b99fe39eff7a6016cea81
---
[Den 0.2.1](https://github.com/bboxy450/bboxy450-den/releases/tag/v0.2.1) shipped from [the compiler and site change](https://github.com/bboxy450/bboxy450-singularity/commit/b9327cbbb6b144f307ef4cb168bd6016d5551f42). All four [builds](https://github.com/bboxy450/bboxy450-den/actions/runs/52634378071) passed. The published crate installed into an empty directory. The [Mac cask](https://github.com/bboxy450/homebrew-tap/commit/9a61813d166f5c70347a4abb29c1326b79872181) fetched the archive and the [host pod](https://github.com/bboxy450/bboxy450-den/commit/2d1467c97910f9c0fb7c26858a623fcc1b01ca95) passed an isolated install. At [the site](https://den.bboxy450.lol) Moon.den passes with two states and Broken.den fails with X601. The [app worker measurement](https://github.com/bboxy450/bboxy450-singularity/commit/f2e2ee2360fca5ce1dabfe6a83932b8e8e9866a6) passed admission for harness 24134446f1f8b70819c84093b4309bfdc83b55aa. This records admission only. The app release is separate.