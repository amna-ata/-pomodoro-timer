# ANSWERS.md

## 1. How to run

No install required. Open `index.html` in any modern browser directly:

```bash
open index.html       # macOS
xdg-open index.html   # Linux
start index.html      # Windows
```

If you want a dev server:

```bash
npx serve .
```

Then visit `http://localhost:3000`. No npm install needed beyond npx resolving `serve` on first run.

---

## 2. Stack & Design Choices

**Stack:** Vanilla HTML, CSS, and JavaScript — no framework, no build step, single file.

I picked this because the app has no real state management complexity — it's a countdown with two modes and a persisted list. Reaching for React here would add tooling overhead without any meaningful benefit. A single `index.html` also makes sharing and deployment trivial.

**Decision 1 — The progress bar as a draining top border rather than a ring.**

A lot of Pomodoro timers use a circular progress ring around the countdown. I went against that intentionally. The full-width bar at the top of the card works with how we read left-to-right, making the "running out" feeling more visceral — you watch it shrink toward nothing. It also frees the center of the card for the only thing that matters: the time. A ring would have competed with the number for attention. The progress bar is that thin line at the very top of `.timer-card`.

**Decision 2 — The countdown uses a display serif (Fraunces) at ~7rem instead of a monospace font.**

Monospace is the obvious choice for a timer because digits don't shift width. But monospace at display size looks mechanical and cold — fine for a terminal, not great for something you're supposed to stare at for 25 minutes. Fraunces at large size has just enough personality that it feels designed rather than default. To solve the width-shifting problem I kept the container centered and fixed-width, so the layout doesn't jump as digits change. The big number lives in `.countdown`.

---

## 3. Responsive & Accessibility

**Responsive behavior:**

On a 360px phone, the timer card fills nearly the full viewport width with tighter internal padding (`1.25rem` sides). The countdown font is clamped with `clamp(4.5rem, 18vw, 7rem)` so it scales down naturally without breaking layout. The settings inputs go from comfortable to compact but stay usable with fat thumbs — they're 100% width within their flex columns. On a 1440px laptop everything tops out at `520px` max-width and sits centered; there's no point spreading a timer wall-to-wall on a wide screen, the whitespace is intentional.

**Accessibility — what I handled:**

Keyboard navigation works fully: Space toggles start/pause, R resets, and Tab cycles through all interactive elements with visible focus rings (`outline: 2px solid var(--focus-clr)` on `:focus-visible`). The mode tabs use proper `role="tablist"` / `role="tab"` / `aria-selected` attributes. The timer card has `aria-live="polite"` so screen readers announce state changes without interrupting. The countdown itself has an `aria-label="Time remaining"` so it reads as something meaningful rather than just "25:00". Color contrast for all text against the dark surface clears WCAG AA.

**Accessibility — what I knowingly skipped:**

I didn't add a visual alternative to the audio cue for the cycle end — there's a brief screen flash, but no persistent banner saying "break started" or similar. Someone who is both deaf and not looking at the screen at the exact moment of transition might miss it. Fixing this properly would mean a more durable modal or notification, which felt like scope creep for this task. The flash was a reasonable middle ground for now.

---

## 4. AI Usage

I used Claude (Anthropic) during this build in a few specific ways:

**Web Audio API tone generation:** I asked for a way to play a short chime without bundling an audio file. It gave me a working oscillator chain using `AudioContext`. The original output used a single oscillator. I changed it to play a sequence of 2–3 notes at staggered start times (`ctx.currentTime + i * 0.18`) because a single beep felt abrupt and unpleasant — the ascending tones for focus-end and descending for break-end add a small but meaningful distinction between the two events.

**CSS progress bar approach:** I asked about ways to show time-draining progress. The initial suggestion was a separate `<div>` element positioned absolutely inside the card. I moved it to a `::before` pseudo-element driven by a CSS custom property (`--progress`) instead, because it removed the need for a JS DOM reference just to update width, and kept the markup cleaner. The timer JS just does `timerCard.style.setProperty('--progress', remaining / totalSecs)` and the CSS handles the visual.

**localStorage date-keying:** Asked for a pattern to store history that auto-clears on a new day. The suggestion used a timestamp and compared midnight boundaries. I simplified it to just storing the ISO date string (`YYYY-MM-DD`) as a key and checking equality — same effect, much less code.

---

## 5. Honest Gap

The settings inputs (focus/break duration) only apply on the *next* reset — they won't change a running timer mid-session, by design, since changing duration mid-countdown is confusing. But there's no tooltip or label explaining this to the user. If you change the focus input while a timer is running, nothing visibly happens, and that's a small but real UX confusion.

With another day I'd add a subtle inline note that appears when you edit an input during a running session — something like "applies on next reset" fading in next to the field. Five lines of JS, one CSS transition, and it would make the behavior explicit without cluttering the idle state.
