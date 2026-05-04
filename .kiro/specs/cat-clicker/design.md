# Design Document: Cat Clicker

## Overview

The Cat Clicker is a single-page web application delivered as one self-contained HTML file. The user sees a large, clickable cat character in the center of the screen. Each click triggers a randomly selected "reaction" — a combination of a CSS animation, an emoji expression change, and a speech bubble message. A persistent click counter tracks total clicks for the session, and milestone events fire at every 10th and 100th click.

The entire app runs in the browser with no build step, no server, and no external assets beyond the Tailwind CSS CDN. All logic is vanilla JavaScript; all styling is Tailwind utility classes plus a small inline `<style>` block for the keyframe animations that Tailwind cannot express.

### Goals

- Deliver a delightful, low-friction interactive toy
- Keep the implementation simple and auditable in a single file
- Ensure the app degrades gracefully when the CDN is unavailable

---

## Architecture

The app is a single HTML file with three logical layers:

```
┌─────────────────────────────────────────────────────┐
│                    index.html                       │
│                                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────┐  │
│  │   HTML/DOM   │  │  CSS / Tail  │  │    JS    │  │
│  │  (structure) │  │  (styling +  │  │ (state + │  │
│  │              │  │  animations) │  │  logic)  │  │
│  └──────────────┘  └──────────────┘  └──────────┘  │
└─────────────────────────────────────────────────────┘
```

There is no framework, no module bundler, and no external state library. The JavaScript section is a single IIFE (Immediately Invoked Function Expression) that:

1. Defines the reaction pool as a plain array of objects
2. Maintains a single integer counter in memory
3. Attaches a click handler to the cat element
4. Manipulates the DOM directly for all visual updates

### Data Flow

```
User Click
    │
    ▼
handleClick()
    ├── increment counter
    ├── check milestones (÷10, ÷100)
    ├── pick random reaction from pool
    ├── cancel any in-flight animation/timer
    ├── apply animation class to cat element
    ├── update cat emoji (expression)
    ├── show speech bubble with message
    └── schedule cleanup (reset emoji, hide bubble)
```

---

## Components and Interfaces

### DOM Structure

```html
<body>                          <!-- Tailwind: flex, center, min-h-screen, bg -->
  <div id="app">                <!-- Tailwind: flex-col, items-center, gap -->
    <div id="counter-display">  <!-- "Clicks: N" label -->
    <div id="speech-bubble">    <!-- hidden by default; shown during reactions -->
    <div id="cat">              <!-- the clickable cat emoji/character -->
  </div>
</body>
```

### JavaScript Interface

All logic lives inside a single `<script>` tag. The public surface (accessible from the browser console for debugging) is minimal:

| Symbol | Type | Description |
|---|---|---|
| `clickCount` | `number` | Current session click total |
| `reactionPool` | `Reaction[]` | Array of all defined reactions |
| `handleClick()` | `function` | Main click handler attached to `#cat` |

### Reaction Object Shape

```js
{
  emoji:     string,   // cat emoji for the expression, e.g. "😸"
  animation: string,   // CSS class name, e.g. "anim-bounce"
  message:   string    // speech bubble text, e.g. "Purrr~"
}
```

### Animation Classes

Defined in an inline `<style>` block using `@keyframes`. Each class applies the animation and resets automatically when it ends.

| Class | Effect | Duration |
|---|---|---|
| `anim-bounce` | Translate up then back | 0.5 s |
| `anim-shake` | Rapid horizontal oscillation | 0.5 s |
| `anim-spin` | Full 360° rotation | 0.6 s |
| `anim-grow` | Scale up then back to 1 | 0.5 s |
| `anim-wiggle` | Small rotational oscillation | 0.5 s |

All animations use `animation-fill-mode: both` so the element snaps back cleanly.

### Speech Bubble

- Positioned above the cat using absolute/relative CSS
- Shown by removing a `hidden` Tailwind class; hidden by adding it back
- Auto-hides after **1500 ms** via `setTimeout`
- Milestone messages override the reaction message when applicable

### Click Counter Display

- Always visible; updated synchronously on every click
- Format: `"Clicks: N"` where N is the current count
- Initialised to `"Clicks: 0"` on page load

---

## Data Models

### Reaction Pool (minimum 8 entries)

```js
const reactionPool = [
  { emoji: "😸", animation: "anim-bounce", message: "Purrr~"           },
  { emoji: "😹", animation: "anim-shake",  message: "Hehehe!"          },
  { emoji: "😾", animation: "anim-wiggle", message: "Not now, human."  },
  { emoji: "😻", animation: "anim-grow",   message: "I love you!"      },
  { emoji: "🙀", animation: "anim-spin",   message: "WHAT WAS THAT?!"  },
  { emoji: "😺", animation: "anim-bounce", message: "Meow!"            },
  { emoji: "😼", animation: "anim-shake",  message: "Feed me!"         },
  { emoji: "😿", animation: "anim-wiggle", message: "Why..."           },
  { emoji: "🐱", animation: "anim-grow",   message: "Nya~"             },
  { emoji: "😽", animation: "anim-spin",   message: "Mrrrow~"          },
];
```

### Application State

```js
let clickCount = 0;           // session click total
let bubbleTimer = null;       // handle for the speech-bubble hide timeout
let animationClass = null;    // currently applied animation class (or null)
```

### Milestone Messages

```js
const milestoneMessages = {
  mod10:  ["10 clicks! You're on a roll!", "Keep going!", "Meow-velous!",
           "You can't stop now!", "The cat approves."],
  mod100: ["100 CLICKS! LEGENDARY!", "THE CAT IS OVERWHELMED!", "PURR-FECTION!"],
};
```

### Milestone Logic

```
if (clickCount % 100 === 0)  → full-screen flash + mod100 message
else if (clickCount % 10 === 0) → mod10 message (replaces reaction message)
```

The full-screen flash is a brief overlay `<div>` that fades in and out using a CSS animation, then is removed from the DOM.

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Click counter increments by exactly 1

*For any* non-negative integer N representing the current click count, after exactly one click event the counter SHALL equal N + 1.

**Validates: Requirements 4.2**

### Property 2: Reaction application completeness

*For any* reaction pool and any click event, the selected reaction's emoji SHALL be applied to the cat element, the reaction's animation class SHALL be added to the cat element, and the speech bubble SHALL display the reaction's message — all as non-empty strings drawn from the pool.

**Validates: Requirements 2.1, 2.2, 2.3, 3.3, 3.4**

### Property 3: Reaction selection is uniform

*For any* reaction pool of size K ≥ 1, after a sufficiently large number of independent selections each reaction should have been chosen approximately 1/K of the time (within a statistically reasonable tolerance of ±3 standard deviations).

**Validates: Requirements 3.1**

### Property 4: Milestone detection correctness

*For any* positive integer N, the milestone speech bubble SHALL fire if and only if N is divisible by 10, and the full-screen flash animation SHALL fire if and only if N is divisible by 100.

**Validates: Requirements 5.1, 5.2**

### Property 5: Speech bubble auto-hides after 1500 ms

*For any* reaction that shows a speech bubble, the bubble SHALL transition to hidden state after exactly 1500 ms have elapsed (verified using fake/controlled timers).

**Validates: Requirements 3.6**

### Property 6: Counter display format

*For any* non-negative integer N representing the click count, the counter display element SHALL contain the text "Clicks: N" where N is the exact current count.

**Validates: Requirements 4.4**

### Property 7: Rapid-click interrupt cancels prior reaction

*For any* two sequential reactions R1 and R2 where R2 is triggered while R1 is still active, the cat element SHALL have R2's animation class applied and R2's emoji displayed — with no trace of R1's animation class remaining.

**Validates: Requirements 2.4**

### Property 8: Responsive layout — no horizontal overflow

*For any* viewport width W in the range [320, 1920] CSS pixels, the page SHALL not produce a horizontal scrollbar (i.e., `document.body.scrollWidth <= W`).

**Validates: Requirements 6.2**

---

## Error Handling

| Scenario | Handling |
|---|---|
| Tailwind CDN unavailable | App remains functional; layout degrades to unstyled HTML. All JS logic continues unaffected. |
| Rapid repeated clicks | Each click cancels the in-flight animation class and `setTimeout` before starting the new reaction, preventing stacked animations or multiple visible bubbles. |
| `Math.random()` edge cases | `Math.floor(Math.random() * pool.length)` always produces a valid index for a non-empty pool. |
| Empty reaction pool | Defensive guard: if pool is empty, click handler returns early with no visible effect. |

---

## Testing Strategy

### Unit Tests (example-based)

These cover specific, concrete scenarios:

- Counter starts at 0 on init
- Counter increments by 1 per click
- Milestone fires at 10, 20, 100, 200 (not at 11, 15, 99)
- Full-screen flash fires at 100, 200 (not at 10, 50)
- Reaction object always has `emoji`, `animation`, and `message` fields
- Speech bubble text matches the selected reaction's message
- Invitation message shown when counter is 0

### Property-Based Tests

Property-based testing is applicable here because the core logic (counter arithmetic, reaction selection, milestone detection) consists of pure functions with clear input/output behavior and universal properties that hold across a wide input space.

**Library**: [fast-check](https://github.com/dubzzz/fast-check) (JavaScript)

**Configuration**: minimum 100 iterations per property test.

Each test is tagged with a comment in the format:
`// Feature: cat-clicker, Property N: <property text>`

#### Property Tests

| Property | Test Description |
|---|---|
| P1: Counter increments by 1 | Generate arbitrary N ≥ 0; set counter to N; simulate click; assert counter === N + 1 |
| P2: Reaction application completeness | Generate arbitrary reaction from pool; simulate click selecting that reaction; assert emoji, animation class, and message are all applied correctly |
| P3: Reaction selection is uniform | Generate pool sizes 1–10; run 1000 selections; assert each entry's frequency is within ±3σ of expected (1/K) |
| P4: Milestone detection | Generate arbitrary N > 0; assert `isMilestone(N) === (N % 10 === 0)` and `isMajorMilestone(N) === (N % 100 === 0)` |
| P5: Speech bubble auto-hides | Generate arbitrary reaction; simulate click; advance fake timer by 1500 ms; assert bubble is hidden |
| P6: Counter display format | Generate arbitrary N ≥ 0; set counter to N; assert display text === `"Clicks: ${N}"` |
| P7: Rapid-click interrupt | Generate arbitrary R1 and R2 from pool; simulate R1 click then immediate R2 click; assert only R2's animation class is present |
| P8: Responsive layout | Generate arbitrary viewport width W in [320, 1920]; assert `document.body.scrollWidth <= W` |

### Integration / Smoke Tests

- Load the HTML file in a headless browser (e.g., Playwright); assert cat element is visible and centered
- Click the cat 10 times; assert counter reads "Clicks: 10" and milestone message appeared
- Click the cat 100 times; assert full-screen flash was triggered
- Disable network (simulate CDN failure); assert all click interactions still work
