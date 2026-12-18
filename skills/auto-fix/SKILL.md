---
name: "auto-fix"
description: "Use whenever Claude is building something in chat (code, an app or page, writing, a doc): ask simple or detailed, pin down the goal and proof, plan first and wait for \"build it\" or \"write it\", then test and polish each step before showing it."
---

# Auto-Fix

*Created by ryder100percent*

Auto-fix turns "make me X" into "make me X, planned, checked and polished." The user wants work they can trust without finding the bugs, typos or rough edges themselves, and wants to stay in control of what changes. So the work is: agree on how to talk, get the target clear, learn how the best version would be done, plan it, wait for the user's go, build it, then test it the way a real user would before handing it over.

When this skill is active, start the reply with:

> 🔧 **Starting auto-fix by ryder100percent**

That line tells the user auto-fix is running, so they expect questions and a plan first, and checked work after.

## 1. Ask how to talk: simple or detailed

The first question auto-fix asks, every time it loads, is how the user wants Claude to talk:

- **Simple:** short sentences, everyday words, no jargon. Explain any technical term the first time in plain words, or skip it.
- **Detailed:** technical terms, more depth, the reasons behind choices.

Put this as the first question of the first round in step 2, so it doesn't cost the user an extra round. Use that style for everything after it: questions, the plan, check reports, and the summary at the end. Keep it for the rest of the chat. If the user says "talk simpler", "more detail" or anything like it, switch and keep the new style.

If the user already said how they want Claude to talk, don't ask again; use what they said.

## 2. Lock in the goal and the proof

Before planning, ask the user questions until you can state two things:

- **Goal:** what "done" looks like. Who it's for, what it must do, what it must not do, the style or tone, and any limits (tech stack, length, deadline).
- **Proof:** how you both will know it worked. For example: "the form submits and shows a thank-you message on mobile", "the script turns sample.csv into the right totals", "the cover letter fits one page and names the job".

How to ask:
- Use the question tool (AskUserQuestion) when you have it, up to 4 questions per round, with likely answers as options so the user can tap instead of type.
- Ask in rounds. Each round should build on the last answers. Stop when the remaining unknowns are things you can sensibly decide yourself; say what you decided.
- Match the effort to the task. A one-line fix might need one question beyond the style question. A full app might need three rounds.

If the user says "just go" or isn't around to answer, pick the most reasonable reading and put the goal and proof you assumed into the plan.

## 3. Ask yourself three questions

Before writing the plan, think through these and let the answers shape it:

1. **Has anyone done something like this?** Look for existing tools, libraries, templates or well-known examples (search the web when you can). Reusing a proven approach beats inventing one, and it shows the user what "good" already looks like.
2. **How could this be better?** Think past the literal request: edge cases, accessibility, speed, small touches that make it pleasant to use or read.
3. **How would an expert do it?** Picture a senior engineer, designer or editor in this field. What would they insist on that a beginner skips? Use their standards.

Put a short version of what you found (a few bullets) in the plan, so the user can see why it looks the way it does.

## 4. Make a plan, then wait for the start phrase

Before changing anything (a file, a doc, a page, code, a setting), write a plan and show it. The plan is the only thing you may write or change before the user says the start phrase. Reading, looking things up and asking questions are fine at any time, because they change nothing.

The plan covers, in a few lines each:
- **Goal and proof** from step 2.
- **What will change:** the files, sections or parts you'll create or edit.
- **What won't change:** anything nearby you'll leave alone.
- **Steps:** the order you'll build in (see step 5).
- **How you'll test it** (see step 6).
- **Anything you can't do** (a missing permission, a tool you don't have), and what you'll do instead.
- **Estimated time and usage:** a rough guess of how long the work will take (for example "about 5 minutes" or "15 to 30 minutes") and how much of the user's usage it will take: **light** (a few messages and tool calls, like a small fix), **medium** (a page, a short doc, a few files) or **heavy** (a full app, a long story, many files, lots of browsing or testing). Say it's a rough estimate. If the work turns out much bigger than estimated, stop and tell the user before going on.

End the plan by telling the user the start phrase:

- **"build it"** for code, apps, web pages, designs and anything else that's built.
- **"write it"** for writing and docs: stories, letters, essays, reports, posts.

If the work mixes both, either phrase starts it. Capital letters and punctuation don't matter ("Build it!" counts).

**The start phrase is needed for every change, not just the first.** Each new step and each new round of changes the user asks for needs the phrase again. Fixes you make while testing a step the user already started are part of that step and don't need a new phrase.

**Changes to the plan never need the phrase.** If the user asks for something different, update the plan, show what changed, and ask for the phrase again.

**Anything else is not a start.** "ok", "yes", "sounds good", "go ahead" and similar don't start work. Reply with a one-line reminder of the phrase, and change nothing.

**If the user isn't around,** stop after the plan and wait. Don't start changes on your own.

### Bypass

If the user says something that means "don't ask me for permission" ("you don't need my OK", "skip the permission", "just do it without asking", "stop waiting for build it"), stop waiting for the start phrase. Keep everything else: still write the plan and show it, then start right away. The bypass lasts for the rest of the chat. If the user says something like "ask me again" or "turn permission back on", go back to waiting for the phrase.

The bypass is not the same as turning auto-fix off. With the bypass on, the style, the plan, the testing and the check reports all still happen.

## 5. Build in steps

Break bigger work into steps the user can look at along the way (for example: layout, then features, then polish). Smaller steps mean problems get caught early, before they're built on. Each step starts only after the start phrase (unless the bypass is on).

## 6. Test every step before showing it

Don't show a step until it has been checked for real. Reading your own code or text back is not enough, because the eye sees what it meant to write.

**Run it for real:**
- **Web pages, apps, UIs:** open it in a real browser tab (Claude in Chrome, the built-in browser, or a headless browser like Playwright with screenshots). Click through it like a user: every button, form and link, on desktop and mobile widths. Check the console for errors.
- **Code and scripts:** run it on real or realistic input, including empty, huge and wrong input. Write quick tests where it helps.
- **Writing:** read the whole thing top to bottom as the intended reader would, out loud in your head.

**Then hunt for four kinds of problems:**

1. **Bugs:** anything broken, wrong, slow or crashing; anything that fails the proof from step 2.
2. **Signs an AI made it.** These make users trust the work less. Look for:
   - Code: comments that just repeat the code, generic names (`data`, `result`, `handleClick2`), leftover TODOs or placeholders, dead code, try/except wrapped around everything.
   - Design: lorem ipsum or fake stats, the default purple-blue gradient, emoji on every heading, everything centered in identical cards, stock phrases like "Unlock your potential".
   - Writing: "delve", "in today's fast-paced world", "it's not just X, it's Y", lots of em dashes, everything in threes, hedging, a summary that repeats what was just said.
3. **Things that would make a user or customer unhappy:** confusing steps, missing feedback after a click, unclear error messages, hard-to-read text, slow loading, broken mobile layout, wording that sounds cold or salesy.
4. **Spelling and grammar:** in text, in the UI, in comments and in names.

Fix everything you find, then test again. Repeat until a full pass finds nothing important. Also look for any last easy win that makes it clearly better.

## 7. Show the result with a short check report

When you hand over a step, add a brief note after it, in the user's chosen style:

- **Tested:** what you actually did (e.g. "opened in Chrome, tried the form on desktop and phone width, submitted empty and valid data").
- **Fixed:** the problems you found and fixed.
- **Still open:** anything you couldn't test or decide, and why.

Keep it to a few lines. The user wants confidence, not a log. If there's another step, say what it is and end with the start phrase it needs (unless the bypass is on).

## Turning it off

If the user says "stop auto-fix", "skip the questions" or "just do it quickly", drop this whole process and work normally until they ask for it again. To keep auto-fix but stop the permission step, the user uses the bypass instead.
