# Design: accept / reject rule verdicts from the live map

Status: **draft / our branch only** (not an upstream issue). Builds on the rule
ledger (`record_rule_outcome` / `rule_health` / `challenge_rule`, schema v6).

## Why (our goal)
We want MIRSAD to help run the **MY-LONDON 3D build pipeline**, whose rules tell
the build what to do / not do. Those rules need **monitoring → tweaking →
promotion** over time. The rule ledger already *records* verdicts and scores
rule health; what's missing is a fast, human-in-the-loop way for the operator to
**give those verdicts** — ideally right on the map, which is the one human
surface. Accept/reject turns the map from a passive dashboard into the operator's
rule-curation console.

Baseline this must move (see `mirsad-evidence/appraisal-log.md`): 9/18 rules
flagged, several ~80–100% false. Success = the operator can retire/true-up rules
faster, and `rule_health` improves (fewer flagged, sharper true-share).

## What it does
On the map, a **rule** (an entity of type `rule`, or any node with
`rule_outcomes`) gets two operator actions in its side panel:
- **Accept** → the rule's latest finding was real → record a `true_red` outcome.
- **Reject** → the finding didn't matter → record a `false` outcome
  (`artefact` by default; `threshold` / `passed_on_drive` as sub-choices later).

Each click appends one `rule_outcome` authored by the operator. `rule_health`
immediately re-scores; the map reflects the new state on its next poll.

## Design principles (inherit MIRSAD's safety model)
1. **Additive, never destructive.** Accept/reject only *append* outcomes. No
   memory, fact, decision or rule is ever deleted or overwritten. (Same stance
   as: facts invalidated-not-deleted; no delete tool over MCP; owner-only purge.)
2. **Owner-only.** Verdicts are the operator's call — mirrors the deliberate
   "no resolve tool over MCP; owner rules from the CLI" decision (#20). The map
   write path must be gated so only the operator can use it (see Security).
3. **Reversible / undo (nearly free).** The ledger is append-only and
   timestamped, so "undo" = append a correcting entry (or a dedicated
   `undo_last_operator_verdict` that marks the prior one superseded). History is
   kept; you can always see what was accepted/rejected and when.
4. **Verifiable.** Every use is measurable against `rule_health` (flagged count,
   true/false share) — no "sounds good" without a number.

## Shape (phased)

### Phase 1 — server write path (owner-only)
- New route, e.g. `POST /rule/verdict` with `{rule, verdict, ref?, evidence?}`.
- Gated **owner-only**: only when the request is loopback-local *and* (if a
  token is set) carries it — i.e. stricter than reads. Never exposed as an MCP
  tool (agents must not self-grade, consistent with the ledger's intent).
- Handler calls the existing `record_rule_outcome(... recorded_by="operator")`.
- Returns the updated `rule_health` row for that rule so the map can update.

### Phase 2 — map UI
- Side panel for a rule node shows: current verdict counts, true/false share,
  whether it's flagged, last true finding — then **Accept** / **Reject** buttons
  (and a small **Undo** of the operator's last verdict on that rule).
- A map filter/toggle to highlight **flagged rules** (the ones needing review),
  so the operator can triage the worst offenders first.

### Phase 3 — promotion / retirement workflow
- Mark a well-behaved rule **promoted** (stable, trusted) and a dead one
  **retired** (kept in history, flagged do-not-use). This is the path toward the
  "first-run perfect 3D pipeline": the ledger becomes the source of which rules
  the pipeline should trust.

## Security notes
- Writes must be strictly operator-gated; a stray page or another origin must not
  be able to POST verdicts (the DNS-rebinding Host/Origin guard already covers
  the no-token local case; with a token, require it on the write route).
- The `/health` probe we added stays read-only and content-free; verdict writes
  are a separate, gated route.

## Open questions (for us to decide as data grows)
- Granularity: accept/reject a **rule** overall, or a specific **finding**?
  (Finding-level is richer but needs findings to be addressable on the map.)
- Default reject verdict: `artefact` vs a quick sub-menu.
- Should "promote/retire" be a rule **fact** (e.g. `status=promoted`) so it shows
  in `subject_brief` and can itself be challenged? (Likely yes — reuses existing
  machinery.)

## Relationship to the owner
This is built for our 3D-pipeline goal on our own branch. If it proves useful and
clean, it may be offered to the owner as a PR — but it is **not** filed as an
upstream issue; he is interested in what we build with his code, and this is us
doing exactly that.
