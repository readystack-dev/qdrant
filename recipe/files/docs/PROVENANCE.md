# Provenance — Qdrant (`v1.20.3-CE-ubuntu24.04-r2`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/qdrant/qdrant
- Revision built: `v1.20.3` (commit `0e7061a7ad2e0660ca7507ad154eb2e95e6f51c6`)
- Source tree: `63ac63da7b31670064d7983ab59f2208a30c061aac90f0e7ea1a45c09e112372` over 2772 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-rust`; base image `ubuntu:24.04`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- Not compiled here, shipped as upstream's prebuilt files: the web UI in /qdrant/static is upstream's prebuilt release https://github.com/qdrant/qdrant-web-ui/releases/download/v0.2.18/dist-qdrant.zip (sha256 `fdce24c04ec1…`)
- SOURCE_DATE_EPOCH: `1796335232` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/qdrant:v1.20.3-CE-ubuntu24.04-r2` — index digest `sha256:8429102eb338be8d1a3ee4147dddfcec39fae6d3b9aba3c881d67de0a86e19b6` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:af3d6038a3d404f5414f5e856d3a289d7c24f7aee78d6eb64411a7b4cc939e3f` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/qdrant:v1.20.3-CE-ubuntu24.04-r2`

## Pinned inputs, and why

- 27 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, language runtimes and toolchains 1, dependency versions readystack sets 11, files the vendor stage downloads 1, pins in the kit's dockerfiles 4, readystack's build engine 1, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-qdrant-v1.20.3-CE-ubuntu24.04-r2.trail.json`, published beside this archive and signed with the release key (`ReadyStack-qdrant-v1.20.3-CE-ubuntu24.04-r2.trail.json.sigstore`), and readable at https://readystack.dev/products/qdrant/trail/v1.20.3-CE-ubuntu24.04-r2.

