---
layout: essay
type: essay
title: "What Happens When You Save a Schedule?"
date: 2026-12-03
published: true
featured: true
labels:
  - Design Patterns
  - Software Engineering
  - EBICSA
---

<img src="/img/design_patterns.jpg" alt="Design patterns illustration">


# What are Design Patterns?

Design patterns are reusable ways to organize code around problems that come up in different projects. A pattern describes which part of the code handles each responsibility and how those parts work together. In EBICSA, the advising app my team built for ICS 314 at UH Mānoa, I used the **Facade** pattern to simplify saving a schedule and an **Adapter** approach to make course listings usable by the schedule generator.

### One call to save a schedule

When I worked on Schedule Builder and My Schedules, I wanted the Schedule Builder page to have one way to save a plan. Saving involves checking who is signed in, validating the selected sections, and checking for duplicates. Those steps belong on the server, but from the page’s perspective, they’re all part of one request.

I used a **Facade** by making `saveSchedule` the page’s entry point for that request. The page passes in the schedule name, the term, and the course reference numbers for the selected sections. The action checks who is signed in and calls the database layer, which validates the sections and checks whether the student has already saved that combination. The page uses the result to decide what message to show.

What makes this a facade is the relationship between the page and the code behind it. The page uses one function for the whole operation. For example, if I changed how we identify duplicate schedules, I could update the database logic while keeping the page’s call to `saveSchedule` the same. That’s the reason I’d use a facade again when a page needs to do something that takes several steps on the server.

### One format for checking conflicts

I used the **Adapter** idea in `parseSection`. The problem was that the course listing and the conflict checker use different formats. A listing might say `MW 10:30 AM - 11:45 AM`. The conflict checker needs a list of meeting days and numerical times so it can tell whether two sections overlap.

I used the parser to translate between those formats. In this example, it turns `MW` into Monday and Wednesday and represents the times as 630 and 705 minutes after midnight. The conflict checker can then ask two questions. Do the sections meet on any of the same days? Do their time intervals overlap?

The parser works as an adapter because it lets the conflict checker work with data that was originally written for a different purpose. If the listings started spelling out the days, I’d change the parser. The conflict checker could still compare days and time intervals the same way.

These two examples helped me understand when to use each pattern. When several operations make up one request, I can use a facade to give the caller one entry point. When two parts of the code expect different formats, I can put the translation in an adapter. In both cases, I know where to make a change when a requirement comes up, whether it’s a new rule for duplicate schedules or a different way of writing meeting times.

## AI Usage

I received help from my AI regarding the implementation of the functions I used in developing code for my EBICSA pages, **Schedule Builder** and **My Pages**. It helped me recognize similar instances/methods we used in various parts of my code along with past assignments that I've coded for.
