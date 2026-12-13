# German B1 — 180-Day Active Vocabulary Mastery (`german-b1-180day-vocab`)

A structured, hands-on 6-month (180-day) German B1 vocabulary curriculum designed for **daily active learning and spaced repetition** — zero passive rote memorization.

## What's Inside

| Resource | Description |
|---|---|
| [`SYLLABUS.md`](SYLLABUS.md) | Master 180-day curriculum linking [`days/day-001.md`](days/day-001.md) through [`days/day-180.md`](days/day-180.md) across 6 monthly phases |
| [`days/`](days/) | 180 self-contained daily lessons with nouns (`der/die/das` + plurals), verbs (`Präsens / Präteritum / Perfekt / Imperativ`), word families, official examples, and active drills |
| [`data/vocabulary_master.json`](data/vocabulary_master.json) | Machine-readable lexicon of **3,245 deduplicated & cross-linked entries** |
| [`data/goethe_b1_wortgruppen.json`](data/goethe_b1_wortgruppen.json) | All **22 official Goethe B1 Wortgruppen** (442 thematic items) |
| [`data/syllabus_180_days.json`](data/syllabus_180_days.json) | Machine-readable 180-day schedule with per-day word IDs and built-in spaced-repetition lookback days |
| [`progress.json`](progress.json) | Leitner / spaced-repetition progress tracker (`current_day`, `weak_words`, `word_states`, `streak_days`, `session_log`) |

## Source Coverage (100% Parsed & Cross-Referenced)

- **Goethe-Zertifikat B1 Wortliste:** 2,875 alphabetical entries (1,487 nouns, 630 verbs, 758 adjectives/adverbs/connectors, 621 word-family links, 2,860 official usage examples) + 22 thematic Wortgruppen.
- **750 Words List:** All 740 foundational high-frequency words integrated into Month 1–2 foundations and cross-tagged (`750_words`).
- **Barron's 501 German Verbs:** All 501 verb conjugation tables (Präsens, Präteritum, Perfekt, Imperativ, auxiliary `haben`/`sein`, separable prefix flags, and usage notes) merged into Goethe verbs plus interleaved across the 180 days.

## Daily Active-Learning Method (6:30 AM Europe/Berlin)

Every morning at **6:30 AM (`Europe/Berlin`)**, a fresh daily coaching session runs automatically:

1. **Check `progress.json`** to load `current_day`, review due items from spaced-repetition intervals (`D-1, D-3, D-7, D-14, D-30`), and pull any `weak_words`.
2. **Active Recall Warm-Up:** Test due & weak words *first* through contextual prompts and quick sentence transformations (never passive flashcards).
3. **Today's Concentrated Lesson (`days/day-NNN.md`):**
   - Introduce today's Wortgruppe (Days 1–22), core nouns with gender/plurals, power verbs (Präsens/Präteritum/Perfekt/Imperativ + separable prefixes), adjectives/connectors, and word families.
   - Mix real-world usage with general vocabulary.
4. **Hands-On Interactive Exercises:**
   - Contextual cloze & collocations
   - Grammar & tense transformations (`Präsens → Präteritum → Perfekt`, singular ↔ plural, main clause → `weil/dass`-clause)
   - Active reading & original B1 paragraph/dialogue production
5. **Update & Commit Progress:** Update `progress.json` (advancing `current_day`, updating Leitner boxes/weak words, appending to `session_log`) and commit/push progress back to this repository.

## Quick Links

- [Start Day 001](days/day-001.md)
- [Full 180-Day Syllabus](SYLLABUS.md)
- [Progress Tracker](progress.json)
