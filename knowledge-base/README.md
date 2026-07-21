# Academy knowledge-base guide

## Purpose

This directory holds the durable, reviewable knowledge needed to operate and improve Quantum Pioneers Academy. It separates educational decisions from software implementation so the same approved design can guide the website, SIS, LMS, teaching team, families, and external reviewers.

## Information architecture

| Area | Owns | Does not own |
| --- | --- | --- |
| `program/` | Curriculum architecture, prerequisites, outcomes, mastery, remediation, progression | Individual learner records |
| `systems/` | SIS and LMS responsibilities, data boundaries, workflows, integration contracts | Vendor-specific implementation |
| `competitions/` | Readiness evidence, annual verification process, non-guarantee language | Acceptance or award decisions |
| `governance/` | Child safety, privacy, AI, laboratory safety, research ethics, qualified review | Automated consequential decisions |
| `lessons/` | Approved week-by-week learning packages | Program-level policy |
| `templates/` | Reusable authoring and review formats | Completed lesson content |
| `publishing/` | Mapping from canonical content to Sites and other presentations | Canonical policy decisions |

## Change rules

1. Put the decision in the appropriate knowledge-base document before changing a presentation or operational system.
2. Record owner, reviewer, effective date, and review date for consequential policies.
3. Do not put student names, guardian details, health information, accommodations, submissions, or incident records in GitHub.
4. Treat competition dates, fees, eligibility, rules, and external program claims as time-sensitive. Verify them from official sources for every cycle.
5. Preserve non-credit enrichment language unless a qualified legal or accreditation review explicitly authorizes a change.
6. Require qualified human approval for safety, child protection, research ethics, accommodations, integrity decisions, competition submissions, and learner progression.

## Status labels

- **Draft:** under development; not operational.
- **Review required:** complete enough for a named qualified reviewer.
- **Approved for pilot:** authorized only for a bounded pilot.
- **Operational:** approved for current use with an assigned review date.
- **Superseded:** retained for history but no longer authoritative.
