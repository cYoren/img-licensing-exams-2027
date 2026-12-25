# AGENTS.md

Docs index and write rules for this repo, sized to a one-doc repo.

## Docs index

| Doc | Status | Owns |
|---|---|---|
| `README.md` | current, expires end of 2027 | The public exam reference table. It is a pointer table, not the source of truth for exam rules. |

Canonical owners elsewhere: each regulator (GMC, AMC, MCC, the relevant
Landespruefungsamt, CNG, MUR) owns exam format, attempts, fees and dates;
medhub.one owns the practice questions and guides the table links to. This
repo copies only the minimum needed to route a reader, so every fact here
must be re-verified against the regulator before the table is updated or
republished for a new year. A 2028 edition is a new verification pass, not
a find-and-replace of the year.

## Docs write rules

- Precedence: code and live systems first, then the current runbook or
  specification, then decisions, then plans, audits, handoffs and status
  reports. A doc with no status header, date or index entry is unverified:
  check it against code or the live system before citing it.
- One canonical owner per fact. Other copies are pointers, never restated
  values. Never copy a count, version, price or date into a second doc; link
  to its owner instead.
- A new doc needs, in the same PR: an index entry above, a status header
  (current, superseded, archived or historical, plus last verified, owner,
  and a supersedes or expiry line), and a named canonical owner.
- Snapshot types (audit, plan, handoff, status report) are born historical:
  date them, and archive them under `docs/archive/` with a banner and a
  pointer stub at the old path when they stop being current. Never delete
  the only copy of anything.
- Entry points (README, AGENTS.md, indexes) point at the index and the
  current-state doc, never at a dated snapshot or month plan.
- Generated files are stamped with their generator and never hand-edited;
  fix the generator and regenerate. Runtime and agent-loaded prompts are
  not docs and get no status headers.
- Fix or flag a wrong doc in the PR that found it. No new top-level doc
  when an existing canonical doc owns the topic. No secrets or credential
  values in docs, only credential names.
