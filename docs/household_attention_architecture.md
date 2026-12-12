# Household Attention architecture

Household Attention is a bounded shared inbox for selected appliance, device and
maintenance conditions. It does not operate devices, perform repairs or claim
physical failure when Home Assistant can only report loss of visibility.

## State boundary

See [current state](current_state.md#repository-state) for accepted, local and
live source counts. This page describes implementation, not revision status.

## Data flow

1. `attention/sources.yaml` declares reviewed entities, source meaning, severity,
   delay and a fresh-install destination profile.
2. `tools/build_attention_controls.py` generates helper definitions, watched
   entities, pause controls, the delivery dashboard, starting destinations and
   the coverage catalogue.
3. `custom_templates/household_attention.jinja` observes entity values and
   reconciles bounded records.
4. `packages/household_attention.yaml` owns the restored store, dashboard/TV
   views, health/coverage summaries, presence checks and phone dispatch.
5. `dashboards/household_attention.yaml` provides routed views and editable
   destination/pause controls.

Generated files are not edited manually.

## Adapters

- Availability: explicit unavailable or configured disconnected states.
- Threshold: numeric thresholds with invalid data treated as unknown.
- Event: timestamped occurrence identity and an allowlisted event type.
- Binary: explicit active/healthy states, with unknown values preserving active
  conditions.
- Wi-Fi: fresh explicit connection evidence.
- Updates: grouped pending components and confirmed clear states.
- Backup: a later successful automatic backup clears an earlier failure.

Unknown data means incomplete coverage. It does not prove recovery or create a
physical fault.

## Lifecycle

Each source keeps one current/last occurrence. Duplicate observations retain
identity and first detection; verified recovery resolves a record; recurrence
creates a new occurrence. Event age and dispatch timeouts bound stale delivery.

Dashboard and TV destinations re-filter active records from current restored
preferences. Phone eligibility is consumed once per occurrence. A later route
change, arrival home or pause expiry does not replay an already-consumed notice.

Home/away delivery uses fresh GPS or matching kiosk Wi-Fi evidence. It is not a
guarantee of physical location. Both selected switches mean always, including
unknown presence.

## Dishwasher candidate boundary

The generated [coverage catalogue](household_attention_coverage.md) owns the
candidate's exact source inventory. The
[dishwasher observation period](current_state.md#dishwasher-observation-period)
owns its scope, deployment state, limitations and acceptance gates.

## Limits

- HA accepting a notify action does not prove handset receipt.
- Grouped entity availability is not physical operation proof.
- The store retains bounded current/last occurrences, not an archive.
- A crash between phone selection and dispatch can lose a notice.
- Home Assistant cannot reliably notify about its own complete outage.
- Physical acceptance and preference state require live observation.

Historical decisions and hashes are in the
[receipt index](household_attention_index.md#historical-installation-evidence).
