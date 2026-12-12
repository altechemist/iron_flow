# IronFlow

A pocket strength coach. IronFlow tells you what to lift today and how heavy, then updates your numbers from what you actually logged.

**Live:** https://ironflow-1cf38.web.app

<img width="1316" alt="IronFlow start screen" src="https://github.com/user-attachments/assets/b09c2802-3ec9-4da1-ac10-ffb2555b4620" />

## Features

- **Onboarding:** goal (strength, hypertrophy or fitness), experience level, units, session length, available equipment
- **Auto-calculated weights:** estimates your one-rep max (1RM) with the Epley formula and sets working weights at the right intensity, rounded to the nearest 2.5 kg
- **A/B/C rotation:** builds each day's plan to fit your session time and equipment, and moves to the next day after each workout
- **Bodyweight mode:** swaps barbell lifts for bodyweight alternatives
- **Workout session:** set logging, smart rest timer (longer rest for heavy compound lifts), personal-record detection, and sharing a summary
- **Custom workouts and templates:** build your own session and save it as a template
- **Exercise library:** 1RM calculator, intensity zones, form instructions, custom exercises
- **Progress and history:** strength trend and bodyweight charts, plus a log of past workouts
- **Morning routine and stretching** guides
- **Accounts:** Google sign-in, with data stored per user in Firestore and protected by Security Rules

## Stack

React 19, TypeScript, Vite, Tailwind CSS, Recharts, Motion, Firebase Authentication, Cloud Firestore.

## Run locally

```bash
npm install
npm run dev      # http://localhost:3000
npm run lint     # TypeScript type check
npm run build
```

Firebase settings are in `firebase-applet-config.json`. These are web client settings, not secrets. Access is enforced by `firestore.rules`.

## Project layout

```
src/App.tsx         All screens (onboarding, dashboard, session, library, progress, history, settings)
src/lib/utils.ts    Training logic: 1RM, working weight, plan generation, rest times
src/types.ts        Data model, default exercises, A/B/C plans
src/firebase.ts     Firebase setup
firestore.rules     Per-user access rules and field validation
```

## Roadmap

Known bugs and planned work are tracked in [Issues](https://github.com/altechemist/iron_flow/issues), including the planned [Expo (React Native) port](https://github.com/altechemist/iron_flow/issues/8). The full plan is in [docs/build-plan.md](docs/build-plan.md).
