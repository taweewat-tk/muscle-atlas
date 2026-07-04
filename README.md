# Muscle Atlas

**Exercise Studio — คลังท่าฝึกเวทเทรนนิ่ง**

A single-page, Thai-language weight-training reference: browse a searchable library
of ~1,290 exercises, filter by body part and equipment, and follow a curated
1-day-per-body-part program with Thai coaching cues.

## Features

- **Full exercise library** — ~1,290 exercises, searchable, filterable by 6 body
  parts (chest, shoulders, back, legs, arms, core) and equipment type (dumbbell,
  machine, barbell, bodyweight, other).
- **Curated programs** — a recommended workout for each body part, with sets, reps,
  rest times, target muscles, and step-by-step Thai coaching cues.
- **Animated demo photos** — each matched exercise alternates between a start/end
  position photo to simulate the motion.

## Run it

It's a single self-contained `index.html` — no build step.

- Open `index.html` directly in a browser, **or**
- Serve it locally:
  ```
  python3 -m http.server 8642
  ```
  then open http://localhost:8642

## Tech

One HTML file, vanilla JS, no dependencies, no build tooling.

## Images & credit

Exercise photos are sourced from
[`yuhonas/free-exercise-db`](https://github.com/yuhonas/free-exercise-db) (MIT
license) via jsDelivr. The app's original image source — the free ExerciseDB CDN —
was retired and moved behind a paid API, so exercises here are matched by name to
free-exercise-db's dataset; matched exercises (~528) show real photos, and the rest
show a simple icon placeholder.

## Spec

See [`exercise-studio-spec.md`](./exercise-studio-spec.md) for the original
implementation spec (data source, UI structure, curated program content).
