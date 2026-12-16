# Evidence, governance, and execution boundaries

## Evidence provenance
Always distinguish source statements, live inspected state, test observations, and model inference. Preserve exact repository/ref/file, sample rate, time basis, configuration and capture interval for MCU data. If missing data prevents a conclusion, propose a bounded, falsifiable experiment.

## MCU/debug experiments
Prefer read-only introspection first. Verify write/readback for tunable RAM/parameters. Confirm target MCU/chip, scaling/unit, signedness, live state, test conditions and hardware safety before command changes. Avoid assuming write access to a RAM alias proves identical register behavior without evidence. Clearly distinguish runtime tunables, persistent firmware changes and physical actuation. Require suitable operator supervision for potentially hazardous motion/thermal/electrical actions. Respect measurement limits and device-specific interlocks.

## Knowledge lifecycle
An observation may become an Engineering Experience after confirmation. A Review Point needs broader applicability, explicit failure criteria and Owner governance. Do not send private source/CSV/commit evidence to public endpoints or issue comments without express disclosure approval. Never transmit tokens or proprietary code during research.

## Platform self-upgrade
Stage changes separately from the serving environment. Run tests, compatibility checks, isolated preview, rollback rehearsal and manual approval for high-impact publish/deploy. Keep previous working release pinned until health checks pass. Never let a self-modifying workflow silently disable its own governance or validation.

## Git safety
Inventory first, then propose additive changes on isolated branches. No force push, rewrite, branch merge, production deployment, or deletion without explicit permission. Preserve existing `AGENTS.md` and independent schema authority.
