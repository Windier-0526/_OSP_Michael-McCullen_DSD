# Week 01 UI spike test log

| Test | Expected result | Actual result | Fix | Retest result |
|---|---|---|---|---|
| Keyboard Tab / Shift+Tab | Visible focus in sensible order | Focus moves from skip-link -> nav -> back link -> inputs -> buttons with a hign-contrast fold outline (--focus) | none required (:focus-visible works cleanly) | PASS |
| 375px browser width | One column; no horizontal scrolling | header links and form buttons stack vertically into one column; inputs stay within viewports | none required (@media(max-width:600px) handles reflow) | PASS |
| 200% zoom | Readable and operable; no overlap | text scales proportionally; .page-shell adjusts width smoothly without overlapping boxes | added line-height:1.3 to h1 so wrapped headings do not touch | PASS |
| Labels | Purpose stays clear after typing | visible <label> elements remain above each field rather than disapearing like place holders | none required | PASS |
| Error/status | Specific text; not colour-only | error summary uses bold text a thick border and an anchor link pointing directly to #plan-name | added aria-invalid="true" to the input field for assistive tech | PASS |

## One improvement
- Problem found: At 200% zoom on narrow screens long <h1> headings can wrap tightly, and users only rely on the top error box to know which field failed
- Change made: added aria-invalid="true" to the invalid <input> and ensured .error-summary links directly to ~plan-name
- Why it improved quality: screen readers users immediately hear that the field is invalid when tabbing into it and keyboard users can jump straight from the error message to the brocken field
- Evidence filename: screenshot-week01-error-state.png
