# Changelog

## v0.8.4 — 2026-12-17

- Discord invite added: "Join the Order of the Chrysalis on Discord" (https://discord.gg/JshTph47a3) under the Ko-fi link in the page footer and README. Footer version bumped; no draw, scoring, or usage code changed.

## v0.8.3 — 2026-12-16

- Shared tier renamed: the **field-weather** at the same moment replaces "other collapses" in the lede, protocol box, tier/alignment prose, code comment, α_shared and Z_shared readout labels, and README. The shared bits are ambient field conditions the asker's own collapse occurs within, identical for every reader in the window — not other people's collapses pulled into the reading.
- Wording only. Architecture unchanged: shared tier remains statistics only (Z_shared, α_shared), live tier remains own collapse, pair remains baseline field. No mechanics, math, or scoring changed. Historical entries keep their original phrasing.

## v0.8.2 — 2026-12-14

- Ko-fi support link added: "Support the tools: ko-fi.com/alistairatrus11" (https://ko-fi.com/alistairatrus11) in the page footer and README, so people can donate to support the tools. Footer version bumped; no draw, scoring, or usage code changed.

## v0.8.1 — 2026-12-14

- Check usage now reads all five counted Workers: Outshift (counts by day, limit 195) and QCi (counts by month, limit as returned) join ANU, QbitSeed, and Qrypt, each line showing the period its Worker returns. The Outshift and QCi Workers gained quota counting 2026-12-13/14; heading is "Usage" rather than "Monthly usage" since Outshift is daily. Numbers are grouped (1,953,125).
- Over-limit counts display as-is with 0 left. ANU read 101/100 on 2026-12-14 and the old parser rejected any count past its limit, so ANU showed "not counted yet" despite a real count; a count past its limit is quota exhausted, not a parse failure.
- Verified before push: extracted script passes `node --check`; quota parser and line rendering tested on the exact shipped functions, 14/14 — the five live /quota shapes read 2026-12-14 (ANU 101/100, QbitSeed 150/150, Qrypt 667/10240, Outshift 19/195 daily, QCi 2/1,953,125), negative/non-integer/bad-period/no-quota rejection, over-limit line flooring at 0 left, number grouping. Diff vs v0.8.0 reviewed: usage block, handler, footer, and docs only — no draw, scoring, or validation code touched. Live in-browser Check usage not yet exercised — verify on Pages after push.

## v0.8.0 — 2026-12-13

- **Drop the old** (Alistair's ruling, orb first, then checker). Removed: the pooled main-six Stouffer figure, the captured-baseline ritual (locked baseline-then-focus two-phase protocol), the baseline shift, and α measured against the main figure. The pooled figure blurred own collapse with shared bits and could not say where a deviation lived; a captured baseline is just another live draw, itself open to its moment. Neither survives.
- One draw now. Framing: the pre-generated pair (Outshift + QCi) is the **baseline field** — bits collapsed before the question existed, nothing to capture; the live tier (ANU, LfDR, QbitSeed, on-demand) is **own collapse**; the shared tier (NQSN, NIST, Qrypt) is **other collapses at the same moment**. Each tier combines by Stouffer Z = Σz / √k over its own fresh sources: Z_live, Z_shared, pair Z, each with n, member names, and named exclusions.
- Headline alignment α_live = |Z_live − pair Z|, with α_shared = |Z_shared − pair Z| beside it, all from the same draw; honest unavailable states with the reason named (no fresh tier source vs no fresh pre-generated source), never estimated. Session log stores zLive, zShared, pairZ, alphaLive, alphaShared per check; trend chart follows α_live (solid) and α_shared (dashed) on a 0–4 axis. Log entries from earlier versions render guarded, without crashing.
- Carried forward from the staged-but-unshipped v0.7.1 (see below): tiered decomposition, α definitions, and the Qrypt pool-sampled prose correction. Per-source scoring, DRAND control, GCP readout, and Check usage unchanged; no source fetch or validation code changed. December quota note stands: Z_live may rest on LfDR alone, n displayed.
- Verified before push: extracted script passes `node --check`; unit tests on the exact script in a Node vm with DOM stubs, 23/23 — exact Z_live/Z_shared/pair Z/α_live/α_shared on a synthetic draw (live z 1/2/3, shared −1/0.5/1, pair 2/−1 → α_live +2.76 headline, α_shared +0.42); live-empty, shared-empty, and pair-down unavailable reasons distinguished through the real renderVerdict path; all-down message; stale shared source excluded by name with n dropping; Z_live n=1 resting on LfDR with named exclusions; rendered verdict asserted free of main-figure, alignment-shift, and contrast-pair strings; old-format log entry (main Z/shift/contrast fields) renders beside a new-format entry without crashing, trend carrying α_live/α_shared series only. Diff vs the staged v0.7.1 draft reviewed: removals and prose only — fetchSource through runDraw byte-identical, no validation or scoring code changed. Live in-browser draw not yet exercised — verify on Pages after push.

## v0.7.1 — 2026-12-13 (staged, never shipped — superseded by v0.8.0)

- Pair-as-baseline alignment. The pre-generated pair (Outshift + QCi) now serves as the imprint baseline: its bits collapsed before the question existed, so the pair Z from the same focus draw is the one reference guaranteed un-imprinted by the asking. Headline alignment figure α = |main focus Z − pair Z|, shown first in the verdict rows and added to session log rows. When neither pre-generated source is fresh at focus, or there is no main focus Z, α is reported unavailable — never estimated.
- The baseline shift (focus − baseline, main and contrast separately) is kept alongside α, unchanged, and the trend chart series are untouched, so readings stay comparable with v0.7.0 and earlier. Main Stouffer combination, contrast readout, locked baseline-then-focus protocol, DRAND control, GCP readout, and Check usage are all unchanged; no source fetch, validation, or scoring code changed.
- Tiered decomposition alongside the main combination (folded into v0.7.1 before push, Alistair's ruling 2026-12-13): inside the main six, live bits and shared bits are now treated differently in the math. Live tier (ANU, LfDR, QbitSeed) is drawn on demand for this reading alone — the only bits that can carry an asker-specific imprint. Shared tier (NQSN and NIST 60-second beacon pulses, Qrypt pool-sampled bytes) is generated independent of the asking, identical or buffered across readers in the window. The verdict now shows Z_live and Z_shared — same Stouffer form, sum(z) / sqrt(n) over each tier's fresh members, with n, member names, and named exclusions — plus α_live = |Z_live − pair Z|, the on-demand sources alone against the pre-generated pair, and α_shared = |Z_shared − pair Z|, the shared tier against the same pair — Alistair's framing: the pair is the baseline field, the live tier your own collapse, the shared tier other collapses at the same moment (matching orb v0.16.1). The main Stouffer combination is unchanged, so the trend stays comparable; no tier weights are invented. When monthly quotas run out (ANU and QbitSeed each December), Z_live may rest on LfDR alone — the displayed n makes that visible. Empty tier or pair down: α_live and α_shared reported unavailable with the reason named, never estimated. Session log rows now carry Z live, Z shared, α live, and α shared; trend chart unchanged.
- Qrypt basis prose corrected in the checker and README: Atlas is pool-sampled — continuous generation into a large replenishing buffered pool, each request sampling fresh bytes generated before the request (settled from Qrypt's own docs, 2026-12-03) — replacing the outdated "whether live draw or pool is not yet established" wording. Qrypt remains labelled Atlas, never a per-request live draw, and still counts in the main combination when fresh. (The v0.6.0 entry below keeps its original wording as the historical record.)
- Verified before push: extracted script passes `node --check`; unit tests on the exact script in a Node vm with DOM stubs, 16/16 — pairAlpha values including pair-unavailable, main-unavailable, and both-unavailable returning null; renderVerdict with synthetic draws (main six z=1, pair z 2/−1 → α +1.74 headline with shift +2.45 kept; pair down → α unavailable with shift still shown; main down → α unavailable with contrast Z still shown); session log rows carry α including the null case. Diff vs v0.7.0 reviewed (34 changed lines in index.html): prose, α wiring, and version only — no source fetch, validation, or scoring changed. Tiered decomposition verified the same way, 28/28: Z_live/Z_shared values and member names on synthetic draws, α_live value, empty-live-tier null with named exclusions, pair-down α_live unavailable with Z_live still computed, stale shared source excluded by name with n dropping, Z_live n=1 resting on LfDR, verdict rows and unavailable reasons through the real render path, log rows carrying tier fields including nulls — and main Z, pair Z, and α numerically identical to the pre-tier v0.7.1 build on the same inputs. α_shared verified the same way, 19/19: α_shared value on synthetic draws (shared z=2 each, pair z 2/−1 → +2.76) through the real renderVerdict path, shared-tier-empty null with the shared reason named, pair-down null with the pair reason named and Z_shared still computed, main-null branch stating α_live and α_shared unavailable with contrast Z still shown, log rows carrying α shared value and null dash — main Z, α, and α_live numerically unchanged on the same inputs. Live in-browser draw not yet exercised — verify on Pages after push.

## v0.7.0 — 2026-12-13

- Added Cisco Outshift and QCi uQRNG as a labelled **pre-generated contrast pair**. Both serve numbers generated before the request — Outshift from a stored list (Cisco's own offer description: pre-generated, not generated on demand; evaluation tier 100,000 bits/day), QCi from a cache of photonic uQRNG output deleted after use — so neither is called a live draw, and neither enters the main Stouffer combination.
- The main Stouffer Z stays over the original six sources (ANU, LfDR, NQSN, QbitSeed, NIST, Qrypt), unchanged, so the session trend stays comparable with every earlier reading. The contrast pair carries its own combined readout — contrast Z, baseline, and focus-minus-baseline shift — shown alongside the main figures in the verdict, the session log, and the trend chart (dashed series), never merged into the main figure. With only one of the pair fresh the contrast Z is that source's z; with neither fresh it is reported not computable.
- Both fetch via Cloudflare Worker proxies the owner controls, and only via the Workers: `https://outshift-qrng-proxy.alistairatrus.workers.dev/outshift` and `https://qci-qrng-proxy.alistairatrus.workers.dev/qci` (CORS open, keys held as Cloudflare secrets, draws validated as source outshift_pregen / qci + 128-hex data_hex). Route is labelled "via Worker". There is no direct or relay fallback — the APIs need keys, which must never be pasted into the page or travel through a public relay. Only draws whose source field reads outshift_pregen (Outshift) or qci (QCi) are scored, and the checker re-checks that field itself before scoring; any other value is rejected and excluded by name.
- Both endpoints verified live 2026-12-13: HTTP 200, correct source fields, 128 valid hex, distinct consecutive draws, CORS `*`, `Cache-Control: no-store`. QCi's auth had returned 401 since 2026-12-03 and resolved on QCi's side with no reply; this is the version QCi renumbered to from the planned v0.6.0.
- Per-source scoring is identical to the existing sources: 512-bit bit-balance z, two-sided p, runs test, bit map, SHA-256 of the raw bytes, route provenance. DRAND stays a non-quantum control outside both combinations; GCP 2.0 stays a separate readout card; Check usage is unchanged (the Outshift and QCi Workers have no /quota routes yet).
- Verified before push: extracted script passes `node --check`; unit tests on the exact script (main six z=1 each → Z 2.4495 over k=6 with the contrast pair present but excluded; contrast z 2/−1 → Z 0.7071 over k=2; contrast n=1 → Z = that z; contrast n=0 → not computable; stale contrast source excluded by name; mocked Worker responses — valid Outshift/QCi draws score 512 bits, wrong source field, short hex, and HTTP 502 all rejected). Diff vs live v0.6.1 reviewed: no existing source fetch, validation, or scoring changed. Live in-browser draw not yet exercised — verify on Pages after push.

## v0.6.1 — 2026-12-03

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
