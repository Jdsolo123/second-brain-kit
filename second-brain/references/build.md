# Building the workspace

Record every created page and data source id in **Setup Progress** immediately. That is what makes setup resumable.

## 1. Pages

Create a page **Second Brain** (icon 🧠) at the workspace level, private. Under it create **Setup Progress** with a to-do list of the steps below plus each chosen module, and **Databases**.

## 2. Core databases

Create each with `notion-create-database` using the `schema` argument (not `database_type`), parent = the **Databases** page. Relations come in step 3 because they need the other ids.

**Life areas**
```sql
CREATE TABLE ("Name" TITLE, "Why" RICH_TEXT)
```

**Goals**
```sql
CREATE TABLE ("Name" TITLE, "Horizon" SELECT('Month':pink, '6 months':orange, 'Year':yellow, '3 years':brown, '5 years':default))
```

**Projects**
```sql
CREATE TABLE ("Name" TITLE, "Status" STATUS('Not started':blue:to_do, 'On hold':purple:to_do, 'In progress':orange:in_progress, 'Completed':green:complete), "Outcome" SELECT('Scoping':yellow, 'Live':green, 'Shipped':blue, 'Paused':gray, 'Killed':red), "Deadline" DATE, "Link" URL)
```

**Tasks**
```sql
CREATE TABLE ("Name" TITLE, "Status" STATUS('Not started':blue:to_do, 'In progress':orange:in_progress, 'Completed':green:complete, 'Ignore':gray:complete), "Priority" SELECT('High':red, 'Medium':yellow, 'Low':green), "Due date" DATE)
```

**Notes**
```sql
CREATE TABLE ("Name" TITLE, "Type" SELECT('Decision':red, 'Meeting':purple, 'Daily':gray, 'Reference':blue, 'Idea':yellow), "Date" DATE)
```

**Contacts** (adjust Circle options to the user's real groups)
```sql
CREATE TABLE ("Name" TITLE, "Circle" SELECT('Family':red, 'Friends':blue, 'School':yellow, 'Work':green, 'Mentors':gray), "Status" SELECT('Active':green, 'Warm':yellow, 'Cold':gray, 'Archived':brown), "Cadence" SELECT('Weekly':red, 'Monthly':orange, 'Quarterly':yellow, 'Yearly':blue, 'As needed':gray), "Last contact" DATE, "Next action" RICH_TEXT, "Email" EMAIL, "Phone" PHONE_NUMBER, "LinkedIn" URL, "Birthday" DATE)
```

**Work Log**
```sql
CREATE TABLE ("Entry" TITLE, "Date" DATE, "Written by" SELECT('Session':blue, 'Routine':green, 'Manual':gray), "Has next steps" CHECKBOX)
```

## 3. Relations, then computed columns

Use `notion-update-data-source`. `<X>` means the data source id of X. `DUAL 'name'` creates the matching property on the other side, so add each relation once.

| On | Statement |
| --- | --- |
| Goals | `ADD COLUMN "Area" RELATION('<Life areas>', DUAL 'Goals')` |
| Projects | `ADD COLUMN "Area" RELATION('<Life areas>', DUAL 'Projects'); ADD COLUMN "Goals" RELATION('<Goals>', DUAL 'Projects')` |
| Tasks | `ADD COLUMN "Project" RELATION('<Projects>', DUAL 'Tasks'); ADD COLUMN "Area" RELATION('<Life areas>', DUAL 'Tasks')` |
| Notes | `ADD COLUMN "Project" RELATION('<Projects>', DUAL 'Notes'); ADD COLUMN "Area" RELATION('<Life areas>', DUAL 'Notes'); ADD COLUMN "People" RELATION('<Contacts>', DUAL 'Notes')` |
| Contacts | `ADD COLUMN "Projects" RELATION('<Projects>', DUAL 'Contacts')` |
| Work Log | `ADD COLUMN "Project" RELATION('<Projects>', DUAL 'Work Log'); ADD COLUMN "Area" RELATION('<Life areas>', DUAL 'Work Log')` |

Computed columns, after the relations exist:

| On | Statement |
| --- | --- |
| Tasks | `ADD COLUMN "Days left" FORMULA('dateBetween(prop("Due date"), today(), "days")')` |
| Tasks | `ADD COLUMN "Done" FORMULA('prop("Status") == "Completed"')` |
| Projects | `ADD COLUMN "Done" FORMULA('prop("Status") == "Completed"')` |
| Projects | `ADD COLUMN "Progress" ROLLUP('Tasks', 'Done', 'percent_checked')` |
| Goals | `ADD COLUMN "Progress" ROLLUP('Projects', 'Done', 'percent_checked')` |

Run each statement in its own call, in this order. Do not use `percent_per_group` (it shows status tags, not a number) or formulas that read across a relation (rejected). If a column is rejected, skip it, tell the user, and carry on.

## 4. Home page

Build on the **Second Brain** page. A linked view is always appended at the end of the page, so work top to bottom: add the heading with `notion-update-page` (`insert_content`), then `notion-create-view` with `parent_page_id` and `show_data_source_title: false`, then the next heading. Before configuring views, fetch `notion://docs/view-dsl-spec`. Do not guess its syntax.

Never use `replace_content` on this page once views exist.

| Order | Heading | View | Setup |
| --- | --- | --- | --- |
| 1 | Today (only with Daily brief module) | list of Daily Brief | newest first |
| 2 | Due next | table of Tasks | `SHOW "Name", "Due date", "Days left", "Priority", "Status"; FILTER "Status" != "Completed"; FILTER "Status" != "Ignore"; SORT BY "Due date" ASC` |
| 3 | Active projects | gallery of Projects | `FILTER "Status" = "In progress"; SHOW "Name", "Progress"` |
| 4 | Life areas | gallery of Life areas | |
| 5 | Goals | table of Goals | `SHOW "Name", "Horizon", "Progress"` |
| 6 | Calendar | calendar of Tasks | by Due date |
| 7 | Recent notes | list of Notes | sort by Date descending |

Then add module views the user picked, and a link to the Claude Operating Manual at the bottom.

The API cannot make buttons or reliably place views in columns. Tell the user they can drag blocks side by side and add "New task" buttons by typing `/button`.

## 5. My Claude Setup page

Create **My Claude Setup** (icon 🧰) under **Second Brain** and link it from the home page and the manual. It is the menu of everything their Claude can do. Copy the content in; the user cannot see this skill's files.

| Section | Columns | From |
| --- | --- | --- |
| Connectors | App, Unlocks, Status (connected / not yet / skipped) | connectors.md |
| Routines | Name, When, Does, Status (on / off) | routines.md |
| Skills and plugins | Name, For, Installed | connectors.md |
| Playbooks | Name, Page link or "not set up" | playbooks.md |
| Cheat sheet | Say, Happens | teach.md |
| Lessons | to-do list | teach.md |

List everything, including what is off, so they can see what is possible. Mark Status only from what you can verify. When they ask "set up my connectors" or "what am I not using?", read this page, compare it with your actual tools, offer the gaps, and update it.
