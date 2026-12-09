# Verb practice

Verb Practice generates Greek verb forms from the lexicon for focused parsing drills. Learners choose the characteristics to practice, identify each form, and can advance through more examples.

## Learner flow

1. Open the options panel and choose a type and any desired tense, voice, mood, person, and number filters.
2. Submit a valid combination; the page selects a matching form and shows its Greek spelling and gloss.
3. Use the verb grid to identify the form. The grid gives feedback and, in parsing mode, updates the session score.
4. Request a random verb or use the optional auto-advance setting to continue practice.

Some combinations are invalid or have no matching lexicon entries. The page validates constraints and checks that a matching form exists before starting that selection.

## Main code paths

- [`src/Verbs/Verb.jsx`](../../src/Verbs/Verb.jsx) coordinates filters, random verb selection, and page-level options.
- [`src/Verbs/VerbMenuOptions.jsx`](../../src/Verbs/VerbMenuOptions.jsx) renders selectable values for each characteristic.
- [`src/Verbs/VerbGrid.jsx`](../../src/Verbs/VerbGrid.jsx) presents answer choices, checks responses, and handles scoring and progression.
- [`src/greek_text/greekLexiconObject.js`](../../src/greek_text/greekLexiconObject.js) contains word forms and parse descriptions; [`src/greek_text/parseLexicon.js`](../../src/greek_text/parseLexicon.js) provides lookup helpers.
- [`src/features/verbSlice.js`](../../src/features/verbSlice.js) stores the selected verb type; [`src/features/wordSlice.js`](../../src/features/wordSlice.js) stores the current word.

## Settings and persistence

Guest verb options and the auto-advance preference are saved in browser local storage through [`src/guestProgress.js`](../../src/guestProgress.js). The page also saves `/verb` as the guest resume location. These preferences are local to the browser and are not currently account-synced.

Parsing Practice reuses `VerbGrid.jsx` to practice a verb selected within a verse. Check the `verbMode` prop and the callers in `Verse.jsx` before changing shared answer or scoring behavior.

## Related guides

- [Product purpose](../product-purpose.md)
- [Learning terms and purpose requirements](../business-rules.md)
- [App map](../app-map.md)
