---
layout: project
type: project
image: /raw.githubusercontent.com/ebicsa-uhm/ebicsa/main/public/ebicsa-logo.svg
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
summary: "A course planning app for UH Mānoa students. I built the schedule generator, manual section picker, and tools for saving and comparing schedules."
---

**My role:** Full-stack developer for Schedule Builder and My Schedules  
**Course:** ICS 314 Software Engineering, Fall 2026 · University of Hawaiʻi at Mānoa

[Try EBICSA](https://ebicsa.vercel.app/) | [Project site and user guide](https://ebicsa-uhm.github.io/) | [Source code](https://github.com/ebicsa-uhm/ebicsa)

## About the project

Once I know which classes I need for a semester, I still have to find sections that fit around my other classes and work. My team built EBICSA to help UH Mānoa Information and Computer Sciences students with that part of planning. The app uses published UH Mānoa course listings. Students can browse classes, track completed courses, ask a Gemini-powered advising assistant questions, and build schedules around their own availability.

I worked with Jonathan, Chicco, and Rodemar. My main responsibility was everything from picking courses and building a schedule to saving it and comparing it with other options. I connected my pages to the course catalog and student profile features my teammates worked on. The course browser is public. Sign in to try the builders, save schedules, or use the advising chat.

## What I built

### Schedule Builder

I built two ways to plan a schedule. The **Generator** recommends courses based on a student's degree pathway and completed courses, then finds combinations of sections that fit their preferred days, time window, class format, and target credits. Students can require certain courses in every option and set different preferences for an individual course. The **Manual Builder** lets students pick specific sections, check for overlaps, and swap a section to see what fits. Students can take a generated schedule into the Manual Builder and keep working on it.

I also wanted the app to explain what to do when it couldn't find a schedule. If two required sections overlap, the message points to the sections and their meeting times. If a course has no section within the selected time window, the student knows which preference to revisit. When a prerequisite is recorded as complete but has no grade, the builder asks the student to confirm the minimum grade listed in the catalog.

![EBICSA Schedule Builder showing planning preferences and a weekly calendar](https://ebicsa-uhm.github.io/images/schedule.png)

### My Schedules

I moved saved schedules from browser storage to PostgreSQL so students could sign in and reopen their plans. I built the flows to rename, bookmark, reorder, and delete saved schedules. Students can compare two schedules side by side, see differences in sections and meeting times, and check details like how many days each plan puts them on campus. At the end of a term, they can mark a schedule complete to move it into their history and add its courses to their Profile.

![EBICSA My Schedules showing two saved schedules side by side](https://ebicsa-uhm.github.io/images/my-schedules-compare-2.png)

## A problem I worked through

Preventing duplicate saves took more thought than I expected. A student could rename a schedule or add the same sections in a different order. It should still count as the same schedule. If they switch to another section of the same course, they should be able to save that as a new option.

I used the set of course reference numbers (CRNs) to identify the sections and scoped the check to the signed-in student and planning term. I put the check in the database write flow so it also applies when someone saves from two tabs close together. When the app finds a duplicate, it links the student to the schedule they already saved. I added Playwright coverage for the duplicate flow, suggested names, and reopening a saved schedule. [Duplicate-save pull request](https://github.com/ebicsa-uhm/ebicsa/pull/76)

## What I learned

The biggest change for me was going from building a page that worked on its own to building features that depended on the rest of the app. A schedule could look right on the calendar and still fail to save if the deployed database was missing course data. Working through that taught me to check the catalog, server action, and database as well as the interface. I also got more comfortable working through GitHub issues and pull requests, especially when changes to the catalog or student profiles affected how my pages worked.

**Stack:** Next.js, React, TypeScript, React Bootstrap, PostgreSQL, Prisma, Auth.js, Playwright, Gemini, and Vercel.

[Account-backed schedules and comparison](https://github.com/ebicsa-uhm/ebicsa/pull/46) | [Generator, Manual Builder, and schedule history](https://github.com/ebicsa-uhm/ebicsa/pull/93) | [Schedule comparison redesign](https://github.com/ebicsa-uhm/ebicsa/pull/112)
