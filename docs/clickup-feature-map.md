# ClickUp feature map, for the Plane fork

Source: ClickUp help centre (1,195 articles) and developer API index, downloaded 19 Nov 2026. Raw text is in `clickup-text/` (one file per article) and `clickup-docs/` in this pack.

I downloaded ClickUp's entire help centre (1,195 articles) plus the developer API index, mapped every section and title, and read about 70 of the core articles, some only in their opening sections. I only skimmed the AI agents, mobile and individual integration articles.

## The one idea everything hangs on

ClickUp is a hierarchy where settings flow downwards:

**Workspace → Space → Folder → Subfolder → List → Task → Subtask → Checklist**

- A Subfolder can't contain another Subfolder; subtasks can nest.
- Statuses, custom fields, automations, views and permissions are set at any level and apply to everything beneath.
- A task has one home List, which decides its statuses and fields, but it can also appear in other Lists.
- Docs, dashboards, forms, whiteboards and chat channels attach to locations in the same tree.
- Optional features ("ClickApps") are switched on per Space, so engineering can have sprints without marketing seeing them.

## The feature ecosystem

| Area                   | What it contains                                                                                                                                                                                                                                                            |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tasks**              | Custom task types (Milestone is one), four status groups (Not started, Active, Done, Closed), multiple assignees including teams, priority, start and due dates, duration, tags, assignable checklists, followers, recurring tasks, templates, custom IDs                   |
| **Relationships**      | Plain links, dependencies (blocks / blocked by), custom relationships between Lists, doc links, automatic references from @mentions                                                                                                                                         |
| **Custom fields**      | 22 types, including dropdown, labels, money, people, formula, rollup, relationship, progress, rating, voting, signature and button; attached by location or by task type; can be required, defaulted or hidden from guests                                                  |
| **Views**              | Task views: List, Board, Calendar, Gantt, Timeline, Workload, Team, Table, Gallery, Map, Mind Map, Activity. Page views: Doc, Whiteboard, Dashboard, Form, Chat, Embed. Each view saves its own grouping, filters and columns, and can be private, protected or the default |
| **Automations**        | One trigger, up to 15 conditions, up to 6 actions. Triggers and actions cover status, assignee, dates, fields, tags, comments, time tracked, schedules, creating tasks and Lists, templates, email and incoming or outgoing webhooks                                        |
| **Reporting**          | Dashboards built from cards: bar, line, pie, calculation, portfolio, table, time and sprint cards. Dashboard-wide filters, drill-down, scheduled reports. Goals with number, true/false, currency or task targets                                                           |
| **Time and resources** | Timers and manual entries, billable time, timesheets with approvals, estimates per assignee, work schedules, time off, capacity in Workload view, automatic rescheduling of dependent tasks, sprints with points and burndown                                               |
| **Collaboration**      | Docs and wikis with nested pages, whiteboards, chat (channels, direct messages, calls), assignable comments, proofing on attachments, an Inbox, email inside tasks, forms with conditional logic, a calendar planner, spreadsheets                                          |
| **People and access**  | Owner, admin, member, limited member and guest roles, plus custom roles. Teams as user groups. Four permission levels (full edit, edit, comment, view) per location or item, with the most specific setting winning                                                         |
| **Platform**           | Templates at every level, importers from other tools, public API and webhooks, about 80 integrations, single sign-on, audit logs, and an AI layer (assistant, agents, AI-filled fields, meeting notes)                                                                      |

## What this means for the Plane fork

- **Three foundations carry the rest:** the hierarchy with inheritance, custom fields, and the saved-view engine. Automations, forms, dashboards, grouping and filtering all read from those three.
- **Custom fields first still holds.** They are the most-referenced feature across the docs: forms create them, automations test and set them, dashboards chart them, views group by them.
- **The hierarchy is the biggest structural gap.** Plane has workspace → project → work item, with nothing equivalent to folders, Lists inside a project, or settings inherited down a tree.
- **The largest documentation areas point to where ClickUp's depth is:** views (about 85 articles), tasks (72), dashboards and cards (58), custom fields (40), docs (33), sprints (32) and automations (26).
