# Household attention — user guide

## Current scope

Read [current state](current_state.md) before treating a source count, runtime
hash or installed preference as current. Historical hashes and acceptance
details are retained in the [receipts](household_attention_index.md#historical-installation-evidence).

The accepted baseline removes the three blind availability rows and uses
conditional phone routing. Existing phone choices stay unchanged during setup: enabled
becomes both home and away on; disabled becomes both off. **No alert becomes
home-only automatically.** See the generated
[coverage catalogue](household_attention_coverage.md).

## What it watches

One shared inbox keeps faults, chores and maintenance separate. The generated
[coverage catalogue](household_attention_coverage.md) is the exact reference
for watched conditions, entities, routes and delays.

For how grouped entities, unknown values and source recovery are interpreted,
see [architecture](household_attention_architecture.md#lifecycle). The
catalogue's [grouping and limits](household_attention_coverage.md#grouping-and-limits)
cover device-specific exclusions.

## Finding your way around

Open **Household Attention** in the Home Assistant sidebar:

| Tab | What it shows |
|---|---|
| Dashboard | Active items selected for dashboard delivery, grouped by kind/category |
| Inbox | All active items, source evidence, coverage gaps and recent washing outcomes |
| Delivery controls | Six destination switches and a pause per device, plus phone presence |

Card headings use device names; the condition is underneath. A blank Dashboard
can mean its switches are off: check Inbox. The inbox uses normal signed-in HA
access; it is not a separate public website or a new per-person access boundary.

## Six destination switches

Each device has **Dashboard**, **TV**, **Lachlan home**, **Lachlan away**,
**Nic home** and **Nic away**. Each person's phone choices are independent:

| Home | Away | Result |
|---|---|---|
| On | On | Always, even if presence is unknown |
| On | Off | Only when known home |
| Off | On | Only when known away |
| Off | Off | No phone alert |

To opt a currently enabled alert into home-only delivery, leave its home switch
on and turn its away switch off. To mute it, turn both off. Setup preserves your
current always/off choices, including washing; it does not select conditional
delivery for you. Before setup finishes the card says setup pending and current
phone delivery remains active. The old plain phone helpers are retained but hidden.

Dashboard and TV switches re-filter existing items immediately. Phone selection
follows the [lifecycle rules](household_attention_architecture.md#lifecycle);
changing a route, arriving home or ending a pause does not replay a consumed
notice.

## How home and away are determined

Phone presence shows **home**, **away** or **unknown**, with an explanation and
location/Wi-Fi report ages. The exact freshness and interpretation rules live in
the [presence section](household_attention_architecture.md#lifecycle).

- A fresh GPS home-zone report means home; a fresh GPS report outside home means away.
- Matching fresh phone and stationary-kiosk Wi-Fi reports can also confirm home.
- No Wi-Fi or another network alone does not prove away.
- Fresh GPS-away conflicting with home Wi-Fi means unknown.
- With no usable evidence, a conditional alert is skipped. Both switches on still means always.
- After a restart, wait for post-start reports: restored readings do not count as fresh.

Nic's Always permission is an agreed setup assumption. iOS decides background
report timing, so a phone staying silent can produce unknown even while physically
home. Missing kiosk data removes the Wi-Fi hint; fresh GPS can still be used.
Network identifiers and coordinates are not shown in these diagnostics or sent
to TV/phones. These statuses describe reported evidence, not guaranteed location.

## Timing and clearing

Capture in the inbox is immediate when HA reports a condition. Exact source
delays and fresh-install routes are owned by the generated
[coverage catalogue](household_attention_coverage.md). Restored route choices
can differ from that profile.

There are no automatic repeats, escalation or recovery pushes. A genuine new
failure after recovery gets a new occurrence. Pausing or changing destinations
does not resolve a fault; source evidence must establish recovery. A successful
automatic backup later than the failure clears the backup item; starting a
backup does not. Invalid washer counts are not zero; unknown update components
remain coverage gaps rather than being treated as up to date.

Kiosk Connection Type was verified during the historical trial and has reported
Wi-Fi. Treat that as evidence from that receipt, not a guarantee of today's
enabled state. Reports older than 15 minutes are uncertain; an old Wi-Fi value
cannot prove a powered-off phone is alive.

## Pausing a device

Set **Pause all routes until** to a future date/time. Until expiry, handler
dashboard/TV/phone delivery is suppressed, while the underlying inbox continues
tracking the issue. Destination switches are preserved. An existing item can
reappear on dashboard/TV when the pause expires, but a skipped phone decision is
not replayed. Set the date/time into the past to end a pause early.

The date picker follows your HA profile's date format; a historical trial
recorded day/month/year.
The pause does not affect the independent laundry lighting or operate a device.

## Washing and the TV

Completed washing is a one-shot event, not a chore that persists until someone
acknowledges it. Once selected notify calls are accepted, it resolves; unavailable
routes are suppressed and an unconfirmed dispatch times out after five minutes.
The event and notification limits are defined in
[architecture](household_attention_architecture.md#lifecycle); they are not
proof that a phone received or displayed the notice.

The existing red laundry-light flash at 20% remains independent. To mute new
washing phone delivery, leave shared routing enabled and turn that person's
home and away switches off. **Turning shared routing off restores the legacy
washing phone path; it is not an all-notifications mute.**

The TV switch filters HA's v1 feed for the separate Bravia app. The existing
descriptive notification title remains compatible; this repository does not
deploy or force a screen change on the television.

## Dishwasher observation

Use the [dishwasher observation period](current_state.md#dishwasher-observation-period)
for current scope and acceptance. Use the generated
[coverage catalogue](household_attention_coverage.md) for the exact entities
and routes.

## Limits and acceptance

The system does not include a generic software-error handler, credential/Repairs
adapter, overdue-backup detector, battery alarms or independent HA/Pi outage
monitor. Diagnostic recommendations are separate in the
[draft plan](household_attention_diagnostics_plan.md).

Local tests exercise production reducers and migration/dispatch templates without
an HA instance, fake devices or notification environment. Historical loading and deployment evidence is indexed under
[current state](current_state.md#earlier-accepted-work). Local checks do not
replace the [dishwasher acceptance gates](current_state.md#dishwasher-observation-period).
