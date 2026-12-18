# Sundry QAQC web app: draft proposal

Replaces the "Management Visitation Checklist" Power App. Draft for discussion, December 2026.

## 1. Problems to fix

| Today | In the web app |
|---|---|
| A returning auditor cannot submit | Every answer autosaves to a server-side draft |
| Connection loss puts the visit at risk | Answers and photos queue on the phone and upload when the signal returns |
| Results live mainly in emails | Dashboard over every visit; email becomes a notification |
| No way to skip a section | "Not applicable" per question and per section, left out of the score |
| Manager on duty is free text | Pick list per branch, with "Other" |
| Reviewer actions are undefined | Tracked actions with owner, due date and status |
| Auditor showed as "work flow" | Each person signs in with their own Microsoft account |

## 2. Roles

| Role | Can do |
|---|---|
| Auditor | Start, edit and submit their own visits |
| Area manager | See their area's branches, assign and close actions |
| Operations manager | See everything, close actions |
| Branch manager (to confirm) | See their branch, respond to actions |
| Admin | Manage branches, people, sections and questions |

## 3. Pages

1. Sign in (Microsoft 365)
2. Home: my drafts, my open actions, New visit
3. Visit setup: branch, manager on duty (name, date and day are automatic)
4. Section list with progress for all 14 sections
5. Section: score or N/A, comment and photos on each question
6. Review and submit: missing answers, score preview, recipients pre-filled by area
7. Visit report: scores, comments, photos, AI brief, actions
8. Dashboard
9. Action tracker
10. Admin

## 4. Dashboard

```
[ Date range ] [ Area ] [ Branch ] [ Section ] [ Auditor ]

 Average score | Visits done | Branches not visited | Open actions | Overdue

 Score trend (by week or month)      | Branch ranking (with change)
 Branch x section heatmap            | Most repeated issues
 All visits: searchable, sortable table, export to Excel
```

Every number opens the visits behind it. Area managers see only their own area.

## 5. Scoring (needs a decision)

With No = 1 and Yes = 5, the lowest possible score is 20% if the score is shown as total / maximum.

- Proposed: `(score - 1) / 4`, averaged over applicable questions. This gives a true 0 to 100%.
- Alternative: keep the current formula so old and new results compare directly.

Also needed: the score bands, whether sections are weighted, and whether any question is critical (fails the visit on its own).

## 6. Architecture

A React (TypeScript) front end using React Router, with a small Node API behind it. The database, mail and AI keys stay on the API side. Screens are in [qaqc-visual-draft.html](qaqc-visual-draft.html).

| Part | Choice |
|---|---|
| Front end | React and React Router, installable on the phone for offline queueing |
| API | Node, which also checks what each role may see |
| Sign in | Microsoft Entra ID, the same approach as the staff ID card app |
| Database | PostgreSQL, or MySQL if the host only offers that |
| Photos | Server disk or object storage, compressed on the phone before upload |
| Email | Microsoft Graph |
| AI | Server-side only, run in the background after submit |

SharePoint: recommended approach is to move to the app's own database and import past visits once. Keeping 10 to 15 lists as the database would make the dashboard slow to build and query. If other reports read those lists, add a one-way copy from the app to SharePoint.

Main tables: `areas`, `branches`, `users`, `sections`, `questions`, `visits`, `answers`, `photos`, `actions`, `action_updates`, `ai_findings`.

Questions are versioned, so editing a checklist does not change old visits.

## 7. Where AI fits

Rule: the database calculates every score and count. AI reads comments and photos. A person approves anything it proposes. The app works fully if AI is switched off.

| Order | Feature | What it does | Value |
|---|---|---|---|
| 1 | Issue tagging | Turns each comment into category, severity and the question it came from | Makes free text filterable and shows repeat problems across branches |
| 2 | Visit brief and suggested actions | Top problems, each linked to its evidence, with a draft action, owner role and due date | Reviewer accepts, edits or rejects |
| 3 | Consistency check before submit | Flags cases such as a score of 5 with a comment about expired goods | Better data quality; never blocks submission |
| 4 | Weekly digest | Writes up the week for each area manager from figures the database calculated | Less reading |
| 5 | Photo review | Flags unusable photos and visible problems | Advisory only; test accuracy first |
| 6 | Ask the data | Questions in plain English, answered through a fixed set of permission-checked queries | Later, once there is history |

Not needed: model training or a vector database. Overdue actions and score drops are plain rules, not AI.

### Implementation

- One server module calls the model, so the provider or model can be changed in one place.
- Model: Claude Opus 5.5 (`claude-opus-5-5`), $4 per million input tokens and $20 per million output tokens.
- Structured outputs, so results are valid data that can be stored and counted.
- Message Batches (half price) for the weekly digest and for tagging imported history.
- Before release, compare the AI's tags with tags a QAQC person gave to about 50 real visits.

### Rough AI cost

Assumes about 6,000 input and 1,500 output tokens per visit for tagging and the brief, and 30 photos of about 1,500 tokens each for photo review. Visit volume is not yet known; 300 a month is a placeholder.

| Scope | Per visit | 300 visits a month |
|---|---|---|
| Tags and brief | about $0.05 | about $16 |
| With photo review | about $0.25 | about $75 |

### Approval needed

Comments and photos would be sent to an outside AI service, and photos may show staff or customers. The CTO should approve this first. Claude is also offered through Microsoft Foundry, billed through Microsoft, which may suit the company; its data terms still need checking.

## 8. Phases

1. Sign in, checklist, autosave, photos, submit, email, visit report
2. Dashboard, action tracker, admin, history import
3. AI features 1 to 4
4. Photo review and ask the data

## 9. Open questions

**For Glory**
1. All questions for the 14 sections, and which are Yes/No
2. The SharePoint list names and columns
3. What reviewers can actually do on the review page
4. The current score formula and bands
5. Visits per month, number of branches, photos per visit
6. Does anything else read the SharePoint lists?

**For the CTO**
1. Hosting and database
2. App registration, including permission to send mail
3. Approval to use an AI service on visit data
