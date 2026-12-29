# Example Gate Run — SYNTHETIC EXAMPLE

> **This is a fully synthetic example.** The tool, its version, its
> hashes, and every finding below are invented for illustration.
> No real software was checked. Hash values are placeholders shortened
> for readability.

## Run #0001 — `example-tool` (fictional)

| Field | Value |
|---|---|
| Artifact | example-tool |
| Source | https://example.invalid/example-tool (fictional URL) |
| Version / commit | v9.9.9-example |
| SHA-256 | `0000…aaaa` (placeholder) |
| License | MIT (fictional license file present) |
| Date / time | 2026-01-01 10:00, UTC |
| Checked by | checking-agent |
| Reviewed by | reviewer-agent |

### Per-stage results

| Stage | Result | Notes |
|---|---|---|
| 0 — External scanner pass | WARN | Scanner flags one pattern in a test fixture; classified as test data after manual review. |
| 1 — Provenance and integrity | PASS | Official source, license present, release tag pinned, hashes recorded. No signature published → noted, not blocking for this artifact class. |
| 2 — Dependencies | PASS | Lockfile present; 4 direct, 11 transitive dependencies, all hash-pinned. No install scripts. |
| 3 — Known vulnerabilities | WARN | One fictional moderate advisory in a transitive dependency; not reachable in the intended use (the affected function is never called). |
| 4 — Static analysis | PASS | No shell execution, no `eval`, no unexpected network calls, no hardcoded secrets. |
| 5 — Isolated install / runtime tests | PASS | Installed in a dedicated environment; synthetic-data test completed within limits; behaviour as documented. |
| 6 — Network / filesystem monitoring | PASS | Only the endpoint declared beforehand was contacted; file access stayed inside the tool's own directory. |
| 7 — Private data & credentials protection | PASS | Telemetry off and verified off; no access to agent state or connected accounts. |
| 8 — Re-check of installed software | — | Not applicable (first admission). |

### Verdict

- **Overall verdict:** **WARN**
- **Deciding stage(s):** 0 and 3 — the worst relevant single-stage
  state decides, so the two WARNs set the overall verdict despite the
  PASS results elsewhere.
- **Owner GO (WARN only):** granted by the Owner after reviewing the
  stage 3 reachability note; scoped to this version only.
- **Open points:** re-run stage 3 as soon as the fictional upstream
  project publishes a fixed release.
- **Next re-check:** before any update, or in 90 days, whichever
  comes first.

### What this example demonstrates

- A WARN is not a failed run — it is a named, bounded risk that a
  human explicitly accepted.
- Had the stage 3 advisory been reachable, the verdict would have
  been **BLOCKED**, and no Owner GO could have lifted it.
- Had the scanner for stage 0 not been installed, stage 0 would have
  been **UNKNOWN** — and UNKNOWN would have blocked admission exactly
  like a BLOCKED, until the stage could actually be run.
