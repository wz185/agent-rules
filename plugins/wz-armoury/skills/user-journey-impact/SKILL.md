---
name: user-journey-impact
description: Lists the user journeys a planned or coded change affects, for end users, internal staff and the engineers who operate the software, and writes them into the pull request description. TRIGGER when planning a change, during self-review, before creating or updating a PR, or when asked which user journeys a change affects. SKIP for monitoring a change after it is deployed.
---

# User journey impact

Find which user journeys a change affects, so they are checked while you build and reviewers see them in the PR.

A user journey is a task a person completes from start to end, for example "customer completes checkout". Include three groups of people:
- End users: customers, on web and mobile app.
- Internal staff: support, sales, finance or operations, in a CRM (customer relationship management system) or admin tools.
- Engineers who operate the software: on-call and support engineers who watch logs, metrics, traces, dashboards and alerts.

A service is not a user. When a change touches an API or event, follow it to the person whose journey depends on it.

## Which stage

Run `gh pr view --json state,baseRefName,body` to find the stage. If `gh` fails for any reason other than "no pull requests found" (not installed, not logged in, detached HEAD), say so and choose only between the planning and self-review stages, which output to chat.

| Stage | Signal | Input | Output |
|---|---|---|---|
| Planning | No code changed yet | The plan and the ticket | Journey list in chat; add it to the plan |
| Self-review | Code changed, no open PR for the branch | The diff against the base branch | Journey list in chat; differences from the plan flagged |
| New PR | You are creating a PR | The pushed branch diff | The `## Affected user journeys` section in the PR body draft |
| Open PR | The PR `state` is `OPEN` | The pushed branch diff | The section updated in the PR body |

If the user is planning or asked for a self-review, use that stage even when a PR is open. Otherwise use the first row that matches.

## Process

1. **Gather.**
   - Planning: skip the diff. Use the files the plan will change.
   - Base branch: the PR's `baseRefName` when an open PR exists, so a stacked PR shows only its own changes. For a new PR, the base you will pass to `gh pr create --base`. Otherwise `gh repo view --json defaultBranchRef -q .defaultBranchRef.name`. If `gh` fails, use `git symbolic-ref --short refs/remotes/origin/HEAD`. If that fails too, ask the user. Run `git fetch origin <base>` first.
   - Self-review diff: `git diff origin/<base>...HEAD`, plus uncommitted work from `git diff HEAD`, plus new files from `git ls-files --others --exclude-standard`. Read the new files in full.
   - PR diff: `git diff origin/<base>...origin/<head>`, where `<head>` is the PR's `headRefName`, or the branch's upstream for a new PR. If the branch has no upstream, say it is not pushed, use the self-review diff, and say the section is based on local work. If `git status` or `git log @{u}..` shows local work that is not pushed, say so and ask before writing the PR body.
   - Skip test, fixture, lockfile and docs-only files. They do not reach a person.
   - Ticket: look for a key such as `ABC-123` in the branch name, then the PR title, then commit messages. Match without case, then uppercase it. Ignore names such as `UTF-8`, `SHA-256` and `ISO-8601`. Confirm the key exists in the issue tracker tool you have (for example Jira), then read its summary, description and acceptance criteria. If there is no key or no tool, say so and continue.
2. **Find entry points.** For each changed or planned file, follow callers until you reach something a person triggers or relies on. Search the current repo only, plus other repos the user names. Count levels of callers from the changed file. After 3 levels with no person found, list the file under "Could not trace". Do not guess. If a file has more than about 10 callers, name the main journeys and add "(wide use)" instead of tracing each caller.
   - UI: page, screen, route, or a component a page uses.
   - API: route handler, then the client that calls it.
   - Async: consumer, job or cron, then what a person sees from it (email, SMS, invoice, notification).
   - Data: migration or shared model, then its readers within those 3 levels of callers.
   - Feature flag or config: the users it targets.
   - Observability: a changed or removed log line, metric, trace span, error message, alert or health check, then the engineer who relies on it to detect or debug a problem.
3. **Name the journeys.** Group entry points into journeys. Name each one by the task, in the user's words, for example "Checkout" or "Refund request". The group heading already says who. Reuse names from the ticket's acceptance criteria where they match. For each journey, record who, the channel (web, app, CRM, admin, email, logs, dashboards, alerts), and what changes for that person.
4. **List journeys checked and not affected.** Name journeys that share the touched code but whose behaviour does not change. List only journeys you actually checked.
5. **Compare.** In self-review and at the PR stages, compare with the last list in this conversation or in the plan. If there is none, skip this step. Add `*(new since plan)*` to journeys the plan did not list. List any planned journey the code no longer touches on a `**Planned, no longer touched:**` line. At the PR stages, show this result in chat only.
6. **Output.** Use the format below.
   - Planning and self-review: show it in chat.
   - New PR: put the section in the body draft, and pass the body with `--body-file` as in Open PR step 5.
   - Open PR:
     1. Find the section: from `## Affected user journeys` to the next line that starts with `# ` or `## `, outside code fences and HTML comments, or to the end of the body. If the heading appears more than once, stop and ask.
     2. Replace the section if it exists. If it does not exist, add it at the end, before any closing footer line such as an attribution line.
     3. Show the new section and get the user's approval.
     4. Read the body again. If it changed since your first read, stop and show the change.
     5. Write the body to a temporary file with the file-write tool or a quoted heredoc (`<<'EOF'`), never `<<EOF`. Then run `gh pr edit --body-file <file>`. Do not use `--body "..."`. In both unquoted forms the shell runs backticks and expands `$` names.

## Format

```markdown
## Affected user journeys

**Customers**
- **Checkout** (web, app): retries a failed card once before showing an error.

**Support staff**
- **Refund request** (admin tool): payment history shows both attempts.

**On-call engineers**
- **Investigate failed payment** (logs): each retry writes a log line with the order ID.
- **Payment failure alert** (alerts): fires only after the retry fails. *(new since plan)*

**Checked, not affected:** Sign-up, Login
**Planned, no longer touched:** Saved cards
**Could not trace:** src/utils/currency.ts
```

- One bold heading per user group. Leave out groups with no affected journeys.
- One bullet per journey: `**Journey** (channel): what changes for that person.` Keep it under about 15 words.
- Describe the change from the person's point of view, not the code's.
- No affected journeys: write `None:` and the reason in place of the group headings, for example "None: renames internal classes; no behaviour, log or metric changes." Keep the `Checked, not affected` line when you checked journeys.
- `*(new since plan)*` and `Planned, no longer touched` appear only in chat output, never in the PR body. Remove them before you write the body.
- Leave out the `Checked, not affected`, `Planned, no longer touched` and `Could not trace` lines when they are empty.
