# Prompt: The Agent Trio (AI Event Planner)

Used with Claude Sonnet 5.5 (high) for the PromptWars x Syntax Squad problem statement.

```
Build a complete, deployable AI Event Planner web app called "The Agent Trio" as ONE self-contained HTML file (HTML + CSS + JavaScript, no build step, no API key, no external dependencies except optional Google Fonts). It must work when opened in a browser.

GOAL
The user enters event type, date, total budget (₹) and number of guests. Three AI agents work as a team and produce a practical, checked, ready-to-use plan: a schedule, a budget split and a checklist.

INPUT FORM
- Event type: dropdown (College Fest, Workshop, Birthday Party, Farewell, Seminar, Other)
- Date (date picker; reject past dates)
- Budget in ₹ (minimum 1000)
- Number of guests (minimum 1)
- Validate all fields with clear inline error messages.

THE THREE AGENTS (each is a separate JavaScript function with its own role and visible output)
1. Mastermind: breaks the event into 5-7 steps (venue, food, decor, entertainment, logistics, schedule, checklist) and assigns each step to the Workhorse with a priority.
2. Workhorse: completes each step. Output:
   - Schedule: time-slotted agenda with realistic durations for the event type
   - Budget split: category-wise amounts scaled to the event type and guest count (per-guest cost shown)
   - Checklist: grouped tasks with deadlines counted back from the event date
3. Devil's Advocate: audits the Workhorse's draft and flags real problems:
   - budget total does not equal the entered budget, or any category is unrealistically low per guest
   - overlapping or back-to-back time slots, no breaks, event running too late
   - missing essentials (first aid, permissions, backup plan, cleanup, seating for guest count)
   - too little preparation time before the date
   Each issue gets a severity (High/Medium/Low) and a specific fix request.

REVISION LOOP (this is the key feature)
- The Devil's Advocate sends flagged items back to the Workhorse, who actually fixes them, then the Devil's Advocate re-checks.
- Repeat up to 3 rounds or until no High/Medium issues remain.
- The draft must be deliberately imperfect on the first pass so the review loop does real work, and every fix must genuinely change the plan.

UI
- Live "Agent Activity" panel showing messages like Mastermind → Workhorse → Devil's Advocate → Workhorse (fixed) with animated step-by-step progress.
- Show Round 1 issues, then the fixed Round 2 result, so judges can see the self-correction.
- Final plan with three tabs or sections: Schedule (timeline), Budget (table plus a simple pie/bar chart drawn with CSS or SVG), Checklist (interactive checkboxes with progress bar).
- A "Verified by Devil's Advocate ✓" badge only when all High/Medium issues are resolved.
- Buttons: Copy Plan, Print/Save as PDF, Plan Another Event.
- Responsive for mobile, clean modern design, dark and light friendly, accessible (labels, contrast, keyboard use).

QUALITY RULES
- Budget categories must sum exactly to the entered budget.
- Plans must differ meaningfully by event type and guest count.
- Handle edge cases (very small or very large budget, 1 guest, 1000+ guests, event tomorrow).
- Clean commented code, no placeholder text, no console errors.

Deliver the full working code in one file, then briefly explain how the agent loop works.
```
