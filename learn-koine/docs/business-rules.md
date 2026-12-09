# Learning terms and purpose requirements

This guide defines the learning terms used in the product docs and the capabilities the app needs to support its purpose. These are product meanings, not a complete list of implementation rules.

## Terms

- **Koine Greek:** the historical form of Greek used in the New Testament, which is the language this app helps students study.
- **Parsing:** identifying a Greek word's grammatical features, such as part of speech and, where relevant, person, number, tense, voice, mood, case, or gender. The relevant features depend on the kind of word.
- **Verse translation:** working out the meaning of a Greek verse in the learner's own language. The app's purpose includes strengthening this skill; its current parsing interface is a study aid, not an automatic translation service.
- **Vocabulary memorization:** learning Greek words and their meanings through repeated review, including flash-card practice.
- **Verb parsing:** identifying the grammatical form of a Greek verb. The app gives this skill dedicated practice.
- **Passage context:** the surrounding verse text in which a word appears. Parsing practice uses scripture context rather than presenting every word in isolation.

## What the app needs to support

To serve its intended learner, the app should provide:

1. Repeated practice identifying forms of Greek words in context.
2. A way to focus specifically on verb forms.
3. Repeated review of common Greek vocabulary.
4. Engagement with New Testament verses that helps learners build their own translation skill.
5. Remember the learner's progress and last area of study.

These requirements describe the learning purpose. Specific interactions and rules (such as scoring, saved progress, and answer acceptance) belong in the guide for the relevant study area once documented from the code.

## Feature visibility

Alphabet learning is currently hidden from the normal learner-facing study navigation. Its code remains in the project, but agents should not treat it as an active core study area unless the product direction changes.
