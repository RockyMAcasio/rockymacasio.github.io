---
layout: essay
type: essay
title: "What I Learned to Check When Using AI"
date: 2026-12-11
published: true
labels:
  - Artificial Intelligence
  - Software Engineering
  - ICS 314
  - EBICSA
---

## I. Introduction

Our deployed app said some courses were missing from the database. I could use those same courses on my computer. I had been working on Schedule Builder and My Schedules for Even Better ICS Advising (EBICSA), my ICS 314 team’s advising app for UH Mānoa students. ChatGPT helped me think through the difference between my local setup and production. Our team eventually identified a difference in the course data available in each database. That experience sums up how I used AI in the course. It helped me figure out what to check, and I still had to look at the actual application to see what was happening.

I used ChatGPT the most for explanations, code examples, troubleshooting, and revising my writing. I also tried GitHub Copilot on a Next.js exercise and prepared a project handoff for Codex as I explored using it on EBICSA issues. Our team used Gemini inside EBICSA for the advising chat, which gave me a chance to think about AI from the user’s side too. Some of the prompts below are paraphrased to show what I asked.

## II. Personal Experience with AI

### 1. Experience quizzes e.g. E18

For E31 and E32, the Browser History exercises, I asked ChatGPT how to work on the correct Git branch and where to make the HTML and CSS changes. For the columns exercise, my request was essentially, “Show me exactly what to replace in `index.html` and `style.css`.” Having the edits laid out helped me get started while I was still getting used to branches and CSS. It was easy to copy a whole file and miss which rule actually made the columns work. Checking the page in the browser gave me a chance to connect each change in the code to something I could see.

### 2. Practice quizzes

On the Bootstrap 5 Island Snow practice quizzes, I asked for a step-by-step walkthrough. I also asked, “Do I need to merge the `navbar5` branch into `main` before submitting?” ChatGPT helped me distinguish committing and pushing my work from merging it. That cleared up a Git question I might have spent part of the practice attempt stuck on. The exercises also had us account for time spent prompting and verifying. That mattered because it could take less time to get an answer than to compare the generated layout to the target and fix the differences.

### 3. Quizzes

During the Banyans Kailua React quiz, I asked ChatGPT how to make a heading continue on the same line before breaking. I had split the heading across two elements, and the screenshot called for the break in a specific place. The suggestion to put the text in one heading and control the break gave me a small change I could try. It helped with the immediate layout problem. The tradeoff during a timed quiz was that every follow-up took time, and I still had to look at the rendered page to see whether the result matched the reference.

### 4. Essays

For E63 on design patterns, I asked ChatGPT to “Start first with answering the question, then going for examples.” I followed up because the draft needed to be clearer about the patterns I had used in my own code. The revision gave me room to explain why `saveSchedule` acts as a facade and how the section parser adapts course listings into values the conflict checker can use. AI made it easier to reorganize the essay. The part that took more thought was making sure a reader could follow what my code does and why the pattern fits.

### 5. Final project

For EBICSA, I used AI to work through requirements for Schedule Builder and My Schedules. One of my requests was to help draft a pull request follow-up about preventing duplicate saves. It helped me turn a general idea into a rule with cases we could test. We decided that the same set of course reference numbers (CRNs) counts as a duplicate for the same student and planning term, even if the name or order changes. A student switching one section has a different schedule. I still had to make sure the check fit our existing save flow, including what happens when two save requests arrive close together.

### 6. Learning a concept / tutorial

For the TypeScript unit-testing exercise, I asked ChatGPT to walk me through the steps and show me where the test code belonged. That helped me see how a test provides an input, calls a function, and checks the result. I also asked for code I could copy, which got me to a runnable example faster. The risk was getting through the steps without knowing what made a case worth testing. Once I could predict the expected result and explain what a failed assertion was telling me, I understood more than I did from seeing a passing test alone.

### 7. Answering a question in class or in Discord

My closest example here was preparing for a team discussion. When I was reviewing a teammate’s pull request, I asked ChatGPT what the teammate would need to change in the code. I wanted to be able to point to a concrete change when I asked about it. That was useful preparation, though it took time to check whether the suggestion fit the pull request. I don’t have a specific example of using an AI-generated answer live in class or in the course Discord. For a quick class discussion, I’d answer from what I remember so I can see what I still need to learn. For a project question, I’d open the pull request or share the relevant error so other people can see what I’m looking at.

### 8. Asking or answering a smart-question

For E11, I asked ChatGPT to help analyze a Stack Overflow post titled “Typescript type casting not working” as an example of a smart question. I focused on what the asker gave someone to work with, including the code and the error. I later asked ChatGPT why a teammate’s pull request was failing on Vercel and in CI. That question narrowed down where to look, and I could have made it easier to answer by including which check failed and the first relevant error from each environment. The E11 discussion helped me identify what those details add to a question. I still had to read the original post and the deployment output to see whether the AI’s explanations fit the evidence.

### 9. Coding example e.g. “give an example of using Underscore .pluck”

In the E019 and E020 functional programming exercises, I asked ChatGPT for TypeScript examples using the campus degree dataset. I also asked it to tell me what the code did. One example was `totalDegreesByCampus`, where I could see how the function selected the records for a campus and added the degree counts. An example tied to the course dataset was easier to follow than an isolated syntax example. A short chain of operations could still be hard to read, so it helped to follow what each step would return for a small set of records.

### 10. Explaining code

I used ChatGPT to help trace what happens after a student clicks Save in EBICSA. My question was essentially, “How does the schedule get from Schedule Builder to My Schedules?” Following the call from the page to the server action and then to the database helped me understand why the server checks the signed-in user and looks up the selected sections by their CRNs. The explanation gave me a path through several files. I still had to check the relevant branch because we had also used browser storage earlier, and an explanation based on that older version would lead me through a different save flow.

### 11. Writing code

For My Schedules, I asked ChatGPT, “Ok lets work on that, Show differences only.” Both weekly calendars needed to stay visible while matching rows were hidden from the summary. The starting code helped with the toggle and filtering, but I had to think through what counted as a match. Two schedules could both contain ICS 314 and still use different sections. Comparing the selected sections by their CRNs let that difference show up. I got more out of the generated code once I could explain why the comparison needed that detail.

### 12. Documenting code

I asked ChatGPT to help create and update `project_context.md` for EBICSA. One request was to “note what we are working on and what I will continue to add for my issues.” The document explained where the schedule code lived, which files belonged to teammates, and how to set up and verify changes. It saved me from repeating those details every time I started a new chat or prepared a task for Codex. It also needed maintenance. If the team changed how the course catalog was seeded, an old handoff could send someone to the wrong file or give the wrong setup steps.

### 13. Quality assurance e.g. “What’s wrong with this code `<code here>`” or “Fix the ESLint errors in `<code here>`”

During the TypeScript testing exercise, I reported an ESLint error as “It now says No magic Number: -1.” ChatGPT helped me connect the message to the literal value in the code. That was a quick way to understand what the lint rule was pointing at. I still needed to know what `-1` meant in that test before deciding how to express it more clearly. I saw a similar distinction when working on Playwright coverage for EBICSA. A clean lint run tells me the code follows the configured rules. A browser test can tell me whether the student’s schedule actually shows up after saving.

### 14. Other uses in ICS 314 not listed

I used AI to explore redesigns for Schedule Builder and My Schedules using our landing page as a visual reference. One of my follow-ups was, “Each image is its own separate page, either Schedule Builder or My Schedules.” The first ideas felt crowded because they tried to show too much together. Seeing a few alternatives helped me decide that the weekly calendar and the saved-schedule comparison each needed enough room on their own page. The mockups also took several prompts to get close to what I had in mind. I still had to judge whether the proposed layouts made sense once the calendar had several classes in it.

## III. Impact on Learning and Understanding

AI made it easier for me to keep moving when several parts of a project were new at once. In EBICSA, I could ask why a save starts in a React page but has to go through an authenticated server action. Then I could trace one schedule through the code and see where it gets tied to a student’s account. Working through that example made the difference between UI state and data stored in PostgreSQL easier for me to explain.

I also noticed how easily I could confuse following instructions with understanding them. A command, a copy-ready component, or a passing test can get me to the next step before I’ve thought through what happened. One way I started checking my understanding was to ask what would happen in a nearby case. If I changed only the name of a saved schedule, would it count as a new schedule? If a course met online asynchronously, would filtering by day remove it? Those questions made me apply the rules myself and gave me something specific to verify.

## IV. Practical Applications

Outside ICS 314, I used ChatGPT during my work with classroom technology. When we pulled a classroom computer to test it after a professor reported an issue, it showed a boot-device error. I shared a photo and asked how to start troubleshooting. After we made a change and reached Windows, I asked what that result told us. ChatGPT helped me interpret the screen and organize the next questions. The people at the machine could see what the firmware showed and whether the computer actually started. That was similar to debugging a deployment. The assistant could help me narrow down possible causes, while the evidence came from the system we were working on.

## V. Challenges and Opportunities

One recurring challenge was getting an answer that fit our project. An AI tool can suggest a schema change or a new dependency without knowing who owns that file or what another teammate is already implementing. I had better results after giving it our project context and narrowing the question to the feature or file I was responsible for. That took time up front, especially when the code was changing across branches. It was worth the effort when it kept a small schedule change from turning into edits across the whole app.

Using AI inside EBICSA introduced a different challenge. In one test scenario for the advising chat, I wanted to check what it would say about ICS 311 when the student had recorded ICS 211 but left the grade blank. A helpful answer would mention the C-or-better requirement and ask the student to confirm the grade. This would make a good classroom exercise because students could compare the generated answer to the catalog and profile data, then explain what the model inferred and whether the available information supported it.

## VI. Comparative Analysis

Traditional exercises gave me a shared starting point and a reason to practice core tools myself. Rebuilding a page from a screenshot made me pay attention to spacing and component structure. Working through the Git steps during a WOD helped me remember which branch I was on and what I was pushing. AI made that practice more interactive because I could ask about the exact heading, command, or error holding me up. I was more likely to stay engaged when I could get past a setup problem and return to the exercise.

I remembered more when I tried something first and used AI after I had a specific question. If I asked for the full solution up front, it was easy to recognize the code afterward without being able to write or debug a similar example on my own. In a team project, the fast answer sometimes made sense when I had already isolated the problem. During a practice exercise, spending a few minutes predicting the result gave me a better measure of what I could do without help.

## VII. Future Considerations

As coding agents get better at reading repositories and running tests, I expect students will spend more time deciding what work to give an agent and reviewing what comes back. I saw an early version of that when I prepared EBICSA context for Codex. An issue needed a clear scope, shared files needed to be respected, and a proposed change needed a way to verify it. Those are skills I would want students to practice even as the tools improve. In future courses, I would like assignments that ask students to trace one decision in an AI-assisted change, show what they checked, and explain what they revised after seeing the result.

## VIII. Conclusion

ICS 314 changed how I ask AI for help. When I started, I often wanted the steps or the code so I could get moving. By the time I was working on account-backed schedules, I had more specific questions about which part of the app owned a rule, what cases the rule needed to cover, and how I could test it. I’d keep AI available for practice and project work and have students include one prompt, one verification step, and one decision they made after seeing the output. Those three details would show what the student learned from the interaction and how they knew the result worked.
