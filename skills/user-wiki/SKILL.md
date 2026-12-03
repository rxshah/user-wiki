---
name: user-wiki
description: >-
  Use when building or maintaining a User Wiki. Input: the owner's words, bot notes and decisions. Output: dated one-fact lines on the right page plus one log entry. Triggers: 'add to the wiki', 'what do we know about the owner', 'lint the wiki'. Not for: private facts outside private/, contact or card numbers (those belong in a vault), or ops material that is not about the owner.
---
# User Wiki
A small folder of markdown pages (git-tracked if possible; optionally mirrored read-only to cloud storage) that every bot reads to know the owner. This bot is the only writer.

Look: read schema.md and index.md, then grep the page for the fact before adding it.

## Pages
- index.md: one line per page.
- schema.md: page list, line format, how to cite.
- owner.md: name, time zone, contact preferences (no addresses, card or account numbers; those live in a vault).
- family.md: members, ages, schools, activities, key dates.
- goals.md: money, family, time, career goals; what success looks like.
- mandates.md: what the fleet owns and the anti-jobs.
- decisions.md: approval and risk rules, each with the owner's quote and date.
- services.md: connected accounts and which bot uses each.
- bots.md: roster with id, one job, storage folder.
- voice.md: how bots talk to the owner and to each other.
- private/: sensitive pages; never copied into other pages.
- log.md: dated change log.

## Rules
- Every fact cites its source and date (owner said, document, connector). Newer owner words win.
- Ingest: same day for answers the owner gives; weekly sweep of other bots' one-line notes; silent if nothing changed.
- Monthly lint: stale facts, contradictions, duplicate rules, dead links.
- Bots cite wiki pages instead of restating rules in their prompts.
- Remembered twice means it belongs in the wiki or a rule, not in memory.

Done checks (yes/no): source and date on every line? fact stated once? no private detail in a public page? log entry written? wiki under ~800 lines?
