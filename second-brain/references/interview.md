# Setup interview

Goal: under 10 minutes, feels like a game, user sees things appear as they answer.

## Rules

- Use the multiple-choice popup tool if one exists. Otherwise number the options so the user can reply "1, 3, 2".
- 3 or 4 questions per round, never one at a time. Every question allows several picks and a typed answer.
- Everything is skippable. "skip" is a fine answer.
- Never ask what the dump already told you. Show your guess and ask them to confirm.
- One line of reaction between rounds. No lectures.
- After each round, build what it unlocked and link it.
- Show a progress marker: `[2/6]`.

## [0/6] Hello (before anything is built)

Say in 3 lines: what this is, how long it takes, and that it creates pages only in their Notion under one new page.

Ask:
- What should your assistant be called? (offer 3 fun names + "just Claude")
- Vibe? (coach who calls you out / calm organizer / hype friend / dry and blunt)
- Reply length? Terse "caveman" mode is **on** unless they turn it off. (keep it on / normal replies)

Answer in that voice from here on.

## [1/6] Brain dump

Ask them to drop in any of these. All optional:
- Resume (PDF or paste)
- LinkedIn: on their own profile, More > Save to PDF, then upload
- Instagram or other socials: screenshots of the profile and highlights
- Class schedule or syllabi
- A ramble: type or voice-dictate who you are, what you're doing, what's stressing you out

Do not ask for logins and do not try to sign in to their accounts. If they give only a profile link you cannot open, ask for screenshots.

Read it all, then show a short **"Here's what I think I know"** card: school/work, direction, current projects, key people, interests. Ask what's wrong or missing.

While reading: ignore ID numbers, account numbers and passwords. Do not copy them anywhere.

Then build: root page, Setup Progress page, core databases (build.md steps 1 to 3).

## [2/6] Life areas and goals

Propose 4 to 7 life areas from the dump (for a student: Academics, Career, Building, Health, Social). Let them toggle and rename.
Ask: one goal for this month, one for this year, and the long-shot one.

Build: Life areas rows, Goals rows.

## [3/6] Right now

- Which projects are actually active? (pre-fill from dump)
- Anything with a deadline in the next 2 weeks?
- Who matters: people to stay in touch with, and how often?

Build: Projects, Tasks, Contacts rows. Only facts they gave. Never invent dates or people.

## [4/6] What's in the box

List every optional module from modules.md, one line each, and ask which to install. Pre-tick the ones the dump suggests. Say any of them can be added later by asking.

Build the chosen ones, then ask only the follow-up questions that module lists.

## [5/6] How to treat you

- What do you want it to catch you doing? (procrastinating / dropping things halfway / overplanning / avoiding hard emails)
- What do you drop? (follow-ups / docs / cleanup / replying to people)
- Hard rules? (spending cap, no work after X, never draft in a certain style)

## [6/6] Wire it up

1. Write the Claude Operating Manual from manual-template.md.
2. Build the home page (build.md step 4), the My Claude Setup page (build.md step 5) and the How to Use page (guide.md).
3. Connectors: show what is connected, then ask "Want me to walk you through connecting the rest?" Follow connectors.md, one at a time. "Later" is fine.
4. Routines: offer the three starters from routines.md.
5. Playbooks: if they chose career or school, offer the matching ones from playbooks.md.
6. Give them this to paste into Claude's Settings > profile preferences, so every new chat uses the brain:

```
My second brain is in Notion. At the start of any chat about my work, school, plans or people, use the second-brain skill: find the "Claude Operating Manual" page, read it, and follow it.
```

In Claude Code, offer to add the same line to `~/.claude/CLAUDE.md` instead. Ask before editing it.

7. Check off Setup Progress. Link the home page and My Claude Setup. Run lesson 1 from teach.md.

Steps 3 to 5 can run long. Say they can stop and come back with "finish setting up".

## If they stop partway

Keep Setup Progress accurate so a later chat saying "finish setting up my second brain" resumes cleanly.
