# EIS-CP01 — Initial 8-repository ecosystem audit (read-only)

Date: 2026-12-16  
Scope: eight repository URLs supplied by the owner  
Status: **PARTIAL — root structure and selected policy/readme files inspected; not full source/data-flow audit**.

## Verified GitHub access

| Repository | Access | Inspected default branch | Root evidence |
| --- | --- | --- | --- |
| FortiorReviewPoints | yes / private | main | README, docs compact architecture, sync note, skill |
| FortiorKnowledgeContributionSkills | yes / public | main | README, contribution architecture, installer, contributor SKILL |
| Fortior-Review-Hub | yes / private | main | root, README, `app` directory |
| FortiorMotorGo | yes / private | master | root, README, SKILL, docs architecture, knowledge directory |
| MCURegister | unavailable / 404 | unknown | no content inspected |
| cilian | unavailable / 404 | unknown | no content inspected |
| Ftscope | yes / private | master | root, AGENTS, Document directory |
| 7462NBolun | yes / private | feature/融合 | root, AGENTS, Document directory |

**Note:** 404 is not evidence that a repository does not exist. No code execution, device test, CI run, production action, or historical branch sweep occurred.

## Architectural observations (verified at inspected paths)
- **Governed review authority:** FortiorReviewPoints explicitly separates candidate contributions from canonical/stable review rules; compact runtime uses manifest, router, index shards and lazy core/action loading. It prohibits publishing ungoverned candidates.
- **Contribution ingress:** FortiorKnowledgeContributionSkills ships a contributor Skill, `install.py`, and Gateway; experience and review points are separate knowledge entities. Its installer currently hardcodes `fortior-knowledge-contributor` and uses a destructive replacement of that Skill's installation directory. The EIS addition must **not** silently modify this installer or its operational behavior.
- **Owner review UI:** Fortior-Review-Hub contains governance, contribution, catalog and snapshot workbenches. Root README appears to remain a vinext starter description, so runtime/publication state needs deeper inspection.
- **Domain knowledge:** FortiorMotorGo routes into a Fortior-domain Skill and has chip/register knowledge directories. The root router is short; the actual domain logic lives deeper.
- **Debugging/firmware invariants:** Ftscope root AGENTS requires tracking requirements and regenerated HTML; it also declares Scope parsing and channel-mapping constraints. 7462NBolun AGENTS requires VOFA CSV to match default Scope channel changes. These requirements must be respected by future automation.

## Evidence-backed preliminary responsibilities
| Responsibility | Existing source of authority | Safe planned EIS interaction |
| --- | --- | --- |
| Governed review-rule publication | FortiorReviewPoints / Owner pipeline | Read stable only; propose candidate with permission |
| Knowledge/experience submission | FortiorKnowledgeContributionSkills Gateway | Stage draft with disclosure approval; never auto-submit |
| Expert governance UI | Fortior-Review-Hub | Study, do not deploy or override workflows |
| Chip and register knowledge | FortiorMotorGo (+ MCURegister pending access) | Retrieve on demand; cite exact file/ref |
| Debugging and MCU experiments | Ftscope + 7462NBolun | Respect existing MCP & instrument capabilities; propose reversible verified experiment |
| Cross-domain engineering research / architecture | New engineering-intelligence Skill | Instruction-only addition, no new knowledge authority |

## CP gates
- **CP01A — audit remaining source paths:** verify actual current interfaces, MCP schema, root AGENTS/instructions on target branches, code/test/CI state and existing command paths. Capture pinned SHAs.
- **CP01B — resolve access gaps:** inspect MCURegister and cilian once access works. Never fabricate contents.
- **CP02 — contract map:** identify truly duplicated schemas, source-of-truth boundaries, reusable adapters and interfaces before designing any shared runtime.
- **CP03 — EIS smoke tests:** trigger on architecture research; do not trigger on routine bug fix. Ensure cited source/version, decision matrix, minimum implementation, explicit uncertainty, and CP acceptance criteria.
- **CP04 — installer integration review:** only after tests and compatibility checks, decide whether to offer EIS as an explicit opt-in install. Preserve default `install.py` behavior until owner approval.
- **CP05 — two case studies:** Ftscope/tool modification and 7462NBolun/firmware debugging; distinguish domain-specific tools from cross-domain research planning.

## Protected operations
No changes to default branches, existing Skills, Gateway, governance pipeline, production data, or site deployment. This branch contains only an additive research Skill and an initial audit document.
