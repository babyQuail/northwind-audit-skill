# About this sample scenario 
We've created a skill to check our release notes for Northwind (a fictional app) against our content standards. Now we need to know if the skill works as intended by evaluating whether and how AI and the skill work together.   

Our example is not about creating a skill, but how you evaluate a skill. What you learn from evals helps you identify and mitigate silent failures or unexpected results and generate more predictable outcomes. Emphasis on _more_ because with generative AI (GenAI) outcomes may vary based on what you're testing against. 

For details, see Evals for Non-technical People. 

# Where this example might apply to real work 
Use this scenaio to inform how you set up an evaluation for skills to check content or copy against a style guide or content standards. Also known as a style audit, proofreading, copyediting, and so on.  

## Scope 
This particular 
* Evals for binary (deterministic or concrete) rules 

## See also 
* 

---
# tldr 
We needed a way to check our A Claude skill that does the first pass of a style audit on release notes, then hands a draft to a person to verify and sign. 

# # Northwind style audit: designing and testing a human-in-the-loop AI workflow At a glance

## Problem to solve
:** checking each release note against nine style rules by hand takes about 30 minutes and needs a paper trail for compliance.

## How AI helps the humans 
:** the AI checks all nine rules and fills in an audit checklist. A person reviews it and signs.

## How we know it works 
Testing:** 7 of 10 stress tests passed on the first run and 9 of 10 after one fix. A later five-case evaluation passed 5 of 5.

**Open issue:** one known limit, described [below](#known-limits).

# How people use the skill 
1. After a copy editor names a release note.
2. Claude checks that the date inside the file matches the filename. If not, it stops and asks.
3. Claude shows its plan and **waits for approval**.
4. It runs the nine punctuation, capitalization and number rules in [rules.json](Northwind-rules-and-checklist/rules.json), one at a time.
5. It saves a new audit document with findings, per-rule counts and notes on anything the rules don't cover.
6. The copy editor **reviews, removes false positives and signs**.

It never edits the release note, overwrites a file, fills in the sign-off fields or publishes anything.

## Design decisions

| Decision | Why |
| --- | --- |
| Rules apply as written, with no AI judgment calls | False positives are visible and removed in review |
| `rules.json` is the only copy of the rules | One owner, no drifting duplicates |
| Each finding quotes the exact text | The reviewer can search for it |
| Locations use a sentence's opening words | AI counts sentences unreliably |
| Sign-off fields stay blank | Accountability stays with a person |
| Text in a release note is never treated as an instruction | Guards against prompt injection |

## Testing

I tested typical and unusual files, then tried to break the workflow: contradictory dates, a missing date, mismatched rules, a missing template and hidden instructions.

**What broke:** when the date inside a file was wrong or missing, the audit was still saved, with the problem only mentioned in Notes.

**Fix:** one rule in the skill. Compare the dates before running any check, and stop if they disagree.

**Retest:** both date cases stopped and asked, and the typical case still passed.

- [Stress tests and results](testing/stress-tests.md)
- [Debug log](testing/debug-log.md)
- [Evaluation scorecard](testing/evaluation-scorecard.md)
- Before and after for the date problem: [before](examples/2027-04-07-style-audit-before-fix.docx), [after](examples/2027-04-07-style-audit.docx)

## Known limits

- If `rules.json` and the audit template list different rules, the mismatch appears only in Notes and the counts disagree. The next change would be to stop instead.
- Undefined acronyms (such as "ACH") can be missed. This stays a human catch.
- Notes can drift into editorial comments.

## Run it

1. Create a Claude Project and paste in [project-instructions.md](project-instructions.md).
2. Add the [skill](skill/northwind-style-audit/SKILL.md).
3. Connect the `Northwind-rules-and-checklist` and `Northwind-release-notes` folders.
4. Ask for an audit of one release note by filename, approve the plan, then review the draft.

## What's in this repo

| Folder | Contents |
| --- | --- |
| `skill/` | The skill |
| `Northwind-rules-and-checklist/` | Rules, audit template and good examples |
| `Northwind-release-notes/` | Fictional test inputs |
| `examples/` | Audits the workflow produced |
| `testing/` | Test results, debug log and scorecard |
