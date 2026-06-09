# CHANGELOG

All notable changes to SwarmClaim OS are documented here.

---

## [2.4.1] - 2026-05-30

- Fixed a nasty edge case in the DLIS feed parser where swarms crossing the Horn of Africa reporting boundary were getting duplicated in the claim queue — downstream this was causing double-submissions to a couple of the Ethiopian microinsurance endpoints (#1337)
- Tightened up the Sentinel-2 NDVI delta thresholds for maize and sorghum; we were flagging too aggressively on naturally senescent fields in late season which inflated pre-emptive claim counts
- Minor fixes

---

## [2.4.0] - 2026-04-11

- Wind trajectory integration now pulls from three regional models instead of two and does a weighted ensemble before committing to a projected swarm path — lead time accuracy improved noticeably in the Pakistan/Rajasthan corridor (#892)
- Added configurable payout holdback windows per provider so insurers that need a 6-hour confirmation buffer before clearing funds can be handled without hacking the global config
- REST adapter for two new South Asian microinsurance partners; existing African provider integrations untouched
- Performance improvements

---

## [2.3.2] - 2026-02-03

- Patched the claim package serializer that was occasionally dropping the geo-polygon attachment when farmer records had non-ASCII characters in the district name field — mostly affected Mali and Niger registries (#441)
- Updated the FAO feed ingestion schedule to respect the twice-daily bulletin cadence more reliably; the old cron setup had a race condition that anyone running this in UTC+5:30 would have hit eventually

---

## [2.2.0] - 2025-08-19

- First pass at pre-emptive claim generation — the core feature, basically. Takes the projected swarm path plus NDVI baseline and spits out a draft claim package 48–72 hours ahead of estimated arrival. Still requires manual review before submission but the structure is all there
- Swarm ingestion pipeline rebuilt from scratch after the old polling approach kept falling over when DLIS had latency spikes; moved to a queue-backed model that actually holds state between retries
- Added a basic farmer registry import tool that handles the CSV formats used by the three largest regional aggregators we're targeting; documented in `/docs/registry-import.md`