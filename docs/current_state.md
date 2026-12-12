# Current state

This page is the authoritative summary for this repository. It separates
accepted source, in-progress work and live evidence. A Git revision, a deployed
file hash and a user-observed device result are different kinds of evidence.

Last reconciled: 12 December 2026.

## Repository state

| Area | Evidence | Meaning |
|---|---|---|
| Accepted `main` | `56039824c27d50bb9fe86b28e1973e0631ec1588` | Current merged repository baseline; not a statement about every live file |
| Household Attention on `main` | 24 source definitions | PR #11 is merged; later trial revisions are historical or superseded |
| Open pull requests | None at this review | PRs #14 and #15 are closed, not merged; their feature refs are no longer active |
| Local dishwasher work | `feature/dishwasher-home-dashboard`, runtime commit `c03c3c53d0ce9f09d606e5870e861f978dd49a2a` | Unpushed WIP, not part of `main` |
| Dishwasher source inventory | 30 definitions on the local branch | Six dishwasher sources are added to the 24-source baseline |
| Branch documentation | Documentation-only cleanup is developed on the dishwasher branch | Later documentation commits do not change the live runtime commit; no runtime edit is part of this pass |

## Live Home Assistant state

The live Pi is not expected to have the same Git `HEAD` as the repository.
At the last verified deployment it was `/config` at
`03044bbc8f9da2fd4b75157622c49557afa8b5d7`, with reviewed files deployed on top.

On 12 December 2026, the nine dishwasher runtime payload files from exact
runtime commit `c03c3c5` were staged, hash-checked, installed and validated with
`ha core check`. One approved Core restart completed on HA 2026.12.2. No
dishwasher cycle, notification, door-clear event or physical appliance action
was forced during deployment.

This establishes deployment/configuration evidence only.

## Dishwasher observation period

The dishwasher candidate is **installed for observation, not merged and not
fully accepted**.

Pending live acceptance includes:

- A natural completion event creates one completion outcome.
- A ready-to-unload condition is created by that event.
- A later closed-to-open door transition clears the ready item.
- No replay occurs after an HA restart.
- Rinse-aid and cleaning reminders resolve when ThinQ reports them cleared.
- Connectivity and error behaviour match the documented source definitions.
- The desired destination switches are enabled and behave as expected.

New helper values are restored runtime preferences. Installing definitions does
not prove that new dashboard, TV or phone destinations are enabled.

Current limitations of this candidate:

- Error events use the existing one-shot event lifecycle; they are not persisted
  until a later normal-status state.
- Completion and ready-to-unload acceptance has no natural-cycle evidence yet.
- No dishwasher light indication was implemented.
- No remote start, stop or programme-control action was added.

Those limitations are follow-up implementation or acceptance items, not
documentation defects.

## Earlier accepted work

PR #11 merged to `main` and superseded the open-PR wording in older trial files.
The accepted Household Attention baseline includes conditional phone routing,
generated delivery controls, grouped device monitoring, the shared inbox and
the TV feed. Historical receipts remain useful for rollback and decision
evidence, but their “current” and “pending” statements describe the date of
that receipt.

## Documentation audit — 12 December 2026

| Classification | Confirmed finding and treatment |
|---|---|
| Incorrect current-state claim | PR #11 was still described as open in several secondary documents; stale hashes/source counts and an obsolete branch were removed from primary guidance |
| Historical content in the wrong location | Trial procedures and receipts were relabelled as dated evidence; current state now has one authoritative page |
| Duplicated documentation | README, attention index and user guide no longer repeat deployment receipts; they link to current state and historical evidence |
| Generated-file mismatch | None in the dishwasher branch: generated coverage and controls match the 30-source configuration |
| Broken/obsolete link | Internal links and anchors pass local checking. The accepted-handoff branch URL remains only inside an explicitly historical text file |
| Missing current information | Dishwasher natural-cycle and restored route preference acceptance is unresolved and listed above as WIP |

The README links to this status page and the source-derived catalogue rather
than duplicating revision, source-count or acceptance details.

## Evidence boundaries

- **Repository state** is established by the checked-out Git tree and GitHub.
- **Live state** requires a named read-only comparison with Home Assistant.
- **Local uncommitted work** is not deployed until explicitly copied and verified.
- **Open/merged PR state** comes from GitHub, not branch names or old receipts.
- **Historical receipts** preserve what happened at a specific date/revision.
- **Proposed behaviour** is not installed merely because it is documented.

For implementation detail, use the
[current Household Attention architecture](household_attention_architecture.md).
The companion Bravia feed has a separate accepted LAN security boundary; see
[Bravia's accepted LAN security boundary](bravia_ambient_host.md#accepted-lan-security-boundary).

Return to the [documentation index](index.md).
