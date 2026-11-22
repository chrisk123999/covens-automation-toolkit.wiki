[CAT API](../wiki/API) / actorUtils

# actorUtils

```ts
actorUtils: object;
```

Defined in: [utilities/actorUtils.mjs:624](https://github.com/chrisk123999/covens-automation-toolkit/blob/b96e82c169680c47c571cf795576d64f3754b08e/scripts/utilities/actorUtils.mjs#L624)

## Type Declaration

### addExhaustion

```ts
addExhaustion: (actor: Actor5e, amount?: number) => Promise<any>;
```

Raise an actor's exhaustion, capped at the system's highest level.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `actor` | `Actor5e` | `undefined` | Actor to act on. |
| `amount?` | `number` | `1` | Levels to add. |

#### Returns

`Promise`\<`any`\>

### addFavorites

```ts
addFavorites: (actor: Actor, entities: any[]) => Promise<void>;
```

Add items or activities to this actor's favorites, delegating to a GM when the user lacks permission.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor` | Actor to act on. |
| `entities` | `any`[] | Items or activities to favourite. |

#### Returns

`Promise`\<`void`\>

### applyConditions

```ts
applyConditions: (actor: Actor5e, conditions: string[], options?: object) => Promise<ActiveEffect>;
```

Create active effects on this actor for each provided condition id, unless the actor is immune or already has
a dedicated effect for conveying the condition.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to act on. |
| `conditions` | `string`[] | Condition ids to apply. |
| `options?` | \{ `overlay?`: `boolean`; \} | Additional options. |
| `options.overlay?` | `boolean` | Whether to show the icon as an overlay (default false) |

#### Returns

`Promise`\<`ActiveEffect`\>

### checkTrait

```ts
checkTrait: (actor: Actor5e, type: string, trait: string) => boolean;
```

Check whether this actor has the trait of the given type.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | The actor to check |
| `type` | `string` | Trait type (e.g. "dr" for damage resistance) |
| `trait` | `string` | Trait value (e.g. "fire" for resistance to fire) |

#### Returns

`boolean`

### confirmBonusAction

```ts
confirmBonusAction: (actor: Actor5e, title: string, content: string, options?: object) => Promise<boolean>;
```

Ask to spend this actor's bonus action, and mark it used on yes.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor whose bonus action is spent. |
| `title` | `string` | Window title. |
| `content` | `string` | Prompt text. |
| `options?` | \{ `userId?`: `string`; \} | Additional options. |
| `options.userId?` | `string` | User the dialog is shown to. |

#### Returns

`Promise`\<`boolean`\>

Whether the bonus action was spent.

### createActor

```ts
createActor: (actorData: object) => Actor5e;
```

Given actor data, create an actor. Socket to the GM if necessary.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actorData` | `object` | Actor data to create. |

#### Returns

`Actor5e`

### getBestAbility

```ts
getBestAbility: (actor: Actor5e, abilities?: string[]) => string;
```

Get this actor's best ability by modifier, provided a list of ability keys.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to act on. |
| `abilities?` | `string`[] | Abilities to choose between; the best is returned. |

#### Returns

`string`

### getBestSave

```ts
getBestSave: (actor: Actor5e, abilities?: string[]) => string;
```

Get this actor's best saving throw by modifier, provided a list of ability keys.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to act on. |
| `abilities?` | `string`[] | Abilities to choose between; the best is returned. |

#### Returns

`string`

### getBestSkill

```ts
getBestSkill: (actor: Actor5e, skills?: string[]) => string;
```

Get this actor's best skill by modifier, provided a list of skill keys.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to act on. |
| `skills?` | `string`[] | Skills to choose between; the best is returned. |

#### Returns

`string`

### getBestTool

```ts
getBestTool: (actor: Actor5e, tools?: string[]) => string;
```

Get this actor's best tool by modifier, provided a list of tool keys.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to act on. |
| `tools?` | `string`[] | Tools to choose between; the best is returned. |

#### Returns

`string`

### getCastableSpells

```ts
getCastableSpells: (actor: Actor5e, options?: object) => Item[];
```

Get all spells which are currently castable by the actor, considering each spell's consumption, optionally
filtering by a list of provided identifiers.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to act on. |
| `options?` | \{ `identifiers?`: `string`[]; \} | Additional options. |
| `options.identifiers?` | `string`[] | Only spells with these identifiers. |

#### Returns

`Item`[]

### getCR

```ts
getCR: (actor: Actor) => number;
```

Get this actor's challenge rating, derived from proficiency when it has none.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor` | Actor to act on. |

#### Returns

`number`

### getEffectByIdentifier

```ts
getEffectByIdentifier: (actor: Actor5e, identifier: string, options?: object) => any;
```

Get the first (or all) effect applicable to this actor which matches the provided identifier.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to act on. |
| `identifier` | `string` | Identifier to match. |
| `options?` | \{ `multiple?`: `boolean`; \} | Additional options. |
| `options.multiple?` | `boolean` | Whether to return all effects matching the identifier (default false) |

#### Returns

`any`

### getEffectByStatusID

```ts
getEffectByStatusID: (actor: Actor5e, id: string) => any;
```

Get the active effect created explicitly to convey a given status effect on this actor, if any.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to act on. |
| `id` | `string` | Status effect id to match. |

#### Returns

`any`

### getEffects

```ts
getEffects: (actor: Actor5e, options?: object) => ActiveEffect[];
```

Get all applicable effects on an actor, optionally including item-applied enchantments (not by default).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to act on. |
| `options?` | \{ `includeItemEffects?`: `boolean`; \} | Additional options. |
| `options.includeItemEffects?` | `boolean` | Also include effects on the actor's items. |

#### Returns

`ActiveEffect`[]

### getEncounterMembers

```ts
getEncounterMembers: (actor: Actor5e) => Actor5e[];
```

Given an Encounter actor, get all unique base actors of the Encounter; quantity is ignored.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to act on. |

#### Returns

`Actor5e`[]

### getEncounters

```ts
getEncounters: (actor: Actor5e) => Actor5e[];
```

Get all Encounter actors in the world which contain this actor as a member.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to act on. |

#### Returns

`Actor5e`[]

### getEquippedWeapons

```ts
getEquippedWeapons: (actor: Actor5e) => Item[];
```

Get all equipped weapons on this actor.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to act on. |

#### Returns

`Item`[]

### getEquivalentSpellSlotName

```ts
getEquivalentSpellSlotName: (actor: Actor5e, level: number, options?: object) => string | undefined;
```

Get the slot name (e.g. "spell2") corresponding to a given cast level.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to act on. |
| `level` | `number` | Spell level. |
| `options?` | \{ `canCast?`: `boolean`; \} | Additional options. |
| `options.canCast?` | `boolean` | Whether to return only if the actor is able to cast a spell of this slot (default false) |

#### Returns

`string` \| `undefined`

### getFirstToken

```ts
getFirstToken: (actor: Actor5e) => any;
```

Get the first active token representing this actor in the current scene.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to act on. |

#### Returns

`any`

### getGroups

```ts
getGroups: (actor: Actor5e) => Actor5e[];
```

Get all Group actors in the world which contain this actor as a member.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to act on. |

#### Returns

`Actor5e`[]

### getItemByIdentifier

```ts
getItemByIdentifier: (actor: Actor5e, identifier: string, options?: object) => any;
```

Get an item (or all items) on this actor which match the provided identifier.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to act on. |
| `identifier` | `string` | Identifier to match. |
| `options?` | \{ `multiple?`: `boolean`; `type?`: `string`; \} | Additional options. |
| `options.multiple?` | `boolean` | Whether to return all items matching the identifier (default false) |
| `options.type?` | `string` | The item type to find. Possible values are the keys of CONFIG.Item.typeLabels. |

#### Returns

`any`

### getItemByIdentifiers

```ts
getItemByIdentifiers: (actor: Actor5e, identifiers: string[], options?: object) => any;
```

Get an item (or all items) on this actor which match any of the provided identifiers.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to act on. |
| `identifiers` | `string`[] | A list of aliases for the same thing. |
| `options?` | \{ `multiple?`: `boolean`; `type?`: `string`; \} | Additional options. |
| `options.multiple?` | `boolean` | Whether to return all items matching the identifiers (default false) |
| `options.type?` | `string` | The item type to find. Possible values are the keys of CONFIG.Item.typeLabels. |

#### Returns

`any`

### getLevelOrCR

```ts
getLevelOrCR: (actor: Actor) => number;
```

This actor's character level, or its challenge rating when it has no levels.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor` | Actor to act on. |

#### Returns

`number`

### getMaxCastLevel

```ts
getMaxCastLevel: (actor: Actor) => number;
```

Get the highest spell slot level this actor has, counting pact slots.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor` | Actor to act on. |

#### Returns

`number`

Zero when the actor has no slots.

### getSavedCastData

```ts
getSavedCastData: (actor: Actor5e) => 
  | {
  baseLevel?: number;
  castLevel?: number;
  saveDC?: number;
}
  | undefined;
```

Get CAT-flagged cast data on an actor.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to act on. |

#### Returns

  \| \{
  `baseLevel?`: `number`;
  `castLevel?`: `number`;
  `saveDC?`: `number`;
\}
  \| `undefined`

### getSense

```ts
getSense: (actor: Actor5e, sense: string) => number;
```

Get one of the actor's sense ranges in feet.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to read from. |
| `sense` | `string` | Sense key, such as darkvision. |

#### Returns

`number`

### getSize

```ts
getSize: (actor: Actor, returnString?: boolean) => string | number;
```

Get this actor's size.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor` | Actor to act on. |
| `returnString?` | `boolean` | Return the size key rather than its numeric rank. |

#### Returns

`string` \| `number`

### getSpeed

```ts
getSpeed: (actor: Actor5e, type?: string) => number;
```

Get one of the actor's speeds in feet.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `actor` | `Actor5e` | `undefined` | Actor to read from. |
| `type?` | `string` | `'walk'` | Movement type, or max for the fastest. |

#### Returns

`number`

### getSpellSlotKey

```ts
getSpellSlotKey: (actor: Actor, level: string | number) => string | undefined;
```

Find the `system.spells` key holding slots of a given level, including pact slots.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor` | Actor to act on. |
| `level` | `string` \| `number` | Spell level. |

#### Returns

`string` \| `undefined`

### getStatusSources

```ts
getStatusSources: (actor: Actor5e, ids: string[]) => ActiveEffect[] | undefined;
```

Get all active effects that are causing each status.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to act on. |
| `ids` | `string`[] | One or more status effect id to match. |

#### Returns

`ActiveEffect`[] \| `undefined`

### getTokens

```ts
getTokens: (actor: Actor5e) => TokenDocument[];
```

Get all active tokens representing this actor in the current scene.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to act on. |

#### Returns

`TokenDocument`[]

### getVehicles

```ts
getVehicles: (actor: Actor5e, options?: object) => any;
```

Get all Vehicle actors in the world which contain this actor in any of the provided positions.
Default positions are any of "crew", "passenger", and "draft"

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to act on. |
| `options?` | \{ `positions?`: `string`[]; \} | Additional options. |
| `options.positions?` | `string`[] | Crew positions to include. |

#### Returns

`any`

### hasNoReactions

```ts
hasNoReactions: (actor: Actor5e) => boolean;
```

Whether this actor has the system's `No Reactions` effect.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to act on. |

#### Returns

`boolean`

### hasSpellSlots

```ts
hasSpellSlots: (actor: Actor, atLeast?: number) => boolean;
```

Whether this actor has any spell slot available at or above a given level.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `actor` | `Actor` | `undefined` | Actor to act on. |
| `atLeast?` | `number` | `0` | Minimum slot level. |

#### Returns

`boolean`

### hasStatusFromActor

```ts
hasStatusFromActor: (actor: Actor, statusIds: string[], sourceActor: Actor) => boolean;
```

Whether this actor has one of these statuses from an effect that the source actor applied.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor` | Actor to check. |
| `statusIds` | `string`[] | Status ids to look for. |
| `sourceActor` | `Actor` | Actor that must have applied the effect. |

#### Returns

`boolean`

### hasTools

```ts
hasTools: (actor: Actor5e, baseItems: string[], options?: object) => boolean;
```

Whether the actor has one of these tools, as a tool item or a check activity on another item.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to act on. |
| `baseItems` | `string`[] | Tool keys from CONFIG.DND5E.tools. |
| `options?` | \{ `equipped?`: `boolean`; \} | Additional options. |
| `options.equipped?` | `boolean` | Only count equipped items. |

#### Returns

`boolean`

### hasUsedBonusAction

```ts
hasUsedBonusAction: (actor: Actor5e) => boolean;
```

Return whether this actor has used their bonus action.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to act on. |

#### Returns

`boolean`

### hasUsedReaction

```ts
hasUsedReaction: (actor: Actor5e) => boolean;
```

Return whether this actor has used their reaction or has the system's No Reactions effect.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to act on. |

#### Returns

`boolean`

### isBloodied

```ts
isBloodied: (actor: Actor5e) => boolean;
```

Whether this actor is at or below half its hit point maximum.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to check. |

#### Returns

`boolean`

### isMasteryEnabled

```ts
isMasteryEnabled: (actor: Actor5e) => boolean;
```

Whether the Weapon Mastery setting applies masteries for this actor.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to check. |

#### Returns

`boolean`

### isWounded

```ts
isWounded: (actor: Actor5e) => boolean;
```

Whether this actor has lost any hit points.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to check. |

#### Returns

`boolean`

### recoverSpellSlots

```ts
recoverSpellSlots: (actor: Actor5e, level: string | number, options?: object) => Promise<void>;
```

Recover spell slots of a given level or slot key (e.g. 2 or "pact").

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to act on. |
| `level` | `string` \| `number` | Spell level. |
| `options?` | \{ `amount?`: `number`; \} | Additional options. |
| `options.amount?` | `number` | Number of slots. |

#### Returns

`Promise`\<`void`\>

### removeFavorites

```ts
removeFavorites: (actor: Actor, entities: any[]) => Promise<void>;
```

Remove items or activities from this actor's favorites, delegating to a GM when the user lacks permission.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor` | Actor to act on. |
| `entities` | `any`[] | Items or activities to favourite. |

#### Returns

`Promise`\<`void`\>

### setBonusActionUsed

```ts
setBonusActionUsed: (actor: Actor) => Promise<void>;
```

Mark this actor's bonus action as used for the current round.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor` | Actor to act on. |

#### Returns

`Promise`\<`void`\>

### setReactionUsed

```ts
setReactionUsed: (actor: Actor) => Promise<void>;
```

Mark this actor's reaction as used for the current round.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor` | Actor to act on. |

#### Returns

`Promise`\<`void`\>

### spendHitDice

```ts
spendHitDice: (actor: Actor5e, selections: false | object[], options?: object) => Promise<{
  count: number;
  formula: string;
  roll: any;
}>;
```

Spend the dice picked with dialogUtils.selectHitDie and roll them.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor whose roll data the roll uses. |
| `selections` | `false` \| `object`[] | Result of dialogUtils.selectHitDie. |
| `options?` | \{ `roll?`: `boolean`; \} | Additional options. |
| `options.roll?` | `boolean` | Evaluate a roll of the spent dice. |

#### Returns

`Promise`\<\{
  `count`: `number`;
  `formula`: `string`;
  `roll`: `any`;
\}\>

Formula is empty and roll undefined when nothing was spent.

### spendSpellSlots

```ts
spendSpellSlots: (actor: Actor5e, level: string | number, options?: object) => Promise<void>;
```

Spend spell slots of a given level or slot key (e.g. 2 or "pact").

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to act on. |
| `level` | `string` \| `number` | Spell level. |
| `options?` | \{ `amount?`: `number`; \} | Additional options. |
| `options.amount?` | `number` | Number of slots. |

#### Returns

`Promise`\<`void`\>

### typeOrRace

```ts
typeOrRace: (actor: Actor) => string;
```

Get this actor's creature type, falling back to its race.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor` | Actor to act on. |

#### Returns

`string`
