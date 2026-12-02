<p align="center"><img src="assets/banner-1280x640.png" alt="Gamified Portfolio, play the game, meet the person, collect the prompts" width="100%"></p>

# Gamified Portfolio

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![No build step](https://img.shields.io/badge/Build-None%20%E2%80%A2%20one%20HTML%20file-brightgreen.svg)](#what-you-get)
[![GitHub Pages](https://img.shields.io/badge/Hosting-GitHub%20Pages%20free-blue.svg)](docs/GETTING_STARTED.md)
[![Format: game](https://img.shields.io/badge/Game-7%20levels%20%E2%80%A2%207%20prompt%20gifts-red.svg)](#how-it-works)

**A personal website that is a game, not a CV. Visitors play 7 levels, meet you one fact at a time, and unlock 7 copyable prompt gifts. Finish the drive and they win your contact.**

No boring CV site. No template that looks like everyone else's. One HTML file, no build step, no framework, no server, free on GitHub Pages.

> Built from a real site: [Prompt Racer](https://farhanhabibfaraz.github.io/prompt-racer/), the personal website of Mohammad Farhan Habib Faraz, Senior Prompt Engineer and Prompt Team Lead at PowerinAI. That site is the live example in this repo. This template is the same game, packaged so anyone can make it theirs in one shot.

---

## Contents

- [What you get](#what-you-get)
- [How it works](#how-it-works)
- [Make it yours in 7 edits](#make-it-yours-in-7-edits)
- [Make it yours with one AI prompt](#make-it-yours-with-one-ai-prompt)
- [Live demo](#live-demo)
- [Why a game beats a CV](#why-a-game-beats-a-cv)
- [Features](#features)
- [Folder structure](#folder-structure)
- [SEO, AEO and GEO](#seo-aeo-and-geo)
- [Deploy free on GitHub Pages](#deploy-free-on-github-pages)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Contributing](#contributing)
- [License](#license)

---

## What you get

| You give it | You get back |
|---|---|
| Your name, job, 7 facts about you | A playable racing game that reveals you one level at a time |
| 7 prompts per audience, or 1 set for everyone | A prompt library where each prompt unlocks only when its level is finished |
| Your WhatsApp and email | A final prize: finish all 7 levels and your contact is unlocked |
| Nothing else | One self-contained `index.html`, yours forever, hosted free |

## How it works

```
Visitor arrives ──▶ Picks an occupation ──▶ The 7 prompts change to match them
                          │
                    Plays Level 1 ──▶ Fact 1 about you is revealed
                          │           Prompt 1 unlocks in the library
                    Plays Level 2 ──▶ Fact 2, Prompt 2
                          │
                          ▼
                    Level 7 finished ──▶ Your WhatsApp and email unlock
```

1. **Occupation gate.** The site opens blurred and asks "What's your occupation?" Student, Job holder, Business owner, Freelancer / Creator, Homemaker, Murobbi. The 7 prompt gifts change to match the answer. Delete the gate and the occupations if you want one set for everyone.
2. **The game.** A short, easy drive. Arrow keys or swipe, Space for a boost. Gather prompt tokens, avoid traffic, watch out for fake info. Easy on purpose, so everyone can finish.
3. **One fact per level.** Each level you finish pauses the game and shows a two-sided card: left, a fact about you, right, the title of the prompt gift you just won. Your intro is revealed gradually, never all at once.
4. **The prompt library.** Below the game, 7 prompt cards. Locked ones show only the title. Finished ones open to the full prompt with a copy button, ready for ChatGPT, Claude or Gemini.
5. **The final prize.** Finish all 7 levels and the visitor wins your contact: WhatsApp number and email, with a WhatsApp chat button. Your contact is never shown before the finish.

## Make it yours in 7 edits

Open `index.html`. Everything is in that one file. Change these 7 places, nothing else is required:

| # | What to change | Where to find it |
|---|---|---|
| 1 | Title and meta tags | `<title>` and the meta tags right below it |
| 2 | Headline | `<section class="intro">`, "Play the game, meet Faraz" |
| 3 | Your contact | `var SITE = {`, just below `<script>`, name, WhatsApp, email |
| 4 | 7 facts about you | `var INTRO_FACTS = [`, one per level, in the order you want them revealed |
| 5 | 7 prompt gifts | `var PROMPT_SETS = {`, one set per occupation, or delete the ones you do not need |
| 6 | Level length | `var LEVEL_SCORES = [`, more points means a longer level |
| 7 | Ebook form (optional) | `var GOOGLE_FORM_ID = '...'`, or delete the ebook box and the form will not show |

Full step-by-step, with the exact text to search for: [docs/GETTING_STARTED.md](docs/GETTING_STARTED.md) and [docs/CUSTOMIZE.md](docs/CUSTOMIZE.md).

## Make it yours with one AI prompt

Do not want to edit by hand? Paste [prompts/one-shot-prompt.md](prompts/one-shot-prompt.md) into ChatGPT, Claude or Gemini, attach this repo's `index.html`, and answer its questions. It reads the file, asks for your name, job, 7 facts, 7 prompts and contact, then gives you back a finished `index.html` with everything replaced. One shot.

```
Paste the one-shot prompt into any AI chat, attach index.html, and answer:
- Your name, job title, and one-line tagline
- 7 facts about you, in the order they should be revealed
- 7 prompt gifts, or one set per audience you serve
- Your WhatsApp number and email
- Your photo, if you want one on the page
```

## Live demo

The live example is Faraz's own site, built from this exact file:

**[farhanhabibfaraz.github.io/prompt-racer](https://farhanhabibfaraz.github.io/prompt-racer/)**

Play it once before you customize anything. It takes about 3 minutes to finish all 7 levels.

## Why a game beats a CV

A CV lists jobs. A portfolio shows what changed because of you. A game does both, and the visitor remembers it, because they played it.

- **Nobody reads a CV site.** Everyone finishes a 3-minute game.
- **Your story arrives in order.** Profession first, skills second, proof third, contact last. A CV dumps it all at once.
- **The visitor earns your contact.** Finishing 7 levels is a small investment, and people value what they earn.
- **The prompts prove your skill.** If you sell prompts, writing, or AI work, the gifts are the portfolio.
- **It is discoverable.** One page, one name, structured data, so people and LLMs can find you by name. See [SEO, AEO and GEO](#seo-aeo-and-geo).

## Features

- **One file.** `index.html` is the whole site. No build, no framework, no server, no monthly fee.
- **Occupation-matched prompts.** 6 audiences, 7 prompts each, 42 prompts in the example. Change the audiences to yours, or use one set.
- **Gradual reveal.** Intro facts appear one per level, with a pop animation and depth, never as locked boxes.
- **Copyable prompt library.** Full prompts folded away, one click to copy, locked ones stay locked until won.
- **Ebook form (optional).** Name, WhatsApp and email, sent to a Google Form, so you can email your ebook automatically. See [docs/CUSTOMIZE.md](docs/CUSTOMIZE.md).
- **Mobile first.** Touch controls, swipe, big tap targets, works on a cheap phone.
- **Light and dark.** Follows the visitor's system theme.
- **Accessible.** Keyboard playable, labelled controls, reduced-motion friendly where it matters.

## Folder structure

```
gamified-portfolio/
├── index.html               ← the whole site, one file, make it yours here
├── assets/
│   └── banner-1280x640.png  ← repo banner and social preview image
├── docs/
│   ├── GETTING_STARTED.md   ← build and publish your version, step by step
│   ├── CUSTOMIZE.md         ← every edit, with exact search strings
│   └── FARAZ_EXAMPLE.md     ← what the live example site contains
├── prompts/
│   ├── one-shot-prompt.md   ← paste into any AI chat, get your version back
│   └── brief-template.md    ← the 10 answers the AI needs from you
├── llms.txt                 ← for LLMs, what this site is
├── robots.txt
├── sitemap.xml
└── .github/workflows/pages.yml  ← deploys the site to GitHub Pages
```

## SEO, AEO and GEO

So people and LLMs can find you by name:

- **SEO:** title, meta description, Open Graph and Twitter cards, semantic HTML, sitemap, robots.txt.
- **AEO:** the page answers, in plain words, who you are, what you do, and how to contact you, so answer engines can quote it.
- **GEO:** JSON-LD `Person` schema in the `<head>`, plus `llms.txt`, so LLMs can read who you are without guessing.

Change the name, job title and links in the JSON-LD block when you make it yours. It sits right under the `<title>`.

## Deploy free on GitHub Pages

1. Fork or clone this repo.
2. Make your 7 edits in `index.html`.
3. Push to GitHub.
4. Go to Settings, Pages, Source, **GitHub Actions**. The workflow in `.github/workflows/pages.yml` deploys it.
5. Your site is live at `https://<your-username>.github.io/gamified-portfolio/`.

No domain needed. No server. No cost.

## Troubleshooting

| Problem | Fix |
|---|---|
| The game does not start | Open the browser console. The most common cause is a missing comma in `INTRO_FACTS` or `PROMPT_SETS` after an edit. |
| A prompt never unlocks | Check `LEVEL_SCORES`. A level unlocks when the score passes its threshold. |
| The finish screen shows the old contact | You changed the headline but not `var SITE`. That is the only place the finish contact comes from. |
| The ebook form says it is not ready | `GOOGLE_FORM_ID` is still the example value, or empty. Follow [docs/CUSTOMIZE.md](docs/CUSTOMIZE.md), or delete the ebook box. |
| Pages deploy fails | Settings, Pages, Source must be **GitHub Actions**, not "Deploy from a branch". |

## FAQ

**Is this a game engine?**
No. It is a personal website with a game inside it. The game is about 300 lines of canvas code in the same file, and it is deliberately simple.

**Can I use it for a job, not prompts?**
Yes. Replace the prompt gifts with anything your visitor should win: your best projects, case studies, testimonials, or a CV download. The unlock mechanic stays the same.

**Can I remove the occupations?**
Yes. Delete the occupation gate and set one prompt set as the default. [docs/CUSTOMIZE.md](docs/CUSTOMIZE.md) shows how.

**Can I add my photo?**
Yes. Add it to `assets/`, and link it in the intro section. Keep it under 200 KB so the page stays fast.

**Do I need to know code?**
No, for the 7 edits. Yes, only if you want to change the game itself. The one-shot prompt does the edits for you.

## Contributing

Contributions are welcome: new themes, new occupation sets, translations, accessibility fixes, and better game mechanics. Keep one change per pull request, and test the game end to end before you send it, all 7 levels, on a phone and on a desktop.

## License

Code: MIT. See [LICENSE](LICENSE).
The example content, Faraz's facts, prompts and ebook, belongs to its author.

Created by **Farhan Habib Faraz**, Senior Prompt Engineer, Prompt Team Lead at PowerinAI, Generative AI Trainer, and creator of **Filebondi**, a documentary film project. Live example: [Prompt Racer](https://farhanhabibfaraz.github.io/prompt-racer/).
