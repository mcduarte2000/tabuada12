# Iteration 9 — Remove the four hardest facts and shrink the mascot picker

* Status: completed
* Period: 2026-12-01
* Shipped in: v1.9.0

The level 2 to 6 pool asked 121 facts, including `11 x 11`, `11 x 12`,
`12 x 11` and `12 x 12`. The four facts with both factors above ten are the
slowest to answer by memory and the least useful in practice, and the request
was to take them out of the game. The same session asked for the mascot picker
to stop hiding half its choices behind a horizontal swipe, which meant cutting
the set from thirty to twenty so that all of them fit on one screen.

## Summary

| Metric | Value |
| --- | --- |
| User stories | 2 (US-33, US-34) |
| EARS requirements | 6 |
| Gherkin scenarios | 6 |
| Facts in the level 2-6 pool | 121 → 117 |
| Largest product asked | 144 → 120 |
| Mascots offered | 30 → 20, in 4 rows of 5 |
| Verified by | static checks, 200000 draws per level, headless Chrome at 320x568, 390x844 and 440x900 |

## Scope

### In scope

- Stop asking `11 x 11`, `11 x 12`, `12 x 11` and `12 x 12`.
- Keep the documented fact count equal to the real pool.
- Keep the confirm key working as before: the largest answer is now `120`, so
  three digits are still reachable.

### Out of scope

- Removing the rest of the tables of 11 and 12. `11 x 2` to `11 x 10` and
  `12 x 2` to `12 x 10` are still asked.
- Deleting stored progress for the four facts. Those entries stay in
  `localStorage` and are simply never selected.
- Changing any other level, timing or rule.

---

## US-33 — Practise without the four hardest facts

**User story**

> As a parent, I want questions such as `11 x 12` kept out of the game, so that
> practice stays concentrated on the facts that are worth memorising.

### Requirements

**R33.1 (ubiquitous)** The fact selection shall exclude `11 x 11`, `11 x 12`,
`12 x 11` and `12 x 12` at every level.

**R33.2 (state-driven)** While the level defines a fact range, the selectable
pool shall be that range minus the excluded facts: 100 facts at level 1 and 117
from level 2 to level 6.

**R33.3 (unwanted behaviour)** If `docs/levels.md` states a fact count that
differs from the pool the selector builds, then the regression suite shall fail.

### Acceptance criteria

```gherkin
Feature: Excluded facts

  Scenario: The four facts never appear
    Given a child plays at level 6 for many questions
    Then no question is 11 x 11, 11 x 12, 12 x 11 or 12 x 12
    And the largest product shown is 120

  Scenario: The pool keeps the rest of the tables of 11 and 12
    Given a child plays at level 6
    Then questions such as 11 x 4 and 12 x 7 still appear

  Scenario: The documented count follows the code
    Given the exclusions in app.js and the count in docs/levels.md disagree
    When the regression suite runs
    Then it fails on the fact count check
```

---

## US-34 — Choose a mascot without swiping

**User story**

> As a child, I want to see every mascot at once, so that I can pick the one I
> like straight away instead of hunting for it along a row.

### Requirements

**R34.1 (ubiquitous)** The mascot picker shall show twenty mascots in four rows
of five, all visible without scrolling the grid.

**R34.2 (state-driven)** While the app runs at 320x568 or larger, the setup step
shall fit the viewport with the play button visible, including when the longest
greeting is shown.

**R34.3 (unwanted behaviour)** If a mascot name is truncated, then the picker
shall instead wrap the name, so that no mascot is identified by an ellipsis.

**R34.4 (ubiquitous)** The mascot list in `mascots.js`, the phrases in
`content.json` and the precache list in `sw.js` shall name the same twenty
mascots in the same order.

### Acceptance criteria

```gherkin
Feature: Mascot picker

  Scenario: Every mascot is visible at once
    Given a child opens the mascot step on a 320 pixel wide phone
    Then twenty mascots appear in four rows of five
    And the grid does not scroll in any direction

  Scenario: The setup fits a small phone
    Given the child has picked the mascot with the longest greeting
    Then the play button is still on screen without scrolling

  Scenario: The lists stay in step
    Given a mascot is added to mascots.js only
    When the regression suite runs
    Then it fails on the list agreement check
```

---

## What changed

| File | Change |
| --- | --- |
| `app.js` | `EXCLUDED_FACTS` in the constant block; `chooseFact()` skips a fact whose key is listed |
| `docs/levels.md` | the pool is 117 facts, the largest product is 120, and the exclusion is explained |
| `tests/regression.js` | two static checks: the four facts are out of the pool, and the documented count matches it |
| `docs/tests/README.md` | the two checks and the regressions they prevent |
| `docs/architecture/*` | the quality tree no longer claims every fact up to 12 x 12 can appear; the module map lists `EXCLUDED_FACTS` |
| `mascots.js`, `content.json`, `sw.js` | the first twenty mascots only; the other ten removed from all three lists |
| `index.html`, `app.js`, `styles.css` | the carousel replaced by a fixed five-by-four grid; eight carousel functions deleted |
| `assets/mascots/fluent/` | ten SVGs deleted; `LICENSE` notices reduced to the twenty shipped |
| `assets/screenshot-*.png`, `manifest.webmanifest` | install screenshots redrawn at 780x1688, and the declared size corrected to match |
| `sw.js` | `VERSION` bumped, because `app.js` and the screenshots are precached |

## Verification

Measurement over 200000 draws per level, using the real `chooseFact()` and
`factWeight()` extracted from `app.js`:

| Level | Distinct facts seen | Expected pool | Draws matching an excluded fact | Largest product |
| --- | --- | --- | --- | --- |
| 1 | 100 | 100 | 0 | 100 |
| 2 | 117 | 117 | 0 | 120 |
| 3 | 117 | 117 | 0 | 120 |
| 4 | 117 | 117 | 0 | 120 |
| 5 | 117 | 117 | 0 | 120 |
| 6 | 117 | 117 | 0 | 120 |

Layout measured in headless Chrome at a true 320, 390 and 440 pixel viewport,
with the longest greeting forced into the coach bubble:

| Viewport | Cells | Rows x columns | Grid height | Page fits | Play button visible |
| --- | --- | --- | --- | --- | --- |
| 320x568 | 20 | 4 x 5 | 207 | yes | yes |
| 390x844 | 20 | 4 x 5 | 278 | yes | yes |
| 440x900 | 20 | 4 x 5 | 280 | yes | yes |

Worst-case finding: with the longest greeting and the first grid sizing, the
320x568 step overflowed by 44 pixels and pushed the play button off screen. The
compact breakpoint was tightened (avatar 30 px, tighter cell padding, smaller
coach bubble) until the page measured exactly 568 with the button at 521.

The install screenshots were regenerated from the app itself at 390x844 with a
device scale factor of 2, which yields the 780x1688 pixels the manifest declares.

```sh
node tests/regression.js          # 98 passed, 0 failed (static only, no Playwright)
python3 tests/validate-docs.py .  # 33 passed, 1 failed, 34 checks
```

Both new checks were made to fail on purpose before being trusted: the fact
check failed while `EXCLUDED_FACTS` was missing, and the count check failed when
`docs/levels.md` was edited back to 121 facts.

## Known gaps

- The browser half of the suite did not run: Playwright is not installed in the
  environment where this change was made. Fact selection was verified through the
  extracted functions, and the four facts were confirmed absent across 1.2 million
  draws. The grid was verified by measuring it in headless Chrome at three
  viewports, not by the suite.
- No physical phone was used. The 320x568 measurement is the tightest supported
  width, but a real Android device with an enlarged system font is still the
  authority for R34.2.
- A child whose stored profile names one of the ten removed mascots lands on the
  mascot step with nothing selected and picks again; the old choice is not
  silently swapped for another animal.
- The `.DS_Store` files under `docs/` fail the naming check. They are ignored by
  git and belong to Finder, not to the project.
- A stored progress entry for one of the four facts stays in storage until it
  expires with the 24-hour progress TTL. It cannot influence selection, because
  the fact is never a candidate.

## Estado ao fechar

Complete in v1.9.0. Both changes are implemented, documented and measured, and
the version number agrees across `app.js`, `index.html` and `CHANGELOG.md`.

Open items carried forward: the browser half of the suite still needs Playwright
on CI to run, and R34.2 deserves one pass on a physical phone with the
accessibility font size raised, since the 320x568 measurement was taken with the
default font.
