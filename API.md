# CAT API

## Utilities

| Utility | Description |
| ------ | ------ |
| [activityUtils](../wiki/activityUtils) | Activity reads and data copies: save DCs, cast data, conditions, damage, ranges, durations and consumption. |
| [actorUtils](../wiki/actorUtils) | Actor lookups and changes: effects, items, tokens, traits, spell slots, conditions, action economy and group membership. |
| [animationUtils](../wiki/animationUtils) | Registered animation lookups, simple Sequencer effects and checks for animation modules. Covers Sequencer, JB2A, Animated Spell Effects: Cartoon, AA and BLFX. |
| [automationUtils](../wiki/automationUtils) | Automations applied to items: status, config values, source priority and applying an automation. Also covers generic macro config, animation selections stored in config, and called events. |
| [combatUtils](../wiki/combatUtils) | Turn checks and per-turn stamps. A stamp records that a token already did something on the current combat turn, such as triggering a once-per-turn effect. |
| [compendiumUtils](../wiki/compendiumUtils) | Compendium lookups by identifier, name or slug, and pickers built on CAT's compendium browser. Spell and monster lookups default to the compendiums enabled in CAT's settings. |
| [crosshairUtils](../wiki/crosshairUtils) | Crosshair aiming and path drawing on the viewed canvas. Ranges are given in feet and checked against the scene's grid and diagonal rule. |
| [dataUtils](../wiki/dataUtils) | Builders for document and effect data before creation, metric conversion, and roll data for formulas. |
| [dialogUtils](../wiki/dialogUtils) | Prompts and confirmation dialogs built on CAT's dialog window. Every prompt can be shown to another user, and the Who Answers Dialogs setting can hand a player's prompt to the GM. |
| [distanceUtils](../wiki/distanceUtils) | Distance conversion and measurement. CAT stores and compares every distance in feet; these helpers move between feet, the scene's grid units, grid spaces and canvas pixels. |
| [documentUtils](../wiki/documentUtils) | Document reads and writes. Writes go through a GM when the user doesn't own the document, and the readers cover CAT identifiers, rules, cast data and effect data. |
| [effectUtils](../wiki/effectUtils) | Active effect creation, origins, conditions, durations and concentration. |
| [folderUtils](../wiki/folderUtils) | Folder creation and folder contents across the world and Actor compendiums. |
| [genericUtils](../wiki/genericUtils) | Wrappers over `foundry.utils` for macros, plus notifications, delays and small formatters. |
| [itemUtils](../wiki/itemUtils) | Item lookups, creation, enchantments, hidden activities and CAT description blocks. Ranges come back in feet. |
| [queryUtils](../wiki/queryUtils) | GM and owner lookups, and queries that run CAT code on another user's client. |
| [regionUtils](../wiki/regionUtils) | Region lookups, geometry and path regions. Covers regions placed by activities, path regions with walls and wall panels, and the region flags CAT reads for visibility and spell wards. |
| [rollUtils](../wiki/rollUtils) | Dice rolls, changes to rolls that have already been made, and roll requests sent to another actor's owner. |
| [summonUtils](../wiki/summonUtils) | Summon creation, placement and lookups. A summon is a linked sidebar actor copied from a source actor and tracked as a `Summon` with its owner, source item and duration. |
| [tokenUtils](../wiki/tokenUtils) | Token measurement, vision, light, forced movement and grapples. Distances in and out of these functions are in feet. |
| [uiUtils](../wiki/uiUtils) | Window placement, dragging and detaching for CAT's application windows, plus html enrichment and popover positioning. |
| [workflowUtils](../wiki/workflowUtils) | Midi-qol workflows (`MidiQOL.Workflow`): using items and activities through midi, and changing a workflow's targets, rolls and damage while it runs. |
