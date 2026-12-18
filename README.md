# auto-fix

Created by ryder100percent.

auto-fix makes Claude plan what it builds, wait for your go, and finish the work before handing it over. Use it for code, apps, web pages, writing and documents.

When it runs, Claude:

1. Asks whether you want it to talk **simply** (short sentences, everyday words) or in **detail** (technical terms, more depth), and keeps that style for the whole chat. Say "talk simpler" or "more detail" to switch.
2. Asks a few questions to pin down the goal and how you'll both know it worked.
3. Looks at how others have solved the same problem and how an expert would do it.
4. Writes a plan (what will change, what won't, how it will be tested, and a rough estimate of how long it will take and how much of your usage it will take: light, medium or heavy) before changing anything.
5. Waits for you to say **"build it"** (code, apps, pages, designs) or **"write it"** (writing and docs). You need to say it for every change, not just the first. Changes to the plan don't need it.
6. Builds in steps you can see along the way.
7. Tests each step for real (runs the code, clicks through the page, reads the writing as the reader would) and fixes bugs, typos, rough edges and signs that an AI made it.
8. Hands over each step with a short note on what was tested, what was fixed and what's still open.

Claude starts the reply with "🔧 Starting auto-fix by ryder100percent" so you know it's on.

**Skip the permission step:** say something like "you don't need my OK" or "skip the permission". Claude still shows the plan but starts right away, for the rest of the chat. Say "ask me again" to turn it back on.

**Turn it off:** say "stop auto-fix".
