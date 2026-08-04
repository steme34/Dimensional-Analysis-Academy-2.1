# Chemistry Skills Academy

A unified browser-based collection of completed chemistry practice games and campaigns.

## Included activities

- Metric Balloon — metric conversions
- Sig Fig Factory — counting significant figures
- Scientific Notation — two complementary missions
- Rocket Fuel — three sequential dimensional-analysis missions

## Run

Open `index.html` in a modern browser. All games use HTML, CSS, and JavaScript only.

Academy assignment completion and Chemistry Passport progress are stored with `localStorage`, so completed activities remain marked after the browser closes on the same device and browser. Individual campaign mission progress continues to use `sessionStorage` during the active browser session.

## Structure

- `index.html` — Academy home screen
- `shared/` — Academy-wide navigation and styling
- `metric-balloon/` — existing Metric Balloon game
- `sig-fig-factory/` — existing Sig Fig Factory game
- `scientific-notation/` — existing two-mission campaign
- `rocket-fuel/` — existing three-mission campaign

## Visual integration update

Academy navigation now appears in a shared full-width header above each activity. It no longer occupies a game-panel grid position, preserving the original side-by-side game and animation layouts on desktop while remaining responsive on mobile.


## Academy completion tracking

Academy-wide activity completion is stored in `sessionStorage`. The Academy home displays completed activity ribbons and an automatic four-activity progress summary. Progress remains available through page refreshes and resets when the browser session ends.


## Sound and animation polish

The Academy includes browser-generated sound effects, a session sound toggle, animated feedback, progress celebrations, and a reduced-motion accessibility fallback. No external audio files or network access are required.


## Chemistry Passport and Replay XP

The Academy now includes persistent replay progression stored with `localStorage`. First-time activity completions award 100 XP, replays award 25 XP, and completing all four activities as a replay cycle awards a 250 XP bonus. Levels, completion statistics, and achievements appear in the Chemistry Passport on the Academy home screen. The required assignment certificate continues to use session-based completion and remains separate from optional XP progression.


## Chemistry Passport avatars

Students can select one of eight Academy avatars. The selected avatar is stored with XP and achievements in `localStorage`, appears in the Chemistry Passport, and is included on the completion certificate. The choice remains editable and is device/browser specific.

## XP and Academy cycles

The Chemistry Passport keeps long-term replay progress in `localStorage` on the current browser and device.

- First completion of each activity awards 100 XP.
- Later completions of that activity award 25 XP.
- The first full Academy cycle awards a one-time 250 XP Academy Graduation Bonus and permanently unlocks the certificate.
- Every later full Academy cycle awards a 100 XP cycle bonus.
- The certificate is not reissued as a new reward; it remains available after it is first unlocked.
- Cycle achievements unlock at 1, 5, 10, 25, and 50 completed Academy cycles.
