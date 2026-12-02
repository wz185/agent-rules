---
name: user-journey-impact
description: Lists the user journeys a change affects, for end users, internal staff and the engineers who operate the software. Writes them into the PR description, or explains what PR review comments mean for those users. TRIGGER when planning, self-reviewing, creating or updating a PR, or when asked which journeys a change or review comment affects. SKIP for monitoring after deploy.
---

# User journey impact

Find which user journeys a change affects, so they are checked while you build and reviewers see them in the PR.

A user journey is a task a person completes from start to end, for example "customer completes checkout". Include three groups of people:
- End users: customers, including businesses that use the product, on web and mobile app.
- Internal staff: support, sales, finance or operations, in a CRM (customer relationship management system) or admin tools.
- Engineers who operate the software: on-call and support engineers who watch logs, metrics, traces, dashboards and alerts.

A service is not a user. When a change touches an API or event, follow it to the person whose journey depends on it.

## Which flow

| Flow | When | Read |
|---|---|---|
| Journeys | Planning, self-review, creating a PR, or updating the PR description | [`references/journeys.md`](references/journeys.md) |
| PR comments | The user asks what review comments on a PR mean for users, or which ones matter | [`references/pr-comments.md`](references/pr-comments.md) |

If the request fits both, run Journeys first, then PR comments, and reuse the journey names. The PR comments output stays in chat. The Journeys flow still asks for approval before it writes the PR description.
