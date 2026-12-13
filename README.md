# German B1 — 180-Day Active Vocabulary Mastery (`german-b1-180day-vocab`)

A finalized **180-day (6-month) German B1 story-first vocabulary syllabus** published as a searchable static website with Answer.AI's [`fastship`](https://github.com/AnswerDotAI/fastship) + [`mdhtml`](https://github.com/AnswerDotAI/mdhtml) (complete with dark/light themes, full-text Pagefind search, and clean `.md` copies alongside every page for effortless daily LLM reading).

- **Live Website (GitHub Pages):** `https://pramodredd.github.io/german-b1-180day-vocab/`
- **LLM Markdown Syllabus:** `https://pramodredd.github.io/german-b1-180day-vocab/syllabus.md`
- **Weekend Weak-Words Hub:** `https://pramodredd.github.io/german-b1-180day-vocab/weak-words.html`

## Structure

| Path | Description |
|---|---|
| [`ship/index.md`](ship/index.md) | Website home page & story-first study method |
| [`ship/syllabus.md`](ship/syllabus.md) | Master 180-day curriculum linking Day 001–Day 180 |
| [`ship/weak-words.md`](ship/weak-words.md) | Weekend Weak-Words & High-Trap Revision Hub (`sein`-verbs, separable verbs, reflexive verbs, umlaut plurals) |
| [`ship/month-01/`](ship/month-01/index.md)–[`ship/month-06/`](ship/month-06/index.md) | 180 daily lessons grouped into 6 monthly chapters |
| [`data/vocabulary_master.json`](data/vocabulary_master.json) | Machine-readable master lexicon (**3,245 unified entries**) |
| [`data/goethe_b1_wortgruppen.json`](data/goethe_b1_wortgruppen.json) | All **22 Goethe B1 Wortgruppen** (442 thematic items) |
| [`data/syllabus_180_days.json`](data/syllabus_180_days.json) | Machine-readable 180-day schedule |
| [`ship.toml`](ship.toml) & [`.github/workflows/docs.yml`](.github/workflows/docs.yml) | `fastship` (`mdhtml`) site configuration and automatic GitHub Pages deployment |

## Local Build & Preview

```bash
pip install fastship
ship-docs       # builds _docs/ with mdhtml, Pagefind search, and llms.txt
ship-preview    # local live preview
```
