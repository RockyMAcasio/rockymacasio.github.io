---
layout: essay
type: essay
title: "My Story in Software Engineering"
date: 2026-12-14
published: true
featured: true
labels:
  - Software Engineering
  - ICS 314
---

<img class="img-fluid" src="../img/software-eng-ref.webp" alt="Reflecting on ICS314">

## Intro 

Before taking ICS 314, I expected to spend most of the semester learning how to build a web app. I was looking forward to that, but I didn’t expect to spend so much time figuring out how to work on the same project as three other people. When we built Even Better ICS Advising (EBICSA), I worked on Schedule Builder and My Schedules. I had to think about what I could work on while my teammates were making changes, how to explain my work in a pull request, and why a feature could work on my computer but fail after we deployed it.

One of the hardest parts of the class was learning so many concepts so quickly. Some weeks, I was still getting comfortable with Git or TypeScript when the next assignment asked me to build something in React. There was also a lot of homework, and sometimes I felt like I was just trying to finish one assignment before starting the next. Looking back, though, doing that much work gave me more chances to practice. By the time we got to EBICSA, I could switch branches, push my changes, and check my work in the browser without having to look up every step. That gave me more time to think about how the scheduling features should work.

## Agile Project Management

Agile project management is a way of working in small steps so a team can review its progress and change its plans as it learns more. In ICS 314, we practiced a style called Issue Driven Project Management. We used GitHub issues to describe tasks, assign them to team members, and track what still needed to be done. When we had changes ready, we opened a pull request so the team could review them before they went into the main branch.

When I started working on Schedule Builder, “let students save a schedule” sounded straightforward. As I worked on it, I had to figure out how the app would know who saved the schedule and how it would show up in My Schedules. Then I had to think about what should happen if a student saved the same sections under a different name. Breaking up the work helped me focus on getting schedules to save to the right account first. Once that worked, I had something I could test while I figured out how to handle duplicates.

I could see myself using this approach if I built a small game with a friend. We could make separate issues for player movement, collisions, and scoring. Once we had a version we could play, we might notice that the controls felt awkward. We could move that issue up and fix it before spending time making more levels. I like that the plan can change after we’ve had a chance to try what we built.

## Open Source Software Development

Open source software development involves making source code available under a license that allows people to use, modify, and share it. People can report problems, suggest changes, or submit code for maintainers to review. A good issue gives someone enough information to see the problem for themselves. A good pull request helps them understand what changed and how they can check it.

I got a feel for this while reviewing my teammates’ pull requests. Sometimes I could see that a check had failed, but I still needed to open the logs and find the error before I could ask a useful question. It also made me think about the pull requests I wrote. I already knew what I had changed in Schedule Builder, but my teammates needed enough detail to try it themselves. For a search change, I could ask them to try 311, ICS311, and ics 311 and see if each one found the same course. Of course, I included ways to test my PR's to make sure everything works (accepted criteria), so they know what to expect when testing locally.

I could use that same approach if I contributed to an open source command-line tool. If a command failed, I’d include the command I ran, what I expected to happen, and the error I got. The maintainer might be working on a different computer and have no idea what I was doing when it failed. Giving them the steps would make it easier for them to see what I saw. I could also make sure to add any suggested changes in future PRs to make the code run better.

## Configuration Management
 
Configuration management is how a team tracks and controls changes to the things that affect how its software is built and run. That includes the source code, dependency versions, and environment settings. Git helped us keep track of changes to the code, and working on EBICSA showed me how much the environment mattered too.

One time, Schedule Builder could find courses on my computer, but the deployed app said some of those same courses were missing. I was confused because I could use the feature locally. Our team found that the production database didn’t have the same course data as my local setup. That experience made me think more about what I mean when I say something works. I knew it worked with the code and data I had on my computer. To understand what was happening on Vercel, I had to look at what the deployed app was actually using.

I’d use that same way of thinking if I were working on another group project, or another software engineering project. If we got different results, I’d check which version of the script we each had, which packages we installed, and whether we used the same input file. From now on, I plan to make sure setups were the same, their steps, and etc. to  to figure out what was wrong and how we can solve any problems like these in the future.

## Looking Back

There were times when I wished we had more time to slow down and get comfortable with one topic before moving on. Working on EBICSA helped me see what all those assignments had been getting me ready for. I used Git because my teammates and I needed to make changes at the same time. I wrote out testing steps because someone else had to review work I’d been looking at for days. I checked the deployed app because that was the version students would actually use. I’m glad I learned how to build a web app, and those are the parts of the class I can see myself using again even if my next project has nothing to do with the web.

Moving forward, I'm grateful I took the class. The class forced me to learn and adapt quickly in order to succeed, and a lot of these concepts are something that I will carry on forward towards a career in technology. It was fun learning and challenging to learn so much at once, but it was all worth it in the end.

## AI Usage

AI was used in this essay to help me with definitions and connecting them to what we did in ICS 314. I laid out the structure of the essay and the topics I wanted to cover, and my LLM assisted in generating examples of what we did, referencing any previous chats that would apply. Reread the essay to make sure the essay adhered to what I wanted to portray for this essay.
