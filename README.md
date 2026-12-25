# Hune

Hune finds train, night train, coach and ferry journeys across Europe, and tells you how each train ran lately. This plugin connects Claude to Hune's timetables and adds a skill that shows Claude how to plan and check a trip with them.

## What you can ask

- "Is the morning TGV from Paris to Marseille often late? I'm going next Monday."
- "How do I get from Amsterdam to Ljubljana next Thursday, by train or coach?"
- "Check this plan for next Monday: Paris 08:13 to Brussels, then the 11:25 to Cologne."
- "Does Eurostar 9434 run on Sunday?"

Claude answers with departure and arrival times, operators and changes. It says when a trip needs separate tickets, and for a change of station it gives the distance and the time to get across. Where Hune has a record for a train, you also see how often it was on time, over up to the last 6 months. Each journey links to its page on hune.app, where you can book.

## What is inside

- `.mcp.json` connects to Hune's MCP server at `https://mcp.hune.app/listed`. It needs no account or key.
- `skills/european-train-trips` tells Claude which Hune tool to use and how to report the result.

The server has five read-only tools: `plan_trip`, `find_train`, `check_itinerary`, `find_place` and `show_trip`. The plugin has no hooks or scripts and installs no packages.

## Set up

On claude.ai and in Cowork, add the plugin, open its Connectors tab and connect Hune. In Claude Code the connection loads with the plugin.

## Data

When Claude uses Hune, it sends the towns, dates, times, train numbers and options of your request to mcp.hune.app. Hune receives those and the name of the assistant app, and does not receive your conversation. Search records are deleted after 24 months. Usage events without personal details go to PostHog in the EU and are deleted after 2 years. The full statement is in the [privacy policy](https://hune.app/privacy/).

Timetables come from operators and public transport authorities, and answers name the source and licence of each one.

## Help

[Setup guide](https://hune.app/assistants/) · [Terms](https://hune.app/terms/) · contact@hune.app

The files in this repository are under the [MIT License](LICENSE). It covers the plugin only. The Hune service has its own terms, and the Hune name and logo belong to Hune.
