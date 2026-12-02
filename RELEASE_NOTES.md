# Qdrant v1.20.3 — ReadyStack release `v1.20.3-CE-ubuntu24.04-r1`

Generated 2026-12-02 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/qdrant:v1.20.3-CE-ubuntu24.04-r1` (linux/amd64). Index digest `sha256:49ceb450fb2d5e2c09cff45e137c2aedf40716e1ba339b7729300e3f9c66436e` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:9a2ed210456d8806492087e15349c5838bd615573ab44abf23c7293590d3b6f2` [`TARGET_DIGEST.txt`].
- **Upstream:** Qdrant v1.20.3 built from source at `v1.20.3` of https://github.com/qdrant/qdrant (the web UI in /qdrant/static is upstream's prebuilt release https://github.com/qdrant/qdrant-web-ui/releases/download/v0.2.18/dist-qdrant.zip (sha256 `fdce24c04ec1…`)) — upstream notes: https://github.com/qdrant/qdrant/releases/tag/v1.20.3 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `qdrant`.
- **Build:** `source-rebuild-rust`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v1.20.2-CE-ubuntu24.04-r3`.

## What changed in this release

- Upstream version v1.20.2 → v1.20.3.
- This release moves Qdrant from 1.20.2 to 1.20.3, a newer release of upstream's 1.20.x line. Upstream's release notes list what changed: https://github.com/qdrant/qdrant/releases/tag/v1.20.3

## Security status at release (measured 2026-12-02)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `qdrant` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/qdrant:v1.20.3-CE-ubuntu24.04-r1` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** Without QDRANT__SERVICE__API_KEY, anyone who reaches ports 6333/6334 can read, change and delete all collections, including through the dashboard. Set an API key, or keep the ports on a private network.
- **Before exposing this service:** Traffic is plain HTTP/gRPC unless you enable TLS (QDRANT__SERVICE__ENABLE_TLS=true with QDRANT__TLS__CERT and QDRANT__TLS__KEY); an API key crosses the network in clear text without it.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:9a2ed210456d8806492087e15349c5838bd615573ab44abf23c7293590d3b6f2`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 3 of 3 use cases passed (3 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /healthz` (200), `GET /collections` (200), `GET /dashboard/` (200); the suite checks nothing else.

## Known issues

- **high** (upstream): Unauthenticated access by default [`RSD-qdrant-f62ceca32d`]

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/qdrant:v1.20.3-CE-ubuntu24.04-r1
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

