<!-- tracker-readme: 2 -->
# README-TRACKER

This repository is the **data repository** of [Projects Tracker](https://tracker.kosphere.com/): every project,
stage, person, activity plan and setting the tracker shows is a YAML file here. The app reads these files with the
GitHub API and commits changes back with the token of whoever edits in it. There is no other database.

This file is written by the app (one commit, `tracker: add README-TRACKER.md …`) and updated when the app's
description of the data changes. Don't edit it by hand: the next update replaces it. The same text is in the app:
the **⋯** menu → **Copy tracker description**.

## Where everything is

| Path | What it holds | Edited in the app |
|---|---|---|
| `config/tracker.yaml` | Workspace name, Jira address, tabs turned off for everyone | Settings → Workspace, Tabs |
| `config/stage-types.yaml` | Kinds of project stages (Development, UAT…), each with a colour | Settings → Stage types |
| `config/stage-statuses.yaml` | Statuses of a stage (Planned, In progress, Completed…) | Settings → Stage statuses |
| `config/roles.yaml` | Roles in a project's team (PM, DevOps, QA…) | Settings → Roles |
| `config/teams.yaml` | Teams people work in, each with a colour | Settings → Teams |
| `config/members.yaml` | People: their roles, team and contacts | Members |
| `config/activity-statuses.yaml` | Statuses of the steps of an activity plan | Settings → Activity statuses |
| `config/date-statuses.yaml` | Whether a plan's date is settled (Confirmed, Awaiting approval, Blocked) | Settings → Date statuses |
| `config/jobs.yaml` | Repositories whose GitHub Actions the Jobs tab shows | Jobs → Configure |
| `config/issues.yaml` | Repositories whose issues the Issues tab shows | Issues → Configure |
| `config/scrum-master.yaml` | How often Scrum Master checks the AI agents, and its reminders | Settings → Scrum Master |
| `projects/<id>.yaml` | One project: its stages, team, links, environments, GitHub project, repositories | Projects, Timeline |
| `activities/<name>.yaml` | One activity plan (a release night, a migration…): its timed steps | Activities, Timeline |
| `notes/<YYYY-MM>.yaml` | Notes of one month, grouped by day (often kept in a separate notes repository) | Notes |
| `agents/<role>.yaml` | The state each AI agent reports (working, waiting for the owner, done…) | Agents (read only) |
| `.github/tracker-check/`, `.github/workflows/data-check.yml` | Data check: fixes formatting and checks every change | Settings → Data check |
| `.github/tracker-jobs/`, `.github/workflows/tracker-jobs.yml` | Jobs bot: collects the runs of the watched repositories | Settings → Jobs bot |
| `.github/scrum-master/`, `.github/workflows/scrum-master.yml` | Scrum Master: opens an issue when an agent goes silent | Settings → Scrum Master |
| branch `tracker-jobs` | `jobs/status.json`, written by the Jobs bot (one commit, replaced every run) | — |

A file that is missing is not an error: the app uses its defaults (or an empty list) until something is saved.
Everything else in the repository (other files, other folders) is ignored by the app.

## Ids: how files point at each other

Every entry in a list file has an `id` and a `name`. Other files point at the **id**; the **name** is only what the
app shows and can change at any time. Keep ids short, lowercase, without spaces, and never change an id that is
used: everything pointing at it would break (the data check reports it).

| This | points at | through |
|---|---|---|
| A project | itself | its file name: `projects/tns.yaml` is the project `tns` |
| A stage's `type` | a stage type | `config/stage-types.yaml` → `id` (the stage's colour comes from it) |
| A stage's `status` | a stage status | `config/stage-statuses.yaml` → `id` (or the defaults) |
| A project's or a stage's `roles` | roles and people | role ids from `config/roles.yaml`, people ids from `config/members.yaml` |
| A person's `roles`, `team` | roles, a team | `config/roles.yaml`, `config/teams.yaml` |
| A plan's `project` | a project | the project's file name, without `.yaml` |
| A plan step's `owner` | people (one id or a list) | `config/members.yaml` → `id` |
| A plan step's `status` | an activity status | `config/activity-statuses.yaml` → `id` |
| A plan step's `after` | other steps | step ids in the same plan |
| A plan's `date_status` | a date status | `config/date-statuses.yaml` → `id` |
| A note's `person`, `project` | a person, a project | a member id, a project id |
| A stage's `tasks` | GitHub issues | issue numbers **in this repository** |
| A project's `github_project` | a GitHub Project | its address |
| A project's `jobs` | repositories | `owner/name`, also listed in `config/jobs.yaml` |

## File formats

All files are YAML. A list file holds one entry per line, `- { id: …, name: … }`. Fields not listed here are ignored
(`config/scrum-master.yaml` is stricter: see there). The examples use the same ids throughout, so together they
make a repository the data check accepts.
**Dates** are `YYYY-MM-DD`; a stage or a plan ends on its `end` day (both days included). **Times** in plans are
`YYYY-MM-DD HH:MM` (wall-clock, no time zone). **Colours** are names: red, rose, pink, fuchsia, purple, indigo, blue,
sky, cyan, teal, emerald, green, lime, yellow, orange, tangerine, brown, slate, gray. In status lists a green (or
emerald) status, or one with the id `done`, counts as done; a red one, or the id `blocked`, as blocked. The order of
the lines is the order in the app.

### config/tracker.yaml

```yaml
workspace: My Workspace                      # the name in the header
jira: "https://your-company.atlassian.net"   # optional: ticket keys like ABC-123 in notes link here
hidden_tabs: [ jobs, issues ]                # optional: tabs turned off for everyone
```

Tabs: `overview` (Red Flag), `timeline`, `agents`, `activities`, `jobs`, `issues`, `projects`, `notes`, `members`.

### config/stage-types.yaml, config/teams.yaml

```yaml
- { id: dev,        name: Development, color: blue }
- { id: acceptance, name: Acceptance,  color: orange }
```

Fields: `id`, `name`, `color`. A stage names its type by id; a person names a team by id. (The examples use the same
ids in both files.)

### config/stage-statuses.yaml, config/activity-statuses.yaml, config/date-statuses.yaml

Fields: `id`, `name`, `color`. Each list has its own ids; without the file the app uses its defaults, shown here.

```yaml
# config/stage-statuses.yaml — a stage's status
- { id: planned,     name: Planned,     color: slate }
- { id: in_progress, name: In progress, color: blue }
- { id: completed,   name: Completed,   color: green }
- { id: blocked,     name: Blocked,     color: red }
```

```yaml
# config/activity-statuses.yaml — a plan step's status
- { id: planned,     name: Planned,     color: slate }
- { id: in_progress, name: In progress, color: blue }
- { id: blocked,     name: Blocked,     color: red }
- { id: dependency,  name: Dependency,  color: orange }
- { id: done,        name: Done,        color: green }
```

```yaml
# config/date-statuses.yaml — is a plan's date settled?
- { id: confirmed,         name: Date confirmed,    color: green }
- { id: awaiting_approval, name: Awaiting approval, color: orange }
- { id: blocked,           name: Date blocked,      color: red }
```

### config/roles.yaml

```yaml
- { id: pm,     name: Project Manager, primary: true }   # primary: these people are shown with the project in lists
- { id: devops, name: DevOps }
- { id: qa,     name: QA }
```

Fields: `id`, `name`, `primary` (true or left out).

### config/members.yaml

```yaml
- { id: jane, name: Jane Doe, roles: [ pm ], team: dev, email: "jane@example.com", phone: "+1 555 0100" }
- { id: sam, name: Sam Lee, roles: [ devops ], team: dev }
- { id: alex, name: Alex Kim, roles: [ qa ], team: acceptance }
```

Fields: `id`, `name`, `roles` (role ids; older files may have one `role:`), `team` (a team id), `title` (free text,
shown while a person has no roles), `email`, `phone`. Everything is read as text, so a phone keeps its leading zeros.
Older repositories may have `config/people.yaml` instead.

### config/jobs.yaml

```yaml
- { repo: acme/alpha-api }                                  # every workflow, the main branch
- { repo: acme/alpha-web, workflows: [ CI ], branch: dev }  # only these workflows, on this branch
```

Fields: `repo` (`owner/name`), `workflows` (names), `branch`, `project` (older files only: now kept in the project's
`jobs`).

### config/issues.yaml

```yaml
- { repo: acme/alpha-api }
- { repo: acme/alpha-web, labels: [ bug, urgent ] }   # only issues that have all of these labels
```

Fields: `repo`, `labels`.

### config/scrum-master.yaml

```yaml
check_every_minutes: 60      # 30, 60, 120 or 360; always at :17 past the hour
default_expect_minutes: 60   # 1–10080: how long an agent may stay silent when its history line gives no expect
remind_every_hours: 3        # 0–168 (the app offers 0, 1, 2, 3, 6, 12, 24); 0: no reminders
```

Only these three `key: number` lines (each with an optional `# comment`), blank lines and comment lines; any other
line, or a key written twice, is reported, and that key keeps its default (60, 60, 3).

### projects/<id>.yaml

```yaml
# projects/alpha.yaml — the project "alpha"
name: Project Alpha
description: Web platform
roles:                       # the project's team: role id -> person id (or a list of them)
  pm: jane
  devops: [ sam ]
stages:                      # bars on the Timeline, in this order
  - { type: dev, start: 2026-09-01, end: 2026-10-31, status: completed }
  - { type: acceptance, label: UAT1, start: 2026-11-01, end: 2026-11-15,
      comment: "Retest payments", roles: { qa: alex }, tasks: [ 12, 15 ] }
links:                       # buttons on the project page, grouped by section
  - { type: jira, url: "https://company.atlassian.net/browse/ALPHA", label: Board }
  - { type: docs, url: "https://wiki.example.com/alpha", label: Wiki, section: Knowledge links }
envs:                        # links per environment (DEV, UAT, PROD…), in this order
  prod:
    - { type: grafana, url: "https://grafana.example.com/d/alpha", label: grafana }
github_project: "https://github.com/orgs/acme/projects/7"
jobs: [ acme/alpha-api ]
```

- **Project:** `name`, `description`, `roles`, `stages`, `links`, `envs`, `github_project` (set by the app), `jobs`.
- **Stage:** `type` (a stage type id), `label` (its name; without it, the type's name), `start`, `end`, `status`
  (a stage status id), `comment`, `roles` (the stage's own team; roles it doesn't name come from the project),
  `tasks` (issue numbers in this repository). A stage without a `type` is an exception (an audit, a freeze) and is grey.
- **Link** (in `links` and `envs`): `type`, `url`, `label`; in `links` also `section` (without it: "Useful links").
  Types with their own icon: `jira`, `ticket`, `docs`, `design`, `github`, `ci`, `grafana`, `azure`, `vault`,
  `link`; any other word works with the plain link icon.

### activities/<name>.yaml

```yaml
# activities/Alpha release night.yaml
name: Alpha release night
project: alpha                       # the project's id (its file name)
description: Release 2.4, hour by hour
date_status: awaiting_approval       # a date status id
date_note: Waiting for the change approval
start: 2026-12-18                    # optional: the plan's days, wider than its steps (set by stretching its bar)
end: 2026-12-19
activities:
  - { id: freeze, name: Change freeze, start: "2026-12-18 18:00", end: "2026-12-18 18:30", owner: jane, status: planned }
  - { id: deploy, name: Deploy, start: "2026-12-18 19:15", end: "2026-12-18 20:00", owner: [ sam, alex ],
      status: planned, after: [ freeze ], lane: 2, comment: "Blue-green" }
```

- **Plan:** `name` (required; the data check names the file after it), `project`, `description`, `date_status`,
  `date_note`, `start`, `end`, `activities`.
- **Step:** `id` (unique in the plan; the app falls back to the step's position, but the data check asks for one), `name` and `start`/`end` (required), `owner`
  (a person id or a list; `owners` is read too), `status` (an activity status id), `after` (ids of steps that must
  finish first), `lane` (its row on the plan's timeline, a whole number from 1; without it the row is chosen
  automatically), `comment`. Everything is read as text, so `22:00` and an id like `01` stay as written.

### notes/<YYYY-MM>.yaml

```yaml
# notes/2026-11.yaml — the notes of November 2026, by day
2026-11-27:
  - { text: Ask about access to UAT, person: jane, project: alpha }
  - { text: Send the release notes, done: true }
  - Just a line of text is a note too
```

Fields: `text` (required), `person` (a member id), `project` (a project id), `done` (true or left out). A day that is
not in the file's month is skipped and reported.

### agents/<role>.yaml

Written by `tracker.py agent …` (one commit per change); the app only reads it.

```yaml
agent: web-developer
state: working
since: "2026-12-16T16:51:30+02:00"
updated: "2026-12-16T16:51:30+02:00"
expected_minutes: 60
history:
  - { session: local_0a1b2c3d-1234-4abc-8def-0123456789ab, at: "2026-12-16T16:51:30+02:00", state: working, project: alpha, expect: 60, task: "What it is doing" }
  - { session: local_0a1b2c3d-1234-4abc-8def-0123456789ab, at: "2026-12-16T17:20:02+02:00", state: done, project: alpha, result: "Page built, 12 tests pass", report: "https://github.com/acme/app/commit/abc1234" }
```

`state` is one of working, waiting_for_owner, failed, idle or done. `history` has one line per change, the newest
last; the newest line of each project is that project's card. Each entry stays on **one line**, and the file has no
`#` comments after values: `tracker.py` reads and appends it line by line.

- **Top:** `state`, `since`, `updated`, `expected_minutes`, `question` (what the owner must decide, while
  waiting); files from before 2026-12-13 also have `project`, `task`, `report`, `person`, `parent`, `session` here.
- **History line:** `at` and `state` (required), `session` (`local_…`, the Claude session), `project`, `parent`
  (the agent whose session launched this one), `expect` (minutes it may stay silent), `task`, `result` (how the
  work ended, in a few words: what came out, or why it stopped, such as "Stopped by the user"), `report`, `question`.

## How things are linked

### A stage and its tasks (GitHub issues)

1. On a stage's card (click a stage on the Timeline or on the project's chart) **Add task** makes a GitHub issue
   **in this repository**, with the typed title.
2. If the project has a `github_project`, the issue is also put on that GitHub Project's board.
3. The issue's number is added to the stage: `tasks: [ 12 ]` in the project file (one commit,
   `tracker: update <project> (stages)`).
4. The card then reads those issues from GitHub and shows each one's state and assignees and how many are done.

The link is kept **only in the stage**: the issue itself does not say which stage it belongs to. An issue made on
GitHub joins a stage when its number is written into that stage's `tasks`. Removing a stage does not close or delete
its issues.

### A project and its GitHub Project

When the repository is opened in the app with a token that can write, a project without `github_project` gets one:
a GitHub Project already among the project's `links` is moved into `github_project`; otherwise the app finds the GitHub Project with the project's name under the owner of this repository (or makes it), links it
to this repository and writes its address into `github_project`. The project's page then shows that GitHub Project's
issues, and tasks added to the project's stages go onto it. GitHub doesn't let a workflow's own token make projects,
so the data check only lists projects that still have none.

### A project and its repositories (Jobs)

`config/jobs.yaml` lists the repositories whose GitHub Actions runs the Jobs tab shows; each project's `jobs` lists
those that belong to it, and its page shows their runs. The Jobs bot (`.github/tracker-jobs/`) collects the latest
runs every 30 minutes into `jobs/status.json` on the branch `tracker-jobs`, and keeps the issue **"Jobs failing"**
open while any job fails.

### Issues tab

`config/issues.yaml` lists the repositories (optionally with labels) whose issues the Issues tab shows. They are read
live from GitHub with the viewer's token; nothing about them is stored here.

### Activity plans

`activities/<name>.yaml` is one plan, usually for one project (`project:`). Its steps have a start and an end
(`YYYY-MM-DD HH:MM`), an `owner` (one person or a list), a status and `after` (steps that must finish first). On the Timeline a plan is a thin
bar under its project's stages; moving or stretching that bar changes the plan's `start`/`end` (and moves its steps),
and sets `date_status` to awaiting approval with a note saying what changed. The data check names a plan's file after
the plan's `name`.

### Notes

`notes/<YYYY-MM>.yaml` holds the notes of a month, by day; a note may name a person and a project. With
`jira:` set in `config/tracker.yaml`, keys like `ALPHA-123` in a note link to that Jira. When people connect with
their own token, each keeps notes in a **notes repository** of their own (same files there), not here.

### AI agents

Each AI agent reports its state into `agents/<role>.yaml` (with the `tracker.py agent …` command of the company
repository, one commit per change). The Agents tab shows them; Scrum Master (`.github/scrum-master/`) checks them on a
schedule and opens an issue for an agent that went silent or failed.

## Who writes what

| Commit message | Made by |
|---|---|
| `tracker: …` | the app, on behalf of whoever edited (their token) |
| `tracker-bot: fix formatting …`, `tracker-bot: name activity plan files …`, `tracker-bot: move settings files from the repository root into config/` | the data check |
| `tracker-bot: jobs status` (branch `tracker-jobs`) | the Jobs bot |
| anything else | people editing on GitHub or in an editor |

Editing by hand works: after every push to `main` the data check fixes formatting slips in a separate commit (and
moves settings files left at the repository's root into `config/`), and puts
whatever it can't fix into the issue **"Tracker data problems"**. The app shows the same problems and keeps working
with the rest.
