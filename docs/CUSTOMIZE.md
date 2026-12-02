# Customize

Every edit in `index.html`, with the exact text to search for. Search in your editor with Ctrl+F or Cmd+F.

## 1. Title and meta tags

Search: `<title>Prompt Racer`

Change the title, the `description` meta tag, and the Open Graph tags below it. Then change the JSON-LD block right under the title: `name`, `jobTitle`, `worksFor`, `url`, and the `sameAs` links. That block is what LLMs read to know who you are.

## 2. Headline

Search: `Play the game, meet <em>Faraz</em>`

Change the name inside `<em>` to yours, and the paragraph below it to your one-line pitch. Keep it short: what you do, and what the visitor wins by playing.

## 3. Your contact

Search: `var SITE = {`

```js
var SITE = {
  name: 'Your name',
  whatsapp: '01XXXXXXXXX',
  email: 'you@example.com',
  waLink: 'https://wa.me/8801XXXXXXXXX'
};
```

WhatsApp must be in international format without the `+` in `waLink`, for example `8801670309328` for a Bangladeshi number. The finish screen reads only from here.

## 4. Your 7 facts

Search: `var INTRO_FACTS = [`

One object per level, in the order they should be revealed. The example order is: profession, skills, content, training, open source, book, GitHub last. Use your own order, but keep the best proof for the end, and your GitHub or portfolio link last.

```js
{label:'THE JOB', short:'The job', text:'Your fact here.'},
```

`label` is the small caps heading, `short` is the toast message, `text` is the fact itself. The last fact can have a `link` and `linkText`, like the GitHub one.

## 5. Your prompt gifts

Search: `var PROMPT_SETS = {`

One set per occupation. Each set has 7 prompts, each with a `title` and a `prompt`. The title is what the visitor sees while it is locked. The prompt is the full text they copy after unlocking.

To use one set for everyone, delete the other sets and the occupation gate (search: `occ-gate`), and set `currentOccupation` to your set. To add an occupation, add a set here and a button in the occupation gate with the same `data-occ` id.

Keep prompts useful and honest. No fake reviews, no invented results.

## 6. Level length

Search: `var LEVEL_SCORES = [`

```js
var LEVEL_SCORES=[350,800,1350,2000,2750,3600,4600], FINISH_SCORE=4600;
```

Each number is the score at which that level ends. Later levels need more points, so they last longer even though combos pay more late in the game. To make the game shorter, lower the numbers. To make it longer, raise them. `FINISH_SCORE` must equal the last number.

## 7. Ebook form (optional)

Search: `var GOOGLE_FORM_ID =`

The form sends name, WhatsApp and email to a Google Form. You need your own form and its ID, plus the three entry IDs, and a poller to email the ebook, exactly as the example does. If you do not want an ebook, delete the ebook box (search: `ebook-box`) and the form will not show. The game and the prompt library work without it.

## 8. Colours and fonts

Search: `:root{`

Change `--accent` for the main colour, `--bg` and `--panel` for the background. The game canvas has its own dark colours and does not follow these variables.

## 9. Photos

Add your photo to `assets/`, keep it under 200 KB, and link it in the intro section. Do not put your photo in the game canvas, it is drawn in code.
