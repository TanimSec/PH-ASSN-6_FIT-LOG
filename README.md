# FitLog

**A workout library with a daily plan.** Browse exercises, open one to see how it is done, and build today's session of up to five workouts.

| | |
|---|---|
| Live site | https://ph-assn-6-fit-log.vercel.app |
| Built for | Programming Hero, Batch 14, Assignment 6 |

![FitLog home page](docs/screenshots/home.webp)

**Contents:** [How it works](#how-it-works) · [Features](#features) · [Screens](#screens) · [Architecture](#architecture) · [Run it locally](#run-it-locally) · [Project structure](#project-structure)

## How it works

```mermaid
flowchart LR
  L[Workout library] --> D[Workout details]
  D --> P{Add to plan}
  P -- fewer than 5 --> T[Today's plan]
  P -- already 5 --> X[Limit notice]
  D --> S[Saved for later]
  T --> M[My Plan<br/>totals, sorting, done]
  S --> M
```

## Features

- **Library:** cards with muscle groups, equipment, duration, calories and rating
- **Details:** difficulty, sets, reps and step-by-step instructions
- **Today's plan:** at most five workouts, no duplicates, with live totals for exercises, minutes and calories
- **Saved list:** keep workouts for another day
- **Sorting:** by duration, calories or rating
- **Feedback:** counters in the navbar, toasts, a loading state, an empty state and a custom 404 page

## Screens

| Workout details | My Plan |
|---|---|
| ![Barbell bench press details](docs/screenshots/workout-details.webp) | ![Empty plan page with totals](docs/screenshots/my-plan.webp) |

## Architecture

```mermaid
flowchart TD
  API[FitLog API] --> LIB[Library page]
  API --> DET[Details page]
  subgraph App[Next.js app]
    LIB --> CTX[FitLogContext<br/>plan and saved lists]
    DET --> CTX
    CTX --> NAV[Navbar counters]
    CTX --> PLAN[My Plan page]
    CTX --> TOAST[Toasts]
  end
```

One React context holds the plan and saved lists, so every page shows the same numbers. The lists live in memory and reset when the page is reloaded.

Workouts come from `https://api.abcz.workers.dev/api/fitlog`.

## Tech stack

Next.js (App Router), React, TypeScript, Tailwind CSS.

## Run it locally

No environment variables are needed.

```bash
git clone https://github.com/TanimSec/PH-ASSN-6_FIT-LOG.git
cd PH-ASSN-6_FIT-LOG
npm install
npm run dev      # http://localhost:3000
```

## Project structure

```text
src/
  app/          home, workouts/[id], my-plan, 404
  components/   hero, library, cards, actions, navbar, toast
  context/      FitLogContext: plan and saved state
  types/        workout type
UI/             Figma and Penpot design files
```

## Contact

Made by **Tasnim Rahman Tanim** · [GitHub](https://github.com/TanimSec) · [LinkedIn](https://www.linkedin.com/in/contacttasnimrahmantanim)
