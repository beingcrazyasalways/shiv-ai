# Shiv AI — the Virtual Suryansh

[![Live demo](https://img.shields.io/badge/Live%20demo-Open%20now-E9A13B?style=flat-square)](https://beingcrazyasalways.github.io/Suryansh-Portfolio/shiv.html) [![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE) ![Last commit](https://img.shields.io/github/last-commit/beingcrazyasalways/shiv-ai?style=flat-square)


**Shiv AI** is a standalone web app: an animated virtual twin of **Suryansh Thakur** ("Shiv" is his pet name) that answers questions about his skills, projects, experience and availability — by text or voice, in English and Japanese.

**Live app:** https://beingcrazyasalways.github.io/Suryansh-Portfolio/shiv.html
**Portfolio:** https://beingcrazyasalways.github.io/Suryansh-Portfolio/

![Shiv AI animation](screenshots/preview-animated.gif)

## What it does

- **Animated character** — Shiv idles, blinks, waves, presents, counts, thinks, celebrates, listens and speaks. The animation is built from Suryansh's own GIF artwork: frames were cut out, aligned to a common anchor, and in-between frames generated for smooth ~24 fps motion.
- **His real voice** — answers play Suryansh's own recorded voice clips (34 clips), never synthetic TTS. Lip-sync is driven by per-clip amplitude envelopes so the mouth tracks the speech.
- **Honest brain** — a scripted knowledge base (95 intents) built only from verified CV facts. Shiv never invents credentials; unrecorded answers are shown as text with a gesture instead of fake speech.
- **Hiring flow** — recruiters can ask screening questions and reach the real Suryansh in one tap (call / WhatsApp / email).
- **Bilingual** — full English / Japanese UI. Japanese mode is text-only until Japanese voice clips are recorded.
- **Homepage companion** — the same engine embeds in the portfolio homepage as a silent companion that roams between sections and opens the full app on tap.

## Screenshots

| App (mobile) | Speaking |
|---|---|
| ![Mobile](screenshots/preview-app-mobile.png) | ![Speaking](screenshots/preview-app-speak.png) |

## How it works

- Sprite-state animation engine (`shiv-engine.js`): per-state WebP sprite strips + `manifest.json` (frames, fps, anchors, bridges), canvas renderer, reduced-motion static fallback, lazy state loading.
- States: idle, wave, present, count, think, thumbsup, celebrate, hop, speak, listen (+ blink and mouth overlays).
- Voice: recorded MP3 clips + `envelopes.json` amplitude data for lip-sync; WebAudio unlock on first interaction.
- Knowledge base: intent matching with gesture mapping — every answer is paired with a matching gesture.
- Static site: HTML/CSS/vanilla JS on GitHub Pages. No backend, no tracking, CSP-hardened (`script-src 'self'`).

## Honest scope

Shiv AI is **not** a general-purpose LLM. It is a scripted, voice-first portfolio assistant: fast, predictable, and truthful by construction. A legacy 3D model (`shiv.glb`) from an earlier iteration is kept in the project history; the live app uses the GIF-sprite rig.

## About Suryansh

B.Tech CSE (Cyber Security), Lovely Professional University (2026). Tech Support Executive at Kochar Tech; front-end web, AI automation, SEO/GEO and cyber security. Based in Delhi NCR, open to tech roles in Noida / Gurgaon / Delhi.

- Portfolio: https://beingcrazyasalways.github.io/Suryansh-Portfolio/
- GitHub: https://github.com/beingcrazyasalways
- LinkedIn: https://www.linkedin.com/in/suryanshthakur1811
- Email: suryanshthakurwk@gmail.com

## Licence

Code: [MIT](LICENSE). Voice recordings, likeness and character artwork remain © Suryansh Thakur and are not licensed for reuse — see [NOTICE](NOTICE).
