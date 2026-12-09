# Parsing practice

Parsing Practice presents a New Testament verse and lets the learner identify the grammatical category of its words, then work through the relevant form choices. The activity supports reading and translation practice by keeping words in verse context.

## Learner flow

1. The page starts with a random verse or loads a verse encoded in the URL.
2. The learner can choose a book, chapter, and verse, or move to a neighboring verse.
3. Selecting a word opens its parsing choices. The broad category choice determines which practice grid is shown (for example, articles, pronouns, verbs, or prepositions).
4. The learner selects grammatical features in that grid and checks the parse.
5. The page tracks the session score and best score for the verse. Correctly parsed words remain marked in the current verse session.

The interface helps learners work out a verse; it does not produce a translation for them.

## Main code paths

- [`src/ParsingPractice/Verse.jsx`](../../src/ParsingPractice/Verse.jsx) loads the verse, renders its words, selects the active parsing grid, and coordinates page state.
- [`src/ParsingPractice/PickVerse.jsx`](../../src/ParsingPractice/PickVerse.jsx) selects verses, updates the URL, and handles moving between passages.
- [`src/ParsingPractice/Word.jsx`](../../src/ParsingPractice/Word.jsx) looks up a clicked word and handles its broad part-of-speech choice.
- `src/ParsingPractice/*Grid.jsx` files implement the category-specific answer choices; `VerbGrid.jsx` is shared with Verb Practice.
- [`src/ParsingPractice/CheckWord.jsx`](../../src/ParsingPractice/CheckWord.jsx) hosts the active grid and checking controls.
- [`src/greek_text/parseLexicon.js`](../../src/greek_text/parseLexicon.js) and [`src/greek_text/greekLexiconObject.js`](../../src/greek_text/greekLexiconObject.js) provide word parse data.
- [`src/features/verseSlice.js`](../../src/features/verseSlice.js), [`src/features/wordSlice.js`](../../src/features/wordSlice.js), and [`src/features/scoreSlice.js`](../../src/features/scoreSlice.js) hold shared verse, selected-word, and score state.

## State and saved progress

The selected verse and selected word are in Redux. Per-word correctness and selected broad category are held in `Verse.jsx` local state and reset when the verse changes. The current and best scores are displayed by [`src/ParsingPractice/ScoreBoard.jsx`](../../src/ParsingPractice/ScoreBoard.jsx). Guest resume location and the optional deponent-verb setting are stored in browser local storage. Guest high scores are local; authenticated score calls use [`src/api/verseScoreApi.js`](../../src/api/verseScoreApi.js) when authentication is enabled.

## Settings

The shared sidebar in [`src/Menu.jsx`](../../src/Menu.jsx) exposes an advanced option for deponent verbs. The setting affects the verb parsing grid and is saved for guests. Check `VerbGrid.jsx` and its callers before changing how this option affects accepted answers.

## Related guides

- [Product purpose](../product-purpose.md)
- [Learning terms and purpose requirements](../business-rules.md)
- [App map](../app-map.md)
