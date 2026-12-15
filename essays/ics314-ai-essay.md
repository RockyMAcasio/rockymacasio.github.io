---
layout: essay
type: essay
title: "Learning to Use AI Effectively"
date: 2026-12-11
published: true
featured: true
labels:
  - Artificial Intelligence
  - Software Engineering
  - ICS 314
  - EBICSA
---

<img width="600px" class="img-fluid" src="../img/ai-essay.png">

## I. Introduction

At the beginning of ICS 314, I mostly used AI when I got stuck. I’d ask what a Git command did, where to put a piece of code, or why something on my page looked wrong. By the time we were working on our final project, I was using it almost every time I worked on a feature. What surprised me was how much the answer depended on what I told it about the project.

For our final project, Even Better ICS Advising (EBICSA), I worked on Schedule Builder and My Schedules. I knew the basics of getting a page to work, but building a feature in a group project brought up questions I hadn’t dealt with before. Where should the database code go? Which files were my teammates working on? How would I know if a change actually worked? I started getting better at giving AI that context. I also learned that even when AI could write a lot of the code, I still needed to understand the parts I’d be testing or explaining to my team.

I mainly used ChatGPT and Codex for explanations, code, troubleshooting, and writing. I also used Claude for some of the coding work as we got further into EBICSA. Our team used Gemini for the advising chat inside the app, so I got to see what using AI looked like from a student’s side too. Some of the prompts below are paraphrased.

## II. Personal Experience with AI

### 1. Experience quizzes

In E31 and E32, the Browser History exercises, I was still getting used to working on different Git branches. For the columns exercise, I asked ChatGPT to show me exactly what to replace in `index.html` and `style.css`. I liked having a place to start, but once I saw the columns on the page, I realized I couldn’t say which CSS rule had put them there. It made more sense when I went back and looked at what changed in the browser as I changed the CSS.

### 2. Practice quizzes

For the Bootstrap 5 Island Snow practice quizzes, I asked ChatGPT to walk me through the steps so I’d be more comfortable doing them on an actual quiz. One thing I asked was whether I needed to merge `navbar5` into `main` before submitting. I had gotten the steps for committing and pushing my branch mixed up with merging it. Getting that cleared up let me go back to practicing the layout. We also had to track the time we spent prompting and checking the answer. It was easy to forget that part when the answer came back quickly but I still had to compare my page to the example and fix the spacing.

### 3. Quizzes

I tried to limit how much I used AI during quizzes. During the Banyans Kailua React quiz, I got stuck on something small. My heading was split into two elements, and the text was breaking in the wrong place. I asked ChatGPT how to get the heading to stay on the same line until the point where I wanted it to break. That gave me a quick change to try. I still had to open the page and compare it to the screenshot. During a timed quiz, a question that specific was useful because I could try the change right away and keep moving.

### 4. Essays

 wrote most of my essays myself because it was easier to talk about what I did in my own words. For E63, my design patterns essay, I asked ChatGPT to start by answering what a design pattern is and then get into my examples. When I read the draft, it sounded like I was just listing features I worked on. I wanted to explain why `saveSchedule` was an example of a facade. From the page’s point of view, saving takes one call, even though the server has several things to check before a schedule can be saved. I understood the pattern better once I could explain it using the code I worked on.

### 5. Final project

EBICSA was the most I’d ever used AI on one project. At first, I’d go to ChatGPT with a rough idea of what I wanted a page to do and ask how to build it. As the project grew, I started getting more specific. For example, I asked for help drafting a pull request follow-up about preventing duplicate saves. That got me thinking about what a duplicate actually meant. If the same student saves the same sections for the same term, changing the name or the order of the classes shouldn’t make it a new schedule. Switching to a different section should. AI helped me get from “prevent duplicates” to cases I could test. I still had to figure out where the check belonged and what should happen if two save requests came in close together.

### 6. Learning a concept / tutorial

Early on, I used ChatGPT for basic setup questions. For example, I asked it to walk me through setting up a local database and explain where to run the commands. I liked being able to stop and ask about one step without having to restart the whole tutorial. I did something similar with TypeScript unit testing and asked where the test code should go and what to paste. That got me to a working example faster, but I could follow every step and still struggle to come up with a test case on my own. I understood it better when I could say what result I expected before running the test.

### 7. Answering a question in class or in Discord

I don’t remember using an AI answer directly in class or in the course Discord. For a quick question in class, it makes more sense to me to answer from what I know or ask someone to clarify. I did use ChatGPT to prepare for a team discussion about a pull request. I asked what my teammate would actually need to change in the code so I could be specific when bringing it up. That helped me understand the suggestion, though I still had to check the pull request to make sure it fit what my teammate was doing.

### 8. Asking or answering a smart-question

For E11, I asked ChatGPT to help me analyze a Stack Overflow post called “Typescript type casting not working.” The person included their code and the error they were getting, which gave people enough information to help. I thought about that later when I asked ChatGPT why a teammate’s pull request was failing on Vercel and in CI. That gave it two places to look. I could have saved a follow-up by including the failing check and the first relevant error from each place. The exercise helped me see why giving someone those details leads to a better answer.

### 9. Coding example

For E019 and E020, I asked ChatGPT to show me TypeScript examples using our campus degree dataset and explain what the code did. One example was `totalDegreesByCampus`. It picked out the records for one campus and added up the degree counts. Seeing it with data from the assignment made the example easier to follow. I still got lost when several operations were chained together, so it helped to use a few records and see what each step would return.

### 10. Explaining code

After getting help writing code, I’d often ask how it worked. For EBICSA, one of my questions was, “How does the schedule get from Schedule Builder to My Schedules?” ChatGPT helped me follow what happened after clicking Save. The page calls a server action, the server checks who’s signed in, and the database saves the selected sections to that student’s account. That was helpful because the whole process was spread across several files. I also had to check which branch I was looking at because an earlier version used browser storage and worked differently.

### 11. Writing code

For My Schedules, I told ChatGPT, “Ok lets work on that, Show differences only.” I wanted the option to hide matching rows in the comparison summary while keeping both weekly calendars visible. The code it gave me helped me get started on the toggle. I still had to think about what counted as a match. Both schedules could have ICS 314 and still use different sections. Comparing the sections by their CRNs made sure the difference showed up. That was the part I needed to understand so I could tell whether the filter was working the way I wanted.

### 12. Documenting code

I asked ChatGPT to help update `project_context.md` for EBICSA and “note what we are working on and what I will continue to add for my issues.” I used the file to keep track of where the schedule code was, which files my teammates owned, and how to run checks. It saved me from explaining the project from the beginning every time I opened a new chat or set up a task for Codex. I still had to keep it up to date. If we changed how course data was loaded, the old instructions could send me to a file we didn’t use anymore.

### 13. Quality assurance

In the TypeScript testing exercise, I asked ChatGPT about the ESLint message “No magic Number: -1.” It pointed me to the value in the test, and I had to go back and understand what `-1` meant there. On EBICSA, I got more familiar with using Playwright too. Even after the code passed lint, I wanted to see what a student would see after clicking Save. Could I open My Schedules and find the schedule I just made? That was a separate thing I could check in the browser.

### 14. Other uses in ICS 314 not listed

I also used AI to mock up cleaner versions of Schedule Builder and My Schedules. I wanted them to feel more like our landing page. One of my follow-ups was, “Each image is its own separate page, either Schedule Builder or My Schedules.” Some of the first mockups tried to squeeze both features together and felt crowded. Looking at different layouts helped me see how much room the weekly calendar needed. It took a few tries to get an idea I liked, and I still had to picture what it would look like with an actual schedule full of classes.

## III. Impact on Learning and Understanding

One thing I liked about using AI was that I could stop at the part I didn’t understand. When I was learning the save flow, I could ask why the React page had to send a request to the server. I’d seen data stored in a browser before. Seeing a schedule show up under a student’s account helped me understand what changes when the data lives in PostgreSQL.

I could also move through an exercise so quickly that I didn’t notice where I stopped understanding it. I started testing myself by changing the example a little. If a class is online and has no set meeting day, what should happen when I filter for Mondays? I’d try to come up with my own answer and then see what the code did. Sometimes that showed me I still had a question about the feature itself.


## IV. Practical Applications

I’ve used ChatGPT at my job as a Multimedia Student Technician too. A professor reported that a classroom computer wasn’t working, so we pulled it out to test it. When we turned it on, it showed a boot-device error. I sent ChatGPT a photo and asked where we could start. After we changed a setting and got into Windows, I asked what that told us. It reminded me of debugging our app on Vercel. I could use an answer to narrow down what to look at, then go back to the computer or the deployed app and see what was happening there. I believe in the future AI could be integrated into the kinds of systems troubleshooting can be and how people in fields such as IT can strengthen their skills using AI as a tool for success.

## V. Challenges and Opportunities

One thing I found frustrating was getting code that looked like it would work until I tried to fit it into our project. An answer might tell me to change the Prisma schema, even though that was a file my teammate owned. Over time, I got more specific about what I was working on and which files I could edit. I used to think giving all that context would slow me down. After going back to correct suggestions that touched the wrong files, I could see why it was worth explaining up front.

Using Gemini in EBICSA made me think about what a student might take for granted in an answer. One case I wanted to check was what the chat would say about ICS 311 if a student had listed ICS 211 as completed but left the grade blank. I’d want it to explain the C-or-better requirement and ask the student to confirm their grade. I think that would make a good class exercise. Students could read the answer alongside the catalog and the profile and decide whether the chat had enough information to say the prerequisite was met.

## VI. Comparative Analysis

The regular exercises gave me practice with things I needed to be able to do myself. Rebuilding a page from a screenshot made me pay attention to spacing and how I split up the components. Doing the Git steps during a WOD helped me remember which branch I was on and what I was pushing. With AI, I could ask about one command or one layout issue and get back to the exercise. That helped me stay engaged when I got stuck on something small.

I remembered more when I tried the exercise first. If I asked for the whole solution right away, the code would make sense while I was reading it. Then I’d open a similar exercise later and have a hard time getting started. In EBICSA, there were times when getting straight to a specific answer was helpful, especially if I already knew what the problem was. For practice, I got more out of trying something, seeing where I got stuck, and asking from there.

## VII. Future Considerations

When I put together the EBICSA context for Codex, I started thinking about what students will need to practice as AI tools get better at working across a repository. I could give Codex a GitHub issue, but I also had to explain which parts of the project belonged to my teammates and what I’d look for when I tested the change. I’d like to see a class assignment where students try a small change themselves, ask AI about the part they got stuck on, and then show what they did with the answer. I’d be interested in seeing what different students chose to check, even if they all started with the same problem.

## VIII. Conclusion

ICS 314 changed how I use AI. At first, I wanted the steps or the code so I could get moving. By the time I was working on EBICSA, I cared more about whether the answer fit what my team was building and whether I could explain why it worked. I still like getting help when I’m stuck. I’ve just gotten better at asking for it and checking what I get back.

If I could change how AI is used in the course, I’d give students time to try a problem themselves and then let them use AI to work through what they got stuck on. I’d have them show one prompt they used, one thing they checked, and one decision they made after seeing the answer. I’m also interested in learning more about machine learning and context engineering. Working on EBICSA made me curious about both how these tools work and how much better they can help when you give them the right information.

## Use of AI

I used ChatGPT as my AI to double check my sentence structure, and to go back in previous chats to find references of the way I used and prompted it. For example, some coding assignments such as E20 live in a past chat, so having it be able to find that chat and reference it was very useful, instead of me manually having to find a chat that adheres to one of the example topics above.
