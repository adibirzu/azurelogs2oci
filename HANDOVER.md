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

## 2026-12-25 snapshot (OCD-840)

- **Code-backed.** Appended onto the 2026-12-07 snapshot on `docs/handover-2026-12-07` (`c80265479bcb326b03ec5625e74d598863af6163`). This project forwards Azure logs to OCI Log Analytics. The tracked application lives under `function/` and the OCI Resource Manager input lives under `stack/`. Preserve `session-handoff.md`.
- **Locally verified and provider verified (GitHub metadata).** Upstream `main` is at `4e3895cc4bb1a69714adce800649ef3800bb3568`; PR #2 (`docs/handover-2026-12-07`) carries the root `HANDOVER.md` baseline reconciled with this 2026-12-25 `OCD-840` update.
- **Unverified.** Cross-cloud credential bindings, synthetic event delivery, and Log Analytics read-back require the environment owners' approval and separate evidence.

## NASA 60-second cold start

1. Run `git status --short --branch` and `git rev-parse HEAD origin/main`.
2. Run `gh-axi pr list --repo adibirzu/azurelogs2oci --state open` and inspect recent runs.
3. Read `README.md` and `session-handoff.md`. Start an authorized local review with `git ls-files stack function`. Confirm ownership and targets before any provisioning or teardown command.
