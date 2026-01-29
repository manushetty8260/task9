# Registration Form — Client-side Validation

Simple registration demo implementing robust client-side validation using JavaScript.

## Files
- [index.html](index.html) — single-file demo with HTML, CSS, and JS.

## Features
- Custom validation (HTML `novalidate`) using JavaScript and regular expressions
- Field-level error messages shown inline (no alerts)
- Real-time validation on `keyup` and `blur`
- Password strength meter and clear feedback
- Reusable validator functions and centralized state handling
- Prevents form submission until all validations pass (`event.preventDefault()`)

## How to run
Open [index.html](index.html) in a browser (double-click or serve with a static server).

## Interview Q/A (short)
- Client-side vs server-side validation: Client-side runs in the browser for faster UX and instant feedback; server-side runs on the server and is authoritative for security. Always validate on the server too.
- Why use regular expressions? For concise pattern checks (e.g., email format, password composition).
- What is `preventDefault()`? A DOM method to stop default browser behavior (used to stop form submission while validating).
- How to improve UX in forms? Inline errors, real-time checks, helpful error text, and progressive disclosure of requirements.
- Common validation mistakes: relying solely on client validation, unclear error messages, not handling edge cases, poor accessibility.

## Suggestions to make it unique
- Add progressive profiling (ask minimal fields first, then more later).
- Add accessible ARIA announcements for errors.
- Integrate zxcvbn for a more advanced password strength meter.

## Submission
Create a new GitHub repo, add these files, include a short description, and push.

---
Generated: Client-side validation demo
