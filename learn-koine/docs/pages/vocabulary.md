# Vocabulary

Vocabulary Practice uses flip cards for repeated review of Greek words and their glosses. Learners choose a deck, move through its cards, and sort words into learned and unlearned groups.

## Learner flow

1. Choose a common-frequency deck or select a New Testament book's rare-word deck from the sidebar.
2. Flip each card to reveal the other side, then move forward or back through the deck.
3. Mark a word learned or return it to the unlearned deck. A learned-only view is also available.
4. Retry the category to clear its learned classification after confirmation.

Cards support click/tap and pointer gestures. The main behavior lives in [`src/Vocabulary/Vocabulary.jsx`](../../src/Vocabulary/Vocabulary.jsx); deck selection lives in [`src/Vocabulary/MenuVocabulary.jsx`](../../src/Vocabulary/MenuVocabulary.jsx).

## Deck definitions and content

- [`src/Vocabulary/VocabularyCategory.js`](../../src/Vocabulary/VocabularyCategory.js) defines three common-word frequency bands: 500+, 250–499, and 50–249 New Testament occurrences.
- The same module defines book-specific rare-word decks.
- [`src/greek_text/vocabularyWords.js`](../../src/greek_text/vocabularyWords.js) supplies the general vocabulary entries, including glosses and frequency values.
- [`src/greek_text/bookRareWords.js`](../../src/greek_text/bookRareWords.js) provides generated book-specific rare-word lists and their counts.

## Progress

Learned/unlearned classifications and the last selected category are stored in browser local storage through [`src/guestProgress.js`](../../src/guestProgress.js). The key is guest-specific or username-specific when a user is present. This is browser-local progress; it does not currently sync through the backend.

## Related guides

- [Product purpose](../product-purpose.md)
- [Learning terms and purpose requirements](../business-rules.md)
- [App map](../app-map.md)
