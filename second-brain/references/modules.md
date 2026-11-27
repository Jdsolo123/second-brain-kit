# Optional modules

Offer all of them. Install only what the user picks. For each: create the databases (parent = **Databases** page), add the routing rows and rules to the manual, tick Setup Progress.

`<X>` = data source id of X. Put relations in the CREATE statement when the target already exists.

## School
For: classes, readings, lecture notes.
```sql
-- Papers
CREATE TABLE ("Name" TITLE, "Topic" SELECT('Coursework':default, 'Career':red, 'Interest':blue), "Link" URL, "Saved" DATE, "Source note" RICH_TEXT, "Area" RELATION('<Life areas>', DUAL 'Papers'))
```
```sql
-- Spheres (subject areas)
CREATE TABLE ("Name" TITLE, "Area" RELATION('<Life areas>', DUAL 'Spheres'))
```
Then add to Papers: `ADD COLUMN "Sphere" RELATION('<Spheres>', DUAL 'Papers')`.
Ask: classes this term, which course site (Canvas, Blackboard, other), weekly sweep day.
Manual rules: check Papers before opening the course site; weekly sweep turns new assignments into Tasks, flags undated ones, never picks between two conflicting dates. Quiz and review help is fine; do not do graded work for them.

## Career
For: internships, companies, networking, outreach.
```sql
CREATE TABLE ("Name" TITLE, "Type" SELECT('Employer':green, 'Target':blue, 'Studied':gray), "Status" SELECT('Researching':yellow, 'Applied':blue, 'Interviewing':purple, 'Active':green, 'Dormant':gray), "Why it matters" RICH_TEXT, "Website" URL, "Location" RICH_TEXT, "Contacts" RELATION('<Contacts>', DUAL 'Company'), "Projects" RELATION('<Projects>', DUAL 'Companies'))
```
(Title the database **Companies**.) Also create a page **Message Style Log**.
Ask: target field, 3 dream companies, channel for cold outreach, paste 2 or 3 messages they have written.
Fill the Style Log from those samples: length, greeting, sign-off, words they use and avoid.
Manual rules: read the Style Log before drafting anything; show drafts for editing; never send without a yes; after they edit a draft, record the lesson in the Style Log. Resume claims must be true: never inflate titles, licences or numbers.

## Life
For: habits, books, shows, tools.
```sql
-- Habits (ask which habits; one CHECKBOX each)
CREATE TABLE ("Day" TITLE, "Date" DATE, "Gym" CHECKBOX, "Read" CHECKBOX)
```
```sql
-- Books
CREATE TABLE ("Name" TITLE, "Status" SELECT('To read':blue, 'Reading':orange, 'Done':green), "Author" RICH_TEXT)
```
```sql
-- Watchlist
CREATE TABLE ("Name" TITLE, "Status" SELECT('To watch':blue, 'Watching':orange, 'Done':green), "Link" URL)
```
```sql
-- Tools
CREATE TABLE ("Name" TITLE, "Link" URL, "What for" RICH_TEXT, "Area" RELATION('<Life areas>', DUAL 'Tools'))
```
Manual rule: when asked for project or gift ideas, check Tools, Books and Watchlist first.

## Daily brief and calendar
For: a morning summary and a colour-coded calendar. Needs email and calendar connectors.
```sql
-- Daily Brief
CREATE TABLE ("Brief" TITLE, "Date" DATE, "Urgent count" NUMBER, "Action required" NUMBER, "Read" CHECKBOX)
```
Ask: which calendar gets new events, categories and a colour for each, brief time.
Manual rules: write the colour legend; the brief covers last 24h email, today's events, due tasks. Only call it automatic if a scheduled task actually exists in their app; otherwise they ask for it ("brief me").

## Research / lab log
For: lab work, experiments, build logs.
```sql
-- Lab Log
CREATE TABLE ("Name" TITLE, "Date" DATE, "Result" RICH_TEXT, "Next step" RICH_TEXT, "Project" RELATION('<Projects>', DUAL 'Lab Log'), "People" RELATION('<Contacts>', DUAL 'Lab Log'))
```

## Council
No database. Create a page **Council Prompt**:
> Answer as five advisors who disagree: a skeptic hunting the fatal flaw, a first-principles thinker, an upside hunter, an outsider with no context, and a doer who only cares about the next step. Then each critiques the others without politeness, and a chair gives one verdict and the first action.

Manual rule: on big decisions give your own verdict first; offer the council only when genuinely torn.

## Momentum check
No database. Manual rules: when a project in progress has had no Work Log row in 2 weeks, say so once and propose the smallest next action. When the user asks for another planning pass before starting, ask what decision it would change.

## Tidy
No database. Manual rules: weekly, list past-due and long-stale tasks and offer to mark them Completed or Ignore. Never delete contacts.
