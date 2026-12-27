# Sakura Coast 🌸

A drivable Japanese coastal island that runs in your browser — built entirely
with code. No model files, no image assets: every tree, torii gate, temple,
wave and petal is procedural.

**▶ Play it: https://bsmjvd.github.io/sakura-coast/**

## What it is
- A full island loop: harbour village, rice terraces, cliffs, lighthouse
  headland, mountain pass, inland valley, north forest, three river bridges
- Manual driving with touch buttons (LEFT/RIGHT, GAS, BRAKE), WASD/arrows,
  Space handbrake, auto-drive toggle, 4 cameras, speedometer, live minimap
- "V4 steps" panel: toggle 9 visual upgrades live (branching sakura,
  shape-grammar temple, procedural PBR, lantern translucency, soft shadows,
  refractive water, caustics + koi, volumetric light + mist, cinematic finish)
- Rain, falling petals, procedural WebAudio engine/tyre/wind sound (no audio files)
- AI traffic, parked cars, boats, vending machines, convenience store, pagoda

## Tech (the honest version)
- Three.js — WebGPU renderer on desktop, automatic WebGL2 fallback
  (iPhones/iPads start on WebGL2 for stability)
- One HTML file + vendored Three.js. No build step, no backend, no assets.
- Built in public with Muse as a daily short-video series:
  Instagram @aden.builds.ai · YouTube @Aden_builds_ai · X @adenbuildsai

## Run locally
Open index.html in a browser, or: python3 -m http.server

## Credits
- Series inspired by @pr0mptcat's Japanese driving scene reel
- V4 visual target inspired by @twentyai.xyz's cherry-blossom Three.js scene
- Built with Muse

## Licence
MIT
