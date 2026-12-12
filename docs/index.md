# Documentation

## 1. Repository entrance

- [README](../README.md): public overview and main dashboard purpose.

## 2. Current setup and architecture

- [Current state](current_state.md): authoritative distinction between `main`,
  local work, open PR work and the live HA installation.
- [Configuration dependencies](configuration_dependencies.md): integrations,
  UI-owned dependencies and known non-YAML setup.
- [Household Attention architecture](household_attention_architecture.md):
  current implementation concepts and boundaries.
- [Bravia ambient host](bravia_ambient_host.md): companion-system ownership and
  accepted historical deployment evidence.

## 3. User guidance

- [Household attention user guide](household_attention_user_guide.md): everyday
  controls, delivery, pauses and interpretation of appliance reminders.

## 4. Development and deployment

- [Development workflow](local_development_workflow.md): branch, review,
  deployment, acceptance and rollback procedure.
- [Repository instructions](../AGENTS.md): safety and approval boundaries.
- [Pull request template](../.github/pull_request_template.md): required review
  and live-acceptance evidence.

## 5. Current status and known limitations

- [Current state](current_state.md#dishwasher-observation-period)
- [TODO](../TODO.md)
- [Household attention coverage notes](household_attention_coverage.md#grouping-and-limits)

## 6. Design evolution

- [Diagnostic monitoring proposal](household_attention_diagnostics_plan.md)
- [Historical Household Attention design narrative](household_attention.md)

## 7. Historical trials and deployment receipts

- [Automation reliability receipt](automation_reliability.md)
- [Black-fan receipt](arlec_black_fan_dashboard_notes.md)
- [Initial Household Attention trial](household_attention_trial.md)
- [Living-room pair trial](household_attention_living_room_trial.md)
- [Grouped-device trial](household_attention_grouped_trial.md)
- [Conditional-routing and reconciled-control receipt](household_attention_presence_trial.md)
- [Original accepted-handoff compatibility note](household_attention_accepted_handoff.txt)

## 8. Generated coverage and reference

- [Household attention coverage](household_attention_coverage.md): generated
  from `attention/sources.yaml`; verify with
  `python tools/build_attention_controls.py --check`.

Historical receipts preserve revision hashes, decisions and rollback evidence.
They do not establish today's repository or live Home Assistant state unless the
[current-state page](current_state.md) says so.
