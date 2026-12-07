# HANDOVER.md - adibirzu/azurelogs2oci

## 2026-12-07 status snapshot

Verified against origin/main at `4e3895cc4bb1` on 2026-12-07.

## Development workflow

Start from a fresh checkout of `main`. Follow the repository's validation instructions and submit changes for review. Use synthetic data for examples and live validation.

## Authoritative files

| File | Purpose |
| --- | --- |
| [README.md](README.md) | Project overview |
| [Event Hubs forwarder](function/EventHubsNamespaceToOCIStreaming/eventhub_to_oci/__init__.py) | Outbound format. Unwraps the Azure Event Hubs `records` array and adds `cloudProvider` to each dictionary record before forwarding it. |
| [docs/DEMO_ECOSYSTEM.md](docs/DEMO_ECOSYSTEM.md) | Integration responsibilities |
| [session-handoff.md](session-handoff.md) | Prior development context |

## Recently landed on main

- #1 simplified repository guidance and delegated detailed procedures to repository documents.
- `d38e863` documented integration responsibilities and data contracts.
- `2dc0d8e` normalized Azure Event Hub envelopes for Log Analytics parsing.

## Currently open PRs

The open PR query returned no results at verification time.

## What remains to be done

- Verify event ingestion with synthetic records and confirm readback in Log Analytics.
- Recheck deployment recovery and environment handling against the current install instructions before a release.
