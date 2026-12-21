# Counsellor CRM

An AI-first CRM for a study-abroad consultancy in Nepal. Staff drop in a chat screenshot or a document, the AI fills in the details, a person confirms, and a reminder system makes sure no student waits for a reply.

> This is a showcase repo. The source code is private. Screenshots (from a demo version with fake data) are coming soon.

**Status:** live and used every day by a real team since 4 October 2026.

---

## The problem

Counsellors handle hundreds of students across WhatsApp, Messenger, Instagram, email and walk-ins. Leads were forgotten, replies came late, and nobody could see who was holding what. Off-the-shelf CRMs were too generic and too slow for staff who work mostly on their phones.

## In numbers

- About 950 commits and about 115 database migrations since 3 October 2026
- 150+ features, each logged in a plain-English spec sheet
- 7 departments, 5 destination countries

---

## Features

**Screenshot-first.** Drop a chat screenshot and the AI reads who it is, what was said, message times and whose turn it is, then suggests a stage. Staff tap Confirm. The AI never decides alone.

**Document reading.** Passports, offer letters and CAS letters are read into editable fields. A person checks every value. Every upload gets a quick AI first look: what it is, whose name is on it, whether it's blurry.

**"Balls" instead of tasks.** Every job is a ball at someone's feet. It can be passed with a note, sent back, nudged 👋 or played. Every pass is kept in its history, and the database makes sure only the holder can play it.

**Reminders at the core.** Every update needs a next follow-up date. New enquiries get "reply within 2 hours". Overdue work shows per person.

**One inbox.** WhatsApp (official Cloud API), Messenger, Instagram and email come in automatically and are matched to the right student. Staff reply from the CRM.

**Mama 🐐, the in-app helper.** Gives each new user a game-style tour, answers "where is…?" questions from a written guide to every screen, and filters out "ok thanks" messages so they don't create work.

**Checklists and upload links.** Country checklists stored as data (the UK has 84 items). Students get a private link to upload documents.

**Ads to enrolments.** Shows which Meta ad each chat came from, and the cost per lead and per enrolled student.

**Team side.** Roles enforced by the database, clock in/out, leave, streaks and badges, team performance views.

**Full history.** Who changed what, when, old and new values. Nothing is truly deleted.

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

- Making AI reading reliable on messy screenshots and scans, and designing it so a person always confirms.
- Meta's messaging platforms: verification, the 24-hour reply window, matching chats to students.
- Keeping a live system stable for a working team while shipping new features most days.

## How it was built

Built with Claude Code. I describe a feature in plain words, Claude asks questions, I decide, Claude builds it, and I test it on demo data before it goes live. A project brief (`CLAUDE.md`) holds the architecture rules and lessons learned. Each session starts from a status file and a decisions log. Team feedback is logged, fixed and confirmed in its own file.
