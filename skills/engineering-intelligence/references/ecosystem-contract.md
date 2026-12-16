# Repository ecosystem contract — audit seed (2026-12-16)

This is a bounded audit seed, not a claim of complete code-path validation. Always recheck the current branch and source before substantial engineering changes.

## Accessible repositories and roles
- **FortiorReviewPoints** (`main`): `review-points/canonical`, `schemas`, `review-packs`, `skills`. Governed rules only; compact Skill router/index/core/action layers; stable build must reject unapproved inputs.
- **FortiorKnowledgeContributionSkills** (`main`): `skills/fortior-knowledge-contributor`, `install.py`, Gateway. Two distinct entities: Engineering Experience and Review Point; publication requires Owner governance. Existing installer installs only the current contributor Skill; do not silently change its default.
- **Fortior-Review-Hub** (`main`): Next/vinext web application; `app`, `db`, `worker`, `tests`; governed UI and publishing lifecycle. Repo README is starter-oriented, so implementation status requires code-level verification.
- **FortiorMotorGo** (`master`): `SKILL.md` router, `skills/fortior-go-skill`, `knowledge` and register/domain research. Read authoritative knowledge from this domain repository, but review-rule authority stays in FortiorReviewPoints.
- **Ftscope** (`master`): `AGENTS.md`, `FTSerialTool_1.2.84_Source`, `Document`; records requirements in `Document/需求与待办.md`, generates HTML, protects Scope/variable mapping invariants.
- **7462NBolun** (`feature/融合`): firmware and debug documentation, `AGENTS.md`; changing `Scope_DefaultChannels()` requires matching VOFA CSV and exact column-order validation.

## Not yet accessible
`MCURegister` and `cilian` returned repository 404 under the connected GitHub session. Do not infer they are nonexistent or their content; request access later only if necessary.

## Integration doctrine
- Domain knowledge, experience, review rule and AI workflow instruction are different artifacts.
- A Skill's instructions are not an approved chip fact or review rule.
- Use shared IDs and evidence links, not content duplication or global file copying.
- No forced monorepo or destructive restructure.
- Root `AGENTS.md` and repository-specific constraints take precedence for local build/test/governance procedures.
- No cross-repository auto-sync claim without tests and actual scheduled/triggered implementation.

## Proposed reusable entity model (not yet deployed)
`Project`, `Repository`, `Module`, `Requirement`, `Task`, `AgentRun`, `Experiment`, `Artifact`, `Evidence`, `KnowledgeClaim`, `ReviewRule`, `Release`.
A project can span repositories. A task can have many agent runs. Experiments must link raw data and source revision. No system-wide control plane is asserted to exist simply because these entities are described.
