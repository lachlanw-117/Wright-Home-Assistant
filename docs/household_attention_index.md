# Household attention

One shared inbox for household faults, washing and maintenance, with editable
dashboard, TV and phone delivery. Git owns detection and helper definitions;
Home Assistant restores the preferences people change day to day.

## Start here

- [User guide](household_attention_user_guide.md): everyday controls, timing and pauses.
- [Coverage catalogue](household_attention_coverage.md): all 24 source rules and exact physical mappings.
- [Implementation](household_attention.md): lifecycle, interfaces, tradeoffs and limitations.
- [Conditional-routing trial](household_attention_presence_trial.md): installed `5fe488c` receipt plus the `b0dcb8c` wording trial.
- [Grouped-device trial](household_attention_grouped_trial.md): historical `e2f0bbc` receipt and remaining physical acceptance.
- [Open PR #11](https://github.com/lachlanw-117/Wright-Home-Assistant/pull/11): review remains open through the trial.

## Current status

The Pi is trialling `b0dcb8cdfb3fb0e05e01cee7143d73456dcd5f89`, a two-file
wording-only delta over `5fe488c`, with 24 sources, six switches per card and
opt-in home/away routing. Blind availability is removed. Hashes, HA validation
and the one approved wording-trial restart passed. The earlier migration and all
48 phone choices remain in force; no migration or preference reset was run.
Background presence, visual acceptance and the companion TV update message
await acceptance.
The [diagnostic monitoring plan](household_attention_diagnostics_plan.md) is a
separate draft; no diagnostic adapters are installed. The new
layout and physical grouping still need acceptance. Kiosk Connection Type was
subsequently observed enabled
and reporting Wi-Fi. Lachlan confirmed a successful real phone test and reported
the separately updated TV consumer working on 14 November 2026. This does not
establish every source's physical acceptance or the TV's exact installed revision.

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

HA accepting a notify action is distinct from the phone receiving it. Short
dashboard names are separate from descriptive notification titles. Grouped
lights watch the physical members because an aggregate can hide a failed bulb.
Unknown observations are coverage gaps; they are not proof of physical failure.
Detection does not operate devices or introduce repair actions.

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

- [Initial nine-source installation](household_attention_trial.md), `6b36c4a`.
- [Living-room pair extension](household_attention_living_room_trial.md), `3cc4573`.
- [Original accepted handoff](household_attention_accepted_handoff.txt), superseded where later decisions are recorded.

Historical installation counts and preferences describe those trial moments.
They are not declarations of today's UI values.

## Screenshots

Capture Dashboard, Inbox and Delivery controls after the new layout is installed
and visually accepted. Review images for phone identifiers, SSID/BSSID, private
messages, tokens and unrelated household data before committing. No screenshot
is supplied yet: the installed layout has not been visually accepted.
