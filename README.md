# QRNG Coherence Checker

Standalone multi-source QRNG coherence checker. It fetches real quantum random numbers from multiple public sources, in parallel, and compares them for coherence and for alignment with the user. Nothing is generated or simulated locally.

Live site: https://alistair-atrus.github.io/qrng-coherence-checker/

## Sources

| Source | What it is | Key needed | Status, 2026-12-13 |
|---|---|---|---|
| ANU Quantum Numbers (AQN) | Quantum vacuum fluctuations, measured live in Canberra, on-demand, private per request | No — optional fallback | Live, fresh. Fetched first via a Cloudflare Worker proxy the owner controls (`https://anu-qrng-proxy.alistairatrus.workers.dev/anu`, CORS open, fixed ANU upstream, ANU key held as a Cloudflare secret, draw validated as success:true + 64 uint8 values), labelled "via Worker". No key needs pasting when the Worker is live. A pasted key still works as a direct fallback if the Worker is down. Free tier: 100 requests per calendar month, no AWS account required — the Worker does not raise that quota. |
| LfDR.de | ID Quantique Quantis hardware, Germany — on-demand photon-detection draws, 64 bytes HEX per draw | No | Live, fresh. Fetched first via a Cloudflare Worker proxy the owner controls (`https://lfdr-qrng-proxy.alistairatrus.workers.dev/lfdr`, CORS open, fixed LfDR upstream, qrn validated as 128 hex chars), labelled "via Worker". Direct fetch is CORS-blocked (ACAO: lfdr.de only), so direct and the public relays (allorigins, codetabs) are fallbacks after the Worker. If all routes fail it shows Blocked / relay-only, never faked. Counted in Stouffer when fresh. |
| NQSN Beacon (Singapore) | NIST Beacon 2.0 format, chain 1, 512 bits per pulse, one pulse per minute — S-Fifteen vacuum-fluctuation QRNGs, run by NQSN / Centre for Quantum Technologies, NUS | No | Live, fresh. Fetched first via a Cloudflare Worker proxy the owner controls (`https://nqsn-qrng-proxy.alistairatrus.workers.dev/nqsn`, CORS open, fixed NQSN upstream, pulse validated as integer pulseIndex + 128-hex localRandomValue), labelled "via Worker". Direct fetch and the public relays (allorigins, codetabs) are fallbacks after the Worker. **A beacon, not on-demand per user — everyone gets the same pulse for that minute.** Pulses older than 2 minutes are flagged stale and excluded from Stouffer, never trusted silently. If all routes fail it shows Blocked / relay-only, never faked. Counted in Stouffer when fresh. |
| QbitSeed | IBM Quantum Heron QPU topping up an entropy reservoir — pool-served, not a per-request live draw — with an Ed25519-signed certificate per draw | No — key held as a Cloudflare secret on the Worker | Live, fresh. Fetched via a Cloudflare Worker proxy the owner controls (`https://qbitseed-qrng-proxy.alistairatrus.workers.dev/qbitseed`, CORS open, fixed QbitSeed upstream, draw validated as source ibm_quantum + 128-hex data_hex), labelled "via Worker". Worker-only: the live API needs a Bearer key, so there is no direct or relay fallback. **Only draws whose source field reads ibm_quantum are scored** — a simulated or classical_failover draw is rejected and excluded, never counted as quantum. Free tier: 150 requests/month, one draw per request. Counted in Stouffer when fresh. |
| NIST Randomness Beacon — chain 2 | NIST Beacon 2.0, chain 2, 512 bits per pulse, one pulse per minute, public, no key | No | Live, fresh. Re-added in v0.5.0 after resuming on 2026-12-02 following a stall of about six days (removed in v0.2.2). Fetched direct first — NIST sends CORS `*`, so no Worker is needed — with the public relays (allorigins, codetabs) as fallback. **A beacon, not on-demand per user — everyone gets the same pulse for that minute.** Pulses older than 2 minutes are flagged stale and excluded from Stouffer, never trusted silently. If all routes fail it shows Blocked / relay-only, never faked. Counted in Stouffer when fresh. |
| Qrypt — Atlas (EaaS) | Qrypt Entropy-as-a-Service, Atlas QRNG (Oak Ridge National Laboratory lineage, four quantum sources XOR-combined, NIST SP 800-90B ESV validated) — 1 KiB per request, of which the checker scores the first 64 bytes | No — key held as a Cloudflare secret on the Worker | Live, fresh. Added in v0.6.0. Fetched via a Cloudflare Worker proxy the owner controls (`https://qrypt-qrng-proxy.alistairatrus.workers.dev/qrypt`, CORS open, fixed Qrypt upstream, draw validated as source qrypt_atlas + 128-hex data_hex), labelled "via Worker". Worker-only: the EaaS API needs a Bearer key, so there is no direct or relay fallback. **Only draws whose source field reads qrypt_atlas are scored** — any other source value is rejected and excluded, never counted as quantum. **Whether the EaaS endpoint is a per-request live draw or a pool is not yet established, so Qrypt is labelled Atlas and is not called a live draw.** Free tier: 10 MB/month, 1,000 requests/day, one draw per request. Counted in Stouffer when fresh. |
| Cisco Outshift — pre-generated contrast | Cisco Outshift QRNG (vacuum-fluctuation hardware) — **pre-generated, not a live draw**: Cisco's own offer description states the numbers are pre-generated and served from a stored list, not generated on demand | No — key held as a Cloudflare secret on the Worker | Live, verified 2026-12-13. Added in v0.7.0. Fetched via a Cloudflare Worker proxy the owner controls (`https://outshift-qrng-proxy.alistairatrus.workers.dev/outshift`, CORS open, fixed Outshift upstream, draw validated as source outshift_pregen + 128-hex data_hex), labelled "via Worker". Worker-only: the API needs a key, so there is no direct or relay fallback. **Only draws whose source field reads outshift_pregen are scored.** Evaluation tier: 100,000 bits/day. **Pre-generated contrast pair:** scored on its own and combined only with QCi in the contrast readout — never entered into the main Stouffer combination, which stays over the original six sources. |
| QCi uQRNG — pre-generated contrast | Quantum Computing Inc. uQRNG (photonic chip) — **pre-generated, not a live draw**: QCi's API serves numbers from a cache of photonic uQRNG output, deleted after use | No — token held as a Cloudflare secret on the Worker | Live, verified 2026-12-13 (auth returned 401 from 2026-12-03 until it resolved on QCi's side). Added in v0.7.0. Fetched via a Cloudflare Worker proxy the owner controls (`https://qci-qrng-proxy.alistairatrus.workers.dev/qci`, CORS open, fixed QCi upstream, draw validated as source qci + 128-hex data_hex), labelled "via Worker". Worker-only: the API needs a token, so there is no direct or relay fallback. **Only draws whose source field reads qci are scored.** **Pre-generated contrast pair:** scored on its own and combined only with Outshift in the contrast readout — never entered into the main Stouffer combination, which stays over the original six sources. |
| DRAND — control | Distributed BLS threshold beacon, api.drand.sh/public/latest, signed, fresh ~30s rounds | No | Live, CORS open. **Non-quantum control, not a QRNG.** Scored for z only, never entered into Stouffer. Contrast: quantum sources together + DRAND flat strengthens a coherence claim; all moving together points at a shared artefact. |
| GCP 2.0 — global netvar | Coherence readout from the Global Consciousness Project 2.0 network of random event generators | Yes, separate GCP token, optional | Token-gated. A field metric, not a draw source; it never enters the Stouffer combination. Not needed for QRNG draws. |

Legacy QRNG@ANU was removed in v0.1.1. ANU retired that old unkeyed endpoint; it timed out on every check.

CURBy was removed in v0.2.2 and stays removed — its latest round was still 28297, 2025-08-22, and its homepage now redirects to a landing page with the API unreachable. NIST was removed in the same version after stalling, then re-added in v0.5.0 once it resumed on 2026-12-02 (see the NIST row above).

A labelled local control using `crypto.getRandomValues()` is available for comparison. It is explicitly not quantum.

## How a check works

1. **Test connections** — fetches each source and reports status, timestamp, bytes, and route.
2. **Capture baseline** — fetches a baseline sample from each fresh source before the user focuses.
3. **Run focus draw** — fetches a focus sample while the user holds their intention / question.
4. **Score** — per source: bit-balance z-score, p-value, runs test, bit map, and SHA-256 of the raw bytes.
5. **Coherence** — fresh sources are combined with Stouffer Z. Same-direction deviation at the same time across independent sources is the coherence signal; a single source drifting alone is not. The main combination stays over the original six sources (ANU, LfDR, NQSN, QbitSeed, NIST, Qrypt) so the trend stays comparable with earlier readings; Cisco Outshift and QCi uQRNG are pre-generated, so they form a labelled contrast pair with their own combined Z, baseline, and shift, shown alongside and never merged into the main figure.
6. **Alignment** — focus-minus-baseline shift, per user, logged over many draws. One draw proves nothing; a trend is the signal.

Every reading shows provenance: source, time, status, route, raw hash. If a source is down, stale, or key-gated, it is shown as such and excluded by name. No source is silently replaced with a pseudo-random fallback.

## Blocked here

If direct, allorigins, and codetabs routes all fail identically for every source at the same time, the checker reports **Blocked here**, not Down. That means the viewing environment is refusing cross-origin requests entirely. The embedded Muse artifact view does this. Use the **Download standalone copy (.html)** button in the Session panel, save the file, and open it in Edge or Chrome, where the same fetches run directly from the browser.

## ANU key setup — optional now

Since v0.3.1 the checker draws from ANU via a Cloudflare Worker proxy first, and no key needs pasting. The ANU key is held as a Cloudflare secret on the Worker's side, never in the repo or the browser.

Pasting a key is still supported as a fallback if the Worker is down:

1. Sign up at https://quantumnumbers.anu.edu.au/ — free tier, 100 requests per calendar month, no AWS account required.
2. Copy the free API key from the API Keys page.
3. Paste it into the **ANU Quantum Numbers** key field in the checker. It is stored only in your browser (localStorage), and is never sent anywhere except to ANU. It unlocks ANU only.
4. Do not paste the ANU key into the GCP field, and do not paste any key in chat or in the repo.

## GCP token setup — optional, not needed for draws

No, the GCP 2.0 token is not needed. The checker draws and scores coherence from its eight quantum sources alone — ANU, LfDR, NQSN, QbitSeed, NIST and Qrypt in the main combination, plus Cisco Outshift and QCi uQRNG as the pre-generated contrast pair; GCP is only an extra global field readout, and it never enters the Stouffer combination.

If you want that card anyway, there is nothing to sign up for and no personal GCP token to create. The token is a single public shared Bearer token that gcp2.net itself publishes for its own live page, in `https://gcp2.net/js/data/api_token.js`. Open that file, copy the Bearer token shown there, and paste it into the separate **GCP 2.0 token** field. It is not the ANU key, and the ANU key will not unlock GCP.

Caveats, verified 2026-11-26: that shared token is rate-limited for all visitors ("Too Many Attempts"), and `gcp2.net/api/getcurrentnetvar` timed out from here and was refused on every route in the checker, so even with the token pasted GCP may still show Blocked here. That does not affect ANU or LfDR draws.

## Files

- `index.html` — the whole checker, single file, no build step. Open it directly in a browser, or serve it with GitHub Pages.
- `README.md` — this file.
- `CHANGELOG.md` — version history.

## Limits, honestly stated

- ANU's gateway can answer a rejected key without CORS headers, which a browser reports the same way as a blocked request. Verify the key at quantumnumbers.anu.edu.au, then retry.
- The in-browser live draw could not be exercised in the builder audit sandbox, which blocks external egress. Verify live in a full browser with the standalone copy or the Pages site.
- A coherence signal is a testable, multi-source deviation. It is not proof of a mechanism on its own.

## Version

v0.7.0 — 2026-12-13. See `CHANGELOG.md`.
