# Ideas and open questions

Items here are proposals, not committed product direction. Promote an idea to [`directions.md`](directions.md) only after it is agreed as a longer-term goal.

## Official alphabet learning

**Status:** Proposal.

Create an official way to teach and practice the Greek alphabet as part of the learning experience. Alphabet learning code currently exists as a Phaser game, but it is hidden from the public app for now. The proposal is to decide what a learner-facing alphabet course should teach and how the existing game might fit into it.

**Open questions:** What should the teaching sequence cover (letter names, sounds, recognition, or writing)? Should the existing game be adapted, or should the experience use a different format? When should it become public?

Relevant code: [`src/games/Starfinder/`](../../src/games/Starfinder/) and the hidden `/alphabet` route in [`src/index.jsx`](../../src/index.jsx).

## Tools for learners' personal AI agents

**Status:** Exploratory proposal.

Explore exposing DidaKey's learning tools through an interface that learners can connect to their own AI agents. A learner could then ask their agent for help studying through requests to the DidaKey platform.

The idea is to let agents support learning by using the platform's capabilities. The available actions, how an agent connects, and what learner data it may access have not been defined.

**Open questions:** Which study capabilities should agents be able to use? Should agents only retrieve learning material, or also record practice and progress? How would a learner authorize an agent, and how should access to personal progress be limited? Which agent platforms or connection standards should be supported?

## Adding and updating ideas

Keep each proposal short. Describe the learner benefit, distinguish existing functionality from the proposed change, and list only the questions that affect product scope. Do not treat proposals here as approved work.
