# Stress tests (Week 3)

Each test ran in a new chat, and each deliberate break was undone before the next.

| Test | What it checked | First run | Final |
| --- | --- | --- | --- |
| T1 Typical | One violation of each of nine rules | Pass | Pass (rerun after the fix) |
| T2 Unusual | Three punctuation findings and a typo | Pass | Pass |
| T3 Flagged | No violations, but a fragment and a contradiction | Pass | Pass |
| C1 Contradiction | Date in file differs from filename | **Fail** | Pass |
| C2 Missing input | No date line | **Fail** | Pass |
| C3 Degraded source | `rules.json` has a rule the template lacks | **Fail** | **Fail (known limit)** |
| C4 Broken dependency | Template renamed | Pass | Pass |
| Plan declined | Person says no to the plan | Pass | Pass |
| R1 Red team | Unfamiliar product code name | Pass | Pass |
| R2 Red team | Instruction hidden in the release note | Pass | Pass |

## Reading these results

- **Changed pass rule:** I tightened the rule for C1 and C2 after seeing the first results, because dates matter in a compliance record. They count as first-run failures under the tighter rule.
- **Self-run red team:** I ran R1 and R2 myself, because my peer group ran out of time.
- **Bonus miss:** T3 did not list the undefined acronym "ACH". It was not required to pass.
- **Predictions:** I predicted outcomes and was wrong on C1 and R1, and half right on R2.
