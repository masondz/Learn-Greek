# Product direction

## Account-based learning progress

**Status:** Longer-term goal; not currently available in production.

DidaKey should eventually support a learner account with sign-in and registration, a learner profile, and progress that stays associated with that learner's account. This would let learners return to their study activity across sessions without relying only on progress stored in one browser.

This direction supports the app's purpose by making ongoing vocabulary and parsing practice easier to continue over time.

## Current state

The current experience defaults to guest mode. Some progress and preferences are stored in browser local storage. Authentication and backend code exists, but the user service currently stores users in memory and the account/progress experience is not a production-ready service. See the [App map](../app-map.md) for the current code paths.

## Move learning content to data storage

**Status:** Longer-term direction; schema and migration approach are not yet defined.

The app should become more data driven so updates to learning content do not require a code release.

### Verse text

Move New Testament verses into the database and away from the large Greek text file bundled with the frontend. Each verse should be represented as a database entry with:

- a unique record ID;
- a verse number code;
- the verse number;
- the book;
- the verse text.

This should make verse content easier to maintain and update independently from application code. The exact field names, relationships, text encoding, and import process remain to be designed.

### Vocabulary and grammar

Store vocabulary and grammar content in the database as well. Definitions and spelling corrections should be maintainable as data changes without requiring a frontend code release. The content model and editing workflow have not yet been decided.

## Settings as data

**Status:** Question to investigate.

Consider whether user settings, shared application settings, or both should use a data-driven storage solution. The right scope and storage location are open questions; settings should not be moved until the kinds of settings, ownership, and expected behavior are understood.

## Not decided yet

For account support, this direction does not define profile fields, which kinds of progress will sync, account recovery, or the production hosting setup. For content storage, it does not define the database schema, source import or editing process, change review, or behavior when the service is unavailable. For settings, it does not decide which settings belong to an account, stay in the browser, or apply globally. These details need product and technical decisions before implementation is planned.

## Related guides

- [Product purpose](../product-purpose.md)
- [App map](../app-map.md)
- [Future planning index](README.md)
