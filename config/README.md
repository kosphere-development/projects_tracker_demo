# config/

Settings of the Projects Tracker workspace. The app reads every file here and writes them back from Settings and
the other pages, so editing in the app is the easy way; editing the files by hand works too. A file that is missing
is not an error: the app uses its defaults (or an empty list) until something is saved.

All files are YAML. A list file holds one entry per line, `- { id: …, name: … }`. An `id` is what other files point
at: keep it short, lowercase, without spaces, and do not change it once it is used. A `name` is what the app shows
and can be changed at any time.

| File | What it holds | Edited in |
|---|---|---|
| `tracker.yaml` | Workspace name, Jira address, tabs turned off for everyone | Settings → General, Tabs |
| `stage-types.yaml` | Kinds of project stages, with a colour | Settings → Stage types |
| `stage-statuses.yaml` | Statuses of a stage (Planned, In progress, Completed…) | Settings → Stage statuses |
| `roles.yaml` | Roles in a project's team | Settings → Roles |
| `teams.yaml` | Teams people work in, with a colour | Settings → Teams |
| `members.yaml` | Members: their roles, team and contacts | Members |
| `activity-statuses.yaml` | Statuses of the steps of an activity plan | Settings → Activity statuses |
| `date-statuses.yaml` | Whether a plan's date is settled | Settings → Date statuses |
| `jobs.yaml` | Repositories whose GitHub Actions the Jobs tab shows | Jobs → Configure |
| `issues.yaml` | Repositories whose issues the Issues tab shows | Issues → Configure |
| `agent-sessions.yaml` | Which Claude session each AI agent runs in (`- agent: <name>`, `session: local_<id>`, `title:`), for Open session on the Agents tab | By hand (the main session) |

Projects (`projects/`), activity plans (`activities/`) and notes (`notes/`) are not settings and stay outside this
folder.

## tracker.yaml

```yaml
workspace: My Workspace                      # the name in the header
jira: "https://your-company.atlassian.net"   # optional: ticket keys like ABC-123 in notes link here
hidden_tabs: [ jobs, issues ]                # optional: overview, timeline, activities, jobs, issues, projects, notes, members
```

## stage-types.yaml

```yaml
- { id: dev,        name: Development, color: blue }
- { id: acceptance, name: Acceptance,  color: orange }
```

A project's stage names its type by id (`type: dev`). Colours: the names offered in Settings (blue, green, orange, purple, red, slate, …).

## stage-statuses.yaml, activity-statuses.yaml, date-statuses.yaml

```yaml
- { id: planned,     name: Planned,     color: slate }
- { id: in_progress, name: In progress, color: blue }
- { id: completed,   name: Completed,   color: green }
- { id: blocked,     name: Blocked,     color: red }
```

The order of the lines is the order in the app. Green (or emerald) counts as done, red as blocked.

## roles.yaml

```yaml
- { id: pm,     name: Project Manager, primary: true }   # primary: these people are shown with the project in lists
- { id: devops, name: DevOps }
```

## teams.yaml

```yaml
- { id: core,     name: Core,     color: cyan }
- { id: platform, name: Platform, color: orange }
```

## members.yaml

```yaml
- { id: jane, name: Jane Doe, roles: [ pm ], team: core, email: "jane@example.com", phone: "+1 555 0100" }
```

`roles` are ids from `roles.yaml`, `team` an id from `teams.yaml`. Everything here is read as text, so a phone number
keeps its leading zeros.

## jobs.yaml

```yaml
- { repo: acme/alpha-api }                                  # every workflow
- { repo: acme/alpha-web, workflows: [ CI ], branch: dev }  # only these workflows, on this branch
```

## issues.yaml

```yaml
- { repo: acme/alpha-api }
- { repo: acme/alpha-web, labels: [ bug, urgent ] }   # only issues that have all of these labels
```
