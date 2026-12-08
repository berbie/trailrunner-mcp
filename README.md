# TrailRunner Mini for AI assistants

Plan hikes, runs and rides, organize your route library and read the map in [TrailRunner Mini](https://apps.apple.com/app/id415987098) on your Mac. Local, no account; every change is one undo step.

TrailRunner Mini lets your AI assistant work with the route planner on your Mac. Say what you want in your own words; the assistant picks the steps.

- **Plan routes**: A to B, or a round trip by distance, time or calories, on TrailRunner's own map data (marked trails, path surfaces, elevation). Join several routes into one tour, and render a tour card image.
- **Organize your library**: find routes the way you remember them ("which of my routes climb more than 1,000 m?"), rename, recolour, flag, sort into collections, move to the Trash and restore.
- **Explore before you go**: marked trails near a place, the climbing on a route, a picture of the current map; download map data for an area to plan offline.
- **Import and export GPX.**
- **Undo**: every change the assistant makes is one step in Edit ▸ Undo, named after the assistant ("Undo Import Routes (Claude)"). The assistant can list its recent changes and undo them.

## Requirements

- macOS and [TrailRunner Mini](https://apps.apple.com/app/id415987098) from the Mac App Store, running while you ask.
- The TrailRunner command-line bridge at `/usr/local/bin/trailrunner-mcp`. The app installs it: toolbar AI-assistant button ▸ Set Up…, or the app menu ▸ Access for AI assistants…
- TrailRunner on iPhone and iPad cannot be reached by an assistant.

## How it runs

The MCP server is part of the Mac app. This plugin only tells Claude to start the signed bridge (`/usr/local/bin/trailrunner-mcp`) over stdio. The bridge talks only to the TrailRunner app running on the same Mac, over a local socket; your library stays on your devices and syncs through iCloud as usual. No account or API key, and no network service of its own.

If you already added TrailRunner to Claude with the app's setup assistant, you don't need this plugin as well.

## Tools

Read: `routes.list`, `routes.details`, `routes.schema`, `route.get`, `collections.list`, `trails.nearby`, `elevation.probe`, `map.screenshot`, `map.sources`, `route.card`, `app.state`, `changes.list`, `cache.preloadStatus`.

Change: `route.plan`, `route.roundTrip`, `route.import`, `route.export`, `route.combineTour`, `route.setAttr`, `route.addPhoto`, `collections.create`, `collections.add`, `route.restore`, `intent.trash`, `route.trash`, `collections.delete`, `landmark.delete`, `changes.undo`, `cache.preloadRegion`.

Every tool carries a title and read-only / destructive hints. Deleting moves routes to the Trash, and each library change is one Undo step.

## Links

- Example prompts and setup: https://trailrunnerx.com/faq/ask-your-assistant/
- Privacy: https://trailrunnerx.com/privacy/
- Support: https://trailrunnerx.com/faq/contact/
