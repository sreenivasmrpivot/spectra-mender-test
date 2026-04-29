<!-- @spectra-mender draft_id=w17-strict-v21113_prd_b5fa5d1ffb3c-1777578637 -->
# mender: add @implements markers to prd (v21113_prd_b5fa5d1ffb3c)

Origin rule: `prd.fr_marker_missing` (severity: P3)

## What

Spectra Watchtower fired `prd.fr_marker_missing` (severity P3) on `saas/docs/drafts/prd.json`. The OpenSpec change `v21113_prd_b5fa5d1ffb3c` was auto-created by W1.7 autopipe but flipped to `rejected` because the PRD has 0 `@implements` markers and 0 FR-IDs.

## Why

Spectra's traceability invariant is P0: no PRD without markers. (Founder-elected strict mode, 2026-04-30.)

## Trace

- @implements: FR-V21113-W1-7-STRICT-REJECTION-001,
               FR-V21113-W1-7-PRD-FR-MARKER-RULE-001
- @verifies:   T-INT-V21113-W1-7-AUTONOMOUS-LOOP-001
- rule_id:     prd.fr_marker_missing
- change_id:   v21113_prd_b5fa5d1ffb3c
- ts:          1777578637


<!-- /@spectra-mender -->
