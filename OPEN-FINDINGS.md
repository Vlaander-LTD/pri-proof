# PRI open findings

Known bugs, open review findings and unmeasured claims, mirroring the "Scope and maturity" section of
https://www.vlaander.com/products/pri/#scope. Copied verbatim from the catalogue data of 2026-12-16.

## Maturity

The open findings from Vlaander's internal review are fixed in the delivered source (commit 1633cb5, 10 October 2026), each with a regression test. The public Arweave record no longer contains the registrant's email address, title or description, only keyed hashes whose key is kept in the deletable database and deleted on erasure. The article cross-site-scripting sink and the deploy settings are fixed. The release of 11 October 2026 (commit cb2b570) moves the website to Next.js 16.3.8 and React 19.3 on the OpenNext Cloudflare adapter, past the December 2025 Next.js advisory; removes 'unsafe-inline' scripts from its CSP; and replaces the flutterwave-react-v3 package, which pulled in axios 0.21.4 and sent payment telemetry through a third-party CORS proxy, with a small checkout loader. Still open: Arweave verification is incomplete, registration does not require a verified email, and 4 website pricing tests fail. Any deployment that wrote proofs with the earlier code has emails in those Arweave records permanently; the source you receive is not such a deployment.

## Pending (open)

- Open review findings: incomplete Arweave verification (data and owner can come from different gateways, no local signature check, no finality check); registration does not require a verified email; and the low findings.
- 4 website pricing-constant tests fail.
- Lookup by hash does not check the chain. Verification against Arweave returns 503 until the operator sets the service wallet address.
- Rebranding: primaevidence.com and Vlaander contact addresses must be replaced, and the legal pages rewritten.
- Live operation, scaling and any regulatory posture are the acquirer's responsibility.

## Claims not measured by Vlaander

- **Third-party code**: None vendored. THIRD_PARTY_NOTICES.md lists every npm dependency in the five lockfiles with version and declared licence, and flags the LGPL, MPL, CC-BY and undeclared-licence items. (*Stated, not measured*)

## Fuzzing per release

Fuzzing runs in the private source repository; only the summary is published here.

| Release | Date | Targets | Fuzz hours | Crashes | Notes |
|---|---|---|---|---|---|
| (none yet) | | | | | No release of this proof repository has been made. |

## How this list changes

A finding is removed only when the fix is in the archive buyers receive (new SHA-256 in `catalog.json`)
and, where it can be, a regression test is in `acceptance/`. Report a new one as described in `SECURITY.md`.
