# Getting started

Build and publish your own gamified portfolio in about 30 minutes.

## 1. Get the template

```bash
git clone https://github.com/farhanhabibfaraz/gamified-portfolio.git my-portfolio
cd my-portfolio
```

Or fork it on GitHub and clone your fork.

## 2. Play the example first

Open `index.html` in a browser, or serve it locally:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. Play all 7 levels once, about 3 minutes. Notice the order: occupation first, then one fact per level, then the contact at the finish. That order is the whole idea.

## 3. Make it yours

You have two ways. Pick one.

### Way A, one AI prompt (easiest)

1. Open [prompts/one-shot-prompt.md](../prompts/one-shot-prompt.md).
2. Copy it into ChatGPT, Claude or Gemini.
3. Attach `index.html` to the same chat.
4. Answer its questions: your name, job, 7 facts, 7 prompts, contact.
5. It gives you a finished `index.html`. Replace the file with it, then check the game once.

### Way B, 7 edits by hand

Open `index.html` and change these, in order:

1. `<title>` and the meta tags below it, your name and tagline.
2. The headline in `<section class="intro">`.
3. `var SITE = {`, your name, WhatsApp and email.
4. `var INTRO_FACTS = [`, your 7 facts, in reveal order.
5. `var PROMPT_SETS = {`, your prompt gifts.
6. `var LEVEL_SCORES = [`, how long each level lasts.
7. `var GOOGLE_FORM_ID = '...'`, only if you want the ebook form.

Every edit, with the exact text to search for, is in [CUSTOMIZE.md](CUSTOMIZE.md).

## 4. Test it

- Play all 7 levels on a desktop and on a phone.
- Check that each level reveals the right fact and unlocks the right prompt.
- Check that the finish screen shows YOUR contact, not Faraz's.
- Check that locked prompts stay locked until won.

## 5. Publish free on GitHub Pages

1. Push to GitHub.
2. Go to Settings, Pages, Source, **GitHub Actions**.
3. The workflow in `.github/workflows/pages.yml` deploys it.
4. Your site is live at `https://<your-username>.github.io/gamified-portfolio/`.

If the deploy fails with "Get Pages site failed", the Pages source is not set to GitHub Actions yet. Set it, then re-run the workflow.
