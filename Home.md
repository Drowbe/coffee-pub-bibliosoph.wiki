# Coffee Pub Bibliosoph

**Audience:** everyone -- players, GMs, and anyone changing the module.

In-game player messaging with journal-backed conversations, plus authored injuries, criticals and fumbles, inspiration cards, searching a room, and quick encounter building, for D&D 5e on Foundry VTT.

Bibliosoph is part of the Coffee Pub suite and requires [Coffee Pub Blacksmith](https://github.com/Drowbe/coffee-pub-blacksmith), which supplies the shared services it builds on.

What sets it apart is that its content is authored rather than hardcoded. Injuries, criticals, fumbles and inspiration cards are journal pages with real mechanics in validated fields -- damage, a condition, roll penalties, a duration -- so applying one puts the numbers on the token instead of leaving the GM to adjudicate a line of prose. And because they are just journal pages, you can write your own.

![Bibliosoph in play: the Quick Encounter builder, the Messages window, the injury picker, and cards for investigation and encounters](https://raw.githubusercontent.com/Drowbe/coffee-pub-bibliosoph/main/documentation/assets/bibliosoph-product.webp)

This page routes. Each section points at the document that answers the question rather than answering it here.

## Playing with Bibliosoph

[Getting started](userguide-getting-started) is the first five minutes: what appears on screen, what each toolbar button does, and who is allowed to press it. Then one guide per feature:

- [Sending messages](userguide-messages) -- conversations, popouts, favourites, mentions, and how loudly the module tells you something arrived
- [Injuries at the table](userguide-injuries) -- what a wound does to a character, how one is dealt, and how to treat it
- [Writing your own injuries](userguide-authoring-injuries) -- every field on the injury sheet, and a prompt you can paste into an AI to draft one
- [Criticals and fumbles](userguide-outcomes) -- what happens on a natural 20 or a natural 1, and who may apply it
- [Inspiration cards](userguide-inspiration) -- drawing, holding and playing a card, and why there is no point to track
- [Searching a room](userguide-investigation) -- what a search finds, and how a GM stocks it
- [Building an encounter](userguide-encounters) -- habitats, difficulty, detection, and deploying to the canvas
- [Settings](userguide-settings) -- every setting by its on-screen name, including toasts and camera accounts

## Building against Bibliosoph

[The bursts API](api-bursts) is the module's public surface: four functions any macro can call to play a canvas burst over a token.

## Working on Bibliosoph itself

[The architecture map](architecture-bibliosoph) is the entry point -- module shape, boot, Blacksmith integration, the toolbar, settings, typed pages and sockets. Each subsystem then has its own document:

- [Injuries](architecture-injuries) -- the schema, authoring pipeline, triggers, application, ticks, expiry, unwind, and treatment rolls
- [Outcomes](architecture-outcomes) -- criticals and fumbles: one schema, two kinds
- [Inspiration](architecture-inspiration) -- cards as real inventory items
- [Investigation](architecture-investigation) -- searching a room, and what reaches the sheet
- [Encounters](architecture-encounters) -- Quick Encounter: cache, habitats, detection levels, deployment
- [Messages](architecture-messages) -- journal-backed conversations and the Messages window
- [Toasts](architecture-toasts) -- channels, roll toasts, social toasts, and the socket relay

## Known issues

Defects that are real and unfixed are in [known issues](known-issues).
