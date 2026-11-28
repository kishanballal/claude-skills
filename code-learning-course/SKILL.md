---
name: code-learning-course
description: Build an interactive learning course (one artifact per lesson) that explains every file in a code project, simple to deep, with exercises and interview prep.
---

# Building a learning course from a project

Goal: the learner can understand and monitor every file in the project, and picks up job skills along the way (for example STA, UVM, FSM, testing, system design).

## 1. Plan the course first
1. Read the whole repo. List every source file, test and script, and how they depend on each other.
2. Order lessons from the bottom up: math or idea first, then the smallest modules, then the modules built from them, then the tests, then the top level.
3. Add side **labs** for skills the code touches but doesn't teach directly (for example timing analysis, verification methods, synthesis, device physics).
4. Write a **project tour**: one page that explains each milestone or month in plain language and links to its lessons.
5. Build an **index** artifact first. It needs:
   - a "Start here" link to the tour
   - a table mapping each milestone to its lessons
   - every lesson and lab, marked Ready or Planned, with an "N of M ready" chip

## 2. Every lesson has the same sections
1. **The plain idea**: an everyday analogy with no jargon, and one small worked example with real numbers.
2. **Annotated code**: the real file, cut into chunks. Explain each chunk line by line: what it does and why it was written that way.
3. **Interactive widget**: let the learner change an input and watch the result. Include a "break it" mode that injects a bug and shows which test catches it.
4. **Run it yourself**: copy-paste commands for the learner's own setup (for example WSL), with the expected output.
5. **Exercises**: 4 to 6 of them, easy to hard, with answers hidden behind a click.
6. **Interview questions**: 5 to 8 questions with short model answers. Link them to the job skill they show.
7. **Prev, Index and Next links** at the bottom.

## 3. Build system
- Keep shared `course.css` and `course.js` files (a theme and a small syntax highlighter that runs on `pre[data-lang]`).
- Keep sources as `*.src.html`. A `build.py` script inlines the CSS and JS so that each lesson is one self-contained file.
- Publish one Artifact per lesson. Record every URL in project memory, and update the index row when a lesson goes live.
- Keep sources in shared project files so later threads can continue the course.

## 4. Rules
- Never change the project's code from the course thread. If you find a bug or a wrong comment, report it to the build thread.
- Check every number and claim against the real code or test output before you publish it.
- Keep anything confidential (patent ideas, security countermeasures, secrets) out of the lessons.
- Go simple to deep, and define every term the first time it appears.
- When the learner asks a side question ("what does 2^24 mean?"), answer it in chat, then fold the explanation into the relevant lesson.
- After each new milestone in the project, update the tour, the index map and the progress log.
- Track which lessons the learner has finished in memory, and suggest the next one.

## 5. Kickoff prompt for a new project
"Build a learning course from this repo using the code-learning-course skill. Start with the index and the project tour, then write lesson 1. I want to learn [skills] for [goal]."
