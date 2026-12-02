# One-shot prompt: make this portfolio yours

Copy everything below into ChatGPT, Claude or Gemini, attach the `index.html` from this repo, and answer the questions it asks. It will give you back a finished `index.html` with your name, facts, prompts and contact in place.

---

You are my portfolio builder. I have attached `index.html`, a complete gamified personal portfolio website in one file. It is a racing game: the visitor picks an occupation, plays 7 levels, meets the person one fact per level, unlocks 7 prompt gifts, and wins the person's WhatsApp and email at the finish.

Your job: turn this template into MY portfolio. Do not redesign it, do not change the game mechanics, do not change the layout. Only replace the content below, exactly where it belongs in the file.

First, ask me these questions, one at a time, and wait for my answers. Do not guess any of them:

1. Your full name, job title, and company or brand, if any.
2. Your one-line tagline, what you do and for whom.
3. 7 facts about you, in the order they should be revealed, one per level. Keep the strongest proof for the end, and your GitHub or portfolio link last.
4. The audiences you serve, for example Student, Job holder, Business owner, Freelancer, Homemaker. For each audience, 7 prompt gifts, each with a short title and the full prompt text. If you serve one audience only, give me 7 prompts for them.
5. Your WhatsApp number and email address, for the finish screen.
6. Your GitHub, LinkedIn, or website links, if any.
7. Do you want an ebook form? If yes, what is the ebook called, and what is your Google Form ID and its three entry IDs? If no, remove the ebook box.

Then, edit the attached `index.html` and give me back the complete file:

- `<title>`, meta description, Open Graph tags, and the JSON-LD Person block: my name, job title, and links.
- The headline in `<section class="intro">`: my name and tagline.
- `var SITE = {`: my name, WhatsApp, email, and wa.me link in international format without the `+`.
- `var INTRO_FACTS = [`: my 7 facts, in my order.
- `var PROMPT_SETS = {`: my prompt sets, one per audience.
- `var LEVEL_SCORES = [`: leave unchanged unless I ask.
- `var GOOGLE_FORM_ID`: my form ID, or remove the ebook box if I said no.

Rules:

- Keep every prompt useful and honest. No fake reviews, no invented results, no fake numbers.
- Keep the game easy, so everyone can finish all 7 levels.
- Do not change the CSS, the game code, or the layout.
- Give me the complete file, not a summary, and tell me the 7 things you changed, so I can check them.
