# 0008. Per-app idle threshold; 2 minutes for Roblox and Minecraft

- Status: Accepted
- Date: 2026-12-24

## Context

Active play requires input within an idle threshold, 30s for everything. In Roblox and
Minecraft a child is often still playing while touching nothing: waiting for a build, a timer,
a round. At 30s that time is under-counted. Keyboard and mouse input cannot tell waiting from
having walked away.

## Decision

A rule may set `idle_threshold_seconds`. It replaces the config-wide threshold while that rule
matches the foreground window. The example config sets 120 on the Roblox and Minecraft player
rules; everything else stays at 30. The `-idle` report option overrides all thresholds.

120 is a starting value, to be tuned against the evening test's notes.

## Alternatives considered

- **Raise the config-wide threshold:** also loosens allowed apps and quieter games.
- **A separate `games` map keyed by app id:** avoids repeating the value on a game's several
  player rules, but adds a second place to describe an app. A field on the rule is simpler.
- **Audio or GPU activity to detect waiting:** needs new probe code, and whether either
  separates waiting from away is untested.

## Consequences

- Each walk-away can now count up to 2 minutes of play in these games instead of 30s.
- A game with several player rules (Minecraft Bedrock and Java) needs the value on each.
- No schema or record change. Existing logs are re-scored with the current config
  ([ADR 0004](0004-raw-facts-reclassify.md)). The `start` record still logs only the
  config-wide value; its config hash identifies the rest.
- An installed `config.json` is kept on reinstall, so it needs the field added by hand or
  `install.ps1 -OverwriteConfig`.
