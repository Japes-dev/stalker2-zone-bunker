# ZoneBunker — mod context for the agent

**First read `harness/AGENTS.md`**: the shared rules, tester workflow, pipeline and game knowledge for every
Stalker 2 mod. They apply here. This file holds only what is specific to this mod.

Purpose: An immersive underground player headquarters in the Zone.

Repo `Japes-dev/stalker2-zone-bunker`, Zone Kit plugin `ZoneBunker` (`/ZoneBunker/`), asset prefix `ZoneBunk`. Created from the
harness on 2026-12-17.

## Current state (one line per checkpoint / release: date, what changed, what the tester confirmed in game)
- 2026-12-17: tester selected `ZoneBunker` in the Zone Kit; the editor-generated GameFeatureData was saved
  and mirrored to `zonekit/ZoneBunker/Content/ZoneBunker.uasset`. Next: kit research for PLAN.md.

## Key facts (verified; cite file:line in the kit)
- _(fill in as research lands)_

## Assets this mod may override
- _(none yet; see harness/docs/compatibility.md before adding any)_

## Files
- `PLAN.md` plan and test matrix · `BUILD.md` every edit asset by asset · `zonekit/README.md` engineering log
  (what each test showed, dead ends) · `zonekit/ZoneBunker/` plugin mirror · `zonekit/tools/` mod-specific generators
  and classifier lists · `zonekit/builds/` checkpoint and release paks · `mod.json` names and pak suffixes.
- `CLAUDE.md` / `GEMINI.md` only import `harness/AGENTS.md` and this file, for tools that don't read `AGENTS.md`.

## Release (only when the tester says "cut a release")
Follow `harness/docs/pipeline.md` § Release. Nexus page: _(record the mod id here once it exists)_.
