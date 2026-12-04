# Changelog

## v0.6.1 — 2026-12-03 (local draft, NOT shipped)

- Added a "Check usage" button: monthly ANU, QbitSeed and Qrypt counts read from the three Workers' /quota routes, without spending a draw. The checker had no usage display before this — the button is new, modelled on the orb's Check usage (orb v0.10.1); no ANU/QbitSeed usage code existed in the checker to extend.
- Qrypt limit is 10240 (10 MB/month at 1 KiB per request, on a 10 MiB reading — a decimal-MB reading would be 9,765; the count is a usage guide, not a billing record). The limit is set by the Worker and displayed as returned; the checker does not recompute it. The daily Qrypt cap (1,000 requests/day) is not tracked — monthly counting only, same as ANU and QbitSeed.
- If the Qrypt Worker has no KV binding it answers 503 and Qrypt shows "not counted yet" — never a guessed number. The same holds for any source whose /quota route fails or returns no count.
- The checker does not parse quota fields from draw responses (unlike the orb) — the /quota button is the only quota path. A quota-bearing Qrypt draw response parses cleanly through the same validator, but it is not wired into the draw display.
- Verified: extracted script passes node --check; mock test 29/29 (quota-bearing responses for all three Workers, Qrypt 503 no-KV case, 200-without-quota case, parseQuota edge cases, all-fail fallback, static wiring checks); diff vs live v0.6.0 is quota display + version only. Live /quota endpoints were not called — the Qrypt Worker v2 is not deployed yet, so the live check waits for the deploy.

## v0.6.0 — 2026-12-03

Qrypt takes v0.6.0 — it shipped first. QCi was also planned as v0.6.0; it renumbers to a later version once its 401 is resolved.

- Added Qrypt Entropy-as-a-Service as a sixth live quantum source: Atlas QRNG (Oak Ridge National Laboratory lineage, four quantum sources XOR-combined, NIST SP 800-90B ESV validated), 1 KiB per request, of which the checker scores the first 64 bytes. Free tier 10 MB/month, 1,000 requests/day, 1 call/sec, one API key.
- Qrypt fetches via a Cloudflare Worker proxy the owner controls, and only via the Worker: `https://qrypt-qrng-proxy.alistairatrus.workers.dev/qrypt` (fixed Qrypt upstream, serves only /qrypt, CORS open, Qrypt API key held as a Cloudflare secret, draw validated as source qrypt_atlas + 128-hex data_hex). Live-verified 2026-12-02: two consecutive draws, source qrypt_atlas, data_hex exactly 128 hex chars, distinct from each other, CORS `*`, `Cache-Control: no-store`. Route is labelled "via Worker". There is no direct or relay fallback — the EaaS API needs a Bearer key, which must never be pasted into the page or travel through a public relay.
- Only draws whose source field reads qrypt_atlas are scored, and the checker re-checks that field itself before scoring: any other source value is rejected and excluded, never counted as quantum. The Worker enforces the same rule server-side.
- Whether the EaaS endpoint is a per-request live draw or a pool is not yet established, so Qrypt is labelled Atlas and is not called a live draw. Qrypt counts in Stouffer when fresh, alongside ANU, LfDR, NQSN, QbitSeed and NIST. DRAND stays a non-quantum control outside Stouffer; GCP 2.0 stays a separate readout card.
- Verified before push: extracted script passes `node --check`; diff vs live v0.5.0 index.html is Qrypt-only plus the version bump. Live Qrypt endpoint verified 2026-12-02: two consecutive draws, source qrypt_atlas, 128 valid hex each, distinct, CORS `*`, no-store.

## v0.5.0 — 2026-12-02

- Re-added the NIST Randomness Beacon, chain 2, as a fifth live quantum source: NIST Beacon 2.0, 512 bits per pulse, one pulse per minute, public, no key. It was removed in v0.2.2 after stalling (last pulse 2044989, 2026-11-26 18:08 UTC) and stayed stalled for about six days before resuming on 2026-12-02 — verified live that day at pulse 2046971, 23:25 UTC, fresh within the minute, CORS `*`.
- NIST fetches direct first, because NIST sends CORS `*` — no Worker proxy is needed or used — with the public relays (allorigins, then codetabs) as fallback. Pulses older than 2 minutes at fetch time are flagged stale and excluded from Stouffer, never trusted silently; if all routes fail, NIST shows Blocked / relay-only and no draw is faked.
- NIST is a beacon, not on-demand per user — everyone gets the same pulse for that minute — and its card says so plainly. It counts in Stouffer when fresh, alongside ANU, LfDR, NQSN and QbitSeed. DRAND stays a non-quantum control outside Stouffer; GCP 2.0 stays a separate readout card.

## v0.4.0 — 2026-11-29

- Added QbitSeed as a fourth live quantum source: IBM Quantum Heron QPU topping up an entropy reservoir — pool-served, not a per-request live draw — with an Ed25519-signed certificate per draw. Free tier 150 requests/month, one draw per request.
- QbitSeed fetches via a Cloudflare Worker proxy the owner controls, and only via the Worker: `https://qbitseed-qrng-proxy.alistairatrus.workers.dev/qbitseed` (fixed QbitSeed upstream, serves only /qbitseed, CORS open, QbitSeed API key held as a Cloudflare secret, draw validated as source ibm_quantum + 128-hex data_hex). Live-verified 2026-11-29: source ibm_quantum, data_hex exactly 128 hex chars, certificate_id + certificate_url present, CORS `*`, `Cache-Control: no-store`. Route is labelled "via Worker". There is no direct or relay fallback — the live API needs a Bearer key, which must never be pasted into the page or travel through a public relay.
- Only draws whose source field reads ibm_quantum are scored, and the checker re-checks that field itself before scoring: a simulated or classical_failover draw is rejected and excluded, never counted as quantum. The Worker enforces the same rule server-side.
- QbitSeed counts in Stouffer when fresh, alongside ANU, LfDR and NQSN. DRAND stays a non-quantum control outside Stouffer; GCP 2.0 stays a separate readout card.

## v0.3.1 — 2026-11-29

- ANU Quantum Numbers now fetches first via a Cloudflare Worker proxy the owner controls: `https://anu-qrng-proxy.alistairatrus.workers.dev/anu` (fixed ANU upstream, serves only /anu, CORS open, ANU key held as a Cloudflare secret, draw validated as success:true + 64 uint8 values). Live-verified 2026-11-29: success:true, exactly 64 numbers 0–255, CORS `*`, `Cache-Control: no-store`. Route is labelled "via Worker".
- No key needs pasting when the Worker is live. The existing pasted-key direct fetch to `api.quantumnumbers.anu.edu.au` remains as the fallback after the Worker; if the Worker errors (including 500 "ANU key not configured" or 502), the checker falls through to it, and only if both routes fail does ANU show Down/Blocked, never faked.
- The ANU key is optional now and fallback-only; it is sent only to ANU, and using the Worker does not raise ANU's 100-requests/month free-tier quota.

## v0.3.0 — 2026-11-29

- Added NQSN Beacon (Singapore) as a third live quantum source: NIST Beacon 2.0 format, chain 1, 512 bits per pulse, one pulse per minute, public, no key. Hardware: S-Fifteen vacuum-fluctuation QRNGs, run by NQSN / Centre for Quantum Technologies, NUS.
- NQSN fetches first via a Cloudflare Worker proxy the owner controls: `https://nqsn-qrng-proxy.alistairatrus.workers.dev/nqsn` (fixed NQSN upstream, serves only /nqsn, CORS open, pulse validated as integer pulseIndex + 128-hex localRandomValue, no key). Live-verified 2026-11-29 with pulses 698992 at 14:15:00Z and 698993 at 14:16:00Z, CORS `*`, `Cache-Control: no-store`. Route is labelled "via Worker".
- Direct NQSN fetch and the public relays (allorigins, then codetabs) remain as fallbacks after the Worker, in that order. Pulses older than 2 minutes are flagged stale and excluded from Stouffer; if all routes fail, NQSN shows Blocked / relay-only and no draw is faked.
- NQSN is a beacon, not on-demand per user — everyone gets the same pulse for that minute — and its card says so plainly. It counts in Stouffer when fresh, alongside ANU and LfDR. DRAND stays a non-quantum control outside Stouffer; GCP 2.0 stays a separate readout card.

## v0.2.2 — 2026-11-28

- Removed NIST Randomness Beacon and CURBy entirely: no source card, no fetch in baseline/focus draws or Test connections, no footer link. CURBy's latest round was still 28297, 2025-08-22 (463 days old). NIST chain 2 stalled on 2026-11-26, last pulse 2044989 at 18:08 UTC, about two days old and not advancing at last check.
- Stouffer now combines only the fresh quantum sources that remain: ANU Quantum Numbers and LfDR (Worker proxy first, then direct, then public relays). DRAND stays a non-quantum control outside Stouffer; GCP 2.0 stays a separate readout card.
- The only remaining NIST/CURBy mention in the checker is the footer note: "v0.2.2: NIST and CURBy removed for staleness."

## v0.2.1 — 2026-11-28

- LfDR now fetches first via a Cloudflare Worker proxy the owner controls: `https://lfdr-qrng-proxy.alistairatrus.workers.dev/lfdr` (fixed LfDR upstream, serves only /lfdr, CORS open, qrn validated as 128 hex chars, no key). Live-verified 2026-11-28 with two different 128-hex draws, CORS `*`, `Cache-Control: no-store`. Route is labelled "via Worker" on the source card, sample card, and route line.
- Public relays (allorigins, then codetabs) and the direct LfDR attempt remain as fallbacks after the Worker, in that order. If all routes fail, LfDR still shows Blocked / relay-only and no draw is faked.
- No other source or behaviour changed. LfDR still counts in Stouffer when fresh; DRAND stays a non-quantum control outside Stouffer.

## v0.2.0 — 2026-11-26

- Added LfDR.de as a third live QRNG alongside NIST and ANU: ID Quantique Quantis hardware, on-demand 64-byte HEX draws from `lfdr.de/qrng_api/qrng`, parsed from the `qrn` field, counted in Stouffer when fresh. Relay-only in the browser (direct fetch is CORS-blocked by lfdr.de); if all relays fail it shows Blocked / relay-only, never faked.
- Added DRAND as a non-quantum control: `api.drand.sh/public/latest`, signed, fresh ~30s rounds, labelled "Control — non-quantum (DRAND, distributed BLS threshold beacon)", scored for z only, never entered into Stouffer. Verdict now includes an explicit control-contrast reading.
- CURBy stays stale-flagged, GCP 2.0 stays a separate readout card, ANU and GCP key fields remain separate. Q-EaaS, QRNGAPI simulator, and Free Universe Splitter were not added.

## v0.1.1 — 2026-11-26

- Removed legacy QRNG@ANU (QRNG@ANU) entirely: no source card, no fetch during baseline/focus draws or Test connections, no footer link. ANU retired that old unkeyed endpoint; it timed out on every check.
- Board now shows NIST, CURBy, ANU Quantum Numbers, and the GCP 2.0 readout card only.
- README: GCP 2.0 token clarified as optional, not needed for draws; the token is gcp2.net's own public shared Bearer token from `/js/data/api_token.js`, no signup, rate-limited, and the endpoint was refused/timed out on 2026-11-26 even with a token.

## v0.1.0 — 2026-11-26

First publish.

- Standalone multi-source QRNG coherence checker, single-file `index.html`.
- Live sources: NIST Randomness Beacon (chain 2, 512-bit pulse/min), CURBy (Bell-test, 512 bits/round), ANU Quantum Numbers (vacuum fluctuations, key-gated), legacy QRNG@ANU, plus a GCP 2.0 netvar coherence card.
- Baseline → focus protocol, per-source bit-balance z-score, p-value, runs test, bit map, SHA-256 provenance, Stouffer Z across fresh sources, focus-minus-baseline alignment, session log and trend chart.
- No simulated quantum data; down, stale, and key-gated sources are flagged and excluded by name.
- Multi-route fetching: direct, then allorigins, then codetabs, with the serving route named on source and sample cards.
- New "Blocked here" status, distinct from Down, when every route is refused before any reply arrives — the embedded artifact view blocks cross-origin egress.
- "Download standalone copy (.html)" button, to open the checker as a file in Edge/Chrome where fetches run directly.
- ANU and GCP keys separated: ANU field unlocks ANU only, GCP 2.0 has its own token field with rejected/expired-token messages.
- CURBy latest round flagged stale (round 28297, 2025-08-22) at last check.
- ANU free-tier key obtained 2026-11-26: FREE_qrng-key_1795703791, Plan FREE, Status ACTIVE, 100 requests per calendar month, no AWS, no billing. Key value is not in this repo.
