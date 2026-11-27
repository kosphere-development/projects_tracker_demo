# Projects Tracker — demo

**Live demo: [tracker.kosphere.com](https://tracker.kosphere.com)** · made by [koSphere](https://kosphere.com)

Projects Tracker is a portfolio planner for teams that run many projects at once: who works on what, which stage
each project is in, what starts or ends soon, where every environment lives, and whom to ask what today.

It has **no server and no database**. All data is plain YAML in a GitHub repository you own; the app reads and
commits those files straight from the browser. This repository is the public demo data the live site opens by
default — everything in it (companies, people, contacts, links, ids) is fictional.

![Timeline](docs/screenshots/01-timeline.png)

---

## Contents

- [Timeline](#timeline)
- [Projects](#projects)
- [Project page](#project-page)
- [Notes](#notes)
- [People](#people)
- [Search](#search)
- [Settings and the automatic data check](#settings-and-the-automatic-data-check)
- [Phones and tablets](#phones-and-tablets)
- [How the data is stored](#how-the-data-is-stored)
- [Using your own data](#using-your-own-data)
- [What is in this demo](#what-is-in-this-demo)

---

## Timeline

The home page: every project as a row, every stage as a coloured bar on one shared calendar.

- **Today line** — a red dashed line marks today; the part of each bar already behind us is drawn solid and the
  rest light, so progress is visible at a glance.
- **Zoom and move** — Month / Quarter / Year presets, zoom buttons, Ctrl/⌘ + scroll or pinch to zoom,
  drag or scroll sideways to move, arrows to page and **Today** to jump back.
- **Stage colours** come from the stage types (Discovery, Design, Development, Acceptance, Production…).
  A stage can also have its own name — *UAT1*, *Pen test*, *Go-live* — or be a one-off without a type
  (*On hold (budget review)*).
- **Next 14 days** — under the chart, the stages that start or end in the next two weeks, grouped by day.

**Stage details.** Click any bar (or an item in *Next 14 days*) to open its card: dates, length, whether it is done,
in progress (with days left) or upcoming, the project description, all of its stages with the current one marked
*now*, the whole team by role, and every environment link.

![Stage details](docs/screenshots/02-timeline-stage-details.png)

**Filters.** *Stage* filters by a stage type or by a stage's own name (*Go-live*, *UAT2*…) and keeps the projects
where such a stage is under way or still ahead. *Person* keeps the projects someone works on, in any role.
When nothing matches, the page says so and offers **Clear filters** instead of an empty chart.

![Filter by a named stage](docs/screenshots/03-timeline-filter.png)

## Projects

The portfolio at a glance: four counters and a table.

- **Total projects**, **In an active stage**, **Starting in 14 days**, **Ending in 14 days**.
- **Click a counter to filter the list** to just those projects; click it again (or *Show all*) to go back.
- The table shows each project's description, leads (people in the roles marked as primary), the current stage
  with its dates, and the next stage.

![Projects](docs/screenshots/04-projects.png)

![Projects filtered by a counter](docs/screenshots/05-projects-counter-filter.png)

## Project page

Everything about one project on one page: description, its own timeline, all stages with dates, the team by role
(each name opens a contact card with e-mail and phone to copy), and **environments** — DEV, UAT, PROD and so on —
each with its links (Grafana, Azure subscriptions, GitHub, CI pipelines, designs, runbooks, status pages…),
shown with a fitting icon.

With write access, each part has its own **Edit** button — details, stages, people, environments — and projects
can be created and deleted. Every save is a commit to the data repository; if someone changed the same file on
GitHub in the meantime, the app says so instead of overwriting it.

![Project page](docs/screenshots/06-project.png)

## Notes

A day-by-day list of what to ask whom — and a quick view of how busy each day is.

- **Day strip** — consecutive days in whole months, from four weeks back to four weeks ahead (further when there
  are notes further away). Working days are coloured by how many notes they have:
  none → **green** (1) → **yellow** (2) → **orange** (3–4) → **red** (5+). **Weekends are grey**, with a small dot
  when they have notes. The big arrows page **one month** at a time; **Today** brings today back into view.
- **The chosen day** — its notes with the person and project they are about (both are links), a tick for done
  and, with write access, add / edit / delete. The chosen day is part of the address, so a day can be shared as a link.
- **Coming up** — the next open notes, to see the week ahead.
- On a **person's page** their open notes are listed: what to ask them next time you meet.

![Notes](docs/screenshots/09-notes.png)

## People

Everyone in the workspace with their roles and number of projects. A person's page shows their contacts, roles,
the projects they are on (with their role in each), those projects on a timeline, and the open notes about them.

![People](docs/screenshots/07-people.png)

![Person](docs/screenshots/08-person.png)

## Search

One search box in the header finds **projects**, **people** and **links** (by name, URL, environment or project)
and opens a project, a person or an environment link straight from the results. Arrow keys and Enter work too.

![Search](docs/screenshots/10-search.png)

## Settings and the automatic data check

- **General** — the workspace name.
- **Stage types** — name and colour of each type used on the timeline.
- **Roles** — the roles people can have; *primary* roles are shown as project leads.
- **Connection** — which repository and branch are open, and whether you can edit.
- **Automatic data check** — one click adds a GitHub Actions workflow to the data repository. On every change,
  whoever makes it, it fixes small formatting slips in its own commit, checks ids, dates and links between files,
  and keeps an issue *Tracker data problems* up to date.

The app itself reads a damaged file as far as it safely can, shows what is wrong and on which line, and offers a
one-click fix when the repair is safe.

![Settings](docs/screenshots/11-settings.png)

## Phones and tablets

The whole app works on small screens: the menu becomes a drawer, the timeline scrolls with a finger and the
notes strip is swiped.

<p>
  <img src="docs/screenshots/12-mobile-notes.png" alt="Notes on a phone" width="300">
  &nbsp;
  <img src="docs/screenshots/13-mobile-timeline.png" alt="Timeline on a phone" width="300">
</p>

## How the data is stored

```
tracker.yaml          # workspace settings (name)
stage-types.yaml      # catalog of stage types: id, name, colour
roles.yaml            # catalog of roles: id, name, primary
people.yaml           # people: id, name, roles, email, phone
projects/<id>.yaml    # one file per project: description, stages, roles, environments
notes/<YYYY-MM>.yaml  # Notes: one file per month, notes grouped by day
```

```yaml
# projects/atlas-payments.yaml (shortened)
name: Atlas Payments Gateway
description: Card and instant payments for all channels
stages:
  - { type: acceptance, label: UAT2, start: 2026-11-23, end: 2026-12-11 }
  - { type: security, label: Pen test, start: 2026-12-07, end: 2026-12-18 }
  - { type: prod, label: Go-live, start: 2026-12-21, end: 2027-02-26 }
roles:
  head: olivia
  pm: amara
  qa: [ hanna, diego ]
envs:
  dev:
    - { type: grafana, url: "https://grafana.demo.example.com/d/atlas-payments-dev" }
    - { type: github, url: "https://github.com/demo-org/atlas-payments" }
```

```yaml
# notes/2026-11.yaml (shortened)
2026-11-27:
  - { text: Ask about access to UAT for the QA team, person: diego, project: nova-mobile }
  - { text: Confirm the pen-test scope, person: fatima, project: andromeda-sso, done: true }
  - Send the weekly status summary
```

Dates are `YYYY-MM-DD`, inclusive. Because it is all git:

- **history comes free** — every edit in the app is a commit with a clear message, and any change can be reverted;
- the files can also be edited on GitHub or in any editor, and reviewed in pull requests;
- access is exactly the repository's access: a private repository stays private.

## Using your own data

1. Create a repository (private is fine). When it is empty, the app offers to create the starter files.
2. Open [tracker.kosphere.com](https://tracker.kosphere.com), choose **Connect**, and enter the repository and a
   GitHub token limited to it (*Contents: Read* to view, *Read and write* to edit).
   The token stays in your browser and is sent only to GitHub.
3. A public repository can be opened without any token: `https://tracker.kosphere.com/?repo=owner/name`.

Without a token the site is read-only, as in this demo.

## What is in this demo

- **18 projects** covering the whole life cycle around late November 2026: just starting (Lyra AI, Kepler Search),
  in development, integration, acceptance (several UAT rounds), security review, pilots in two cities,
  a data migration with a weekend cutover, launched with hypercare, a year-end freeze, a project on hold,
  a fixed-deadline release, one finished (Comet Analytics), one being retired (Legacy Billing Sunset)
  and one starting next year (Polaris HR);
- **24 people** in 12 roles, with (fictional) contacts;
- **43 notes** from October to December 2026.

If you like the tracker, a ⭐ on this repository is appreciated.
