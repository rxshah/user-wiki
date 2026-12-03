# User wiki

<img src="assets/icon.png" width="128">

User wiki is the skill a Grok Bot loads when it builds or maintains a wiki about the owner. The wiki is a small folder of markdown pages. Facts are dated one-line entries, each with a source. This bot is the only writer. Other bots read the pages instead of restating rules in their prompts.

## Install

### As a plugin

1. Install this plugin from the repo's marketplace listing. The add link goes here once Cursor lists it.

### By hand

1. Copy `skills/user-wiki` into the agent's skills folder.

## What it does

The skill names a standard set of pages (owner, family, goals, decisions, services, bots, voice, a private folder, and a change log), how to ingest a fact, and a monthly lint. Contact details, card numbers, and account numbers stay out of the wiki. They belong in a password vault.

This repo ships the skill, not a filled-in wiki.


## Contributing

Changes go through pull requests and are reviewed automatically before merge.
## License

MIT. See LICENSE.
