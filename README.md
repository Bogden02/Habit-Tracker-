# Ember & Exile — 3D Island Asset Library

This repository hosts the public 3D `.glb` game assets for **Ember & Exile: Island Habit Survival**, a competitive, survival-themed family habit-tracking web app built with React and Three.js.

## Project Overview
* **Core Concept:** Family members compete to survive on a stylized 3D tropical island by completing their custom daily habits. Consistency keeps their personal torch lit and upgrades their shelter; neglecting habits drains Vitality and banishes them across the water to **Ghost Island** until they complete a 2-day redemption streak.
* **Fairness Engine:** All survival math, weather shifts, and leaderboard rankings are calculated strictly via **Daily Completion Percentage** (zero pay-to-win or store mechanics).
* **Rendering Stack:** WebGL / Three.js (`GLTFLoader`, `AnimationMixer`, `OrbitControls`) loading assets directly via GitHub Pages CDN.

## Included 3D Asset Packs
All models are sourced from [Kenney.nl](https://kenney.nl/assets) under a **CC0 1.0 Universal (Public Domain)** license:
1. **Mini Characters:** Pre-animated low-poly survivor avatars (`idle`, `walk`, `sprint`, `jump` clips).
2. **Survival Kit:** Central tribal bonfire, progressive shelter tiers (lean-tos, canvas tents, wooden huts), barrels, and camp props.
3. **Pirate Kit:** Tropical palm trees, rowboats (redemption rafts), treasure chests (Weekly Immunity Idol), and shipwrecks (Ghost Island landmarks).
4. **Nature Kit:** Island cliffs, boulders, bushes, and campfire logs.

## CDN Usage
Once GitHub Pages is enabled on the `main` branch, any `.glb` file in the root directory is accessible at:
```text
https://<your-github-username>.github.io/<your-repo-name>/<filename>.glb
