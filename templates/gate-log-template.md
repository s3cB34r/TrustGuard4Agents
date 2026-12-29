# Gate Run Log

One entry per gate run. Copy the entry block below for each new run.
Never edit a completed entry — corrections go into a new entry that
references the original run number.

**Register:** [where this log lives in your environment]
**Owner:** [OWNER]
**Verdict rules:** PASS / WARN / BLOCKED / UNKNOWN — UNKNOWN is
fail-closed; the worst relevant single-stage state decides; a WARN
requires the Owner's explicit GO; a GO never lifts BLOCKED or UNKNOWN.

---

## Run #0000 — [artifact name]

| Field | Value |
|---|---|
| Artifact | [name] |
| Source | [official repository / registry URL] |
| Version / commit | [release tag or commit hash] |
| SHA-256 | [hash(es) of the artifact(s)] |
| License | [license found, or "none"] |
| Date / time | [YYYY-MM-DD HH:MM, timezone] |
| Checked by | [checking agent] |
| Reviewed by | [reviewer, or "—"] |

### Per-stage results

| Stage | Result | Notes |
|---|---|---|
| 0 — External scanner pass | | |
| 1 — Provenance and integrity | | |
| 2 — Dependencies | | |
| 3 — Known vulnerabilities | | |
| 4 — Static analysis | | |
| 5 — Isolated install / runtime tests | | |
| 6 — Network / filesystem monitoring | | |
| 7 — Private data & credentials protection | | |
| 8 — Re-check of installed software (if applicable) | | |

### Verdict

- **Overall verdict:** [PASS / WARN / BLOCKED / UNKNOWN]
- **Deciding stage(s):** [stage numbers that set the overall state]
- **Owner GO (WARN only):** [reference to the approval, or "—"]
- **Open points:** [what remains unresolved]
- **Next re-check:** [date or trigger, e.g. "before update"]
