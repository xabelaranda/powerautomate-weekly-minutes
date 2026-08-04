# Weekly Meeting Minutes — Power Automate Automation

Automated weekly reporting built with **Microsoft Power Automate**, **SharePoint** and **Office 365 Outlook**.
It reads my **task tracker** in SharePoint, filters and flattens the data, and turns it into a styled
HTML **meeting-minutes** email — so recurring meetings summarize themselves instead of me doing it by hand.

> ⏱️ **Impact:** ~**180 minutes/week** given back — time redirected from copy-pasting a report to
> the analysis and strategy that actually move the business.

---

## The problem

I keep a task tracker (a SharePoint list) with every open item: owner, market, meeting it belongs to,
category, deadline, problem and next steps. Before each weekly meeting I had to turn that raw list into
readable minutes: filter the right items, clean up multi-choice fields, figure out how urgent each
deadline was, and format everything into an email — by hand, for several regional groups.
It was ~30–45 minutes per group, repetitive and easy to get wrong.

## The solution

A single Power Automate flow (replicated into **4 regional variants**) that turns the tracker into
finished minutes on a click (or on a schedule):

1. **Pull** all open / in-progress items from the SharePoint task tracker (`$filter`, up to 5,000 rows).
2. **Normalize** multi-choice columns (Market, Meeting, Stakeholder, Category) into flat arrays.
3. **Filter** each row against business rules (market ∈ region, meeting = the weekly sync,
   stakeholder ∈ my group, owner = me).
4. **Enrich** each row with a deadline status: `Overdue` / `Near Due (≤7d)` / `On Time` / `No date`.
5. **Render** a responsive HTML table with color-coded status badges.
6. **Stamp** the ISO week number (`WK32`, `WK33`, …) computed in local time.
7. **Send** the minutes via Outlook.

### Flow at a glance

```mermaid
flowchart TD
    A[Manual / Scheduled trigger] --> B[Get items from task tracker - SharePoint]
    B --> C[Initialize variables]
    C --> D{For each item}
    D --> E[Normalize multi-choice fields]
    E --> F{Business filters<br/>market · meeting · stakeholder · owner}
    F -- match --> G[Append enriched row<br/>+ deadline status]
    F -- no match --> D
    G --> D
    D --> H[Build HTML minutes table]
    H --> I[Compute ISO week number]
    I --> J[Send styled minutes email via Outlook]
```

---

## Key techniques

- **Multi-choice handling** — SharePoint returns choice/person columns as objects/arrays;
  `Select` + `intersection` turn them into clean, comparable values.
- **Set-based filtering** — `intersection(...) > 0` to match a row against a region's market list.
- **Deadline classification** — pure expression logic using `ticks()` differences
  (`6,048,000,000,000` ticks = 7 days) instead of extra actions.
- **ISO week number** — computed with `dayOfYear` of the current week's Thursday, in local time,
  correctly handling week 53.
- **Null-safety everywhere** — `coalesce`, `empty()` guards and `if(...)` fallbacks so a missing
  field never breaks a run.
- **Instant vs. scheduled** — the same logic runs from a manual button or a weekly recurrence trigger.

## Regional variants

The same engine, parameterized per group:

| Variant   | Markets                                   | Output language |
|-----------|-------------------------------------------|-----------------|
| Group 1   | 3 Andean markets                          | Spanish         |
| Group 2   | 4 Southern-cone markets                   | Spanish         |
| Group 3   | 3 Central-America / Caribbean markets     | Spanish         |
| Group 4   | 1 North-America market                    | English         |

## Tech stack

`Power Automate (Logic Apps workflow definition)` · `SharePoint Online connector` ·
`Office 365 Outlook connector` · `Workflow Definition Language (WDL) expressions` · `HTML/CSS email`

## Repo layout

```
.
├── README.md
├── flows/
│   └── weekly-minutes.definition.json   # sanitized, reusable workflow definition
├── docs/
│   └── ... (screenshots / notes)
├── .gitignore
└── LICENSE
```

## How to reuse

1. Open the sample in [`flows/weekly-minutes.definition.json`](flows/weekly-minutes.definition.json).
2. In Power Automate, create a flow and open **… → Peek code / code view**, or import as a package.
3. Replace every `<PLACEHOLDER>` (SharePoint site, list id, recipients, owner e-mail).
4. Point the SharePoint and Outlook actions at your own connections.
5. Adjust the `createArray('Market A', ...)` / `createArray('Stakeholder 1', ...)` filters and the
   column internal names to match your list.

> ⚠️ **Note on data:** this repo ships a **sanitized** definition only. Real tenant ids,
> connection ids, internal e-mail addresses, site URLs and internal process names are intentionally
> removed and replaced with generic placeholders.

---

## What I actually take from this

I didn't build this to have "AI do my job". I built it to **stop doing the part of my job that a
machine does better** — turning a task tracker into meeting minutes — so I can spend that time on
analysis and strategy. AI was the partner that compressed weeks of trial-and-error into an afternoon;
I still own the problem, the logic and the decisions.

## About

Built by **Eduardo Aranda**. Feedback and questions welcome.
