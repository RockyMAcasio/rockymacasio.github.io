---
layout: project
type: project
image: img/ebicsa-logo.svg
title: "Even Better ICS Advising (EBICSA)"
date: 2026
published: true
featured_order: 1
labels:
  - TypeScript
  - Next.js
  - React
  - PostgreSQL
  - Prisma
  - Playwright
summary: "A course planning app for UH Mānoa students. I built the schedule generator, the manual section picker, and the tools for saving, comparing and completing schedules."
---

<img class="img-fluid rounded mb-3" src="{{ '/img/landing.png' | relative_url }}" alt="EBICSA landing page">

# What is EBICSA?

EBICSA (Even Better ICS Advising) is a course planning app for UH Mānoa Information and Computer Sciences students. Most advising tools stop once they tell you which classes you need. EBICSA picks up from there and finds sections that fit around your other classes and your job. Students can browse the Spring 2027 catalog, track completed courses, ask a Gemini-powered advising assistant questions, and build schedules around their own availability. Jonathan, Chicco, Rodemar and I built it for ICS 314. They took the catalog, the student profile and transcript import, and the advising chat. I took everything from picking courses to building a schedule, saving it, and comparing it with other options.

**My role:** Full-stack developer for Schedule Builder and My Schedules  
**Course:** ICS 314 Software Engineering, Fall 2026 · University of Hawaiʻi at Mānoa

- [Try EBICSA](https://ebicsa.vercel.app/) (the course browser is public; sign in to use the builders and save schedules)
- [Project site and user guide](https://ebicsa-uhm.github.io/)
- [Source code](https://github.com/ebicsa-uhm/ebicsa)

## What I built

### Schedule Builder

I built two ways to plan a schedule.

- **Generator.** It recommends courses from a student's degree pathway, sample plan and completed courses. It then finds combinations of sections that fit their preferred days, time window, class format and target credits. Students can require certain courses in every option and set different preferences for a single course.
- **Manual Builder.** Students pick specific sections from the full catalog, check for overlaps, and swap a section to see what fits. A generated schedule can be opened in the Manual Builder and edited.

I also wanted the app to say something useful when it can't find a schedule. If two required sections overlap, the message points to those sections and their meeting times. If a course has no section in the selected time window, it tells the student which preference to revisit. Courses a student has already completed are marked and left out of generation. When a prerequisite is missing, or marked complete without a grade, the builder shows the catalog requirement and asks the student to confirm. It warns but never blocks, since advisors sometimes grant exceptions.

<img class="img-fluid rounded mb-3" src="{{ '/img/ebicsa-schedule-builder.png' | relative_url }}" alt="EBICSA Schedule Builder showing planning preferences and a weekly calendar">

### Smarter schedule generation

After our presentation I went back to the Generator. A schedule that fits is not always one a student would actually pick, so I reworked how it searches and ranks.

- **Ranking, not first-found.** The old search returned the first few schedules it reached, which could be spread across five days with long gaps. It now collects a wider pool of equally good schedules and scores each one: fewer campus days, shorter gaps between classes, and fewer very early or late classes score better. It then skips near-duplicates that differ by only one section, so the options shown are actually different.
- **Labs travel with their lectures.** A course like PHYS 151 and its lab, PHYS 151L, is treated as one choice made of conflict-free lecture and lab pairs. The Generator never schedules one without the other, and the pair counts once against a requirement's limit.
- **Prerequisite order.** A course is no longer scheduled in the same term as one of its own prerequisites, such as PHYS 151 alongside PHYS 152. A lab that lists its lecture as "or concurrent" is verified together with it.
- **Priorities.** Courses a student marks as preferred come first, then ICS courses, then other requirements, with Gen Ed fillers fit in around them. The search prunes with these weights so it stays fast.
- **Only the Gen Eds the plan still needs.** The Generator reads the sample plan and the student's completed courses, works out which plan lines are already covered (including a language course covering the lower levels) and adds only the designations still missing. Lines left over from earlier semesters count as catch-up.

I added options around it:

- **Available only.** A filter that limits courses to ones with open seats this term.
- **Ignore prerequisites.** Students who've been given an advisor exception can generate with courses they haven't formally qualified for. Because it changes what the Generator trusts, turning it on opens an "are you sure" warning first.
- **Requirement hover details.** Requirements that take several courses, like five Writing Intensive (WI) courses or two Global & Multicultural (FG) groups, show a hover card with how many are done, which courses counted, and what's left. If a completed course's designation can't be confirmed, the card says so instead of guessing.

I added unit tests for the ranking, lab pairing, priority order and prerequisite rules.

### My Schedules

I moved saved schedules from browser storage to PostgreSQL so students could sign in and reopen their plans. Students can rename, bookmark, reorder and delete saved schedules. They can compare two schedules side by side, filter to only the differences in sections and meeting times, and see details like how many days each plan puts them on campus. At the end of a term, they can mark a schedule complete to move it into their history and add its courses to their Profile. A popup then offers to record a grade for each course, saved to My Profile through the same action the profile page uses.

<img src="{{ site.baseurl }}/img/ebicsa-my-schedules.png" alt="EBICSA My Schedules showing two saved schedules side by side" style="max-width: 100%; height: auto;">


## Preventing duplicate saves

Preventing duplicate saves took more thought than I expected. A student can rename a schedule or add the same sections in a different order, and it should still count as the same schedule. If they switch to a different section of the same course, though, that should save as a new option.

I identify a schedule by the set of its course reference numbers (CRNs) and scope the check to the signed-in student, so another student can still save the same combination. The check lives inside the database write, under a per-user lock, so it holds even when someone saves from two tabs at nearly the same time. When the app finds a duplicate, it links the student to the schedule they already saved. I added Playwright tests for the duplicate flow, suggested names and reopening a saved schedule. [Duplicate-save pull request](https://github.com/ebicsa-uhm/ebicsa/pull/76)

## Interface polish

Late in the project I added animation and design polish across both pages. Preferred courses slide into their list, and the calendar animates in when a schedule opens. Loading, success and error messages are consistent, and the Compare Schedules view was tidied up.

## What I learned

The biggest shift for me was going from building a page that worked on its own to building features that depend on the rest of the app. A schedule could look right on the calendar and still fail to save because the deployed database was missing course data. That taught me to check the catalog, the server action and the database, not just the interface. I also got more comfortable working through GitHub issues and pull requests, especially when changes to the catalog or student profiles affected my pages.


## How I used AI

I used LLMs throughout this project, mainly Claude, as a development tool. Early on I used them to think through structure: how Schedule Builder and My Schedules should split into components, server actions and database tables, and how a saved schedule should be modeled. For the code, I had them draft implementations, write tests, and help track down bugs, for example when a schedule saved locally but not on the deployed database.

I decided what to build, wrote the issues, and reviewed every change before it went into a pull request. I ran the app and the Playwright tests myself, and I rewrote or rejected suggestions that didn't fit our codebase or the requirements. The generator ranking, the duplicate-save design and the prerequisite rules came from working through the edge cases myself and then having the tools help me implement and test them. Using AI made it faster to try an approach, but I still had to understand the code well enough to explain it, fix it and defend it in review.

**Stack:** Next.js, React, TypeScript, React Bootstrap, PostgreSQL, Prisma, Auth.js, Playwright, Gemini, and Vercel.

**Pull requests:** [Account-backed schedules and comparison (#46)](https://github.com/ebicsa-uhm/ebicsa/pull/46) | [Duplicate-save prevention (#76)](https://github.com/ebicsa-uhm/ebicsa/pull/76) | [Generator, Manual Builder and schedule history (#93)](https://github.com/ebicsa-uhm/ebicsa/pull/93) | [Completed courses and prerequisite prompts (#106)](https://github.com/ebicsa-uhm/ebicsa/pull/106) | [Animations and design polish (#112)](https://github.com/ebicsa-uhm/ebicsa/pull/112)
