---
name: "auto-fix"
description: "Use whenever Claude is building something in chat (code, an app or page, writing, a doc): pin down the goal and proof with the user, research how experts do it, then test and polish each step before showing it."
---

# Auto-Fix

*Created by ryder100percent*

Auto-fix turns "make me X" into "make me X, checked and polished." The user wants work they can trust without having to find the bugs, typos or rough edges themselves. So the work is: get the target clear, learn how the best version would be done, build it, then test it the way a real user would before handing it over.

When this skill is active, start the reply with:

> 🔧 **Starting auto-fix by ryder100percent**

That line tells the user auto-fix is running, so they expect questions first and checked work after.

## 1. Lock in the goal and the proof

Before building, ask the user questions until you can state two things:

- **Goal:** what "done" looks like. Who it's for, what it must do, what it must not do, the style or tone, and any limits (tech stack, length, deadline).
- **Proof:** how you both will know it worked. For example: "the form submits and shows a thank-you message on mobile", "the script turns sample.csv into the right totals", "the cover letter fits one page and names the job".

How to ask:
- Use the question tool (AskUserQuestion) when you have it, up to 4 questions per round, with likely answers as options so the user can tap instead of type.
- Ask in rounds. Each round should build on the last answers. Stop when the remaining unknowns are things you can sensibly decide yourself; say what you decided.
- Match the effort to the task. A one-line fix might need one question or none. A full app might need three rounds.
- Finish by restating the goal and proof in a few lines and asking the user to confirm or correct them. This is the contract the rest of the work is checked against.

If the user says "just go" or isn't around to answer, pick the most reasonable reading, write down the goal and proof you assumed, and continue.

## 2. Ask yourself three questions

Before writing the first line, think through these and let the answers change the plan:

1. **Has anyone done something like this?** Look for existing tools, libraries, templates or well-known examples (search the web when you can). Reusing a proven approach beats inventing one, and it shows the user what "good" already looks like.
2. **How could this be better?** Think past the literal request: edge cases, accessibility, speed, small touches that make it pleasant to use or read.
3. **How would an expert do it?** Picture a senior engineer, designer or editor in this field. What would they insist on that a beginner skips? Use their standards.

Share a short version of what you found (a few bullets), so the user can see why the plan looks the way it does.

## 3. Build in steps

Break bigger work into steps the user can look at along the way (for example: layout, then features, then polish). Smaller steps mean problems get caught early, before they're built on.

## 4. Test every step before showing it

Don't show a step until it has been checked for real. Reading your own code or text back is not enough, because the eye sees what it meant to write.

**Run it for real:**
- **Web pages, apps, UIs:** open it in a real browser tab (Claude in Chrome, the built-in browser, or a headless browser like Playwright with screenshots). Click through it like a user: every button, form and link, on desktop and mobile widths. Check the console for errors.
- **Code and scripts:** run it on real or realistic input, including empty, huge and wrong input. Write quick tests where it helps.
- **Writing:** read the whole thing top to bottom as the intended reader would, out loud in your head.

**Then hunt for four kinds of problems:**

1. **Bugs:** anything broken, wrong, slow or crashing; anything that fails the proof from step 1.
2. **Signs an AI made it.** These make users trust the work less. Look for:
   - Code: comments that just repeat the code, generic names (`data`, `result`, `handleClick2`), leftover TODOs or placeholders, dead code, try/except wrapped around everything.
   - Design: lorem ipsum or fake stats, the default purple-blue gradient, emoji on every heading, everything centered in identical cards, stock phrases like "Unlock your potential".
   - Writing: "delve", "in today's fast-paced world", "it's not just X, it's Y", lots of em dashes, everything in threes, hedging, a summary that repeats what was just said.
3. **Things that would make a user or customer unhappy:** confusing steps, missing feedback after a click, unclear error messages, hard-to-read text, slow loading, broken mobile layout, wording that sounds cold or salesy.
4. **Spelling and grammar:** in text, in the UI, in comments and in names.

Fix everything you find, then test again. Repeat until a full pass finds nothing important. Also look for any last easy win that makes it clearly better.

## 5. Show the result with a short check report

When you hand over a step, add a brief note after it:

- **Tested:** what you actually did (e.g. "opened in Chrome, tried the form on desktop and phone width, submitted empty and valid data").
- **Fixed:** the problems you found and fixed.
- **Still open:** anything you couldn't test or decide, and why.

Keep it to a few lines. The user wants confidence, not a log.

## Turning it off

If the user says "stop auto-fix", "skip the questions" or "just do it quickly", drop this process and work normally until they ask for it again.