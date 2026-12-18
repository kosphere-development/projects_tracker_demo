# Projects Tracker — demo

**Live demo: [tracker.kosphere.com](https://tracker.kosphere.com)** · made by [koSphere](https://kosphere.com)

Projects Tracker is a portfolio planner for teams that run many projects at once: who works on what, which stage
each project is in, what starts or ends soon, where every environment lives, and whom to ask what today.

It has **no server and no database**. All data is plain YAML in a GitHub repository you own; the app reads and
commits those files straight from the browser. This repository is the public demo data the live site opens by
default — everything in it (companies, people, contacts, links, ids) is fictional.

The app is dark by default, with a light theme one click away (the sun in the header, or Settings → *Appearance*);
the side menu folds to icons (*Collapse*), and while data loads the page shows its outline in grey.

![Timeline](docs/img/01-timeline.png)

---

## Contents

- [Red Flag](#red-flag)
- [Timeline](#timeline)
- [Activities](#activities)
- [Projects](#projects)
- [Project page](#project-page)
- [Notes](#notes)
- [Private notes: a repository of your own](#private-notes-a-repository-of-your-own)
- [Members](#members)
- [Search](#search)
- [Agents](#agents)
- [Jobs and Issues](#jobs-and-issues)
- [Settings](#settings)
- [When a data file has a mistake](#when-a-data-file-has-a-mistake)
- [Automatic fixes: add the data check bot to your repository](#automatic-fixes-add-the-data-check-bot-to-your-repository)
- [Phones and tablets](#phones-and-tablets)
- [How the data is stored](#how-the-data-is-stored)
- [The tracker description: README-TRACKER.md](#the-tracker-description-readme-trackermd)
- [Using your own data](#using-your-own-data)
- [What is in this demo](#what-is-in-this-demo)

---

## Red Flag

The first page: what needs attention today, worked out from the data (it has no file of its own).

![Red Flag](docs/img/33-red-flag.png)

- **Agents** — an agent that failed or went silent, and every agent **waiting for you** with its question
  (see [Agents](#agents)).
- **Note Alert** — open notes from past days, newest first, with the person and project each is about.
- **Projects now** — every project with something wrong, on a short timeline where the line is today: stages past
  their end that are not completed, blocked steps of plans that have started, steps past their end that are not
  done, a plan whose date is not confirmed yet (*Awaiting approval: Atlas go-live night*), with the days left of the
  current stage.
- **Failed jobs** — workflows whose latest run failed (see [Jobs and Issues](#jobs-and-issues)).
- With nothing wrong anywhere the page shows *Everything OK, relax man* and a picture instead.

## Timeline

The home page: every project as a row, every stage as a coloured bar on one shared calendar.

- **Today line** — a red dashed line marks today; the part of each bar already behind us is drawn solid and the
  rest light, so progress is visible at a glance.
- **Hide completed** and **Hide planned** — two boxes above the chart (with how many stages each hides) make it
  compact: only what is under way stays. *Highlight by status* on a project's chart colours its stages by status.
- **Zoom and move** — Week / Month / Quarter / Year presets, *Fit* to show every stage, zoom buttons, Ctrl/⌘ + scroll or pinch to zoom,
  drag or scroll sideways to move, arrows to page and **Today** to jump back.
- **Drag to change dates** (with write access, mouse) — drag a bar to move the stage, drag its left or right edge
  to change the start or the end. Changed bars get a dashed frame and a bar at the bottom offers **Save** (one
  commit for all of them) or **Cancel**. The same works on the project and person pages.
- **Stage colours** come from the stage types (Discovery, Design, Development, Acceptance, Production…).
  A stage can also have its own name — *UAT1*, *Pen test*, *Go-live* — or be a one-off without a type
  (*On hold (budget review)*).
- **Next 14 days** — under the chart, the stages that start or end in the next two weeks, grouped by day.
- **Stage groups** — when stages of one type overlap (*Pilot: Warsaw* and *Pilot: Kyiv* in Sirius Logistics
  Tracking), they fold into one bar, *Pilot · 2 stages · 1 done*; a click opens it and shows the stages right
  under it. Such a project keeps one row per stage type, so a filter or a moved stage never reshuffles it. Drag a
  folded group to move all of its stages at once.
- **Activity plans** — a thin bar under a project's stages (*Atlas go-live night*) opens that plan;
  see [Activities](#activities). With write access, drag the bar to move the whole plan to other days, or its
  edges to give it free days before or after its steps (room to add more). After such a change the plan's date
  becomes *Awaiting approval*, with a note saying what changed (*Dates changed on the timeline: Sun 20 Dec – Mon 21 Dec → Sun 27 Dec – Mon 28 Dec*);
  a note you wrote yourself is kept after it.

**Stage details.** Click any bar (or an item in *Next 14 days*) to open its card: dates, length, whether it is done,
in progress (with days left) or upcoming, its **status** (*Planned, In progress, Completed, Blocked*, set in the stage
editor), the stage's comment, the project description, all of its stages with the current one marked
*now*, the team and every environment link.

**Tasks of a stage.** The card lists the stage's tasks — GitHub issues of the data repository, with their state,
assignees and how many are done — and, with write access, **Add task** makes a new issue there and links it to the
stage (its number goes into the stage's `tasks`). The link is kept in the stage only: an issue made on GitHub joins a
stage when its number is written into `tasks`.

**A team per stage.** A stage can have its own people for a role — say, other QA on UAT2 — marked *only this stage*;
every other role comes from the project. Roles nobody holds are listed on one *Not assigned* line with **Assign**,
which opens the stage editor (*Team for this stage*).

![Stage details](docs/img/02-timeline-stage-details.png)

**Filters.** *Stage* filters by a stage type or by a stage's own name (*Go-live*, *UAT2*…) and keeps the projects
where such a stage is under way or still ahead. *Person* keeps the projects someone works on, in any role.
When nothing matches, the page says so and offers **Clear filters** instead of an empty chart.

![Filter by a named stage](docs/img/03-timeline-filter.png)

## Activities

Plans of timed work: a release night, a migration weekend, a cutover. Each plan has its own timeline
in **hours** — what happens when, in which order, and who does it.

![Activities](docs/img/25-activities.png)

- **The list** — plans still ahead (or running) first, then past ones; each with its time, project, number of
  activities and a bar coloured by status.
- **The plan's timeline** — no project column: every activity is a block with its name, time and who is
  responsible. Work that runs **in parallel** goes on separate lanes; a step that waits for another stays on
  its lane where it can, and an **arrow** leads to it. An arrow turns red and dashed when a step starts before
  the one it waits for has ended. *Fit* shows the whole plan; zoom, scroll and drag work as on the main timeline.
- **Click a block** to open its card: time and duration, the people responsible (contact card on a click),
  what it waits for and what comes next, the comment, and its **status** — change it right there (one commit).
  *Edit* changes everything else; *+ Then* adds the next step after it and *+ Before* a step it waits for,
  both already linked.
- **The time line** — while a plan runs, a red line marks the time **by itself**, moves on and stays in view
  (zoom or scroll to another part and the view stays there; *Now* brings it back to the line);
  above the chart, *Running* lists what is under way (with the minutes left) and *Next* what starts next.
  The part of each block already behind the line is drawn stronger.
- **Test run** — starts a violet test line at the start of the plan, at ×1, ×10, ×60 or ×300 speed, with
  *Pause* and *Stop*: a quick way to walk through the night before it happens. Nothing is saved.
- **Drag blocks** (with write access, mouse) to move them by 5-minute steps, or drag an edge to change the
  start or the end; drag **up or down** to put a step on another row (it keeps that row; *Row → Automatic* in
  *Edit* lets the tracker place it again). **Save** writes all changes in one commit. With *Steps that follow move too* (on by default),
  the steps that wait for the one you move — and the ones after them — move by as much as its end did.
  The same option shows in *Edit* when you change a step's time: *Also move the 9 steps that follow by +15 min*.
- **Move plan** — the release moved to another night? Give the first step its new start and **every step moves
  by as much**: durations, gaps and what runs in parallel stay as they are. You see it on the timeline first;
  *Save* writes it in one commit.
- **Filters** — *Person*, *Role* (DevOps, QA…) or *Team*: the steps of whoever you pick get a violet outline
  and the rest turn paler; nothing is hidden, so you still see the whole night. A counter says how many steps
  match (*7 of 45 steps*), the list below is marked the same way, and the choice stays in the address to share.
  A person's team is picked in Members → *Edit* from the teams in `config/teams.yaml` (Settings → *Teams*).
- **Date status** — is the plan's date settled? *Date confirmed*, *Awaiting approval* or *Date blocked*, with a
  note (who approves, why it is blocked). Change it right on the plan page, next to the date (one commit), or in
  *Edit plan*. It shows on the plan's card and in colour on its marker on the main timeline. The list is the
  same for every project; Settings → *Date statuses of plans* lets you change it.
- **In progress, Upcoming, Past** — the list comes in three blocks; *Hide past* and *Hide upcoming* leave what is
  running now, and *Plans on a timeline* shows the plans on a calendar of their own.
- **A new person right from a step** — *Responsible → + New person…* adds someone who is not in Members yet.
- **Statuses** — *Planned, In progress, Blocked, Dependency, Done* by default; their names, order and colours
  are set in Settings → *Activity statuses*.
- On a **project page**, the *Activities* block lists the project's plans and starts a new one.

![A plan: release night](docs/img/26-activity-plan.png)

![Editing an activity: a new start, and the steps that follow move too](docs/img/27-activity-edit.png)

![Move plan: the whole night a week later](docs/img/31-move-plan.png)

![Filter: the Platform team's steps outlined, the rest paler](docs/img/32-activity-filter.png)

## Projects

The portfolio at a glance: four counters and a table.

- **Total projects**, **In an active stage**, **Starting in 14 days**, **Ending in 14 days**.
- **Click a counter to filter the list** to just those projects; click it again (or *Show all*) to go back.
- The table shows each project's description, leads (people in the roles marked as primary), the current stage
  with its dates, and the next stage.

![Projects](docs/img/04-projects.png)

![Projects filtered by a counter](docs/img/05-projects-counter-filter.png)

## Project page

Everything about one project on one page, in two columns: the project's work on the left, its people and links
on the right.

- **Contact persons** — the team by role; each name opens a contact card with e-mail and phone to copy.
- **Its own timeline** — the project's stages on a calendar (dragging works here too). A click on a stage opens
  the same card as on the Timeline right under the chart, with the chosen stage framed in its colour; *Escape* or
  the cross closes it.
- **Stages** — folded to one line (*Stages (9) · now: Pen test*) until you open it; then one thin row per stage:
  **type**, **label** (its own name, e.g. *UAT2*, or *—*), **dates** and **comment**. Click a row to see the stage's team — own roles marked *only this stage*, the rest from the
  project — its tasks (with *Add task*), and to edit it.
- **Environments** — DEV, UAT, PROD and so on, each with its links (Grafana, Azure subscriptions, GitHub,
  CI pipelines, designs, runbooks, status pages…), shown with a fitting icon.
- **Activities** — the project's [activity plans](#activities) (release nights, cutovers), and *+ New plan*.
- **Project links in sections** — see below.
- **Agents** — the AI agents working on this project, with their state, task and [result](#agents).
- **Questions about this project** — the open notes about the project from Notes, by day, with
  the person each is for (*Show done* for the rest); *Open in Notes* opens them there, filtered.

![Project page](docs/img/06-project.png)

**Customize layout.** The button at the top lets you arrange the page the way you work: drag a block by its name
(or use its arrows) to move it, **⇄** moves it to the other column, **◫** makes a block of the main column half or
full width, and the eye hides it (hidden blocks wait in a list to be shown again). The side column can be
*Narrow*, *Medium* or *Wide*; *Reset layout* brings the default back. The layout is yours and the same for every
project: it is kept in this browser and, when you have a [notes repository of your own](#private-notes-a-repository-of-your-own),
also there (`config/project-layout.json`), so it follows you to other browsers.

![Customize layout](docs/img/36-project-customize.png)

With write access, each part has its own **Edit** button — details, stages, people, environments, each links
section — and projects can be created and deleted. Every save is a commit to the data repository; if someone
changed the same file on GitHub in the meantime, the app says so instead of overwriting it.

**Project links in sections** — buttons grouped into sections you name yourself: *Jira links* (board, backlog,
key tickets), *Knowledge links* (wiki, runbooks), *Design*… Links without a section go to **Useful links**.
Types `jira` and `ticket` get their own icon. Each section has its own *Edit links* — rename it, add or remove
its links, or delete it — and **+ Add links section** starts a new one.

![Project links](docs/img/23-project-links.png)

![Editing project links](docs/img/24-project-links-edit.png)

![Questions about this project](docs/img/30-project-notes.png)

**Ticket keys become links.** Set the Jira address once (Settings → Workspace → *Jira address*, e.g.
`https://company.atlassian.net`); then keys like `ATLAS-131` in notes open that ticket.
No Jira login or token is involved — they are plain links, opened in your own browser session (SSO included).

## Notes

A day-by-day list of what to ask whom — and a quick view of how busy each day is.

- **Day strip** — consecutive days in whole months, from four weeks back to four weeks ahead (further when there
  are notes further away). Working days are coloured by how many notes they have:
  none → **green** (1) → **yellow** (2) → **orange** (3–4) → **red** (5+). **Weekends are grey**, with a small dot
  when they have notes. The big arrows page **one month** at a time; **Today** brings today back into view.
- **Bigger days** — the zoom buttons next to *Today* make the days bigger: first with the number of notes,
  then wide enough to show the first notes of each day right in the strip. The size is remembered in this browser.
- **Filter by person or project** — pick a person, a project or both: the strip counts only their notes and
  *All notes* lists every one of them, from every day (done ones behind *Show done*). A day from the list opens
  below; a new note there is already about that person or project. The filter is part of the address.
- **The chosen day** — its notes with the person and project they are about (both are links), a tick for done
  and, with write access, add / edit / delete. The chosen day is part of the address, so a day can be shared as a link.
- **Ticket keys** like `ATLAS-131` link to Jira when the workspace has a Jira address.
- **Edit a note** — the pencil changes its text and also who and which project it is about (or clears them).
- **Move a note to another day** — drag it onto a day in the strip, or use its calendar button: *Tomorrow*,
  *Next week* or any date. One commit (two when it moves to another month: it is added there first).
- **Several lines and lists** — Shift+Enter starts a new line (Enter saves); lines starting with `- ` or `1. `
  are shown as a list.
- **A new person from a note** — the *Person* list of a note has *+ New person…*, for someone not in Members yet.
- On a **person's page** their open notes are listed: what to ask them next time you meet.

![Notes](docs/img/09-notes.png)

![Bigger days, with their notes](docs/img/28-notes-zoom.png)

![All notes about one project](docs/img/29-notes-filter.png)

## Private notes: a repository of your own

Project knowledge is shared; notes are often personal. So the data can live in **two repositories**:

- the **shared** one (*knowledge sharing*) — projects, people, catalogs. Everyone who opens the tracker reads it;
- a **notes repository of your own** (*private notes*) — only your notes, read and written there and nowhere else.

People who only want to look at the projects need nothing else. When you connect **with a token**, notes are
always your own: the Notes page invites you to set your notes repository, and notes are never written to the
shared one. Without a token (like this public demo) the shared repository's notes are shown read-only.

![Invitation on the Notes page](docs/img/22-notes-invite.png)

**Setting it up** — on the Notes page (above), in the *Private notes* block on Connect, or in
Settings → *Notes repository*: enter the repository (`owner/name` or a link) and, if needed,
a token for it. The tracker checks it can read the repository before using it; an empty one is fine.

![Notes repository in Settings](docs/img/19-notes-repo-settings.png)

**Which token.** A fine-grained GitHub token covers repositories of **one owner**. A notes repository in the same
organisation as the shared one can use the token you already have — leave the field empty. One in your personal
account needs its own token (*Contents: Read and write* on that repository). Both stay in your browser and are sent
only to api.github.com.

![Notes repository set](docs/img/20-notes-repo-set.png)

The Notes page then shows where your notes are kept; the shared repository's notes are not shown, and new notes
go only to your repository. Problems in your notes files link to your repository, and *Fix and commit* writes there.
The setting is saved in this browser for this shared repository; *Stop using this notes repository* removes it
(your notes stay in that repository, just not shown until you set it again).

![Notes from the private repository](docs/img/21-notes-private.png)

## Members

Everyone in the workspace in a table — **Name, Role, Team, Email, Phone** — filtered by role, project or team.
A person's page shows their contacts, roles,
the projects they are on (with their role in each), those projects on a timeline, and the open notes about them.

![Members](docs/img/07-people.png)

![Person](docs/img/08-person.png)

## Search

One search box in the header finds **projects**, **people** and **links** (by name, URL, environment or project)
and opens a project, a person or an environment link straight from the results. Arrow keys and Enter work too.

![Search](docs/img/10-search.png)

## Agents

For teams whose work is partly done by AI agents (Claude, GitHub Copilot and the like). Each agent reports its own
state with a small script — *working*, *waiting for you*, *failed*, *idle* or *done*, with the project, the task,
**how it ended** and a link to its report — and the page shows **one card per agent and project**:

![Agents](docs/img/34-agents.png)

- agents that need you first: **STUCK** (working, but silent for longer than it said it would take), **FAILED**,
  and **Waiting for you** with the question to answer;
- **All agents** — each card's state, project, task, since when and the last update; idle and done ones behind
  *Show idle and done*;
- **Result** — how a piece of work ended, in a few words: *Merged, 38 new tests pass*, *Stopped: source table
  locked*, or *Stopped by the user* when you stopped the session yourself;
- **Today's changes** — every report of the day in columns (time, agent, project, state, task, result), sortable
  by any column;
- an agent's page — its state now and its last 20 changes; *Open session* when the agent said which session runs it.

![An agent](docs/img/35-agent.png)

**Where agents report.** Agents that work in this data repository write `agents/<role>.yaml` here. Agents that work
in **other repositories** (your code) report there instead: **Configure** on the Agents page lists those
repositories, and **Install** copies the skill *report-to-scrum-master* with its script into each one
(`.github/skills/`). The agents then write their state into that repository's own branch `scrum-master-report`
(only `agents/` files, no code), the page reads it from there, and no key to the data repository is needed.
*Update* brings a newer skill, *Remove* deletes it again. Each project page lists its own agents.

The demo has five fictional agents: one working on the Orion CRM cutover, one waiting for a go / no-go answer on
Atlas UAT2, one failed nightly load in Helios Data, one stopped by the user in Nova Mobile and one done.
**Scrum Master** (Settings → *Hire Scrum Master*) is a GitHub Actions bot for your own repository: it checks the
agents on a schedule — those of the work repositories too — and opens an issue for an agent that is stuck or failed.

## Jobs and Issues

Two tabs that look outside the data repository, both read live from GitHub with the viewer's token:

- **Jobs** — the latest GitHub Actions run of each workflow in the repositories you watch (*Configure*: all
  workflows or only some, on the main branch or another). A project lists the repositories that belong to it, and
  its page shows their runs; failed runs also show on Red Flag. The **jobs bot** (Settings → *Jobs bot*) collects
  the runs every 30 minutes into the branch `tracker-jobs`, so everyone sees them; private repositories it cannot
  read are read in the browser with your own token (*Tokens*).
- **Issues** — the issues of the repositories you choose (optionally only those with certain labels): open,
  closed or all, each with its whole history.

Both are empty in this demo: they need repositories of your own.

## Settings

- **Workspace** — the workspace name and the optional **Jira address** (ticket keys in notes then link to Jira).
- **Stage types** — name and colour of each type used on the timeline.
- **Roles** — the roles people can have; *primary* roles are shown as project leads.
- **Teams** — the teams people work in, with their colour on a plan's *Teams* view.
- **Activity statuses** — the statuses of activities, in order, with their colours.
- **Date statuses of plans** — whether a plan's date is settled (*Date confirmed*, *Awaiting approval*, *Date blocked*).
- **Stage statuses** — the statuses of stages; a stage past its end whose status is not green (*Completed*) is on Red Flag.
- **Tabs** — turn off tabs nobody in the workspace uses (Jobs, Issues, Agents…), for everyone.
- **Automatic data check** — installs the data check bot (see [below](#automatic-fixes-add-the-data-check-bot-to-your-repository)).
- **Jobs bot** and **Scrum Master** — install, update or remove the other two bots, the same way.
- **Connection** — which repository and branch are open, and whether you can edit.
- **Notes repository** — where your own notes are kept (see [Private notes](#private-notes-a-repository-of-your-own)).
- **Appearance** — *Dark* (the default) or *Light*.

A stage whose status is not in the list (its id was changed or removed in `config/stage-statuses.yaml`) shows grey;
a banner lists such statuses and **Replace with** puts one from the list in their place, in one commit.

![Settings](docs/img/11-settings.png)

## When a data file has a mistake

The files are meant to be edited by hand too, so typos happen. The tracker never just breaks or goes blank:
it reads each file as far as it safely can and shows a notice at the top of every page, one card per file.

![Data files that need attention](docs/img/14-data-problems.png)

There are three kinds of problems, each with its own colour and way out:

| Kind | What you see | What happens to the data | How to fix it |
|---|---|---|---|
| **Formatting slip** (yellow) — a missing `}` or `]`, wrong indentation, a long dash `—` instead of `-`, a stray comma | *“Formatting slips were fixed while reading; nothing is missing.”* and the exact slip, e.g. *line 3: missing closing brace added* | Everything is shown — the file was repaired in memory | **Show the fix** to see the repaired file first, then **Fix and commit** — one commit with the repair. Or let the bot do it. |
| **Some lines unreadable** (red) | *“Some lines could not be read. The rest is shown…”* and each broken line with its number and text | The good lines are shown; the broken ones are skipped. **Saving this file is paused**, so nothing that was not read can be lost | **Fix in GitHub** opens the file in GitHub's editor; *Line 13* links straight to that line |
| **Unreadable file** (red) | *“This file could not be read, so its data is hidden. Saving it is paused.”* and the YAML error with its line | The file's data is hidden (here: one project is missing from the list) | **Fix in GitHub**, or **View on GitHub** to look first |

**See what will be changed before committing.** *Show the fix* opens the repaired file right in the notice,
so you can check it before *Fix and commit* writes it:

![The fix, before committing](docs/img/15-data-problems-preview.png)

After *Fix and commit* the card disappears, the data reloads, and the notice confirms the commit; the other files
still wait for a person:

![After Fix and commit](docs/img/16-data-problems-fixed.png)

Fixing by hand works the usual git way: edit the file on GitHub (or locally and push), press **Refresh** in the
tracker's header, and the notice goes away once the file reads cleanly. A tip under the notice points to the data
check bot when it is not installed yet.

## Automatic fixes: add the data check bot to your repository

The tracker can install a small **GitHub Actions workflow** — the data check bot — into your data repository.
It then runs on GitHub **on every change to the data on `main`, whoever makes it**: the tracker, someone editing on
GitHub, a push from a laptop, a merged pull request. It checks `config/tracker.yaml`, the catalogs, `config/members.yaml` and the
project files. It:

1. **fixes formatting slips** by itself, in a separate commit by *tracker-bot*
   (*“tracker-bot: fix formatting in config/members.yaml”*), and **renames an activity plan's file** to match the plan's
   name when it doesn't (*“tracker-bot: name activity plan files after their plans”*);
2. **checks the data across files** — dates, ids, a role or person that does not exist, a stage type that is not
   in the catalog, in activity plans times, statuses, `after` links (no loops) and two plans with the same name — things that are valid YAML
   but still wrong;
3. **keeps one issue, “Tracker data problems”,** listing what needs a person, with a link to each line and an
   edit link. The issue updates on every run and **closes itself** when everything passes.

**Installing it** — Settings → *Automatic data check* → **Enable automatic data check**. It is one commit that adds
`.github/workflows/data-check.yml` and `.github/tracker-check/`. The token you use for this also needs
*Workflows: Read and write* (fine-grained) or the `workflow` scope (classic), because it adds a workflow file;
the bot itself then runs with GitHub's own token, not yours.

![Install the data check](docs/img/17-data-check-install.png)

![Installed](docs/img/18-data-check-installed.png)

The section then shows the installed version, offers **Update** when a newer one is out, links to its runs on
GitHub, and can **remove** it again (one commit; your data files are not touched).

**What a run reports** — here is the real output for three mistakes: a missing brace in `config/members.yaml`,
an unclosed quote in `config/roles.yaml`, and a project whose PM is typed as `amra` instead of `amara`:

> ### Tracker data check
>
> **Formatting fixed automatically** (separate commit):
> - config/members.yaml:3 — missing closing brace added
>
> **Needs a person (2):**
> - projects/atlas-payments.yaml:15 — pm: person "amra" is not in config/members.yaml
> - config/roles.yaml:14 — the file can't be read here: Missing closing "quote

The two remaining problems also go into the *Tracker data problems* issue, and each shows as an annotation on
the run, next to its file and line. Once both are fixed, the next run closes the issue by itself.

## Phones and tablets

The whole app works on small screens: the menu becomes a drawer, the timeline scrolls with a finger and the
notes strip is swiped.

<p>
  <img src="docs/img/12-mobile-notes.png" alt="Notes on a phone" width="300">
  &nbsp;
  <img src="docs/img/13-mobile-timeline.png" alt="Timeline on a phone" width="300">
  &nbsp;
  <img src="docs/img/37-mobile-agents.png" alt="Agents on a phone" width="300">
</p>

## How the data is stored

```
README-TRACKER.md      # written by the app: what every file is for, how they link, every format
config/                # settings; config/README.md describes every file and its format
  tracker.yaml         # workspace settings
  stage-types.yaml     # catalog of stage types
  roles.yaml           # catalog of roles
  members.yaml         # members
  teams.yaml           # catalog of teams
  activity-statuses.yaml # statuses of activities (optional: defaults are used without it)
  date-statuses.yaml   # whether a plan's date is settled (optional)
  stage-statuses.yaml  # statuses of stages (optional: defaults are used without it)
  jobs.yaml            # repositories the Jobs tab watches (optional)
  issues.yaml          # repositories the Issues tab shows (optional)
  scrum-master.yaml    # Scrum Master's schedule and reminders (optional)
projects/<id>.yaml     # one file per project; <id> is the file name
activities/<name>.yaml # one file per activity plan (a release night…), named after the plan
notes/<YYYY-MM>.yaml   # Notes: one file per month
agents/<role>.yaml     # each AI agent's own state (written by the agents)
```

The complete reference — every file, every field and how they point at each other — is
[README-TRACKER.md](README-TRACKER.md) (see [below](#the-tracker-description-readme-trackermd)); the sections that
follow show the main files with examples from this demo.

Dates are `YYYY-MM-DD` and inclusive. Ids are short words (`acceptance`, `olivia`, `atlas-payments`) that other
files refer to. Every file below is taken from this demo.

### `config/tracker.yaml` — workspace

```yaml
workspace: koSphere Demo Portfolio
jira: "https://jira.demo.example.com"
```

| Field | Required | Meaning |
|---|---|---|
| `workspace` | yes | Name shown in the header. |
| `jira` | no | Address of your Jira: ticket keys like `ATLAS-131` in notes link to `<jira>/browse/ATLAS-131`. |

### `config/stage-types.yaml` — stage types

```yaml
- { id: discovery,   name: Discovery,       color: purple }
- { id: design,      name: Design,          color: pink }
- { id: dev,         name: Development,     color: blue }
- { id: integration, name: Integration,     color: cyan }
- { id: acceptance,  name: Acceptance,      color: orange }
- { id: security,    name: Security review, color: red }
- { id: pilot,       name: Pilot,           color: teal }
- { id: prod,        name: Production,      color: green }
- { id: hypercare,   name: Hypercare,       color: emerald }
- { id: maintenance, name: Maintenance,     color: slate }
```

| Field | Required | Meaning |
|---|---|---|
| `id` | yes | Used by stages in project files (`type: acceptance`). |
| `name` | recommended | Shown on the timeline and in filters (the id is shown when it is missing). |
| `color` | recommended | Without it the stages are grey. One of: `red` `rose` `pink` `fuchsia` `purple` `indigo` `blue` `sky` `cyan` `teal` `emerald` `green` `lime` `yellow` `orange` `tangerine` `brown` `slate` `gray`. |

### `config/roles.yaml` — roles

```yaml
- { id: head,      name: Head of Project, primary: true }
- { id: pm,        name: Project Manager, primary: true }
- { id: delivery,  name: Delivery Manager }
- { id: ba,        name: Business Analyst }
- { id: architect, name: Solution Architect }
- { id: team_lead, name: Team Lead }
- { id: designer,  name: Product Designer }
- { id: devops,    name: DevOps }
- { id: sre,       name: SRE }
- { id: qa,        name: QA Lead }
- { id: security,  name: Security Engineer }
- { id: data,      name: Data Engineer }
```

| Field | Required | Meaning |
|---|---|---|
| `id` | yes | Used in `config/members.yaml` and in each project's `roles`. |
| `name` | yes | Shown next to people. |
| `primary` | no | `true`: people in this role are the project's **leads** on the Projects page. |

### `config/teams.yaml` — teams

```yaml
- { id: apps,     name: Apps, color: cyan }
- { id: data,     name: Data, color: orange }
- { id: delivery, name: Delivery, color: pink }
- { id: platform, name: Platform, color: lime }
- { id: qa,       name: QA, color: blue }
- { id: security, name: Security, color: tangerine }
```

| Field | Required | Meaning |
|---|---|---|
| `id` | yes | Used as a person's `team` in `config/members.yaml`. |
| `name` | yes | Shown on an activity plan's *Team* filter and *Teams* view. |
| `color` | yes | The team's colour on the *Teams* view. |

### `config/members.yaml` — members

```yaml
- { id: olivia, name: Olivia Bennett,   roles: [ head ],           email: "olivia@demo.example.com", phone: "+1 555 0100" }
- { id: marcus, name: Marcus Lindqvist, roles: [ head, delivery ], email: "marcus@demo.example.com", phone: "+1 555 0101" }
- { id: amara,  name: Amara Okafor,     roles: [ pm ],             email: "amara@demo.example.com",  phone: "+1 555 0102" }
```

| Field | Required | Meaning |
|---|---|---|
| `id` | yes | Used in projects' `roles` and in notes' `person`. |
| `name` | yes | Full name. |
| `roles` | no | Role ids from `config/roles.yaml` — what the person usually does. |
| `team` | no | A team id from `config/teams.yaml` (`platform`, `qa`…); activity plans can highlight a team's steps and group them by team. |
| `email`, `phone` | no | Shown on the contact card, with a copy button. Keep them in quotes. |

### `projects/<id>.yaml` — a project

```yaml
# projects/atlas-payments.yaml
name: Atlas Payments Gateway
description: Card and instant payments for all channels
links:
  - { type: jira, url: "https://jira.demo.example.com/jira/software/projects/ATLAS/boards/1", label: Board, section: Jira links }
  - { type: jira, url: "https://jira.demo.example.com/jira/software/projects/ATLAS/backlog", label: Backlog, section: Jira links }
  - { type: ticket, url: "https://jira.demo.example.com/browse/ATLAS-120", label: "ATLAS-120 Payment provider contract", section: Jira links }
  - { type: docs, url: "https://wiki.demo.example.com/spaces/ATLAS", label: Wiki, section: Knowledge links }
  - { type: docs, url: "https://wiki.demo.example.com/spaces/ATLAS/runbook", label: Runbook, section: Knowledge links }
  - { type: monitoring, url: "https://status.demo.example.com/atlas", label: Status page }   # no section: "Useful links"
stages:
  - { type: discovery, start: 2026-06-01, end: 2026-06-26 }
  - { type: design, start: 2026-06-22, end: 2026-07-24 }
  - { type: dev, start: 2026-07-27, end: 2026-10-16 }
  - { type: integration, start: 2026-10-12, end: 2026-10-30 }
  - { type: acceptance, label: UAT1, start: 2026-11-02, end: 2026-11-20 }
  - { type: acceptance, label: UAT2, start: 2026-11-23, end: 2026-12-11, comment: "Second round: card payments and refunds", roles: { qa: [ yuki, diego ], ba: sofia } }
  - { type: security, label: Pen test, start: 2026-12-07, end: 2026-12-18, roles: { security: [ fatima, peter ] } }
  - { type: prod, label: Go-live, start: 2026-12-21, end: 2027-02-26 }
  - { type: hypercare, start: 2027-03-01, end: 2027-03-26 }
roles:
  head: olivia
  pm: amara
  ba: lena
  architect: rahul
  team_lead: tomas
  devops: ivan
  qa: [ hanna, diego ]
  security: fatima
envs:
  dev:
    - { type: grafana, url: "https://grafana.demo.example.com/d/atlas-payments-dev" }
    - { type: azure, url: "https://portal.azure.com/#@demo.example.com/resource/subscriptions/c2441295-…", label: Subscription DEV }
    - { type: github, url: "https://github.com/demo-org/atlas-payments" }
    - { type: ci, url: "https://ci.demo.example.com/atlas-payments", label: Pipelines }
    - { type: design, url: "https://design.demo.example.com/atlas-payments", label: Designs }
  uat:
    - { type: grafana, url: "https://grafana.demo.example.com/d/atlas-payments-uat" }
    - { type: azure, url: "https://portal.azure.com/#@demo.example.com/resource/subscriptions/96b4b1c2-…", label: Subscription UAT }
  prod:
    - { type: grafana, url: "https://grafana.demo.example.com/d/atlas-payments-prod" }
    - { type: vault, url: "https://vault.demo.example.com/ui/vault/secrets/atlas-payments" }
    - { type: docs, url: "https://docs.demo.example.com/atlas-payments/runbook", label: Runbook }
    - { type: link, url: "https://status.demo.example.com/atlas-payments", label: Status page }
```

A one-off stage needs no type — it is drawn in grey:

```yaml
# projects/andromeda-sso.yaml (part)
stages:
  - { label: On hold (budget review), start: 2026-10-19, end: 2027-01-15 }
  - { type: dev, label: Resume, start: 2027-01-18, end: 2027-03-12 }
```

| Field | Required | Meaning |
|---|---|---|
| `name` | yes | Project name. The project's id is the file name (`atlas-payments`). |
| `description` | no | One line under the name. |
| `links` | no | Links for the whole project, shown as buttons on its page, in this order: `type`, `url`, optional `label`, as for `envs`, and optional `section` — the name of the group it is shown in (sections appear in the order they first occur; links without one are in *Useful links*). |
| `stages` | no | List of stages, in any order; they may overlap. |
| `stages[].start`, `stages[].end` | yes | First and last day of the stage. |
| `stages[].type` | no | A stage type id: gives the colour and the name. |
| `stages[].label` | no | The stage's own name (*UAT2*, *Go-live*); shown instead of the type's name. |
| `stages[].status` | no | A stage status id from `config/stage-statuses.yaml` (`planned`, `in_progress`, `completed`, `blocked` by default). A stage past its end that is not completed is shown on Red Flag. |
| `stages[].comment` | no | Free text about the stage (scope, risks…), shown next to its dates and in its details. |
| `stages[].roles` | no | The team for this stage only, like the project's `roles`. A role set here replaces the project's for this stage; other roles come from the project. |
| `roles` | no | Role id → one person id, or a list of them. |
| `envs` | no | Environment name (`dev`, `uat`, `prod`, any other) → list of links, shown in this order. |
| `envs.*[].type` | yes | `grafana` `azure` `github` `ci` `docs` `design` `vault` `jira` `ticket` `link` get their own icon; any other word works too. |
| `envs.*[].url` | yes | The address (`http`/`https`); keep it in quotes. |
| `envs.*[].label` | no | Text shown instead of the address. |

### `activities/<name>.yaml` — an activity plan

```yaml
# activities/Atlas go-live night.yaml (part)
name: Atlas go-live night
project: atlas-payments
description: "Night of 20 → 21 Dec: switch card and instant payments to the new gateway. Go / no-go call at 02:30."
activities:
  - { id: freeze, name: Change freeze and comms, start: "2026-12-20 21:00", end: "2026-12-20 21:30", owner: amara, status: planned }
  - { id: backup, name: Database backup, start: "2026-12-20 21:30", end: "2026-12-20 22:30", owner: ivan, status: planned, after: [ freeze ] }
  - { id: traffic-off, name: Drain payment traffic, start: "2026-12-20 21:30", end: "2026-12-20 22:00", owner: chloe, status: planned, after: [ freeze ] }
  - { id: deploy, name: Deploy gateway 2.0, start: "2026-12-20 22:30", end: "2026-12-20 23:45", owner: [ ivan, tomas ], status: planned, after: [ backup, traffic-off ] }
  - { id: pen-retest, name: Security re-check, start: "2026-12-21 00:15", end: "2026-12-21 01:00", owner: fatima, status: blocked, after: [ deploy ], comment: VPN access for the night not approved yet }
```

| Field | Required | Meaning |
|---|---|---|
| `name` | yes | The plan's name, and also its file name (`/ \ : * ? " < > |` become `-`). Two plans can't share a name; renaming a plan in the app renames its file. |
| `project` | no | A project id: the plan shows on that project's page and timeline. |
| `description` | no | A line or two about the plan. |
| `date_status` | no | Is the date settled: an id from `config/date-statuses.yaml` (or the defaults `confirmed`, `awaiting_approval`, `blocked`). |
| `date_note` | no | Why, or who approves; shown next to the date status. |
| `activities[].id` | yes | Short id, unique in the plan; `after` refers to it. |
| `activities[].name` | yes | What is done. |
| `activities[].start`, `end` | yes | `"YYYY-MM-DD HH:MM"`, in quotes; local time as written (no time zones). |
| `activities[].owner` | no | Who is responsible: a person id, or a list of them. |
| `activities[].status` | no | A status id from `config/activity-statuses.yaml` (or the defaults). |
| `activities[].after` | no | Ids of activities that must finish first; drawn as arrows. |
| `activities[].comment` | no | Free text, shown in the activity's card. |
| `activities[].lane` | no | The row on the plan's timeline, from 1, set by dragging the block up or down (or *Row* in *Edit*). Without it the row is chosen automatically; if two steps set to one row overlap, the later one goes to the next free row. |

### `config/activity-statuses.yaml` — statuses of activities (optional)

```yaml
- { id: planned,     name: Planned,     color: slate }
- { id: in_progress, name: In progress, color: blue }
- { id: blocked,     name: Blocked,     color: red }
- { id: dependency,  name: Dependency,  color: orange }
- { id: done,        name: Done,        color: green }
```

Without this file these five are used. Saving *Activity statuses* in Settings creates it.

### `config/date-statuses.yaml` — whether a plan's date is settled (optional)

```yaml
- { id: confirmed,         name: Date confirmed,    color: green }
- { id: awaiting_approval, name: Awaiting approval, color: orange }
- { id: blocked,           name: Date blocked,      color: red }
```

Without this file these three are used, for every plan. Saving *Date statuses of plans* in Settings creates it;
from then on add, rename or recolour them there.

### `notes/<YYYY-MM>.yaml` — notes of one month

```yaml
# notes/2026-11.yaml (part)
2026-11-24:
  - { text: Which search ranking metrics matter most?, person: lena, project: kepler-search, done: true }
  - { text: Ask about the data retention policy, person: peter, project: helios-data }
2026-11-27:
  - { text: Ask about access to UAT for the QA team, person: diego, project: nova-mobile }
  - { text: Check the demo date with the client, person: amara }
  - Send the weekly status summary
2026-12-03:
  - text: |-
      Ask Olivia before the steering meeting:
      - budget for Q1
      - hiring plan for QA
    person: olivia
```

| Field | Required | Meaning |
|---|---|---|
| key `YYYY-MM-DD` | yes | The day; it must be in the file's month. |
| `text` | yes | The note. It can have several lines (`text: |-` as above); lines starting with `- ` or `1. ` show as a list. A one-line note can also be just text (`- Send the weekly status summary`). |
| `person` | no | A person id: the note shows on their page. |
| `project` | no | A project id. |
| `done` | no | `true` once done: shown crossed out, and no longer listed on the person's page. |

Because it is all git:

- **history comes free** — every edit in the app is a commit with a clear message, and any change can be reverted;
- the files can also be edited on GitHub or in any editor, and reviewed in pull requests;
- access is exactly the repository's access: a private repository stays private;
- with the automatic data check installed, a slip made by hand is fixed or reported automatically.

## The tracker description: README-TRACKER.md

Every data repository the tracker can write to gets a [`README-TRACKER.md`](README-TRACKER.md) at its root: where
each file is and what it is for, the format of every file with an example, how the files point at each other (ids,
a stage's tasks, the project's GitHub Project, jobs, plans, notes, agents) and who writes what. A new repository
gets it with the starter files; an existing one the first time it is opened with write access, and again whenever
the tracker's description gets a new version (the first line, `<!-- tracker-readme: 2 -->`, says which). It is
written by the app, so editing it by hand does not last.

The same text is one click away in the app: the **⋯** menu in the header → **Copy tracker description** — handy for
a wiki page, a ticket, or an AI assistant that has to work with the data.

## Using your own data

1. Create a repository (private is fine). If it is empty, the tracker fills it with a small starter set by itself —
   one example project with stages around today (a stage comment, a stage's own team, links in two sections),
   three people, roles, stage types and an activity plan for the release evening — so there is something to see.
   It also gets [`README-TRACKER.md`](#the-tracker-description-readme-trackermd), the description of every file.
   An empty notes repository likewise gets a short `notes/README.md` and a first note.
2. Open [tracker.kosphere.com](https://tracker.kosphere.com), choose **Connect**, and enter the repository and a
   GitHub token limited to it (*Contents: Read* to view, *Read and write* to edit).
   The token stays in your browser and is sent only to GitHub.
3. A public repository can be opened without any token: `https://tracker.kosphere.com/?repo=owner/name`.

Without a token the site is read-only, as in this demo.

## What is in this demo

- **18 projects** covering the whole life cycle around mid-December 2026 (stage statuses as of 18 December): just starting (Lyra AI, Kepler Search),
  in development, integration, acceptance (several UAT rounds), security review, pilots in two cities,
  a data migration with a weekend cutover, launched with hypercare, a year-end freeze, a project on hold,
  a fixed-deadline release, one finished (Comet Analytics), one being retired (Legacy Billing Sunset)
  and one starting next year (Polaris HR);
- **3 activity plans**: the Atlas go-live night (parallel steps, a blocked security re-check, a step waiting
  for a vendor), the Orion CRM cutover weekend, and a finished UAT environment refresh;
- **24 people** in 12 roles, with (fictional) contacts;
- **50 notes** from October to December 2026, one of them with a list; the older ones are done, a few recent ones
  are still open (Red Flag's *Note Alert*) and a few are for the days ahead;
- **5 AI agents** on the Agents tab, all fictional, reporting on 18 December: working, waiting for an answer,
  failed, stopped by the user and done, each with the result of its work.

If you like the tracker, a ⭐ on this repository is appreciated.
