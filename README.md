# Counsellor CRM

A CRM that tells staff what to do next. It reads every incoming message and email, matches it to the student, decides what needs doing, and puts it in front of the right person before it's late. New staff don't need weeks of training: the system tells them what to do.

> This is a showcase repo. The source code is private.

**Status:** live and used every day by a real team at a study-abroad consultancy in Nepal since 4 October 2026.

---

## The problem

Counsellors handle hundreds of students across WhatsApp, Messenger, Instagram, email and walk-ins. Leads were forgotten, replies came late, and nobody could see who was holding what. Every new hire took weeks to learn the process. Off-the-shelf CRMs were too generic and too slow for staff who work mostly on their phones.

## In numbers

- About 950 commits and about 115 database migrations since 3 October 2026
- 150+ features, each logged in a plain-English spec sheet
- 7 departments, 5 destination countries

---

## How it works

**1. One inbox.** WhatsApp (official Cloud API), Messenger, Instagram and email come in automatically and are matched to the right student. Staff reply from the CRM.

**2. AI works out the next action.** Each incoming message or email is read, linked to the student's journey, and turned into a clear next step. "Ok thanks" replies are filtered out so they don't create work. A person confirms before anything important changes.

**3. Every job is a "ball" with an owner.** The next step lands at someone's feet. It can be passed with a note, sent back, nudged 👋 or played. Every pass is kept in its history, and the database makes sure only the holder can play it.

**4. Reminders and deadlines.** Every update needs a next follow-up date. New enquiries get "reply within 2 hours". Overdue work shows per person, and quiet students get checked on.

## Less training

- **Mama 🐐, the in-app helper:** gives each new user a game-style tour and answers "where is…? / can I…?" from a written guide to every screen.
- Because the system decides the next step and who holds it, new staff follow the balls instead of memorising the process.

## Supporting features

- **Screenshot and document reading:** chat screenshots, passports, offer letters and CAS letters are read into editable fields. A person checks every value.
- **Checklists and upload links:** country checklists stored as data (the UK has 84 items). Students get a private link to upload documents.
- **Ads to enrolments:** which Meta ad each chat came from, and the cost per lead and per enrolled student.
- **Team side:** roles enforced by the database, clock in/out, leave, streaks and badges, team performance views.
- **Full history:** who changed what, when, old and new values. Nothing is truly deleted.

---

## Tech stack

Next.js 16 (App Router) · TypeScript · Tailwind CSS 4 · Supabase (Postgres, Auth, Storage, row-level security) · Vercel · Anthropic Claude API · Meta WhatsApp Cloud API · Messenger/Instagram webhooks · Gmail API

## Design choices

- **Security in the database.** Outsiders get "permission denied" on everything, not just hidden buttons.
- **Built for bad internet.** Changes save reliably, even on weak mobile connections.

## What was hard

- Turning messy, real conversations across four channels into the right next action, while a person stays in control.
- Meta's messaging platforms: verification, the 24-hour reply window, matching chats to students.
- Keeping a live system stable for a working team while shipping new features most days.

## How it was built

Built with Claude Code. I describe a feature in plain words, Claude asks questions, I decide, Claude builds it, and I test it on demo data before it goes live. A project brief (`CLAUDE.md`) holds the architecture rules and lessons learned. Each session starts from a status file and a decisions log. Team feedback is logged, fixed and confirmed in its own file.
# Counsellor CRM

A CRM that tells staff what to do next. It reads every incoming message and email, matches it to the student, decides what needs doing, and puts it in front of the right person before it's late. New staff don't need weeks of training: the system tells them what to do.

> This is a showcase repo. The source code is private.

**Status:** live and used every day by a real team at a study-abroad consultancy in Nepal since 4 October 2026.

---

## The problem

Counsellors handle hundreds of students across WhatsApp, Messenger, Instagram, email and walk-ins. Leads were forgotten, replies came late, and nobody could see who was holding what. Every new hire took weeks to learn the process. Off-the-shelf CRMs were too generic and too slow for staff who work mostly on their phones.

## In numbers

- About 950 commits and about 115 database migrations since 3 October 2026
- 150+ features, each logged in a plain-English spec sheet
- 7 departments, 5 destination countries

---

## How it works

**1. One inbox.** WhatsApp (official Cloud API), Messenger, Instagram and email come in automatically and are matched to the right student. Staff reply from the CRM.

**2. AI works out the next action.** Each incoming message or email is read, linked to the student's journey, and turned into a clear next step. "Ok thanks" replies are filtered out so they don't create work. A person confirms before anything important changes.

**3. Every job is a "ball" with an owner.** The next step lands at someone's feet. It can be passed with a note, sent back, nudged 👋 or played. Every pass is kept in its history, and the database makes sure only the holder can play it.

**4. Reminders and deadlines.** Every update needs a next follow-up date. New enquiries get "reply within 2 hours". Overdue work shows per person, and quiet students get checked on.

## Less training

- **Mama 🐐, the in-app helper:** gives each new user a game-style tour and answers "where is…? / can I…?" from a written guide to every screen.
- Because the system decides the next step and who holds it, new staff follow the balls instead of memorising the process.

## Supporting features

- **Screenshot and document reading:** chat screenshots, passports, offer letters and CAS letters are read into editable fields. A person checks every value.
- **Checklists and upload links:** country checklists stored as data (the UK has 84 items). Students get a private link to upload documents.
- **Ads to enrolments:** which Meta ad each chat came from, and the cost per lead and per enrolled student.
- **Team side:** roles enforced by the database, clock in/out, leave, streaks and badges, team performance views.
- **Full history:** who changed what, when, old and new values. Nothing is truly deleted.

---

## Tech stack

Next.js 16 (App Router) · TypeScript · Tailwind CSS 4 · Supabase (Postgres, Auth, Storage, row-level security) · Vercel · Anthropic Claude API · Meta WhatsApp Cloud API · Messenger/Instagram webhooks · Gmail API

## Design choices

- **Security in the database.** Outsiders get "permission denied" on everything, not just hidden buttons.
- **Built for bad internet.** Changes save reliably, even on weak mobile connections.

## What was hard

- Turning messy, real conversations across four channels into the right next action, while a person stays in control.
- Meta's messaging platforms: verification, the 24-hour reply window, matching chats to students.
- Keeping a live system stable for a working team while shipping new features most days.

## How it was built

Built with Claude Code. I describe a feature in plain words, Claude asks questions, I decide, Claude builds it, and I test it on demo data before it goes live. A project brief (`CLAUDE.md`) holds the architecture rules and lessons learned. Each session starts from a status file and a decisions log. Team feedback is logged, fixed and confirmed in its own file.
# Counsellor CRM

A CRM that tells staff what to do next. It reads every incoming message and email, matches it to the student, decides what needs doing, and puts it in front of the right person before it's late. New staff don't need weeks of training: the system tells them what to do.

> This is a showcase repo. The source code is private. Screenshots (from a demo version with fake data) are coming soon.

**Status:** live and used every day by a real team at a study-abroad consultancy in Nepal since 4 October 2026.

---

## The problem

Counsellors handle hundreds of students across WhatsApp, Messenger, Instagram, email and walk-ins. Leads were forgotten, replies came late, and nobody could see who was holding what. Every new hire took weeks to learn the process. Off-the-shelf CRMs were too generic and too slow for staff who work mostly on their phones.

## In numbers

- About 950 commits and about 115 database migrations since 3 October 2026
- 150+ features, each logged in a plain-English spec sheet
- 7 departments, 5 destination countries

---

## How it works

**1. One inbox.** WhatsApp (official Cloud API), Messenger, Instagram and email come in automatically and are matched to the right student. Staff reply from the CRM.

**2. AI works out the next action.** Each incoming message or email is read, linked to the student's journey, and turned into a clear next step. "Ok thanks" replies are filtered out so they don't create work. A person confirms before anything important changes.

**3. Every job is a "ball" with an owner.** The next step lands at someone's feet. It can be passed with a note, sent back, nudged 👋 or played. Every pass is kept in its history, and the database makes sure only the holder can play it.

**4. Reminders and deadlines.** Every update needs a next follow-up date. New enquiries get "reply within 2 hours". Overdue work shows per person, and quiet students get checked on.

## Less training

- **Mama 🐐, the in-app helper:** gives each new user a game-style tour and answers "where is…? / can I…?" from a written guide to every screen.
- Because the system decides the next step and who holds it, new staff follow the balls instead of memorising the process.
- **Planned:** a browser extension that learns how the team works, to cut training time further.

## Supporting features

- **Screenshot and document reading:** chat screenshots, passports, offer letters and CAS letters are read into editable fields. A person checks every value.
- **Checklists and upload links:** country checklists stored as data (the UK has 84 items). Students get a private link to upload documents.
- **Ads to enrolments:** which Meta ad each chat came from, and the cost per lead and per enrolled student.
- **Team side:** roles enforced by the database, clock in/out, leave, streaks and badges, team performance views.
- **Full history:** who changed what, when, old and new values. Nothing is truly deleted.

---

## Tech stack

Next.js 16 (App Router) · TypeScript · Tailwind CSS 4 · Supabase (Postgres, Auth, Storage, row-level security) · Vercel · Anthropic Claude API · Meta WhatsApp Cloud API · Messenger/Instagram webhooks · Gmail API

## Design choices

- **Security in the database.** Row-level security means outsiders get "permission denied" on every query, not just hidden buttons.
- **Three layers.** Database holds facts, a rules layer holds business logic, screens only display.
- **People separate from journeys.** A person has a permanent `P-` ID and each journey an `E-` ID. Duplicates merge safely and the merge is logged.
- **Built for bad internet.** Updates show "sending → saved ✓", retry on their own, never save twice, and unsent text survives a closed tab.
- **Fast pages.** About 2 database round trips per page.
- **Swappable AI.** Every AI call is logged with its cost.

## What was hard

- Turning messy, real conversations across four channels into the right next action, while a person stays in control.
- Meta's messaging platforms: verification, the 24-hour reply window, matching chats to students.
- Keeping a live system stable for a working team while shipping new features most days.

## How it was built

Built with Claude Code. I describe a feature in plain words, Claude asks questions, I decide, Claude builds it, and I test it on demo data before it goes live. A project brief (`CLAUDE.md`) holds the architecture rules and lessons learned. Each session starts from a status file and a decisions log. Team feedback is logged, fixed and confirmed in its own file.
