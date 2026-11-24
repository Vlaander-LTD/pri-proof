# PRI: Prima Evidence — Source Code

Source code for a proof-of-authorship web service: files are hashed in the browser, the hash is recorded on Arweave, and a Cloudflare Workers backend handles accounts, Flutterwave payments and an admin console.

> **Maturity.** The open findings from Vlaander's internal review are fixed in the delivered source (commit 1633cb5, 10 October 2026), each with a regression test. The public Arweave record no longer contains the registrant's email address, title or description, only keyed hashes whose key is kept in the deletable database and deleted on erasure. The article cross-site-scripting sink and the deploy settings are fixed. The release of 11 October 2026 (commit cb2b570) moves the website to Next.js 16.3.8 and React 19.3 on the OpenNext Cloudflare adapter, past the December 2025 Next.js advisory; removes 'unsafe-inline' scripts from its CSP; and replaces the flutterwave-react-v3 package, which pulled in axios 0.21.4 and sent payment telemetry through a third-party CORS proxy, with a small checkout loader. Still open: Arweave verification is incomplete, registration does not require a verified email, and 4 website pricing tests fail. Any deployment that wrote proofs with the earlier code has emails in those Arweave records permanently; the source you receive is not such a deployment.

**Status:** Available
**Licence and price:** https://www.vlaander.com/products/pri/ ("License this")
**Source archive SHA-256 (what a licensee receives):** `43a7092473779d8853fbcaa9a930c8b10b85fa5e2bc9c8794ba43a258a121e76`

## What this engine is

The engine's description on vlaander.com, copied verbatim (catalogue data of 2026-11-19):

Prima Evidence records that a file existed at a point in time. The browser computes the file's SHA-256 hash with the Web Crypto API, so the file itself is not uploaded. When a proof is confirmed (paid, from a credit balance or as a free trial), the backend writes a JSON record to Arweave holding the hash, the proof id, a timestamp and keyed hashes (HMAC-SHA256) of the registrant's email and of any title or description. The key is random per proof and kept only in the backend's own store, which can be erased. It uses the Irys bundler first and falls back to a direct Arweave transaction.

The source has six packages. The backend is a Cloudflare Worker built with Hono, using KV, four Durable Objects, a queue for Arweave uploads and a five-minute cron. There are two web front ends: a React 18 and Vite app with a user dashboard and admin pages, and a Next.js 16 website (React 19, deployed to Cloudflare Workers with the OpenNext adapter) in English and Japanese. There are Node and Python client SDKs. There is also a marketing-automation worker (prima-agent) that uses the Anthropic API, X and Resend.

It ships with the Prima Evidence brand. The code references the primaevidence.com domain throughout, and the website and agent carry Vlaander contact addresses. A buyer running it under its own name must replace these and rewrite the legal pages.

## What is public here, and what is not

| Public in this repository (Apache-2.0, see `LICENSE`) | Not public |
|---|---|
| Interfaces: declarations only (`interfaces/`) | The engine's source code |
| The black-box acceptance suite (`acceptance/`) | Build logs from the sealed source |
| The benchmark harness, workloads and result schema (`bench/`) | Debug symbols |
| Attested benchmark results, one file per run (`results/`) | |
| The workflows that build, test, benchmark and scan (`.github/`) | |
| Every claim, labelled measured or stated (`CLAIMS.md`) | |
| Known bugs and unmeasured claims (`OPEN-FINDINGS.md`) | |

The source code is delivered under a commercial Licence Agreement, after payment and business
verification, as an archive whose SHA-256 is pinned above, in [catalog.json](https://www.vlaander.com/catalog.json) and in
Schedule 1 of the Licence Agreement. The Apache-2.0 licence covers only the files in this repository.

## How to verify before you buy

PRI is a TypeScript web service, so there is no evaluation image. Vlaander runs a hosted
evaluation sandbox from the sealed source instead; ask for access at sales@vlaander.com. The sandbox is reset
and its data deleted after the evaluation period. The acceptance suite in `acceptance/` runs against it:

```bash
ACCEPTANCE_BASE_URL=<sandbox URL you were given> ./acceptance/run.sh
gh attestation verify results/<date>-bench.json -R Vlaander-LTD/pri-proof
```

Each release carries a diligence pack as release assets: the SPDX SBOM of this repository, the latest
attested results, `OPEN-FINDINGS.md`, and a link to the current Licence Agreement. Every asset is attested.

After purchase, check the archive you receive:

```bash
sha256sum PRI.tar.gz   # must equal source_sha256 in catalog.json and in the attested run
```

## Claims and findings

- [`CLAIMS.md`](CLAIMS.md): every published figure, labelled "Measured by Vlaander" or "Stated, not measured".
- [`OPEN-FINDINGS.md`](OPEN-FINDINGS.md): known bugs, open review findings and unmeasured claims, dated.
- The product page is the reference: https://www.vlaander.com/products/pri/. If this repository and the product page disagree, the product page is newer; please report the difference.

## Security

See [`SECURITY.md`](SECURITY.md). Do not report vulnerabilities in public issues.

---

Vlaander LTD, RC 8298878, Federal Republic of Nigeria. Rendered from the Vlaander catalogue by `apps/web/scripts/new-proof-repo.ts` in Vlaander-Shop; edit the catalogue there, not this file.
