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

## The restaurant behind the Save button

When you click **Save** in EBICSA, the advising app my team built for ICS 314 at UH Mānoa, it feels like nothing happens. A message pops up and your schedule is in My Schedules. But a lot of work happened behind that button, and the way that work is organized is the best way I know to explain what a design pattern is.

Think of a restaurant. The dining room is where customers sit, the waiter takes the order, and the kitchen cooks. A customer never walks into the kitchen, and the cook never comes out to ask who ordered the soup. Restaurants work because every job has one place to live, and everyone knows which door to knock on. A **design pattern** is the same idea for code: a reusable, named way of dividing up responsibilities that shows up in many projects. You can solve the problem without a name for it, but once you have the name, you can say "that's the waiter" and a teammate (or an interviewer) knows exactly what you mean.

I worked on Schedule Builder and My Schedules, so that's the part of the restaurant I'll walk through. Here are the patterns I can point to in the real code.

## The waiter: a Facade

The Schedule Builder page is the dining room. When a student saves, the page calls one function, `saveSchedule`, in `src/app/my-schedules/actions.ts`:

```ts
export async function saveSchedule(name, term, crns, confirmations = []) {
  const session = await auth();
  const email = session?.user?.email;
  if (!email) return { error: 'Sign in to save schedules to your account.' };
  try {
    const saved = await createSavedSchedule(email, { name, term, crns, confirmations });
    revalidatePath('/my-schedules');
    return saved;
  } catch (error) { /* turn known errors into friendly messages */ }
}
```

This is the **Facade** pattern. Saving is really several steps: check who is signed in, validate the name and sections, look for a duplicate, write to the database, and refresh the cached My Schedules page. The page doesn't know or care about any of that. It hands over a name, a term, and a list of course reference numbers (CRNs), and it gets back either a saved schedule or a message to show. It's a Next.js *server action*, so it also runs only on the server, which is why the page never touches the database directly. If I change how duplicates are detected, the page's call stays exactly the same.

## The kitchen: a data access layer, a transaction, and custom errors

Behind the waiter is the kitchen, `src/lib/db/schedules.ts`. Every Prisma query for schedules lives there, so no page writes its own database code. This is a **data access layer** (sometimes called the repository pattern). The queries are written once, such as a shared `scheduleDetails` select that lists exactly which fields a saved schedule needs, and everything that reads a schedule reuses it.

Two details in this layer taught me a lot. First, writes go through `withOwnerLock`, which opens a Prisma transaction and locks the user's row (`SELECT ... FOR UPDATE`) before changing anything. That way, if a student double-clicks Save, or saves from two tabs, the two requests line up instead of both slipping past the duplicate check. Second, the kitchen doesn't shout vague errors at the waiter. It throws specific ones, like `ScheduleError` and `DuplicateScheduleError` (which extends it and carries the id of the schedule you already saved). The facade catches those and turns them into the right message. Prisma itself is created once in `src/lib/prisma.ts` and exported, so the whole app shares one client, which is the **Singleton** idea.

## The order slip: one tagged type for every change

My Schedules lets you rename, bookmark, reorder, mark complete, and delete schedules. I didn't write five server actions. There is one, `changeSchedule(id, change)`, and `change` is a tagged union:

```ts
export type ScheduleChange =
  | { type: 'rename'; name: string }
  | { type: 'bookmark'; bookmarked: boolean }
  | { type: 'move'; targetId: number; side: 'before' | 'after' }
  | { type: 'completeCourses' }
  | { type: 'delete'; completedCodes: string[] };
```

Each change is a small object that describes *what to do*, like an order slip handed to the kitchen. The data layer reads the `type` and handles it in a `switch`. This is a lightweight version of the **Command** pattern, and TypeScript helps by making sure every kind of change is handled and carries only the fields it needs. Adding a new action to My Schedules means adding one more line to the type, not a new pipeline.

## The translator: an Adapter

Course listings come from the UH catalog as text, like `MW 10:30 AM - 11:45 AM`. The conflict checker and the calendar need real numbers: which days, and when each meeting starts and ends in minutes. `parseSection` in `src/lib/schedule-builder.ts` sits between the two. It turns `MW` into Monday and Wednesday and the times into 630 and 705 minutes after midnight, and it rejects anything it can't read. A similar function, `parseMeetings`, translates the same strings into rows for the database. That's the **Adapter** pattern, a translator at the door so the rest of the code never has to read the catalog's format. If the catalog changed how it writes days, I'd only fix the translator.

## The dining room: component composition and the server/client split

The front end follows patterns too. Each page is split into a **server component** and a **client component**. In `schedule-builder/page.tsx`, the server component reads the URL, loads the signed-in student's profile and completed courses from the database, and passes the results as props to `ScheduleGenerator`, which is a `'use client'` component that owns the interactive parts. The server fetches, the client reacts. My Schedules does the same thing: `page.tsx` loads the data (and redirects you to sign in if needed), then `ScheduleList` handles clicks, modals, and comparing schedules.

Inside the client side, I used **composition** instead of copy-paste. `SectionRow` is one small component for a selected section, and both the Generator and the Manual Builder use it. It takes the parts that change (`heading`, `time`, `actions`, `children`) as props and keeps the look the same everywhere. Shared logic is pulled out the same way. For example, `useScheduleLeaveWarning` is a custom React hook that wraps all the messy browser-event code for "you have an unsaved schedule, are you sure you want to leave?", so a component only has to write `useScheduleLeaveWarning(dirty)`. State inside the builders is plain React `useState`, kept local to the component that needs it, and anything that has to survive moving between the Generator and the Manual Builder travels through the URL (`readScheduleDraft` and `scheduleDraftHref`) or a small `sessionStorage` helper.

## The decor: scoped CSS and design tokens

Styling follows a convention too. Each area has its own **CSS Module**, such as `schedule-builder.module.css` and `my-schedules.module.css`, and classes are imported as `styles.card` or `builderStyles.sectionRow`. That means my `.card` can't accidentally restyle someone else's `.card`, which matters on a team project where several people write CSS at once. For things that change per course, like the colored blocks on the calendar, `scheduleCourseColor` hands back CSS custom properties (`--course-fill`, `--course-edge`) and the stylesheet reads them. Colors live in one palette and the CSS stays simple. For standard pieces like modals, badges, and buttons I used React-Bootstrap instead of building my own.

## Why bother with names?

Before this assignment, I would have said I just put code where it seemed to fit. Looking back, I was already following patterns, and the names helped me see why they worked. If an interviewer asks "What are design patterns?", my answer is that they're named, proven ways to give every piece of code one job and one front door, like a restaurant. If they ask which ones I used, I can point to the Facade in `saveSchedule`, the data access layer and transaction behind it, a Command-style `ScheduleChange`, an Adapter in `parseSection`, the server/client component split, composition with `SectionRow` and custom hooks, and CSS Modules for scoped styling.

## AI Usage

I used Claude, an AI assistant, to help me revise this essay, and I also used OpenAI's Codex to help structure it. Claude read through my EBICSA code (Schedule Builder, Manual Builder, and My Schedules) to help me identify and name the design patterns I had used, and helped me tighten the wording and structure of the essay. I checked the patterns and code examples against my own files, and the experience of building these pages is mine.
