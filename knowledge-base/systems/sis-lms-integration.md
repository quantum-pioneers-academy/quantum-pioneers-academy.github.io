# SIS–LMS integration boundaries

**Status:** Conceptual data contract; security and privacy review required

## Ownership rule

The SIS answers **who may participate and what has been formally approved**. The LMS answers **what learning was delivered and what evidence was produced**. GitHub answers **what the approved architecture and content specifications are**.

## Controlled data flow

| Direction | Permitted data | Prohibited or restricted data |
| --- | --- | --- |
| SIS → LMS | Academy learner ID, preferred display name, cohort, level, enrollment state, approved support instructions, supervision constraints | Full guardian records, emergency contacts, consent documents, incident narratives, medical documentation |
| LMS → SIS | Module completion summary, gateway mastery summary, safety/integrity check status, portfolio index, review-needed flags | Full chat history, unnecessary clickstream, draft reflections, raw source files unless specifically required |
| GitHub → LMS/Sites | Approved curriculum text, outcomes, templates, policy versions, public links | Learner records, credentials, submissions, private incidents |

## Minimum integration events

- Learner enrollment created, updated, paused, or ended
- Level placement approved
- Support instructions changed
- Module evidence complete
- Gateway mastery recommended
- Safety or integrity review required
- Portfolio ready for human review
- Progression or completion approved in the SIS and released to the LMS

## Identity model

Use an opaque Academy learner identifier between systems. Do not use an email address as the permanent integration key. Keep guardian identity and authorization in the SIS. Provision only the minimum LMS account data needed for the delivery model.

## Failure behavior

- A sync failure must not erase evidence or silently change placement.
- Conflicting records enter a human reconciliation queue.
- Consent withdrawal or safety suspension propagates promptly and blocks applicable activities.
- The last verified state and source system remain visible in the audit record.
- No system infers consent or eligibility from LMS participation.

## Security baseline

- Encrypted transport and approved credential storage
- Least-privilege service accounts
- Field-level mapping and validation
- Audit logs for consequential changes
- Retry limits and duplicate-event protection
- Tested backup, recovery, export, correction, and deletion workflows
- Separate development/test data with no real child records
