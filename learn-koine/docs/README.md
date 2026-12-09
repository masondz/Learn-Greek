# Project Guide

This documentation helps people and AI agents understand the app, find the code behind its behavior, and plan future work. Use the guides below as maps; check the linked source when documenting or changing behavior.

## Start here

- [Product purpose](product-purpose.md) — who the app serves and what learners can do with it.
- [App map](app-map.md) — how the frontend, backend, state, and learning data fit together.
- [Learning terms and purpose requirements](business-rules.md) — shared definitions and capabilities the app needs to support its learning purpose.

## Study areas

- [Parsing practice](pages/parsing-practice.md) — verse and word parsing flow.
- [Vocabulary](pages/vocabulary.md) — vocabulary study and progress.
- [Verb practice](pages/verb-practice.md) — verb selection, answer checking, and settings.
- Alphabet learning code is present but hidden from the normal learner-facing navigation for now.

## Future plans

- [Future planning guide](future/README.md) — how agreed direction, proposals, and open questions are recorded.
- [Product direction](future/directions.md) — longer-term goals for learner accounts and progress, data-driven content, and an open question about settings.
- [Ideas and open questions](future/ideas.md) — proposals for official alphabet learning and personal-agent access, not yet committed to.

## Existing project references

- [Project README](../README.md) — current overview, technology stack, setup, and data attribution.
- [Setup guide](../SETUP_GUIDE.md) — existing setup and authentication notes. Verify details against the current code before relying on them.
- [Verse score migration notes](../VERSE_SCORE_MIGRATION.md) — historical implementation and migration details for verse scores.
- [Backend README](../backend/README.md) — backend-specific information.

## Keeping these guides useful

- Keep each guide focused on one topic and link to related guides instead of copying large sections.
- Describe observed behavior as current only after checking the implementation; label proposals and historical notes clearly.
- Link to the smallest useful source files or functions, and update those links when code ownership changes.
- Add new guides here so readers can discover them.
