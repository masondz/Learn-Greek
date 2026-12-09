# App map

This is a guide to the main runtime areas and where to start tracing behavior. It is intentionally selective; use the source files for exact implementation details.

## Runtime and routes

- [`src/index.jsx`](../src/index.jsx) creates the browser routes, lazy-loads study pages, and mounts the providers.
- [`src/App.jsx`](../src/App.jsx) renders the home page and links to Vocabulary, Parsing Practice, Verbs, and About.
- [`src/StudySidebar.jsx`](../src/StudySidebar.jsx) provides navigation among the three main study areas.
- [`src/ProtectedRoute.jsx`](../src/ProtectedRoute.jsx), [`src/AuthContext.jsx`](../src/AuthContext.jsx), and [`src/authConfig.js`](../src/authConfig.js) contain the optional authentication flow. The current app defaults to guest mode: `AUTH_ENABLED` is false unless `VITE_AUTH_ENABLED=true` is set for the frontend build. In guest mode, study routes are available without signing in.

The route `/alphabet` is wired in `src/index.jsx`, but alphabet learning is hidden from the normal home and study navigation. See [Product purpose](product-purpose.md).

## Study areas

- **Parsing Practice:** [`src/ParsingPractice/Verse.jsx`](../src/ParsingPractice/Verse.jsx) owns the main verse experience. `PickVerse.jsx` provides verse selection, `Word.jsx` handles word interactions, and the part-of-speech grid components provide focused parsing choices.
- **Vocabulary:** [`src/Vocabulary/Vocabulary.jsx`](../src/Vocabulary/Vocabulary.jsx) is the main page. `VocabularyCategory.js` defines category groupings (frequency and by books), while `MenuVocabulary.jsx` and the shared vocabulary data support study selection and cards.
- **Verb Practice:** [`src/Verbs/Verb.jsx`](../src/Verbs/Verb.jsx) coordinates the verb study page; `VerbGrid.jsx` presents form choices and `VerbMenuOptions.jsx` exposes study options (what kind of verbs to study).
- **About:** [`src/About/About.jsx`](../src/About/About.jsx) describes the app to learners and contains content attribution.

Focused flow guides belong under `docs/pages/` as those guides are written.

## Shared state and behavior

- [`src/store.js`](../src/store.js) combines Redux slices for verse, word, count, parsing, verb, and score state.
- [`src/features/`](../src/features/) contains those state slices and related helpers. A page dispatches actions and reads selectors to coordinate its current study session.
- [`src/utils.js`](../src/utils.js) contains shared parsing and scoring helpers, including high-score reads and writes.
- [`src/guestProgress.js`](../src/guestProgress.js) stores guest resume location, vocabulary progress, and verb preferences in browser local storage.
- [`src/api/verseScoreApi.js`](../src/api/verseScoreApi.js) handles score API calls when authenticated scoring is enabled; guest high scores are stored locally by `utils.js`.

Note: Guest Mode is used by default to override authentication. Users can still save progress and high scores in local storage.

## Learning content

- [`src/greek_text/`](../src/greek_text/) contains the Greek New Testament text, lexicon and parsed word usages, vocabulary lists, and grammatical reference data.
- [`src/ParsingPractice/PickVerse.jsx`](../src/ParsingPractice/PickVerse.jsx) defines the book and chapter/verse selection metadata used by parsing practice.
- [`SR-usfm/`](../../SR-usfm/) contains source USFM text at the repository level. [`src/greek_text/greekText.js`](../src/greek_text/greekText.js) is the frontend text data entry point; check the generation or transformation path before editing either representation.

## Backend and persistence

- [`backend/LearnGreekAPI/Program.cs`](../backend/LearnGreekAPI/Program.cs) configures the .NET API, PostgreSQL database, JWT authentication, and controllers.
- `backend/LearnGreekAPI/Controllers/` contains auth and verse-score endpoints; `Models/` defines API and database shapes; `Services/` contains user-related logic.
- **Current release:** learners use guest mode by default. Vocabulary progress, resume location, verb preferences, and guest verse high scores are stored in browser local storage. Authentication and authenticated score code exists, but it is conditional and is not a production sign-in or complete account-progress service. The API expects PostgreSQL connection settings and a JWT signing key to start; the current user service uses in-memory storage.
- **Longer-term goal:** provide sign-in and registration, learner profiles, and progress that can persist with the learner's account. Treat this as future product direction; do not describe it as currently available. Record agreed details in the future-planning docs as they are created.

Relevant code: [`src/authConfig.js`](../src/authConfig.js), [`src/AuthContext.jsx`](../src/AuthContext.jsx), [`src/guestProgress.js`](../src/guestProgress.js), [`src/api/verseScoreApi.js`](../src/api/verseScoreApi.js), and [`backend/LearnGreekAPI/Program.cs`](../backend/LearnGreekAPI/Program.cs).

For local setup, use the [project README](../README.md) and [backend README](../backend/README.md). Some existing setup documentation may describe earlier behavior, so check the code when details matter.
