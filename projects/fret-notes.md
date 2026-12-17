---
layout: project
type: project
image: img/fret-notes-logo.svg
title: "Fret Notes"
date: 2026
published: true
featured_order: 2
labels:
  - TypeScript
  - HTML
  - CSS
  - GitHub Pages
summary: "A guitar practice tracker I designed and built with ChatGPT assistance to organize practice sessions, set goals, and track progress."
---

<img class="img-fluid" src="../img/fret-notes.png" alt="Fret Notes guitar practice tracker showing the session form and practice progress">

[Try Fret Notes Here:](https://rockymacasio.github.io/fret-notes/) 

## What is this About?

Fret Notes is a guitar practice tracker that connects my interest in playing guitar with software development. I wanted a way to keep track of what I practiced instead of just remembering how long I played. The app lets me log practice time, write notes, and organize sessions into songs, scales, technique and accuracy, fretboard and theory knowledge, or miscellaneous practice.


## Development of Fret Notes

I developed this project with ChatGPT's help in generating and updating the code. My role focused on deciding what the app should do, trying the interface, and requesting changes that would make it more useful for my own practice. I proposed the practice categories,  progress levels, searchable history, weekly goals, practice streaks, and weekly recap. These additions made it easier to see both what I was learning and how consistently I was practicing.

<img class="img-fluid" src="../img/fret-notes-weekly.png" alt="Fret Notes weekly goals, practice streak, and weekly recap">

The app uses TypeScript for its logic, HTML for its structure, and CSS for its appearance. The TypeScript source is converted into JavaScript so it can run in a browser. Practice sessions and goals are saved using localStorage, so they remain available after refreshing the page on the same browser. The weekly recap groups practice by category and activity, while the streak counts consecutive practice days. I published the app using GitHub Pages.


## My Reflection of this Project

One takeaway from this project was how much a small app can change through feedback. The first version was a simple practice log, but each change helped it fit the way I wanted to use it. It also gave me a practical example of how typed objects, arrays, forms, and browser storage work together in an application. 

With this project, I am able to log in my progress more efficiently and I can track how much progress I've made since starting this application. Further down the road, I would like to try and shift this into a mobile application where you can synchronously link your data from the website onto your phone to track progress wherever you are, no matter the device. This application does need some more revisions that I will hopefully work on in the future to use as a reference point in software development, but for now it serves as an efficient tool in being a tracker for progressing my guitar skills.

## Future Developments

As this was one of the first projects I made throughout my Spring semester, there's a lot to work on that I plan on adding to this. Albeit it works as a way to track guitar progress, it seems more tediously to write it down every time you practice.

To combat this, I would probably work on something that is unique to FretNotes instead of it only being used as a tracker. Some things I'd want to implement in the future when I have time, include:
- AI integration (Being able to be in the background, and listen to progress)
- Chord sheets
- Profile 
- Friends page

[View the source code](https://github.com/rockymacasio/fret-notes)
