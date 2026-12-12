# Household attention

One shared inbox for household faults, washing and maintenance, with editable
dashboard, TV and phone delivery. Git owns detection and helper definitions;
Home Assistant restores the preferences people change day to day.

## Start here

- [Current state](current_state.md): authoritative source, WIP, PR and live-state boundaries.
- [User guide](household_attention_user_guide.md): everyday controls, timing and pauses.
- [Coverage catalogue](household_attention_coverage.md): generated physical
  mappings; 24 on accepted `main`, 30 on the dishwasher observation branch.
- [Architecture](household_attention_architecture.md): current lifecycle,
  adapters, interfaces and boundaries.
- [Historical implementation narrative](household_attention.md): retained
  design decisions and earlier trial assumptions.
- [Development workflow](local_development_workflow.md): branch, review,
  deployment and acceptance rules.

## Current status

Use [current state](current_state.md) for repository, PR, live and WIP status.
Trial documents below preserve hashes, decisions, failures, rollback evidence
and limitations from their own dates.

## Architecture

```mermaid
flowchart LR
    Sources[Reviewed physical entity list] --> Observe[Observe and reconcile]
    Observe --> Store[Current or last occurrence per source]
    Store --> Inbox[Shared inbox and coverage]
    Store --> Routes[Destination and expiring pause controls]
    Routes --> Dashboard[HA dashboard]
    Routes --> TV[Filtered v1 feed to Bravia]
    Routes --> Delay[Once per occurrence phone decision]
    Delay --> Notify[HA notify action]
    Notify --> Receipt[HA accepted receipt]
```

For lifecycle, routing and evidence semantics, use the
[architecture page](household_attention_architecture.md). The source-specific
entity and timing reference is the generated [coverage catalogue](household_attention_coverage.md).

## Boundary with Bravia

This repository owns household source mappings and observation, attention
records and their lifecycle, destination preferences and pauses, phone delivery,
the HA dashboard and inbox, and the filtered TV sensor. It also owns household
configuration and the records of HA trial installations and acceptance. A new
household condition or a change to routing normally belongs here.

The [Bravia Ambient Display repository](https://github.com/lachlanw-117/Bravia-Ambient-Display)
owns the host's read-only HA adapter and sanitised notice endpoint, validation,
caching and freshness presentation, and the Android screensaver's layout,
accessibility and lifecycle. Bravia does not decide when a household fault has
recovered or maintain a separate household inbox. Its host may use HA evidence
to produce a grouped update count; raw evidence and phone routing are not sent
to the TV. HA's expiry remains authoritative for events, including offline.

The interface is `sensor.household_attention_tv`, with schema version 1 and
destination-filtered items. Bravia translates it into its authenticated,
read-only `/notices` feed. The companion
[notice contract](https://github.com/lachlanw-117/Bravia-Ambient-Display/blob/main/HOUSEHOLD_ALERTS.md#read-only-contract-and-freshness)
defines that feed and its freshness behaviour. Changes to either side of this
interface need coordinated review, synthetic producer and consumer checks,
compatible rollout and linked changes in both repositories when applicable.
Record the exact installed revisions and acceptance separately; repository state
alone does not establish what is live. Runtime deployments, restarts, pushes and
merges each require the separately applicable approval and trial process.

This is AI-assisted household configuration. The local checks exercise production
functions, but do not replace HA validation or real household observations.
Existing third-party attribution remains in the repository's LICENSE and NOTICE.

## Historical installation evidence

These are receipts, not present-day deployment manifests:

- [Initial nine-source installation](household_attention_trial.md), `6b36c4a`.
- [Living-room pair extension](household_attention_living_room_trial.md), `3cc4573`.
- [Grouped-device extension](household_attention_grouped_trial.md), `e2f0bbc`.
- [Conditional-routing and later reconciled controls](household_attention_presence_trial.md), `5fe488c`, `b0dcb8c` and `2e5ef98`.
- [Original accepted handoff](household_attention_accepted_handoff.txt), superseded where later decisions are recorded.

Historical installation counts and preferences describe those trial moments.
They are not declarations of today's UI values.

## Screenshots

Capture Dashboard, Inbox and Delivery controls only for a reviewed, privacy-safe
acceptance change. Review images for phone identifiers, network data, private
messages, tokens and unrelated household data before committing.
