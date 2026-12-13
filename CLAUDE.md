# letterlight.app content pipeline

Eleventy 3 + Nunjucks SEO site for the Letterlight app. It publishes imagined letters from historical mentors, journaling-prompt guides, facts pages and app feature pages. Pushing to `main` deploys to GitHub Pages through `.github/workflows/deploy.yml`, which runs `npm ci`, `npm test`, `npm run check` and `npm run build`.

The publishing procedure is in `.claude/skills/letterlight-publish/SKILL.md`. Follow it. This file covers what the skill doesn't: the layout, the gotchas, and the review rules learned while running it. The design is in `docs/superpowers/specs/2026-11-19-seo-content-engine-design.md`.

## Commands

- `npm test`: builds, then runs `test/**/*.test.js`. Pipe the output to a file and grep `^ℹ (pass|fail)|✖`, because the full output is long.
- `npm run check [paths]`: content rules in `tools/check.js`. Run it on new pages first, then on everything.
- `npm run build`: builds into `_site/`.
- `node tools/verify-quote.js <quote-id>`: fetches the quote's `source_url` and exits 0 only on a word-for-word match. It ignores spacing and typography.
- `node tools/verify-facts.js src/facts/<mentor>.md`: checks each fact's `evidence` against its `source_url`.

## Layout

- `src/letters/<mentor>-on-<problem>.md`: letters. The layout adds the "imagined AI letter" label and the verified quote.
- `src/journaling-prompts/<problem>.md`: guides. `src/facts/<mentor>.md`: facts pages. `src/features/*.md`: app feature pages, with images in `src/assets/app/`.
- `src/_data/mentors.json` holds `voice` and `publicDomain`. `problems.json` holds `query` and `sensitive`. `site.json` holds `apiBase` for the waitlist Worker.
- `content/quotes.yaml`: verified quotes. `content/topics.yaml`: the publishing queue (`status: queued | published | flagged`).
- Problem hub pages are at `/problems/<id>/`, not `/<id>/`.

## Limits enforced by `tools/check.js`

- **Title and description:** title at most 60 characters; description 120–160. The description is the check that fails most often, so count before writing.
- **Letters:** body 600–1,100 words, exactly 3 prompts, `signoff` at most 40 characters, `signature` at most 30. The salutation is at most 15 words. The body must not end on a short line; move it into `signoff` or merge it into the last paragraph.
- **Facts pages:** 5–8 facts of 20–130 words each, with `title, text, source, source_url (https), evidence` and an optional `status: legend`. A number in the title must equal the count of non-legend facts.
- **Similarity and wording:** at most 0.35 similarity with any other page, and no phrases from `tools/banned-phrases.txt`.
- **Daily cap:** 10 pages per UTC date. `PER_DAY_EXCEPTIONS` holds one-off dates the user approved. Never add one without the user's explicit yes for that date.

## Finding public-domain quotes

Fetch a source the way the verifier does:

```js
import { sourceText } from './tools/verify-quote.js'; // Wikisource URLs get ?action=render
```

Search Wikisource titles with `https://en.wikisource.org/w/api.php?action=query&list=search&format=json&srsearch=...`. Guessed titles 404 often. Project Gutenberg returned 503, so prefer Wikisource.

Sources that work:

| Mentor | Source (translation) |
|---|---|
| Marcus Aurelius | `The_Thoughts_of_the_Emperor_Marcus_Aurelius_Antoninus/Book_I`…`XII` (George Long, 1862) |
| Seneca | `Moral_letters_to_Lucilius/Letter_N` (Gummere); `Of_Anger/Book_II`; `Of_Consolation:_To_Helvia` (Aubrey Stewart) |
| Epictetus | `https://classics.mit.edu/Epictetus/epicench.html` (Enchiridion, Elizabeth Carter, 1758) |
| Lao Tzu | `Tâo_Teh_King` (James Legge, 1891). Chapter 68 is in verse. |
| Confucius | `The_Chinese_Classics/Volume_1/Confucian_Analects/I`…`XX` (Legge, 1861) |
| Socrates | `Apology_(Jowett)`; set `work: Plato, Apology` |
| Emerson | `Essays:_First_Series/Self-Reliance`; `Nature_(1836)/Chapter_1` (plain `Nature_(Emerson)` is a disambiguation page) |
| Hillel | `1911_Encyclopædia_Britannica/Hillel` (Bacher); `Hebrew_tales;_selected_and_translated_from_the_writings_of_the_ancient_Hebrew_sages` (Hurwitz, 1826, a retelling of the Talmud) |
| Tolstoy | `Twenty-three_Tales/<Title>` (Louise and Aylmer Maude, 1906) |
| Chekhov | `Reminiscences_of_Anton_Chekhov/To_Chekhov's_Memory` (Kuprin) and `/Fragments_of_Recollections` (Gorky), translated by Koteliansky and Woolf. There is no 1911 Britannica article on Chekhov. |
| Facts pages | `1911_Encyclopædia_Britannica/<Name>`; Rumi's title is `Rūmī`. Thoreau: `Walden_(1854)_Thoreau/Economy` and `Excursions_(1863)_Thoreau/Biographical_Sketch`. |

Before reusing a quote, check `content/quotes.yaml`: each passage should appear on only one page. Wikisource text sometimes contains zero-width spaces (U+200B), so choose quote or evidence spans that avoid them.

## Accuracy review (required before every push)

Letters are imagined, but every historical detail in them must be true. After writing, reread each claim about the mentor's life against a source and cut or soften whatever overreaches. Errors caught so far:

- invented feelings or habits ("I regret the harshness", a household routine);
- the wrong order or timing of events (an illness dated to childhood when the source gives no age);
- anachronisms (books in Hillel's Jerusalem);
- a paraphrase that says more than the source ("lost his temper" when the source says "insulted him");
- addressing the reader as Lucilius.

Keep out suicide, abuse and graphic death, even when the source mentions them (for example, Seneca's Letter 78 and the cobbler in Tolstoy's "Where Love Is, God Is").

For facts pages, mark anything the source calls tradition, legend or miracle as `status: legend`. Don't call devotional or memoir sources "true stories"; use "stories and legends" or "stories from his friends". If a mentor has fewer than 5 sourced facts, skip that mentor rather than padding the page.

Then run the `avoid-ai-writing` skill on the prose. Use no em dashes in our own text; quotes stay as the source has them. Cut "It's not X, it's Y" lines.

## Publishing and verifying

- **No new journaling guides.** The user decided this on 2026-11-25 and reconfirmed it on 2026-12-13. The live guides stay. Batches are facts pages first (while mentors without one remain), then letters.
- **Facts titles** follow searches people actually make (Search Console, 2026-12-13): "X fun facts: N true stories", "Who was X? N facts about ...", "Facts about X: ...". Keep the number accurate even when it is not at the start of the title, because the check only reads a leading number.
- **Sensitive pages** (`sensitive: true`, or grief, depression, abuse, addiction or self-harm) and flagged pages are never pushed without the user's explicit yes in the conversation. "Continue" is not a yes.
- **Topics:** after publishing, set the topics to `status: published`. When fewer than 10 rows are still queued, append rows that don't repeat an existing slug or file.
- **Commit message:** `content: <n> new pages (<slugs>)` with the Co-Authored-By line.
- **Confirm the deploy:**

  ```bash
  SHA=$(git rev-parse HEAD); ID=$(gh run list -L3 --json databaseId,headSha -q ".[]|select(.headSha==\"$SHA\")|.databaseId")
  gh run view $ID --json status,conclusion   # poll until completed
  curl -s -o /dev/null -w "%{http_code}\n" https://letterlight.app/letters/<slug>/
  ```

- **Waitlist stats:** run the curl in the skill. The admin token at `~/.config/letterlight/admin_token` stays private; never print it, and don't print email rows unless the user asks for them.
- **Tests that name real content:** for example, `test/facts.test.js` uses a mentor with no facts page (currently Hillel). Update such tests when you add the page they rely on.
