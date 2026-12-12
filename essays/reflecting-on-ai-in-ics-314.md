---
layout: essay
type: essay
title: "AI Becomes Everyday Life"
date: 2026-12-11
published: true
labels:
  - Artificial Intelligence
  - Software Engineering
  - ICS 314
  - EBICSA
---

## I. Introduction

At the beginning of ICS 314, I mostly used AI when I got stuck. I’d ask what a Git command did, where to put a piece of code, or why something on my page looked wrong. By the time we were working on our final project, I was using it almost every time I worked on a feature. What surprised me was how much the answer depended on what I told it about the project.

For our final project, Even Better ICS Advising (EBICSA), I worked on Schedule Builder and My Schedules. I knew the basics of getting a page to work, but building a feature in a group project brought up questions I hadn’t dealt with before. Where should the database code go? Which files were my teammates working on? How would I know if a change actually worked? I started getting better at giving AI that context. I also learned that even when AI could write a lot of the code, I still needed to understand the parts I’d be testing or explaining to my team.

I mainly used ChatGPT and Codex for explanations, code, troubleshooting, and writing. I also used Claude for some of the coding work as we got further into EBICSA. Our team used Gemini for the advising chat inside the app, so I got to see what using AI looked like from a student’s side too. Some of the prompts below are paraphrased.

## II. Personal Experience with AI

### 1. Experience quizzes e.g. E18

For E31 and E32, the Browser History exercises, I was still getting used to switching Git branches and figuring out which HTML and CSS files to edit. For the columns exercise, I asked ChatGPT, “Can you show me exactly what to replace in `index.html` and `style.css`?” That made it easier to get started. The downside of replacing a whole file was that I could see the columns working and still have no idea which CSS rule made them work. Going back to the code and checking it against what I saw in the browser helped me understand the change.

### 2. Practice quizzes

For the Bootstrap 5 Island Snow practice quizzes, I asked ChatGPT to walk me through the steps so I’d be more comfortable doing them on an actual quiz. One thing I asked was whether I needed to merge `navbar5` into `main` before submitting. I had gotten the steps for committing and pushing my branch mixed up with merging it. Getting that cleared up let me go back to practicing the layout. We also had to track the time we spent prompting and checking the answer. It was easy to forget that part when the answer came back quickly but I still had to compare my page to the example and fix the spacing.

### 3. Quizzes

I tried to limit how much I used AI during quizzes. During the Banyans Kailua React quiz, I got stuck on something small. My heading was split into two elements, and the text was breaking in the wrong place. I asked ChatGPT how to get the heading to stay on the same line until the point where I wanted it to break. That gave me a quick change to try. I still had to open the page and compare it to the screenshot. During a timed quiz, a question that specific was useful because I could try the change right away and keep moving.

### 4. Essays

I wrote most of my essays myself because it was easier to explain my experience in my own words. I used ChatGPT more for E63, the design patterns essay. I told it, “Start first with answering the question, then going for examples.” I also asked it to be clearer about which patterns I had used in my own code. It helped me look at `saveSchedule` as an example of a facade and explain how the section parser turns course listings into something the conflict checker can use. The first draft sounded like I was listing things I worked on. I had to go back and explain why each example fit the pattern.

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

During the TypeScript testing exercise, I told ChatGPT, “It now says No magic Number: -1.” It helped me figure out what ESLint was pointing at. I still needed to know why the test used `-1` before I could give that value a meaningful name or decide how to handle it. I also learned to check different things when testing EBICSA. Passing ESLint meant the code followed our lint rules. With Playwright, I could check something I actually cared about as a user, like whether a schedule appeared in My Schedules after I saved it.

### 14. Other uses in ICS 314 not listed

I also used AI to mock up cleaner versions of Schedule Builder and My Schedules. I wanted them to feel more like our landing page. One of my follow-ups was, “Each image is its own separate page, either Schedule Builder or My Schedules.” Some of the first mockups tried to squeeze both features together and felt crowded. Looking at different layouts helped me see how much room the weekly calendar needed. It took a few tries to get an idea I liked, and I still had to picture what it would look like with an actual schedule full of classes.

## III. Impact on Learning and Understanding

AI made it easier for me to ask questions as I went. When I was learning how schedule saving worked, I could stop at the part I didn’t understand and ask why the React page needed to send the request to the server. Following one schedule through the code helped me see the difference between what’s on the page and what’s actually saved in PostgreSQL. That made more sense to me once it was something I had to build.

I also got better at noticing when I’d followed instructions without really understanding them. One thing that helped was changing the example and seeing if I could predict what would happen. What if I saved the same schedule under a different name? What if an online class didn’t have a meeting day? Questions like those made me think about how the feature should work before I checked what the code actually did.

## IV. Practical Applications

I’ve also used ChatGPT at my job as a Multimedia Student Technician. One time, a professor reported that a classroom computer wasn’t working. We pulled it out to test it, and it showed a boot-device error when we turned it on. I shared a photo of the screen and asked where to start. After we made a change and got into Windows, I asked what that result told us. ChatGPT helped me make sense of what I was seeing, but we had to test the actual computer to see what happened. It reminded me of troubleshooting EBICSA on Vercel. An AI answer can give me a place to look, and checking the system is how I find out what’s actually going on.

## V. Challenges and Opportunities

One thing that got frustrating was when AI gave me code that made sense on its own but didn’t fit our project. It might suggest editing our database schema without knowing a teammate was already working on it. I started getting better answers when I told it which feature I was working on, which files were mine, and what behavior we already had. That took a little longer to explain, but it saved time when I got back to the code.

We had a different kind of challenge with the AI chat inside EBICSA. One case I wanted to check was what it would tell a student asking about ICS 311 if their profile showed they took ICS 211 but didn’t include a grade. I’d want it to mention the C-or-better requirement and ask the student to confirm their grade. I think that would make a good exercise in ICS 314. Students could look at the AI’s answer, compare it with the course catalog and the student’s profile, and check whether it assumed anything it couldn’t know.

## VI. Comparative Analysis

The regular exercises gave me practice with things I needed to be able to do myself. Rebuilding a page from a screenshot made me pay attention to spacing and how I split up the components. Doing the Git steps during a WOD helped me remember which branch I was on and what I was pushing. With AI, I could ask about one command or one layout issue and get back to the exercise. That helped me stay engaged when I got stuck on something small.

I remembered more when I tried the exercise first. If I asked for the whole solution right away, the code would make sense while I was reading it. Then I’d open a similar exercise later and have a hard time getting started. In EBICSA, there were times when getting straight to a specific answer was helpful, especially if I already knew what the problem was. For practice, I got more out of trying something, seeing where I got stuck, and asking from there.

## VII. Future Considerations

I think students will spend more time working with AI tools that can read a whole repository, change files, and run tests. I started thinking about that when I put together the EBICSA context for Codex. Giving it a GitHub issue was a start. It also needed to know which files we were allowed to change and how we’d check that the feature worked. I’d like to see more assignments where students get to use an AI tool for a small change and then explain what they checked and what they ended up changing themselves.

## VIII. Conclusion

ICS 314 changed how I use AI. At first, I wanted the steps or the code so I could get moving. By the time I was working on EBICSA, I cared more about whether the answer fit what my team was building and whether I could explain why it worked. I still like getting help when I’m stuck. I’ve just gotten better at asking for it and checking what I get back.

If I could change how AI is used in the course, I’d give students time to try a problem themselves and then let them use AI to work through what they got stuck on. I’d have them show one prompt they used, one thing they checked, and one decision they made after seeing the answer. I’m also interested in learning more about machine learning and context engineering. Working on EBICSA made me curious about both how these tools work and how much better they can help when you give them the right information.
