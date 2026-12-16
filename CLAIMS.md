# PRI claims

Every figure published for PRI on https://www.vlaander.com/products/pri/, copied verbatim from the catalogue data of 2026-12-16.
Each one is labelled:

- **Measured by Vlaander**: produced by Vlaander from the source archive buyers receive, on the hardware recorded below. A licensee can rerun it after delivery; from the first attested run on, the result file is in `results/`.
- **Stated, not measured**: as given in the catalogue, not measured by Vlaander, and not a guarantee. Third-party or catalogue information is provided for general identification only and has not been independently verified by Vlaander. It is not a promise, warranty, representation or guarantee of present or future performance.

## Performance

- **API read latency, local server, 20 simultaneous users**: Median 6.3–9.7 ms for the stats, verify and pricing endpoints; p95 19–44 ms; p99 34 ms to 1.0 s (three runs, about 22 requests per second) (*Measured by Vlaander*)
- **Rate limit under the shipped load test**: 100 requests per 15 minutes per client address: run unchanged from one machine, the shipped load test was refused (429) after the first ~100 requests (*Measured by Vlaander*)

## Assurance

- **Tests**: Run by Vlaander from the delivered archive on 11 October 2026: backend 653 of 653 passing (Cloudflare Workers pool), agent 330 of 330, React app 63 of 63, Next.js website 166 of 170 (the 4 failures are pricing-constant tests that failed before and were left unchanged); tsc clean in all five TypeScript packages; the OpenNext build and a local preview of the English and Japanese pages succeeded. The SDKs have no tests. (*Measured by Vlaander*)
- **Test coverage**: Lines by package: backend 61.8%, agent 43.1%, React app 11.8%, website 10.5%; overall 28.5% (functions 30.2%, branches 29.3%) of each package's src, untested files included. From the project's own tests: 1,212 passing and 4 failing (the website pricing tests). Vitest with v8 coverage (istanbul for the backend, whose Workers test pool does not support v8), measured by Vlaander on the delivered archive, 16 November 2026. The two SDKs have no tests and are not counted (*Measured by Vlaander*)
- **Internal review**: Vlaander quality gate, 7 October 2026: 1 critical and 6 high findings, plus medium findings. Fixed in the delivered source (commit 1633cb5, 10 October 2026), each with a regression test: customer emails written permanently to Arweave; the stored cross-site-scripting sink in the website's articles; the deploy settings; an email recoverable from a file hash; non-atomic credit grants; markup accepted as a hash; an unvalidated transaction id in a payment API path; JSON-LD script injection; sign-out not revoking the token; the agent's auto-posting default, unauthenticated email webhook and contact-revealing beacon; unpinned CI actions and staging deploying to production; ignored idempotency keys; 1,000-value verification codes. Fixed earlier (8 October 2026): the critical payment flaw, cheaper-currency credit packs and the Node SDK hashing the wrong bytes. Fixed in the release of 11 October 2026 (merge commit cb2b570), with tests: W3, the website's Next.js 15.5.2 inside the December 2025 advisory range (moved to Next.js 16.3.8 on OpenNext, commits 5b67095 and 1c4c846); the 'unsafe-inline' scripts in the website CSP (per-request nonce, commit 00dbfc5); W6, flutterwave-react-v3 pulling in axios 0.21.4 and sending payment telemetry through a cors-anywhere proxy (replaced by a small checkout loader in the website and the React app, axios removed, commits 2b4b666 and c3ca61e). Open: incomplete Arweave verification, registration without a verified email, and the low findings. (*Measured by Vlaander*)
- **Third-party code**: None vendored. THIRD_PARTY_NOTICES.md lists every npm dependency in the five lockfiles with version and declared licence, and flags the LGPL, MPL, CC-BY and undeclared-licence items. (*Stated, not measured*)

Rows on the product page that carry no figure are descriptions and are not repeated here.

## How the measured figures were produced

- **Date**: 2026-10-11
- **Hardware**: AMD EPYC 7763, GitHub Codespace (shared Azure VM), 4 vCPU (2 cores), 15 GiB
- **Toolchain**: Node 24.21.0, npm 11.19.0, TypeScript 5.9.3; Vitest 2.1.9 with @cloudflare/vitest-pool-workers 0.5.41 (backend), Vitest 4.0.18 (agent, website), Vitest 1.6.1 (React app); Next.js 16.3.8, React 19.3.0, @opennextjs/cloudflare 1.20.10, Wrangler 4.149.0 (website); Python 3.14.2; Ubuntu 24.04
- **Source archive measured (SHA-256)**: `ff5aea7ecff9c6221aa7f23784d1b20d537c72e477f981ec1ca4f894ba06e70d`
- **Method**: The delivered source archive (commit cb2b570) was extracted into an empty directory. In each of the five npm packages, `npm ci`, then `tsc --noEmit`; then `vitest run` in the backend (Cloudflare Workers pool), the agent, the Next.js website and the React app. The Node SDK was type-checked and the Python SDK's modules parsed. The website was built with `opennextjs-cloudflare build` and served with `opennextjs-cloudflare preview`, and its English and Japanese home, pricing, use-case, developer, auth and verify pages, robots.txt and sitemap.xml were requested. Counts are the tests each runner reports. Packing the same commit twice gave a byte-identical archive. Performance (12 October 2026): prima-workers-backend from the same archive, run locally with wrangler dev --local (Node 24.21.0) on 2 CPUs; the archive's k6 load-test.js (k6 0.57.0, 2 CPUs, same machine: ramp to 20 virtual users over 90 s, GET health, stats, verify and pricing with 0.5 s pauses), once unchanged and three times with one change, a distinct CF-Connecting-IP per iteration so that the per-address rate limit is evaluated on every request but does not trip.

Notes:

- Measured on the archive above. The archive delivered since 21 October 2026 (SHA-256 43a7092473779d8853fbcaa9a930c8b10b85fa5e2bc9c8794ba43a258a121e76) was rebuilt from it with only its LICENSE file and the licence line of README.md rewritten for licensing; the code, tests and benchmark tools are byte-identical.
- The latency figures are from a local simulation of Cloudflare Workers (workerd, with local KV and Durable Objects), not from Cloudflare's network, and cover read endpoints only: the load test deliberately skips proof creation, which writes to Arweave and costs money. Throughput was set by the script's pauses (about 22 requests per second), not by the server.
- The health endpoint answered 200 but reported degraded, because its Arweave and Flutterwave checks had no credentials in this setup; it is left out of the figures above (median 33–37 ms, including those failed checks).
- To rerun the load test from one machine, give each request its own client address (CF-Connecting-IP) or raise the general rate limit on a test deployment; otherwise it measures the rate limiter.
- On the previous delivered archive (57af96b4…, commit 1633cb5, 10 October 2026) the same suites gave backend 653 of 653, agent 330 of 330, website 148 of 152 and React app 58 of 58. The added website and React app tests cover the OpenNext deploy configuration, the CSP nonce and the Flutterwave checkout loader.
- The 4 failing website tests check pricing constants. They failed before these fixes too and were deliberately left, because pricing is the operator's decision.
- The OpenNext build completed, and every page requested from the local preview returned 200 (English pages are served without a locale prefix; /en paths redirect to them). Each response carried a CSP with a fresh script nonce and no 'unsafe-inline' scripts, and every executable script tag carried the nonce.
- In the React app, `tsc -p tsconfig.node.json` (vite.config.ts only) reports a missing Node types package; the app's own `tsc` passes. This file is unchanged by the release.
- The SDKs have no test suites. The React app's Playwright tests were not run. Nothing was deployed and no Arweave, Flutterwave or Resend call was made; those integrations are exercised against mocks.
