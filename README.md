# Toggl 2.0 — Smart Project Setup (Prototype)

A working frontend prototype reimagining how new users go from their first
tracked time entry to a fully structured, capacity-aware project — without
the manual setup chain (task → project → client → template) that exists today.

## How to view the prototype

The prototype is hosted via GitHub Pages and can be accessed directly in any modern browser:

Live Prototype: https://dmelanie123.github.io/time-intelligence-prototype/

Alternatively, the source code can be viewed in the GitHub repository and run locally by opening index.html in any modern browser (Chrome, Edge, Firefox, or Safari). No build process, server, or dependencies are required.

## Suggested walkthrough (~3 minutes)

1. **Track instantly** — type anything into "What are you working on?" and
   press play (or Enter). Stop it. Your entry lands on the calendar.
   No project, task, or client required — this preserves what Toggl
   already does well.

2. **The helper moment** — after your first entry, a card appears offering
   Smart Project Setup. This is the core sequencing idea: structure is
   offered *after* value, never demanded before.

3. **Smart Setup** — describe your work in plain language, or tap an example.
   The richest path is **"Building a mobile app for a fintech client"**.
   Toggl drafts: tasks with owners + hour estimates + per-task to-do lists,
   start/go-live dates, a dependency-aware scheduled roadmap, team capacity,
   cost, and overrun alerts.

4. **Things to try in the preview:**
   - Edit any task's hours → cost and capacity recalculate live
   - Note Diego flagged over capacity → one click reassigns to Lena
   - Try "Managing a marketing campaign", assign all tasks to Maya and set Maya's hours very high →
     no other Marketing teammate exists, so you get advice instead of a
     reassign button (reduce hours / push the date / add help)
   - Extend the go-live date → the overload clears, because capacity is
     computed against the project timeline
   - Change start/go-live dates → the roadmap reschedules every task

5. **Create the project** — your earlier entry attaches to it retroactively,
   the timer chip switches to it (and is switchable thereafter), and the
   calendar shows project colour.

6. **Team calendar** — toggle teammates (Sarah, Diego, Jonas, Lena, Maya)
   in the "Show" filter to overlay their tracked time on your week.

## Honest notes on what's real vs. scripted

- The "AI" generation is **scripted**: three crafted scaffolds plus a generic
  fallback, keyword-matched from your description. The prototype tests
  whether the *experience* is right; production would use an LLM against
  Toggl's existing project-template schema (client, estimates, billing,
  milestones, alerts — all of which already exist in the product).
- Capacity math is simplified: task hours spread across the project
  timeline at 8h/day per person, added to a static base utilisation.
- Teammate calendar entries are sample data to demonstrate the team view.

## Why this area 
Tracking time in Toggl is already easy. Making tracked time *valuable* is
the hard part — and today the user has to supply all the intelligence
manually (tasks, projects, clients, estimates, templates). The machinery
for time intelligence exists but is buried behind its own setup wall.
This prototype flips the sequence: track first, then let the product draft
the structure from one sentence.
