# Your Build Week 01 test and improvement

| TEST | Expected | Actual | Fix | Retest
|Keyboard | Visible focus and logical order | Skip link appears on first tab; focus ring (#f4b942) is clearly visible on input and button in top-to-bottom order | noe required | PASS
| 375px width | No horizontal scrolling | No horizontal overflow; .panel padding reduces to 1rem and buttom expands to 100% width for easy thumb tapping. | Constrained text input max-width so it fits comfortably inside the panel on narrow screens | PASS
| State / Message | Clear and not colour-only | Error and success states use both left border accents and explicit text headings ("Error; Postcode not recognised") | Added reole="alert" and a bold "Error:" prefix so screen readers and colour-blind users immediately identify issues


## Monday explanation
- Problem: Residents miss bin collections because local council schedules are hard to check quickly on mobile devices
- Decision: built a single-screen postcode lookup with 0 account creation and high-contrast focus states so users get an answer in seconds
- Failure state: Include an explicit error panel with and "Error:" text prefix and example format rather than relying on red borders alone
- Test: Tested keyboard-only navigation (Tab order and :focus-visible outlines) and mobile viewport wrapping at 375px width
- Next improvement: Add interactive SQL validation and an "Add to calendar" reminder button on the success state
