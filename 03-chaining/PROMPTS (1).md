# PROMPTS.md: Living Prompt Pack

> Module 3 · Prompt Chaining. Re-architect the build with prompt chains; capture the reusable ones here.

## How to use this pack

_Each prompt is a reusable step. Chain them: the output of one becomes the input to the next._

## Prompt chain: Booking Trust Chain of Thought

### Step 1: Expand: add the two missing screens
```
Build the next phase of this app in a strict sequence:
1. Add a screen "First-guest protection, at checkout".
2. Add a screen "First review request, after the stay".
3. Navigation: write the logic so First-guest protection, at checkout links to First review request, after the stay.

Build these in order so First-guest protection, at checkout is the anchor for First review request, after the stay.
```

### Step 2: Behavior: handle loading, empty and error states
```
Apply the following logic constraints to the Prototype Brief flow:
- Use skeleton screens for the Sequence for first bookings loading state.
- If no data is present, show the empty state: "Ups! I took a coffee break, I will get back to you... please reload the page!".
- On fetch failure, trigger the error state: "Ups! We went on vacation... please reload the page!".

Maintain the same design language throughout and tether all behavior strictly to these rules.
```

### Step 3: Refine: polish one thing on one screen
```
The Brief and results needs a professional Northstar, okr, real metric to test polish.
1. Start by listing the 3 biggest gaps in typography and spacing compared to AirBnB.
2. Once you've identified those, resize the headers and update the Version of the results card to match.

Don't change anything else in the project or touch the underlying logic.
```

## Reusable techniques learned

- Thought me to structure the prompt one step at a time, refine and see the sequence before landing a specific design.

## What broke (and the fix)

_Where a single mega-prompt failed and chaining fixed it._

I found that in Lovable it was a bit harder to stop at just the idea structure without seeing it to fine tune it. So I spent time finetuning and refining this process in a circle. Fixed the output at the end for metrics and views.

## Show & Swap read

_What my partner understood from my prompts with no explanation, and what I'll change._

- **What they said each prompt does:** _____
- **What they'd swap to reuse it:** _____
- **What I'll tighten:** _____
