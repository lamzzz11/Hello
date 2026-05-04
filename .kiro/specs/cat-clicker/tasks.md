# Implementation Plan: Cat Clicker

## Overview

Build a single self-contained `index.html` file that delivers the Cat Clicker app. The implementation proceeds in layers: HTML structure → CSS animations → JavaScript logic (state, reactions, milestones) → wiring everything together → tests. Each step produces runnable, verifiable output before the next begins.

## Tasks

- [~] 1. Create the HTML skeleton and Tailwind layout
  - Create `index.html` with `<!DOCTYPE html>`, `<head>`, and `<body>`
  - Add the Tailwind CDN `<script>` tag in `<head>`
  - Add an inline `<style>` block (empty placeholder for keyframe animations)
  - Add an empty `<script>` block at the bottom of `<body>` for the IIFE
  - Build the DOM structure: `#app` wrapper → `#counter-display` → `#speech-bubble` → `#cat`
  - Apply Tailwind utility classes: `flex`, `flex-col`, `items-center`, `justify-center`, `min-h-screen` on `<body>`; `gap-4` on `#app`; `hidden` on `#speech-bubble`
  - Set `#cat` font-size to at least `120px` and apply `cursor-pointer`
  - Set `#cat` default emoji to `🐱` and `#counter-display` text to `"Clicks: 0"`
  - Set `#speech-bubble` text to `"Click me!"` (invitation message, visible on load)
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 4.1, 4.3, 4.4, 5.3, 6.1, 6.2, 6.3, 7.1, 7.2, 7.4_

- [~] 2. Implement CSS keyframe animations
  - [~] 2.1 Write the five `@keyframes` rules inside the inline `<style>` block
    - `bounce`: translate Y from 0 → -30px → 0, duration 0.5 s
    - `shake`: translate X oscillation (±8px), duration 0.5 s
    - `spin`: rotate 0 → 360deg, duration 0.6 s
    - `grow`: scale 1 → 1.4 → 1, duration 0.5 s
    - `wiggle`: rotate ±15deg oscillation, duration 0.5 s
    - Each `.anim-*` class applies the animation with `animation-fill-mode: both` and `animation-iteration-count: 1`
    - _Requirements: 3.2_

- [~] 3. Implement core JavaScript state and data
  - [~] 3.1 Write the IIFE shell and declare application state variables
    - `let clickCount = 0`
    - `let bubbleTimer = null`
    - `let animationClass = null`
    - Cache DOM references: `catEl`, `counterEl`, `bubbleEl`
    - _Requirements: 4.3_

  - [~] 3.2 Define the `reactionPool` array (10 entries)
    - Include all 10 reaction objects from the design: `{ emoji, animation, message }`
    - Entries must cover all 5 animation classes and at least 5 distinct emoji expressions
    - _Requirements: 2.5, 3.2, 3.3, 3.4_

  - [~] 3.3 Define `milestoneMessages` object with `mod10` and `mod100` arrays
    - `mod10`: at least 3 celebratory strings distinct from reaction messages
    - `mod100`: at least 2 all-caps celebratory strings
    - _Requirements: 5.1, 5.2_

- [~] 4. Implement pure helper functions
  - [~] 4.1 Implement `pickRandom(pool)` — returns a random element from an array
    - Use `Math.floor(Math.random() * pool.length)`
    - Guard: return `null` if pool is empty
    - _Requirements: 3.1_

  - [~] 4.2 Write property test for `pickRandom` — Property 3: Reaction selection is uniform
    - **Property 3: Reaction selection is uniform**
    - Generate pool sizes 1–10; run 1000 selections; assert each entry's frequency is within ±3σ of expected (1/K)
    - **Validates: Requirements 3.1**

  - [~] 4.3 Implement `isMilestone(n)` — returns `true` if `n % 10 === 0`
    - _Requirements: 5.1_

  - [~] 4.4 Implement `isMajorMilestone(n)` — returns `true` if `n % 100 === 0`
    - _Requirements: 5.2_

  - [~] 4.5 Write property test for milestone helpers — Property 4: Milestone detection correctness
    - **Property 4: Milestone detection correctness**
    - Generate arbitrary N > 0; assert `isMilestone(N) === (N % 10 === 0)` and `isMajorMilestone(N) === (N % 100 === 0)`
    - **Validates: Requirements 5.1, 5.2**

  - [~] 4.6 Implement `formatCounter(n)` — returns the string `"Clicks: N"`
    - _Requirements: 4.4_

  - [~] 4.7 Write property test for `formatCounter` — Property 6: Counter display format
    - **Property 6: Counter display format**
    - Generate arbitrary N ≥ 0; assert `formatCounter(N) === \`Clicks: \${N}\``
    - **Validates: Requirements 4.4**

- [~] 5. Implement the click handler and DOM update logic
  - [~] 5.1 Implement `showBubble(message)` — sets bubble text, removes `hidden`, schedules hide after 1500 ms
    - Cancel any existing `bubbleTimer` before setting a new one
    - _Requirements: 2.3, 3.4, 3.6_

  - [~] 5.2 Write property test for `showBubble` — Property 5: Speech bubble auto-hides after 1500 ms
    - **Property 5: Speech bubble auto-hides after 1500 ms**
    - Use fake/controlled timers (e.g., `jest.useFakeTimers` or fast-check's scheduler); advance by 1500 ms; assert bubble has `hidden` class
    - **Validates: Requirements 3.6**

  - [~] 5.3 Implement `applyReaction(reaction)` — updates cat emoji, removes old animation class, adds new animation class, calls `showBubble`
    - Store the new class in `animationClass`
    - Listen for `animationend` event to reset emoji to default `🐱` and clear `animationClass`
    - _Requirements: 2.2, 2.3, 3.3, 3.5_

  - [~] 5.4 Write property test for `applyReaction` — Property 2: Reaction application completeness
    - **Property 2: Reaction application completeness**
    - Generate arbitrary reaction from pool; call `applyReaction`; assert `catEl.textContent === reaction.emoji`, `catEl.classList.contains(reaction.animation)`, and `bubbleEl.textContent === reaction.message`
    - **Validates: Requirements 2.1, 2.2, 2.3, 3.3, 3.4**

  - [ ] 5.5 Implement `handleClick()` — main click handler
    - Increment `clickCount`
    - Update `counterEl.textContent` via `formatCounter`
    - Determine message: if `isMajorMilestone`, pick from `mod100`; else if `isMilestone`, pick from `mod10`; else use reaction message
    - Pick a random reaction; override message if milestone applies
    - Call `applyReaction` with the (possibly message-overridden) reaction
    - If `isMajorMilestone`, create and append a full-screen flash overlay `<div>` with a CSS flash animation, then remove it after the animation ends
    - _Requirements: 2.1, 2.2, 2.4, 4.2, 5.1, 5.2_

  - [ ] 5.6 Write property test for `handleClick` — Property 1: Click counter increments by exactly 1
    - **Property 1: Click counter increments by exactly 1**
    - Generate arbitrary N ≥ 0; set `clickCount = N`; call `handleClick()`; assert `clickCount === N + 1`
    - **Validates: Requirements 4.2**

  - [ ] 5.7 Write property test for rapid-click interrupt — Property 7: Rapid-click interrupt cancels prior reaction
    - **Property 7: Rapid-click interrupt cancels prior reaction**
    - Generate arbitrary R1 and R2 from pool; call `applyReaction(R1)` then immediately `applyReaction(R2)`; assert `catEl.classList.contains(R2.animation)` is true and `catEl.classList.contains(R1.animation)` is false
    - **Validates: Requirements 2.4**

- [ ] 6. Checkpoint — wire up and verify core interactions
  - Attach `handleClick` as a `click` event listener on `catEl` inside the IIFE
  - Initialise the counter display to `"Clicks: 0"` and show the invitation bubble `"Click me!"` on load
  - Open `index.html` in a browser; manually verify: cat is visible and centered, clicking increments counter, speech bubble appears and disappears, animations play, milestone at click 10 shows special message, milestone at click 100 shows flash
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 7. Implement responsive layout refinements
  - [ ] 7.1 Add responsive Tailwind classes to `#cat` so font-size scales across breakpoints
    - Use `text-8xl sm:text-9xl` (or equivalent) to keep the cat prominent on small screens
    - Verify no horizontal scrollbar appears at 320 px viewport width
    - _Requirements: 6.1, 6.2, 6.3_

  - [ ] 7.2 Write property test for responsive layout — Property 8: Responsive layout — no horizontal overflow
    - **Property 8: Responsive layout — no horizontal overflow**
    - Generate arbitrary viewport width W in [320, 1920]; set `window.innerWidth` (or use Playwright viewport); assert `document.body.scrollWidth <= W`
    - **Validates: Requirements 6.2**

- [ ] 8. Write the fast-check property test harness
  - Create `cat-clicker.test.js` (or inline `<script type="module">` test runner) that imports fast-check
  - Extract the pure helper functions (`pickRandom`, `isMilestone`, `isMajorMilestone`, `formatCounter`) so they are testable in isolation (export from a module or expose on a test-only global)
  - Configure each property test with `{ numRuns: 100 }` minimum
  - Tag each test with `// Feature: cat-clicker, Property N: <property text>`
  - Run all property tests and confirm they pass
  - _Requirements: 3.1, 3.2, 4.2, 4.4, 5.1, 5.2_

- [ ] 9. Write Playwright smoke / integration tests
  - [ ] 9.1 Set up Playwright and create `cat-clicker.spec.js`
    - Install Playwright (`npm init playwright@latest` or equivalent)
    - Configure it to load `index.html` via `file://` protocol
    - _Requirements: 7.1_

  - [ ] 9.2 Write smoke tests
    - Assert `#cat` is visible and vertically/horizontally centered in the viewport
    - Click the cat 10 times; assert `#counter-display` reads `"Clicks: 10"` and a milestone message was shown
    - Click the cat 100 times total; assert the full-screen flash overlay appeared
    - Simulate CDN unavailability (block the Tailwind CDN URL); assert clicking still increments the counter and shows the speech bubble
    - _Requirements: 1.1, 4.4, 5.1, 5.2, 7.3_

- [ ] 10. Final checkpoint — all tests green
  - Run the fast-check property test suite; confirm all 8 properties pass
  - Run the Playwright smoke tests; confirm all assertions pass
  - Open `index.html` directly in a browser (no server) and verify the self-contained delivery requirement
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP
- Each task references specific requirements for traceability
- Checkpoints (tasks 6 and 10) ensure incremental validation before moving on
- Property tests use [fast-check](https://github.com/dubzzz/fast-check) with a minimum of 100 runs per property
- Integration/smoke tests use [Playwright](https://playwright.dev/) loading `index.html` via `file://`
- Pure helper functions must be extractable for unit/property testing — keep them free of DOM side-effects
