[CAT API](../wiki/API) / actorUtils

# actorUtils

> **actorUtils**: `object`

Defined in: [utilities/actorUtils.mjs:624](https://github.com/chrisk123999/covens-automation-toolkit/blob/fbc6e7f2e5c21b30bf216b1f7e4576964aa68d51/scripts/utilities/actorUtils.mjs#L624)

## Type Declaration

### addExhaustion

> **addExhaustion**: (`actor`, `amount?`) => `Promise`\<`any`\>

Raise an actor's exhaustion, capped at the system's highest level.

#### Parameters

##### actor

`Actor5e`

Actor to act on.

##### amount?

`number` = `1`

Levels to add.

#### Returns

`Promise`\<`any`\>

### addFavorites

> **addFavorites**: (`actor`, `entities`) => `Promise`\<`void`\>

Add items or activities to this actor's favorites, delegating to a GM when the user lacks permission.

#### Parameters

##### actor

`Actor`

Actor to act on.

##### entities

`any`[]

Items or activities to favourite.

#### Returns

`Promise`\<`void`\>

### applyConditions

> **applyConditions**: (`actor`, `conditions`, `options?`) => `Promise`\<`ActiveEffect`\>

Create active effects on this actor for each provided condition id, unless the actor is immune or already has
a dedicated effect for conveying the condition.

#### Parameters

##### actor

`Actor5e`

Actor to act on.

##### conditions

`string`[]

Condition ids to apply.

##### options?

Additional options.

###### overlay?

`boolean` = `false`

Whether to show the icon as an overlay (default false)

#### Returns

`Promise`\<`ActiveEffect`\>

### checkTrait

> **checkTrait**: (`actor`, `type`, `trait`) => `boolean`

Check whether this actor has the trait of the given type.

#### Parameters

##### actor

`Actor5e`

The actor to check

##### type

`string`

Trait type (e.g. "dr" for damage resistance)

##### trait

`string`

Trait value (e.g. "fire" for resistance to fire)

#### Returns

`boolean`

### confirmBonusAction

> **confirmBonusAction**: (`actor`, `title`, `content`, `options?`) => `Promise`\<`boolean`\>

Ask to spend this actor's bonus action, and mark it used on yes.

#### Parameters

##### actor

`Actor5e`

Actor whose bonus action is spent.

##### title

`string`

Window title.

##### content

`string`

Prompt text.

##### options?

Additional options.

###### userId?

`string`

User the dialog is shown to.

#### Returns

`Promise`\<`boolean`\>

Whether the bonus action was spent.

### createActor

> **createActor**: (`actorData`) => `Actor5e`

Given actor data, create an actor. Socket to the GM if necessary.

#### Parameters

##### actorData

`object`

Actor data to create.

#### Returns

`Actor5e`

### getBestAbility

> **getBestAbility**: (`actor`, `abilities?`) => `string`

Get this actor's best ability by modifier, provided a list of ability keys.

#### Parameters

##### actor

`Actor5e`

Actor to act on.

##### abilities?

`string`[] = `...`

Abilities to choose between; the best is returned.

#### Returns

`string`

### getBestSave

> **getBestSave**: (`actor`, `abilities?`) => `string`

Get this actor's best saving throw by modifier, provided a list of ability keys.

#### Parameters

##### actor

`Actor5e`

Actor to act on.

##### abilities?

`string`[] = `...`

Abilities to choose between; the best is returned.

#### Returns

`string`

### getBestSkill

> **getBestSkill**: (`actor`, `skills?`) => `string`

Get this actor's best skill by modifier, provided a list of skill keys.

#### Parameters

##### actor

`Actor5e`

Actor to act on.

##### skills?

`string`[] = `...`

Skills to choose between; the best is returned.

#### Returns

`string`

### getBestTool

> **getBestTool**: (`actor`, `tools?`) => `string`

Get this actor's best tool by modifier, provided a list of tool keys.

#### Parameters

##### actor

`Actor5e`

Actor to act on.

##### tools?

`string`[] = `...`

Tools to choose between; the best is returned.

#### Returns

`string`

### getCastableSpells

> **getCastableSpells**: (`actor`, `options?`) => `Item`[]

Get all spells which are currently castable by the actor, considering each spell's consumption, optionally
filtering by a list of provided identifiers.

#### Parameters

##### actor

`Actor5e`

Actor to act on.

##### options?

Additional options.

###### identifiers?

`string`[] = `[]`

Only spells with these identifiers.

#### Returns

`Item`[]

### getCR

> **getCR**: (`actor`) => `number`

Get this actor's challenge rating, derived from proficiency when it has none.

#### Parameters

##### actor

`Actor`

Actor to act on.

#### Returns

`number`

### getEffectByIdentifier

> **getEffectByIdentifier**: (`actor`, `identifier`, `options?`) => `any`

Get the first (or all) effect applicable to this actor which matches the provided identifier.

#### Parameters

##### actor

`Actor5e`

Actor to act on.

##### identifier

`string`

Identifier to match.

##### options?

Additional options.

###### multiple?

`boolean` = `false`

Whether to return all effects matching the identifier (default false)

#### Returns

`any`

### getEffectByStatusID

> **getEffectByStatusID**: (`actor`, `id`) => `any`

Get the active effect created explicitly to convey a given status effect on this actor, if any.

#### Parameters

##### actor

`Actor5e`

Actor to act on.

##### id

`string`

Status effect id to match.

#### Returns

`any`

### getEffects

> **getEffects**: (`actor`, `options?`) => `ActiveEffect`[]

Get all applicable effects on an actor, optionally including item-applied enchantments (not by default).

#### Parameters

##### actor

`Actor5e`

Actor to act on.

##### options?

Additional options.

###### includeItemEffects?

`boolean` = `false`

Also include effects on the actor's items.

#### Returns

`ActiveEffect`[]

### getEncounterMembers

> **getEncounterMembers**: (`actor`) => `Actor5e`[]

Given an Encounter actor, get all unique base actors of the Encounter; quantity is ignored.

#### Parameters

##### actor

`Actor5e`

Actor to act on.

#### Returns

`Actor5e`[]

### getEncounters

> **getEncounters**: (`actor`) => `Actor5e`[]

Get all Encounter actors in the world which contain this actor as a member.

#### Parameters

##### actor

`Actor5e`

Actor to act on.

#### Returns

`Actor5e`[]

### getEquippedWeapons

> **getEquippedWeapons**: (`actor`) => `Item`[]

Get all equipped weapons on this actor.

#### Parameters

##### actor

`Actor5e`

Actor to act on.

#### Returns

`Item`[]

### getEquivalentSpellSlotName

> **getEquivalentSpellSlotName**: (`actor`, `level`, `options?`) => `string` \| `undefined`

Get the slot name (e.g. "spell2") corresponding to a given cast level.

#### Parameters

##### actor

`Actor5e`

Actor to act on.

##### level

`number`

Spell level.

##### options?

Additional options.

###### canCast?

`boolean` = `false`

Whether to return only if the actor is able to cast a spell of this slot (default false)

#### Returns

`string` \| `undefined`

### getFirstToken

> **getFirstToken**: (`actor`) => `any`

Get the first active token representing this actor in the current scene.

#### Parameters

##### actor

`Actor5e`

Actor to act on.

#### Returns

`any`

### getGroups

> **getGroups**: (`actor`) => `Actor5e`[]

Get all Group actors in the world which contain this actor as a member.

#### Parameters

##### actor

`Actor5e`

Actor to act on.

#### Returns

`Actor5e`[]

### getItemByIdentifier

> **getItemByIdentifier**: (`actor`, `identifier`, `options?`) => `any`

Get an item (or all items) on this actor which match the provided identifier.

#### Parameters

##### actor

`Actor5e`

Actor to act on.

##### identifier

`string`

Identifier to match.

##### options?

Additional options.

###### multiple?

`boolean` = `false`

Whether to return all items matching the identifier (default false)

###### type?

`string`

The item type to find. Possible values are the keys of CONFIG.Item.typeLabels.

#### Returns

`any`

### getItemByIdentifiers

> **getItemByIdentifiers**: (`actor`, `identifiers`, `options?`) => `any`

Get an item (or all items) on this actor which match any of the provided identifiers.

#### Parameters

##### actor

`Actor5e`

Actor to act on.

##### identifiers

`string`[]

A list of aliases for the same thing.

##### options?

Additional options.

###### multiple?

`boolean` = `false`

Whether to return all items matching the identifiers (default false)

###### type?

`string`

The item type to find. Possible values are the keys of CONFIG.Item.typeLabels.

#### Returns

`any`

### getLevelOrCR

> **getLevelOrCR**: (`actor`) => `number`

This actor's character level, or its challenge rating when it has no levels.

#### Parameters

##### actor

`Actor`

Actor to act on.

#### Returns

`number`

### getMaxCastLevel

> **getMaxCastLevel**: (`actor`) => `number`

Get the highest spell slot level this actor has, counting pact slots.

#### Parameters

##### actor

`Actor`

Actor to act on.

#### Returns

`number`

Zero when the actor has no slots.

### getSavedCastData

> **getSavedCastData**: (`actor`) => \{ `baseLevel?`: `number`; `castLevel?`: `number`; `saveDC?`: `number`; \} \| `undefined`

Get CAT-flagged cast data on an actor.

#### Parameters

##### actor

`Actor5e`

Actor to act on.

#### Returns

\{ `baseLevel?`: `number`; `castLevel?`: `number`; `saveDC?`: `number`; \} \| `undefined`

### getSense

> **getSense**: (`actor`, `sense`) => `number`

Get one of the actor's sense ranges in feet.

#### Parameters

##### actor

`Actor5e`

Actor to read from.

##### sense

`string`

Sense key, such as darkvision.

#### Returns

`number`

### getSize

> **getSize**: (`actor`, `returnString?`) => `string` \| `number`

Get this actor's size.

#### Parameters

##### actor

`Actor`

Actor to act on.

##### returnString?

`boolean`

Return the size key rather than its numeric rank.

#### Returns

`string` \| `number`

### getSpeed

> **getSpeed**: (`actor`, `type?`) => `number`

Get one of the actor's speeds in feet.

#### Parameters

##### actor

`Actor5e`

Actor to read from.

##### type?

`string` = `'walk'`

Movement type, or max for the fastest.

#### Returns

`number`

### getSpellSlotKey

> **getSpellSlotKey**: (`actor`, `level`) => `string` \| `undefined`

Find the `system.spells` key holding slots of a given level, including pact slots.

#### Parameters

##### actor

`Actor`

Actor to act on.

##### level

`string` \| `number`

Spell level.

#### Returns

`string` \| `undefined`

### getStatusSources

> **getStatusSources**: (`actor`, `ids`) => `ActiveEffect`[] \| `undefined`

Get all active effects that are causing each status.

#### Parameters

##### actor

`Actor5e`

Actor to act on.

##### ids

`string`[]

One or more status effect id to match.

#### Returns

`ActiveEffect`[] \| `undefined`

### getTokens

> **getTokens**: (`actor`) => `TokenDocument`[]

Get all active tokens representing this actor in the current scene.

#### Parameters

##### actor

`Actor5e`

Actor to act on.

#### Returns

`TokenDocument`[]

### getVehicles

> **getVehicles**: (`actor`, `options?`) => `any`

Get all Vehicle actors in the world which contain this actor in any of the provided positions.
Default positions are any of "crew", "passenger", and "draft"

#### Parameters

##### actor

`Actor5e`

Actor to act on.

##### options?

Additional options.

###### positions?

`string`[] = `...`

Crew positions to include.

#### Returns

`any`

### hasNoReactions

> **hasNoReactions**: (`actor`) => `boolean`

Whether this actor has the system's `No Reactions` effect.

#### Parameters

##### actor

`Actor5e`

Actor to act on.

#### Returns

`boolean`

### hasSpellSlots

> **hasSpellSlots**: (`actor`, `atLeast?`) => `boolean`

Whether this actor has any spell slot available at or above a given level.

#### Parameters

##### actor

`Actor`

Actor to act on.

##### atLeast?

`number` = `0`

Minimum slot level.

#### Returns

`boolean`

### hasStatusFromActor

> **hasStatusFromActor**: (`actor`, `statusIds`, `sourceActor`) => `boolean`

Whether this actor has one of these statuses from an effect that the source actor applied.

#### Parameters

##### actor

`Actor`

Actor to check.

##### statusIds

`string`[]

Status ids to look for.

##### sourceActor

`Actor`

Actor that must have applied the effect.

#### Returns

`boolean`

### hasTools

> **hasTools**: (`actor`, `baseItems`, `options?`) => `boolean`

Whether the actor has one of these tools, as a tool item or a check activity on another item.

#### Parameters

##### actor

`Actor5e`

Actor to act on.

##### baseItems

`string`[]

Tool keys from CONFIG.DND5E.tools.

##### options?

Additional options.

###### equipped?

`boolean` = `true`

Only count equipped items.

#### Returns

`boolean`

### hasUsedBonusAction

> **hasUsedBonusAction**: (`actor`) => `boolean`

Return whether this actor has used their bonus action.

#### Parameters

##### actor

`Actor5e`

Actor to act on.

#### Returns

`boolean`

### hasUsedReaction

> **hasUsedReaction**: (`actor`) => `boolean`

Return whether this actor has used their reaction or has the system's No Reactions effect.

#### Parameters

##### actor

`Actor5e`

Actor to act on.

#### Returns

`boolean`

### isBloodied

> **isBloodied**: (`actor`) => `boolean`

Whether this actor is at or below half its hit point maximum.

#### Parameters

##### actor

`Actor5e`

Actor to check.

#### Returns

`boolean`

### isMasteryEnabled

> **isMasteryEnabled**: (`actor`) => `boolean`

Whether the Weapon Mastery setting applies masteries for this actor.

#### Parameters

##### actor

`Actor5e`

Actor to check.

#### Returns

`boolean`

### isWounded

> **isWounded**: (`actor`) => `boolean`

Whether this actor has lost any hit points.

#### Parameters

##### actor

`Actor5e`

Actor to check.

#### Returns

`boolean`

### recoverSpellSlots

> **recoverSpellSlots**: (`actor`, `level`, `options?`) => `Promise`\<`void`\>

Recover spell slots of a given level or slot key (e.g. 2 or "pact").

#### Parameters

##### actor

`Actor5e`

Actor to act on.

##### level

`string` \| `number`

Spell level.

##### options?

Additional options.

###### amount?

`number` = `1`

Number of slots.

#### Returns

`Promise`\<`void`\>

### removeFavorites

> **removeFavorites**: (`actor`, `entities`) => `Promise`\<`void`\>

Remove items or activities from this actor's favorites, delegating to a GM when the user lacks permission.

#### Parameters

##### actor

`Actor`

Actor to act on.

##### entities

`any`[]

Items or activities to favourite.

#### Returns

`Promise`\<`void`\>

### setBonusActionUsed

> **setBonusActionUsed**: (`actor`) => `Promise`\<`void`\>

Mark this actor's bonus action as used for the current round.

#### Parameters

##### actor

`Actor`

Actor to act on.

#### Returns

`Promise`\<`void`\>

### setReactionUsed

> **setReactionUsed**: (`actor`) => `Promise`\<`void`\>

Mark this actor's reaction as used for the current round.

#### Parameters

##### actor

`Actor`

Actor to act on.

#### Returns

`Promise`\<`void`\>

### spendHitDice

> **spendHitDice**: (`actor`, `selections`, `options?`) => `Promise`\<\{ `count`: `number`; `formula`: `string`; `roll`: `any`; \}\>

Spend the dice picked with dialogUtils.selectHitDie and roll them.

#### Parameters

##### actor

`Actor5e`

Actor whose roll data the roll uses.

##### selections

`false` \| `object`[]

Result of dialogUtils.selectHitDie.

##### options?

Additional options.

###### roll?

`boolean` = `true`

Evaluate a roll of the spent dice.

#### Returns

`Promise`\<\{ `count`: `number`; `formula`: `string`; `roll`: `any`; \}\>

Formula is empty and roll undefined when nothing was spent.

### spendSpellSlots

> **spendSpellSlots**: (`actor`, `level`, `options?`) => `Promise`\<`void`\>

Spend spell slots of a given level or slot key (e.g. 2 or "pact").

#### Parameters

##### actor

`Actor5e`

Actor to act on.

##### level

`string` \| `number`

Spell level.

##### options?

Additional options.

###### amount?

`number` = `1`

Number of slots.

#### Returns

`Promise`\<`void`\>

### typeOrRace

> **typeOrRace**: (`actor`) => `string`

Get this actor's creature type, falling back to its race.

#### Parameters

##### actor

`Actor`

Actor to act on.

#### Returns

`string`
