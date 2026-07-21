# Student Information System structure

**Status:** Conceptual architecture; vendor and legal review required before implementation

## SIS role

The SIS is the authoritative operational record for who the learner is, whether participation is authorized, where the learner is placed, and what formal Academy milestones have been approved. It is not the lesson-delivery system.

## Core domains

### Identity and relationships

- Learner record and Academy identifier
- Preferred name and age/grade band
- Guardian relationships and authorized contacts
- Emergency contacts
- Staff, instructor, mentor, and reviewer roles

### Consent and eligibility

- Program participation consent
- Privacy and media choices
- Laboratory and field-activity permissions
- Research-specific consent or approval status
- Competition interest and submission authorization
- Consent version, signer, date, expiration, and withdrawal

### Placement and enrollment

- Diagnostic administration and reviewed placement decision
- Level, cohort, start/end dates, delivery mode, and assigned staff
- Prerequisite gaps and approved support plan
- Enrollment status and change history

### Learner support

- Accessibility plan indicator and implementation responsibilities
- Minimum necessary accommodation instructions
- Escalation owner and review date
- Sensitive source documentation stored only in an approved restricted system, not in GitHub or general LMS content

### Participation and progression

- Attendance or participation summary
- Gateway mastery summary received from the LMS
- Safety and integrity clearance status
- Human-approved remediation, reassessment, acceleration, progression, and completion decisions
- Portfolio index or link, not duplicate artifact storage

### Safety and incidents

- Training acknowledgements
- Authorized supervision level
- Incident, concern, and escalation records with restricted access
- Resolution authority, actions, and required follow-up

### External opportunities

- Competition or program identifier
- Current-cycle eligibility review
- Required consent, nomination, mentor, proctor, and submission status
- No field representing guaranteed acceptance, award, internship, or advancement

## Minimum lifecycle states

Inquiry → consent pending → diagnostic scheduled → placement review → enrolled → active → support hold or remediation → level completed → continuing or exited.

## Required controls

- Role-based access and least privilege
- Guardian and learner identity verification appropriate to risk
- Complete audit history for consent and consequential decisions
- Data minimization and documented retention/deletion periods
- Export, correction, and withdrawal procedures
- No automated progression, discipline, safety, or child-protection decisions
- No credentials, secrets, or identifiable learner data in GitHub

## SIS reports

- Enrollment and capacity by cohort
- Missing consent or safety clearance
- Placement and prerequisite support needs
- Progression decisions awaiting qualified review
- Accessibility actions due
- Competition eligibility reviews due
- Completion and exit summaries
