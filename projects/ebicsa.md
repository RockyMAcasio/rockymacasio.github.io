---
layout: project
type: project
image: img/ebicsa-schedule-builder.png
title: "Even Better ICS Advising (EBICSA)"
date: 2026
published: true
labels:
  - TypeScript
  - Next.js
  - React
  - PostgreSQL
  - Prisma
  - Playwright
summary: "A course planning app for UH Mānoa students. I built the schedule generator, the manual section picker, and the tools for saving, comparing and completing schedules."
---

<img src="{{ site.baseurl }}"img/landing.png" alt="EBICSA Landing Page" style="max-width: 100%; height: auto;">

# What is EBICSA?

EBICSA (Even Better ICS Advising) is a course planning app for UH Mānoa Information and Computer Sciences students. It starts where most advising tools stop: once you know which classes you need, it finds sections that fit around your other classes and work. Students can browse the Spring 2027 catalog, track completed courses, ask a Gemini-powered advising assistant questions, and build schedules around their own availability. Jonathan, Chicco, Rodemar and I built it for ICS 314. They built the catalog, the student profile and transcript import, and the advising chat. I built everything from picking courses and building a schedule to saving it and comparing it with other options.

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

I also wanted the app to explain what to do when it couldn't find a schedule. If two required sections overlap, the message points to the sections and their meeting times. If a course has no section in the selected time window, the student knows which preference to revisit. Courses a student has already completed are marked and left out of generation. When a prerequisite is missing, or recorded as complete without a grade, the builder shows the catalog requirement and asks the student to confirm. It warns but never blocks, since advisors sometimes grant exceptions.

<img src="{{ site.baseurl }}/img/ebicsa-schedule-builder.png" alt="EBICSA Schedule Builder showing planning preferences and a weekly calendar" style="max-width: 100%; height: auto;">


### My Schedules

I moved saved schedules from browser storage to PostgreSQL so students could sign in and reopen their plans. Students can rename, bookmark, reorder and delete saved schedules. They can compare two schedules side by side, filter to only the differences in sections and meeting times, and see details like how many days each plan puts them on campus. At the end of a term, they can mark a schedule complete to move it into their history and add its courses to their Profile.

<img src="{{ site.baseurl }}/img/ebicsa-my-schedules.png" alt="EBICSA My Schedules showing two saved schedules side by side" style="max-width: 100%; height: auto;">


### Polish

Late in the project I added animation and design polish across both pages. Preferred courses slide into their list, and the calendar animates in when a schedule opens. Loading, success and error messages are consistent, and the Compare Schedules view was tidied up.

## A problem I worked through

Preventing duplicate saves took more thought than I expected. A student could rename a schedule or add the same sections in a different order. It should still count as the same schedule. If they switch to another section of the same course, they should be able to save that as a new option.

I used the set of course reference numbers (CRNs) to identify a schedule's sections and scoped the check to the signed-in student, so another student can save the same combination. I put the check inside the database write, under a per-user lock, so it also holds when someone saves from two tabs close together. When the app finds a duplicate, it links the student to the schedule they already saved. I added Playwright coverage for the duplicate flow, suggested names and reopening a saved schedule. [Duplicate-save pull request](https://github.com/ebicsa-uhm/ebicsa/pull/76)

## What I learned

The biggest change for me was going from building a page that worked on its own to building features that depended on the rest of the app. A schedule could look right on the calendar and still fail to save if the deployed database was missing course data. Working through that taught me to check the catalog, server action and database as well as the interface. I also got more comfortable working through GitHub issues and pull requests, especially when changes to the catalog or student profiles affected my pages.

## What's next

I'm working on a larger Generator pass: an "available seats only" filter, ranking generated schedules by campus days, gaps and early or late classes, an option to generate while ignoring prerequisites (with a warning first), a grade-entry step when marking a schedule complete, and sample-plan progress for Writing Intensive and Foundations requirements. This is in progress and not merged yet.

**Stack:** Next.js, React, TypeScript, React Bootstrap, PostgreSQL, Prisma, Auth.js, Playwright, Gemini, and Vercel.

**Pull requests:** [Account-backed schedules and comparison (#46)](https://github.com/ebicsa-uhm/ebicsa/pull/46) | [Duplicate-save prevention (#76)](https://github.com/ebicsa-uhm/ebicsa/pull/76) | [Generator, Manual Builder and schedule history (#93)](https://github.com/ebicsa-uhm/ebicsa/pull/93) | [Completed courses and prerequisite prompts (#106)](https://github.com/ebicsa-uhm/ebicsa/pull/106) | [Animations and design polish (#112)](https://github.com/ebicsa-uhm/ebicsa/pull/112)
