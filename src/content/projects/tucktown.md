---
title: "Tucktown"
tagline: "An idle pixel game that lives in the Mac wallpaper and grows when you take out the trash — Swift, AppKit, Core Animation"
summary: "Free, open-source Mac app: throw a file in the Trash and tiny villagers carry it off, study it, and slowly grow a town at the bottom of your desktop."
file: "tucktown.md"
order: 2
featured: true
tags: ["Desktop", "macOS", "Game", "Product"]
stack: ["Swift 6", "AppKit", "SwiftUI", "Core Animation", "FSEvents", "Swift Testing", "Sparkle", "Three.js", "TypeScript", "GitHub Actions"]
skills: ["Native macOS development", "Performance measurement", "Privacy-first design", "Game systems design", "Signing & release"]
repo: "https://github.com/anderpudding/desktop-village"
---
<p class="proj-hero"><img src="/projects/tucktown/icon.webp" alt="Tucktown app icon" width="120" height="120" /></p>

## Why I built it

I wanted to replace the default Mac wallpaper but could not decide what to replace it with. If I was going to look at something all day, I wanted it to be a little fun. Tidying up files is the opposite: a chore where you do the work and nothing happens.

Tucktown puts the two together. The wallpaper is a small pixel town, and the files you throw away are what make it grow.

| What I did not want | What Tucktown does |
|---|---|
| A wallpaper that drains the battery | Drawing **stops** while windows cover the whole screen |
| A game that nags | No notifications, streaks, or rewards to collect |
| Pressure to delete files you need | Only the first 30 files of a day count in full |
| An app that knows what I deleted | File names are **never saved or shown** |

## Goal

> Take out the trash. A tiny town grows.

It had to be a good wallpaper first and a game second: calm, light, and never in the way of the desktop. Growth is paced over months rather than minutes. And it had to be something other people could install, which meant signing, notarization, and updates, not only a build that runs on my Mac.

## What it does

<figure class="shot shot-wide"><img src="/projects/tucktown/sunset.webp" alt="Tucktown at sunset: a row of tiled-roof pixel houses around a clock tower along the bottom of the desktop, with files falling from the sky" loading="lazy" /><figcaption>The town at sunset. The small white papers are files on their way down.</figcaption></figure>

- **Throw a file away, watch it land.** It falls from the sky, and a villager picks it up and carries it to a research building.
- **Six fields of research.** Images, documents, music and video, code, archives, and everything else each have their own building with 8 levels.
- **A town shaped by your files.** What you throw away most decides which buildings rise.
- **30 relics.** Unusual files sometimes turn out to be treasure, and each relic has a short story in the Relic Book.
- **A sky that follows the clock.** Dawn, day, sunset, and night, or fixed to the one you like.
- **Several displays.** Choose the town, only the sky, or nothing for each screen.

<div class="shots shots-2">
  <figure class="shot"><img src="/projects/tucktown/level-1.webp" alt="Level 1: a small town with a hall and a few houses" loading="lazy" /><figcaption>Where it starts: level 1</figcaption></figure>
  <figure class="shot"><img src="/projects/tucktown/level-8.webp" alt="Level 8: a wide town with a tall hall in the middle" loading="lazy" /><figcaption>Where it can go: level 8</figcaption></figure>
  <figure class="shot"><img src="/projects/tucktown/night.webp" alt="The town at night with lit windows, stars, and a moon" loading="lazy" /><figcaption>Night</figcaption></figure>
  <figure class="shot"><img src="/projects/tucktown/relic-book.webp" alt="The Relic Book open at the Monday Mug, with question marks for relics not found yet" loading="lazy" /><figcaption>The Relic Book</figcaption></figure>
</div>

## System architecture

<figure class="shot shot-wide"><img src="/projects/tucktown/architecture.svg" alt="Architecture diagram: macOS Trash, desktop, and menu bar connect to the AppKit app, which uses the UI-free VillageCore module; state is saved in local JSON files and Sparkle is the only network use" loading="lazy" /><figcaption>macOS on the left, a thin AppKit app in the middle, and the rules in a module that knows nothing about the screen.</figcaption></figure>

It is one Swift package. The app depends on the core, and the core never imports AppKit.

```
Sources/VillageCore/   Rules: scoring, studies, relics, villagers, saving
Sources/VillageApp/    AppKit app: trash, scene, wallpaper, menu, updates
Resources/             Pixel art, font, icon, Info.plist
Tests/                 Core and app tests (484 pass)
scripts/bundle.sh      Builds, assembles, and signs the .app
site/                  tucktown.app: TypeScript, Vite, Three.js
```

Three principles shaped the code:

1. **Rules live apart from drawing.** Scoring, growth, and villager behavior are plain Swift, so they are tested without opening a window.
2. **Do nothing when nobody is looking.** The frame timer stops when a display is asleep or fully covered, and drops from 30 to 15 fps on battery or in Low Power Mode.
3. **Know as little as possible.** The app reads the metadata it needs, uses it, and forgets it.

### A file's journey

<figure class="shot shot-wide"><img src="/projects/tucktown/journey.svg" alt="Six steps: notice, read metadata, show, batch, study, and grow; only the start time, file counts, relic ids, and points reach the disk" loading="lazy" /><figcaption>From the Trash to a taller building, and the little that is written down.</figcaption></figure>

A few decisions worth explaining:

- **Compare folders, do not count events.** In my tests, 20 files thrown away together arrived in two callbacks, followed by events with nothing new in them. So an event only means "look again", and the difference between two listings decides what is new.
- **Research takes real time.** Points used to arrive about two seconds after a delete, sometimes before the villager reached the building. Now a study takes `min(120, 10 + 4 × (files − 1))` minutes, except the first tidy-up of a new town, which takes one minute.
- **No queue to manage.** Each field has at most one study. More files join it, and it never runs longer than two hours from its start.
- **Relics are decided early and revealed late.** The roll happens when files are thrown away, because it needs their metadata. Only the relic's id waits in the save, so nothing about the files has to be stored.

## Why these technologies

| Choice | Why this, not the alternative |
|---|---|
| **Swift + AppKit** (not Tauri or Godot) | A desktop-level window, Trash events, and the menu bar all need native code anyway, and an app that is always on has to be light. |
| **Core Animation** (not SpriteKit) | A test scene at 30 fps used 5–6% CPU in SpriteKit and 0.5% in Core Animation on the same display. |
| **FSEvents** (not polling) | The system says when a Trash folder changes, so the app does not have to keep checking. |
| **Direct download** (not the Mac App Store) | Watching the Trash needs Full Disk Access, which the App Store sandbox does not allow. |
| **Sparkle** | Updates outside the App Store. The app requires a signed feed and verifies each update before unpacking it. |
| **JSON files** (not a database) | The whole save is one small state file and one settings file. |
| **Three.js** for the website | The site tells the story of one thrown-away file as you scroll, using art exported from the app itself. |

## Challenges

- **The first renderer was too expensive.** I set a budget of under 2% CPU before writing the game, then tested the riskiest parts with a throwaway app. SpriteKit failed even with a nearly empty scene, and dropping to 15 fps barely helped. Switching to Core Animation at that point cost a prototype instead of a rewrite.
- **macOS changed every wallpaper at once.** Tucktown can also set the system wallpaper, so the town shows in Mission Control and on the lock screen. During testing, one call for one display replaced the wallpaper on all three of mine. The app now asks first, assumes a change can reach every display, and checks each one again a few seconds later. Animated wallpapers cannot be restored by an app, so it warns about that before changing anything.
- **Asking for a big permission honestly.** macOS has no "Trash only" access, so the app has to ask for Full Disk Access. The onboarding says what it looks at and what it never does. Without permission the town still lives, but does not grow.
- **Not losing a town that took months.** An unusable save file is renamed and kept, never overwritten. A file that cannot be read is left alone and saving stops. A lock keeps two copies of the app from writing to the same folder.

## Run it locally

Requires macOS 14 or later and Xcode.

```bash
git clone https://github.com/anderpudding/desktop-village.git
cd desktop-village
swift test
DV_SIGN_IDENTITY="Apple Development" scripts/bundle.sh
open build/Tucktown.app
```

Without an Apple Development certificate, leave out `DV_SIGN_IDENTITY`; you then have to turn Full Disk Access on again after every build. Development builds also read a few switches from the environment:

| Switch | What it does |
|---|---|
| `DV_DEMO=1` | A random file falls every 3 seconds |
| `DV_DEMO_LEVEL=8` | Shows a made-up town of that level, without saving |
| `DV_DEMO_SKY=night` | Fixes the sky to `dawn`, `day`, `sunset`, or `night` |
| `DV_DATA_DIR=<folder>` | Keeps the save somewhere else |
| `DV_TRASH_DIR=<folder>` | Watches another folder instead of the Trash |

## What I learned

**A number decided more than an opinion could.** My design started with SpriteKit, and a small measurement ruled it out before the game existed. Writing down what would count as failure, such as a warm laptop, a blocked click, or a file name on screen, was as useful as the feature list. I also learned to distrust what a system API appears to promise: the wallpaper call takes one display, and the only way to find out that it could change three was to look.

## Try it

Tucktown is free and notarized by Apple. So far it has been tested only on an Apple silicon Mac with macOS 27.

<div class="proj-links">
  <a class="proj-link-site" href="https://tucktown.app/" target="_blank" rel="noopener">tucktown.app &rarr; website</a>
  <a href="https://github.com/anderpudding/desktop-village/releases/latest" target="_blank" rel="noopener">latest release &rarr; download</a>
  <a href="https://github.com/anderpudding/desktop-village" target="_blank" rel="noopener">github.com/anderpudding/desktop-village &rarr; source</a>
</div>
