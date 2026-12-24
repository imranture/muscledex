<img src="logo-mark.png" alt="" width="64" height="64">

# MuscleDex

**Pick Exercise by Muscle.** Pick the muscles you want to train on a 3D body and see the exercises that work them. Each exercise plays as a 3D animation with the working muscles colored, plus form cues and the studies behind the muscle tags.

- **Web:** https://imranture.com/muscledex/
- **Android:** in closed testing on Google Play, coming soon.

This repository holds the **built web app** that GitHub Pages serves. The source code is kept in a separate, private repository.

## What it does

- **3D muscle picker.** Tap a muscle on the body to pick it, long-press to pick a single head (such as the upper chest), drag to rotate.
- **Exercise finder.** 105 exercises across 20 muscles, filtered by the muscles picked, equipment and search.
- **Animated exercises.** Every exercise plays as a 3D rep with the primary and assisting muscles colored, at three speeds, with a setup view.
- **Evidence.** 82 studies from PubMed back the muscle tags. A single head is marked only where a study or the anatomy supports it.
- **Favorites and recents,** kept on the device.
- **No data collected:** no account, no analytics, no ads. See the [privacy policy](https://imranture.com/muscledex/privacy/).

## Tech

**App**
- React 19, TypeScript and Vite
- three.js through React Three Fiber and drei for the 3D body and the exercise player
- Capacitor for the Android app, with the AndroidX splash screen
- Geist and Geist Mono fonts

**3D body and animation**
- Body model from MakeHuman (MPFB2, CC0) in Blender, with a Mixamo-style skeleton and per-muscle regions
- glTF-Transform and meshoptimizer to compress the model
- Movements built from joint angles and two-bone inverse kinematics (hands on the bar, feet on the floor), not motion capture
- MediaPipe pose landmarks to compare the animations against real exercise video

**Quality**
- Vitest unit tests: joint limits, contacts, collisions, balance and muscle tags (680+ tests)
- Playwright browser tests for the desktop and phone layouts, with touch gestures
- oxlint

**Tooling and hosting**
- Node scripts with Playwright and sharp to render the exercise thumbnails and the store screenshots
- GitHub Pages behind Cloudflare for the web app

## Method

- Muscle roles follow the ExRx convention: primary muscles do most of the work, assist muscles help, and stabilizers are not shown.
- Muscle lists are cross-checked against [free-exercise-db](https://github.com/yuhonas/free-exercise-db) (public domain).

## Disclaimer

For general information only, not medical or training advice. Consult a qualified professional for personalized guidance.

## Contact

Support and feature requests: support@imranture.com

© 2026 Imran Ture. All rights reserved.
