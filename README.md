# Civic Commons: notes for Commons Knowy

A Knowy for the Civic Commons. The code is [neighborhood-agent](https://github.com/The-Relational-Technology-Project/neighborhood-agent), the same code that runs [Knowy Plover](https://knowy.org) for the Outer Sunset. Here the "place" is the shared library behind [Relational Builder's gallery](https://relationalbuilder.org/gallery).

This repo is everything the stewards govern. Edit a file here and the agent picks it up within a few minutes.

- `place.md`: name, voice, what it cares about.
- `behavior.md`: how it answers and how it takes contributions.
- `agent.yml`: home page words, menu, look, log topics, and where contributions go.
- `sources.yml`: what it reads. One live source, the commons database.
- `people.yml`, `resources.yml`: who and what it may point to.
- `corrections/`, `suggestions/`: reviewed fixes and suggested sources.
- `golden.yml`: acceptance questions.

Run it from a checkout of the code repo:

```bash
DATA_REPO=https://github.com/The-Relational-Technology-Project/civic-commons COMMONS_ANON_KEY=<the commons publishable key> npm run dev
DATA_REPO=../civic-commons npm run golden -- ../civic-commons/golden.yml
```
