# Daily operating rhythm and handoffs

## How agents talk to each other
One file per handoff in `handoffs/`, named `<date>-<from#>-to-<to#>-<topic>.md`:
```
From: #11 Social Scheduler   To: #9 Claims Checker
Task: Check the week-50 honey posts
Input: drafts/2026-12-14-honey/social-week.md
Due: today   Status: OPEN | DONE | BLOCKED (reason)
```
The Mall Director reads every OPEN handoff each morning.

## Daily (about 30 minutes of GAT time)
| When | Who | What |
|---|---|---|
| Morning | #1 Mall Director | Reads handoffs and metrics, writes `drafts/<date>-daily-plan.md` (max 5 tasks) |
| Day | #2, #6, #11, #12 | Do their assigned tasks into `drafts/` |
| Day | #9 Claims Checker | Checks every draft; BLOCKED drafts go back to the author |
| Evening | GAT | Approves, edits or rejects; moves approved files to `approved/`; posts by hand |
| Evening | #1 Mall Director | Logs what GAT approved or rejected in `evals/` |

## Weekly (Monday)
- #18 Analytics Reporter: fills `metrics/weekly.csv` from real exports GAT provides.
- #1 Mall Director: one-page brief: what made money, what didn't, the plan for next week.
- GAT: decides next week's priorities and any spending.

## Week-by-week pilot
| Week | Focus |
|---|---|
| 1 | Fill fact sheets. Registry campaign plus honey listing. First week of posts. |
| 2 | Daily posting, short videos. Registry follow-ups. First metrics. |
| 3 | Plan the AATP live-selling pilot. Start #4 Product Scout (merchant prospects). |
| 4 | Run the live pilot. Measure. Keep what earns, drop what doesn't. |
