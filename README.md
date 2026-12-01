# Project Onboarding Automation: n8n + Microsoft 365

*A case study of an automation I designed and built independently for an early-stage startup.*

> **Documentation only.** This repository describes the problem, the design and the results. The workflow source is not published.

**Status:** prototype stage. Tested end to end against a Microsoft 365 test tenant. Not yet deployed to production.

## Summary

When a creative project brief is submitted, a team normally has to set up the project by hand: create a Teams channel, add a
Planner task, email the right people and file a copy of the brief. I replaced that manual routine with an automation built in
self-hosted **n8n** on top of **Microsoft Graph**. A single webhook call now creates the Teams channel (and the client's team
if it does not exist), the Planner task, the briefing email and an archived PDF of the brief in OneDrive, and alerts someone by email
if anything fails.

The automation re-implements an existing Power Automate flow and extends it with parallel execution, input validation and
failure alerting.

## The requirement

The existing process was a Power Automate flow triggered by a form. The goal was to rebuild it in n8n and make it more robust.

| Area | Requirement |
|------|-------------|
| Teams | Create a channel named after the project code inside the client's team; create the team first if it does not exist |
| Channel content | Post the full brief in the channel and add the Account Manager and Design Lead to the team |
| Planner | Create one task in a fixed plan: start = issue date + 1 day, due = date of the first client review |
| Email | Send the brief to the Account Manager and Design Lead (addresses come from a SharePoint directory) |
| Archive | Save a PDF of the brief in a OneDrive folder |
| Dates | Accept dates like `02 Oct 2026` or `2026-10-02` and show them consistently as `YYYY-MM-DD` |
| Reliability | The three jobs (Teams, Planner, email and PDF) run independently, so one failure does not block the others |
| Visibility | Someone is alerted by email when any part fails, with enough detail to find the cause |
| Integration | The trigger is a webhook, so a custom web form can call it later |

## Solution overview

Five workflows work together: one main workflow, three independent branches and one shared error handler.

```mermaid
flowchart LR
    F["Form / curl<br/>POST JSON"] --> W[Webhook]
    W --> N["Normalize data<br/>dates, brief ID"]
    N --> L1[Look up Account Manager email]
    L1 --> L2[Look up Design Lead email]
    L2 --> S[Static mappings]
    S --> T["Branch: Teams<br/>find or create team,<br/>channel, post, add members"]
    S --> P["Branch: Planner<br/>create task"]
    S --> E["Branch: Email and PDF<br/>email, HTML, PDF,<br/>OneDrive upload"]
    T -. failure .-> X[Error Handler workflow]
    P -. failure .-> X
    E -. failure .-> X
    S -. failure .-> X
    X --> A[Alert email]
```

| # | Workflow | Responsibility |
|---|----------|----------------|
| 1 | Error Handler | Receives failures from the other four workflows and emails an alert with the workflow, failed node and error |
| 2 | Branch: Teams | Finds or creates the client team, creates the channel, posts the brief, adds the two people |
| 3 | Branch: Planner | Creates the Planner task |
| 4 | Branch: Email and PDF | Sends the briefing email, renders the brief to PDF and uploads it to OneDrive |
| 5 | Main | Webhook, data cleaning, email lookups; starts the three branches at the same time |

### The Teams branch in detail

```mermaid
flowchart TD
    A[Receive brief data] --> B[List teams the service account has joined]
    B --> C{Team named after the client exists?}
    C -- Yes --> F[Build channel name and message]
    C -- No --> D[Create team]
    D --> E["Read new team ID from the response header,<br/>wait 10 seconds"]
    E --> F
    F --> G["Create channel (retry up to 3 times)"]
    G --> H[Post brief to channel]
    H --> I[Add Account Manager and Design Lead to the team]
```

## Key design decisions

| Decision | Why | Trade-off |
|----------|-----|-----------|
| Run the three jobs as separate workflows started from the main one, without waiting for them | In n8n, branches that fan out from one node run one after another, not at the same time. Starting each branch as its own execution gives real parallelism and isolates failures | More workflows to deploy and keep in sync; the main workflow shows success even when a branch fails, so the alert email is the signal |
| One shared error-handler workflow | One place to format and send alerts, with the failing workflow, node and error text | Alerts only fire for automatic runs, not for test runs inside the editor |
| Parse dates explicitly | `new Date()` can shift a date by a day depending on the time zone; explicit parsing is predictable and can reject impossible or ambiguous dates | A few more lines of code |
| Look up email addresses in a SharePoint list | Keeps names and addresses out of the workflow and lets non-developers maintain them | Names in the form must match the list exactly |
| Use a signed-in service account (delegated OAuth) | Posting to Teams channels and creating Planner tasks are not possible with application-only permissions | Needs a dedicated licensed account and a client secret that must be renewed |
| Fail early on unknown names | An unknown person stops the run in the main workflow with the name in the error, before anything is created | The submission is rejected rather than partially processed |

## Challenges and how I solved them

- **Branches were not actually parallel.** I first built three branches from one node and found they ran sequentially. I confirmed
  this from the execution log, then moved each branch into its own workflow so the three run at the same time.
- **New Teams are not ready immediately.** Creating a team returns before it is usable. I read the new team's ID from the response
  header, wait, and retry channel creation so it does not fail on timing.
- **Date formats and time zones.** The form can send `02 Oct 2026`. I wrote a parser that outputs `YYYY-MM-DD`, rejects invalid
  dates such as 31 February and refuses ambiguous numeric formats.
- **OAuth setup.** Five Microsoft credentials share one Entra app registration, and every permission needs both the scope in the
  credential and admin consent in Entra. One credential had been created under a different app registration and still worked, so I
  checked the `createdBy` metadata on an uploaded file to confirm which app was really being used.
- **OneDrive upload needs a folder ID, not a path.** I looked up the folder's ID through Microsoft Graph, since the web address is
  not the ID.
- **Silent failures.** The webhook replies immediately, so the sender never sees a later error. I added the error-handler workflow
  and made its alert include the error description, not just the short message.
- **Channel name rules.** Channel names must be unique and limited in length, so names are cleaned of forbidden characters,
  upper-cased and cut to 49 characters.

## Testing and results

I tested incrementally and then forced failures to check the isolation worked.

| Scenario | Expected | Result |
|----------|----------|--------|
| Existing client | Channel, post, task, email and PDF are all created | Passed |
| New client | Team is created first, then everything else | Passed |
| Unknown person name | Main workflow fails before any branch starts; alert email sent | Passed |
| Forced failure in the Planner branch | Only that branch fails, the others finish, one alert arrives | Passed |
| Forced failure in the Email and PDF branch | Same | Passed |
| Reused project code | Teams branch fails with "channel already exists"; the other branches still finish; alert sent | Passed |

Observed run times on the test tenant:

| Part | Time |
|------|------|
| Main workflow (returns to the sender) | about 1 s |
| Planner branch | under 1 s |
| Email and PDF branch | 2 to 4 s |
| Teams branch, existing client | about 17 s |
| Teams branch, new client | about 31 s |

Because the jobs are short, the main gain from the parallel design is isolation rather than raw speed.

## Tech stack

n8n 2.17.8 (self-hosted in Docker) · Microsoft Graph API · Microsoft Entra ID (OAuth 2.0, delegated permissions, admin consent) ·
Microsoft Teams · Planner · SharePoint (REST API) · OneDrive · Outlook · Gotenberg (HTML to PDF) · JavaScript (n8n Code nodes) ·
Cloudflare Tunnel for external webhook testing · curl

## What this project demonstrates

- Integrating several Microsoft 365 services through Microsoft Graph and OAuth 2.0
- Designing for failure: independent branches, a shared error handler and clear alert messages
- Finding and fixing a real platform limit (n8n's sequential branch execution)
- Input validation and predictable date handling
- Testing incrementally, including deliberately breaking each part
- Preparing a project for handover: requirements, decisions, limits and next steps written down

## Limitations and next steps

- The webhook has no authentication yet. A shared-secret header is the planned next step once the real form is connected.
- The webhook replies immediately, so the form cannot show later errors. The alert email is the signal.
- Inside the Email and PDF branch the steps run in order, so a failed email stops the PDF. Splitting them would remove that dependency.
- The Teams post carries an "n8n" attribution line added by the built-in node; calling Graph directly would remove it.
- Production deployment needs a company-owned app registration and service account, a stable public address for the webhook, and
  a reminder to renew the client secret.

<details>
<summary>Sample input (fictional data)</summary>

```json
{
  "date_of_issue": "12 Oct 2026",
  "client_country": "Singapore",
  "client": "Acme Retail",
  "brand_name": "Northwind",
  "asset": "Flagship store display",
  "topic": "Spring launch campaign",
  "project_code": "ACME-2610SG-NORTHWIND_STORE-Spring launch",
  "target_audience": "Young professionals",
  "print_job": "Yes",
  "interactive_design_needed": "No",
  "project_overview": "Launch campaign for the spring collection.",
  "asset_print_details": "Two A1 posters and one banner",
  "asset_size": "A1, 3m x 1m",
  "date_internal_review": "15 Oct 2026",
  "date_client_review": "20 Oct 2026",
  "expected_working_hours": 40,
  "account_manager": "Alex Morgan",
  "design_lead": "Sam Rivera",
  "submitted_by": "Jordan Lee"
}
```

</details>

---

All names, addresses and data in this repository are fictional placeholders. Documentation only; source code is not published.
