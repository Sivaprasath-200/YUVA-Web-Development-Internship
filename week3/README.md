# Week 3: Add JavaScript

## Overview
Added interactive JavaScript functionality for the portfolio built in the [YuvaIntern](https://yuvaintern.com/) Web Development Winter Internship (20-Dec-2026 to 17-Jan-2027).

## Reference
- MDN Web Docs: JavaScript first steps (https://developer.mozilla.org/en-US/docs/Learn/JavaScript/First_steps)

## Variables, Functions, and Events
Variables store values in memory (such as `const` or `let` references to DOM elements and theme state). Functions group reusable logic into named or arrow blocks so the same checks or UI updates can run on demand. Events are browser signals—such as `click`, `submit`, or `scroll`—that trigger event listeners to respond to user actions dynamically.

## Features Implemented
1. **Dark / Light Mode Toggle:** Switches a theme class on `document.body` and updates button state on click.
2. **Contact Form Email Validation:** Intercepts `submit`, checks for empty or malformed email addresses, and displays an inline error message before sending.
3. **Back-to-Top Button:** Listens to `scroll` events to show the button past a vertical threshold and smoothly scrolls back to the top on click.

## Deliverables
- `script.js` (or inline/linked JS for the three features)
- Report: 2–3 page `.doc`/`.docx` with JS code, 2–3 line logic notes, and working screenshots
