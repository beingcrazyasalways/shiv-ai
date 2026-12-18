# Contributing to Shiv AI

Thanks for your interest in Shiv AI — Suryansh Thakur's animated virtual twin.

## Ground rules

- **Truth first.** Shiv's knowledge base contains only verified facts about
  Suryansh. Never add invented credentials, employers, metrics or quotes.
  If a fact cannot be sourced from his CV or portfolio, it does not go in.
- **Voice and likeness are personal.** The voice clips, character artwork and
  likeness are © Suryansh Thakur and are not licensed for reuse (see NOTICE).
  Contributions must not add synthetic voice clones or imitation artwork.
- **Bilingual parity.** Any user-facing string needs both English and
  Japanese versions. Japanese copy should be natural, polite Japanese —
  flag uncertain translations in your PR description.
- **No tracking, no backend creep.** The app is a static site with a strict
  CSP (`script-src 'self'`). Changes must not add analytics, external
  scripts or network calls beyond the documented AI fallback proxy.

## Running locally

Serve the folder with any static server, e.g. `python3 -m http.server`,
then open the Shiv page. Check both themes (dark/light), both languages
(EN/日本語), and a narrow mobile viewport before submitting.

## Pull requests

- One change per PR, with a clear description of what and why.
- Include screenshots for visual changes (desktop + mobile).
- Confirm: no console errors, reduced-motion fallback still works,
  keyboard path intact.

## Reporting issues

Open an issue with the page URL, browser/device, language and theme, and
the exact question you asked Shiv if the problem is an answer.
