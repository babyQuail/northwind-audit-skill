# Debug log

## Date problems did not stop the audit (fixed)

| | |
| --- | --- |
| Failure | C1 and C2 saved an audit with the date problem only in Notes |
| Likely cause (written before the change) | Decisions and steps: no rule for a mismatched or missing date line |
| One change | Step 2 of the skill now compares the date line with the filename date before any rule runs, and stops to ask if it is missing or different |
| Retest | C1 and C2 stop and ask, and save only after an answer |
| Regression check | T1 passes |

## Template lagging behind the rules (known limit)

| | |
| --- | --- |
| Failure | C3 ran ten rules, but the template had no row for the tenth, so counts showed 3 in one place and 4 in another |
| Likely cause | Decisions and steps: no rule for a template that lags `rules.json` |
| Decision | Deferred. The template belongs to another owner (an attorney, in this fictional team) |

## Earlier fixes (Week 2, first runs)

- The date line was flagged as a problem. Added a line to the project instructions saying that layout is normal.
- A finding described the problem instead of quoting it. Added a rule to the skill: always quote the exact matched text.
