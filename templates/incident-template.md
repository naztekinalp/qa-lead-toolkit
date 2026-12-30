# Quality Incident Template

Use this after any production issue that reached users or was caught late in the release cycle. Keep it blameless and fill it within 48 hours while details are fresh.

## Summary
[One sentence: what broke and for whom]

## Timeline
- Detected: [date / time, by whom or which alert]
- Mitigated: [date / time]
- Resolved: [date / time]

## What happened
[Short description of the failure and how it showed up]

## Impact
- Users / customers affected: 
- Features or flows affected: 
- Severity: Critical / High / Medium / Low

## Root cause
[Technical cause, not the person]

## Detection gap
- Why didn't tests, review, or monitoring catch this earlier?
- Which layer should have caught it (unit, API, E2E, monitoring)?

## Prevention actions
| Action | Owner | Due date |
|--------|-------|----------|
|        |       |          |

## Follow-up
- [ ] Regression test added for this scenario
- [ ] Release checklist or Definition of Done updated if needed
- [ ] Summary shared with stakeholders
