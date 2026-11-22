[CAT API](../wiki/API) / actorUtils

# actorUtils

Actor lookups, traits, spell slots, conditions and resources.

## Functions

### addExhaustion()

```ts
function addExhaustion(actor: Actor5e, amount?: number): Promise<any>;
```

Defined in: [utilities/actorUtils.mjs:450](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L450)

Raise an actor's exhaustion, capped at the system's highest level.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | `undefined` | Actor to act on. |
| `amount?` | `number` | `1` | Levels to add. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`any`\>

***

### addFavorites()

```ts
function addFavorites(actor: Actor, entities: (
  | Activity
| Item)[]): Promise<void>;
```

Defined in: [utilities/actorUtils.mjs:558](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L558)

Add items or activities to this actor's favorites, delegating to a GM when the user lacks permission.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor to act on. |
| `entities` | ( \| [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) \| [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html))[] | Items or activities to favourite. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

***

### applyConditions()

```ts
function applyConditions(
   actor: Actor5e, 
   conditions: string[], 
   options?: object
): Promise<ActiveEffect>;
```

Defined in: [utilities/actorUtils.mjs:299](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L299)

Create active effects on this actor for each provided condition id, unless the actor is immune or already has
a dedicated effect for conveying the condition.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |
| `conditions` | `string`[] | Condition ids to apply. |
| `options?` | \{ `overlay?`: `boolean`; \} | Additional options. |
| `options.overlay?` | `boolean` | Whether to show the icon as an overlay (default false) |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html)\>

***

### checkTrait()

```ts
function checkTrait(
   actor: Actor5e, 
   type: string, 
   trait: string
): boolean;
```

Defined in: [utilities/actorUtils.mjs:167](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L167)

Check whether this actor has the trait of the given type.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | The actor to check |
| `type` | `string` | Trait type (e.g. "dr" for damage resistance) |
| `trait` | `string` | Trait value (e.g. "fire" for resistance to fire) |

#### Returns

`boolean`

***

### confirmBonusAction()

```ts
function confirmBonusAction(
   actor: Actor5e, 
   title: string, 
   content: string, 
   options?: object
): Promise<boolean>;
```

Defined in: [utilities/actorUtils.mjs:483](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L483)

Ask to spend this actor's bonus action, and mark it used on yes.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor whose bonus action is spent. |
| `title` | `string` | Window title. |
| `content` | `string` | Prompt text. |
| `options?` | \{ `userId?`: `string`; \} | Additional options. |
| `options.userId?` | `string` | User the dialog is shown to. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean`\>

Whether the bonus action was spent.

***

### createActor()

```ts
function createActor(actorData: object): Actor5e;
```

Defined in: [utilities/actorUtils.mjs:514](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L514)

Given actor data, create an actor. Socket to the GM if necessary.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actorData` | `object` | Actor data to create. |

#### Returns

[`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs)

***

### getBestAbility()

```ts
function getBestAbility(actor: Actor5e, abilities?: string[]): string;
```

Defined in: [utilities/actorUtils.mjs:115](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L115)

Get this actor's best ability by modifier, provided a list of ability keys.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |
| `abilities?` | `string`[] | Abilities to choose between; the best is returned. |

#### Returns

`string`

***

### getBestSave()

```ts
function getBestSave(actor: Actor5e, abilities?: string[]): string;
```

Defined in: [utilities/actorUtils.mjs:127](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L127)

Get this actor's best saving throw by modifier, provided a list of ability keys.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |
| `abilities?` | `string`[] | Abilities to choose between; the best is returned. |

#### Returns

`string`

***

### getBestSkill()

```ts
function getBestSkill(actor: Actor5e, skills?: string[]): string;
```

Defined in: [utilities/actorUtils.mjs:139](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L139)

Get this actor's best skill by modifier, provided a list of skill keys.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |
| `skills?` | `string`[] | Skills to choose between; the best is returned. |

#### Returns

`string`

***

### getBestTool()

```ts
function getBestTool(actor: Actor5e, tools?: string[]): string;
```

Defined in: [utilities/actorUtils.mjs:151](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L151)

Get this actor's best tool by modifier, provided a list of tool keys.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |
| `tools?` | `string`[] | Tools to choose between; the best is returned. |

#### Returns

`string`

***

### getCastableSpells()

```ts
function getCastableSpells(actor: Actor5e, options?: object): Item[];
```

Defined in: [utilities/actorUtils.mjs:404](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L404)

Get all spells which are currently castable by the actor, considering each spell's consumption, optionally
filtering by a list of provided identifiers.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |
| `options?` | \{ `identifiers?`: `string`[]; \} | Additional options. |
| `options.identifiers?` | `string`[] | Only spells with these identifiers. |

#### Returns

[`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html)[]

***

### getCR()

```ts
function getCR(actor: Actor): number;
```

Defined in: [utilities/actorUtils.mjs:541](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L541)

Get this actor's challenge rating, derived from proficiency when it has none.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor to act on. |

#### Returns

`number`

***

### getEffectByIdentifier()

```ts
function getEffectByIdentifier(
   actor: Actor5e, 
   identifier: string, 
   options?: object
): 
  | ActiveEffect
  | ActiveEffect[]
  | undefined;
```

Defined in: [utilities/actorUtils.mjs:103](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L103)

Get the first (or all) effect applicable to this actor which matches the provided identifier.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |
| `identifier` | `string` | Identifier to match. |
| `options?` | \{ `multiple?`: `boolean`; \} | Additional options. |
| `options.multiple?` | `boolean` | Whether to return all effects matching the identifier (default false) |

#### Returns

  \| [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html)
  \| [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html)[]
  \| `undefined`

***

### getEffectByStatusID()

```ts
function getEffectByStatusID(actor: Actor5e, id: string): 
  | ActiveEffect
  | undefined;
```

Defined in: [utilities/actorUtils.mjs:216](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L216)

Get the active effect created explicitly to convey a given status effect on this actor, if any.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |
| `id` | `string` | Status effect id to match. |

#### Returns

  \| [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html)
  \| `undefined`

***

### getEffects()

```ts
function getEffects(actor: Actor5e, options?: object): ActiveEffect[];
```

Defined in: [utilities/actorUtils.mjs:16](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L16)

Get all applicable effects on an actor, optionally including item-applied enchantments (not by default).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |
| `options?` | \{ `includeItemEffects?`: `boolean`; \} | Additional options. |
| `options.includeItemEffects?` | `boolean` | Also include effects on the actor's items. |

#### Returns

[`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html)[]

***

### getEncounterMembers()

```ts
function getEncounterMembers(actor: Actor5e): Actor5e[];
```

Defined in: [utilities/actorUtils.mjs:46](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L46)

Given an Encounter actor, get all unique base actors of the Encounter; quantity is ignored.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |

#### Returns

[`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs)[]

***

### getEncounters()

```ts
function getEncounters(actor: Actor5e): Actor5e[];
```

Defined in: [utilities/actorUtils.mjs:55](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L55)

Get all Encounter actors in the world which contain this actor as a member.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |

#### Returns

[`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs)[]

***

### getEquippedWeapons()

```ts
function getEquippedWeapons(actor: Actor5e): Item[];
```

Defined in: [utilities/actorUtils.mjs:505](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L505)

Get all equipped weapons on this actor.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |

#### Returns

[`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html)[]

***

### getEquivalentSpellSlotName()

```ts
function getEquivalentSpellSlotName(
   actor: Actor5e, 
   level: number, 
   options?: object
): string | undefined;
```

Defined in: [utilities/actorUtils.mjs:322](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L322)

Get the slot name (e.g. "spell2") corresponding to a given cast level.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |
| `level` | `number` | Spell level. |
| `options?` | \{ `canCast?`: `boolean`; \} | Additional options. |
| `options.canCast?` | `boolean` | Whether to return only if the actor is able to cast a spell of this slot (default false) |

#### Returns

`string` \| `undefined`

***

### getFirstToken()

```ts
function getFirstToken(actor: Actor5e): 
  | TokenDocument
  | undefined;
```

Defined in: [utilities/actorUtils.mjs:91](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L91)

Get the first active token representing this actor in the current scene.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |

#### Returns

  \| [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)
  \| `undefined`

***

### getGroups()

```ts
function getGroups(actor: Actor5e): Actor5e[];
```

Defined in: [utilities/actorUtils.mjs:28](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L28)

Get all Group actors in the world which contain this actor as a member.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |

#### Returns

[`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs)[]

***

### getItemByIdentifier()

```ts
function getItemByIdentifier(
   actor: Actor5e, 
   identifier: string, 
   options?: object
): 
  | Item
  | Item[]
  | undefined;
```

Defined in: [utilities/actorUtils.mjs:268](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L268)

Get an item (or all items) on this actor which match the provided identifier.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |
| `identifier` | `string` | Identifier to match. |
| `options?` | \{ `multiple?`: `boolean`; `type?`: `string`; \} | Additional options. |
| `options.multiple?` | `boolean` | Whether to return all items matching the identifier (default false) |
| `options.type?` | `string` | The item type to find. Possible values are the keys of CONFIG.Item.typeLabels. |

#### Returns

  \| [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html)
  \| [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html)[]
  \| `undefined`

***

### getItemByIdentifiers()

```ts
function getItemByIdentifiers(
   actor: Actor5e, 
   identifiers: string[], 
   options?: object
): 
  | Item
  | Item[]
  | undefined;
```

Defined in: [utilities/actorUtils.mjs:283](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L283)

Get an item (or all items) on this actor which match any of the provided identifiers.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |
| `identifiers` | `string`[] | A list of aliases for the same thing. |
| `options?` | \{ `multiple?`: `boolean`; `type?`: `string`; \} | Additional options. |
| `options.multiple?` | `boolean` | Whether to return all items matching the identifiers (default false) |
| `options.type?` | `string` | The item type to find. Possible values are the keys of CONFIG.Item.typeLabels. |

#### Returns

  \| [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html)
  \| [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html)[]
  \| `undefined`

***

### getLevelOrCR()

```ts
function getLevelOrCR(actor: Actor): number;
```

Defined in: [utilities/actorUtils.mjs:549](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L549)

This actor's character level, or its challenge rating when it has no levels.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor to act on. |

#### Returns

`number`

***

### getMaxCastLevel()

```ts
function getMaxCastLevel(actor: Actor): number;
```

Defined in: [utilities/actorUtils.mjs:528](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L528)

Get the highest spell slot level this actor has, counting pact slots.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor to act on. |

#### Returns

`number`

Zero when the actor has no slots.

***

### getSavedCastData()

```ts
function getSavedCastData(actor: Actor5e): 
  | {
  baseLevel?: number;
  castLevel?: number;
  saveDC?: number;
}
  | undefined;
```

Defined in: [utilities/actorUtils.mjs:37](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L37)

Get CAT-flagged cast data on an actor.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |

#### Returns

  \| \{
  `baseLevel?`: `number`;
  `castLevel?`: `number`;
  `saveDC?`: `number`;
\}
  \| `undefined`

***

### getSense()

```ts
function getSense(actor: Actor5e, sense: string): number;
```

Defined in: [utilities/actorUtils.mjs:205](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L205)

Get one of the actor's sense ranges in feet.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to read from. |
| `sense` | `string` | Sense key, such as darkvision. |

#### Returns

`number`

***

### getSize()

```ts
function getSize(actor: Actor, returnString?: boolean): string | number;
```

Defined in: [utilities/actorUtils.mjs:185](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L185)

Get this actor's size.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor to act on. |
| `returnString?` | `boolean` | Return the size key rather than its numeric rank. |

#### Returns

`string` \| `number`

***

### getSpeed()

```ts
function getSpeed(actor: Actor5e, type?: string): number;
```

Defined in: [utilities/actorUtils.mjs:195](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L195)

Get one of the actor's speeds in feet.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | `undefined` | Actor to read from. |
| `type?` | `string` | `'walk'` | Movement type, or max for the fastest. |

#### Returns

`number`

***

### getSpellSlotKey()

```ts
function getSpellSlotKey(actor: Actor, level: string | number): string | undefined;
```

Defined in: [utilities/actorUtils.mjs:336](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L336)

Find the `system.spells` key holding slots of a given level, including pact slots.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor to act on. |
| `level` | `string` \| `number` | Spell level. |

#### Returns

`string` \| `undefined`

***

### getStatusSources()

```ts
function getStatusSources(actor: Actor5e, ids: string[]): 
  | ActiveEffect[]
  | undefined;
```

Defined in: [utilities/actorUtils.mjs:226](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L226)

Get all active effects that are causing each status.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |
| `ids` | `string`[] | One or more status effect id to match. |

#### Returns

  \| [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html)[]
  \| `undefined`

***

### getTokens()

```ts
function getTokens(actor: Actor5e): TokenDocument[];
```

Defined in: [utilities/actorUtils.mjs:82](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L82)

Get all active tokens representing this actor in the current scene.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |

#### Returns

[`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[]

***

### getVehicles()

```ts
function getVehicles(actor: Actor5e, options?: object): Actor5e[];
```

Defined in: [utilities/actorUtils.mjs:67](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L67)

Get all Vehicle actors in the world which contain this actor in any of the provided positions.
Default positions are any of "crew", "passenger", and "draft"

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |
| `options?` | \{ `positions?`: `string`[]; \} | Additional options. |
| `options.positions?` | `string`[] | Crew positions to include. |

#### Returns

[`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs)[]

***

### hasNoReactions()

```ts
function hasNoReactions(actor: Actor5e): boolean;
```

Defined in: [utilities/actorUtils.mjs:423](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L423)

Whether this actor has the system's `No Reactions` effect.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |

#### Returns

`boolean`

***

### hasSpellSlots()

```ts
function hasSpellSlots(actor: Actor, atLeast?: number): boolean;
```

Defined in: [utilities/actorUtils.mjs:176](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L176)

Whether this actor has any spell slot available at or above a given level.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | `undefined` | Actor to act on. |
| `atLeast?` | `number` | `0` | Minimum slot level. |

#### Returns

`boolean`

***

### hasStatusFromActor()

```ts
function hasStatusFromActor(
   actor: Actor, 
   statusIds: string[], 
   sourceActor: Actor
): boolean;
```

Defined in: [utilities/actorUtils.mjs:247](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L247)

Whether this actor has one of these statuses from an effect that the source actor applied.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor to check. |
| `statusIds` | `string`[] | Status ids to look for. |
| `sourceActor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor that must have applied the effect. |

#### Returns

`boolean`

***

### hasTools()

```ts
function hasTools(
   actor: Actor5e, 
   baseItems: string[], 
   options?: object
): boolean;
```

Defined in: [utilities/actorUtils.mjs:624](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L624)

Whether the actor has one of these tools, as a tool item or a check activity on another item.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |
| `baseItems` | `string`[] | Tool keys from CONFIG.DND5E.tools. |
| `options?` | \{ `equipped?`: `boolean`; \} | Additional options. |
| `options.equipped?` | `boolean` | Only count equipped items. |

#### Returns

`boolean`

***

### hasUsedBonusAction()

```ts
function hasUsedBonusAction(actor: Actor5e): boolean;
```

Defined in: [utilities/actorUtils.mjs:461](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L461)

Return whether this actor has used their bonus action.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |

#### Returns

`boolean`

***

### hasUsedReaction()

```ts
function hasUsedReaction(actor: Actor5e): boolean;
```

Defined in: [utilities/actorUtils.mjs:415](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L415)

Return whether this actor has used their reaction or has the system's No Reactions effect.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |

#### Returns

`boolean`

***

### isBloodied()

```ts
function isBloodied(actor: Actor5e): boolean;
```

Defined in: [utilities/actorUtils.mjs:605](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L605)

Whether this actor is at or below half its hit point maximum.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to check. |

#### Returns

`boolean`

***

### isMasteryEnabled()

```ts
function isMasteryEnabled(actor: Actor5e): boolean;
```

Defined in: [utilities/actorUtils.mjs:494](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L494)

Whether the Weapon Mastery setting applies masteries for this actor.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to check. |

#### Returns

`boolean`

***

### isWounded()

```ts
function isWounded(actor: Actor5e): boolean;
```

Defined in: [utilities/actorUtils.mjs:613](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L613)

Whether this actor has lost any hit points.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to check. |

#### Returns

`boolean`

***

### recoverSpellSlots()

```ts
function recoverSpellSlots(
   actor: Actor5e, 
   level: string | number, 
   options?: object
): Promise<void>;
```

Defined in: [utilities/actorUtils.mjs:367](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L367)

Recover spell slots of a given level or slot key (e.g. 2 or "pact").

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |
| `level` | `string` \| `number` | Spell level. |
| `options?` | \{ `amount?`: `number`; \} | Additional options. |
| `options.amount?` | `number` | Number of slots. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

***

### removeFavorites()

```ts
function removeFavorites(actor: Actor, entities: (
  | Activity
| Item)[]): Promise<void>;
```

Defined in: [utilities/actorUtils.mjs:585](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L585)

Remove items or activities from this actor's favorites, delegating to a GM when the user lacks permission.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor to act on. |
| `entities` | ( \| [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) \| [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html))[] | Items or activities to favourite. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

***

### setBonusActionUsed()

```ts
function setBonusActionUsed(actor: Actor): Promise<void>;
```

Defined in: [utilities/actorUtils.mjs:470](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L470)

Mark this actor's bonus action as used for the current round.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor to act on. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

***

### setReactionUsed()

```ts
function setReactionUsed(actor: Actor): Promise<void>;
```

Defined in: [utilities/actorUtils.mjs:440](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L440)

Mark this actor's reaction as used for the current round.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor to act on. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

***

### spendHitDice()

```ts
function spendHitDice(
   actor: Actor5e, 
   selections: false | object[], 
   options?: object
): Promise<{
  count: number;
  formula: string;
  roll:   | Roll
     | undefined;
}>;
```

Defined in: [utilities/actorUtils.mjs:379](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L379)

Spend the dice picked with [dialogUtils.selectHitDie](../wiki/dialogUtils#selecthitdie) and roll them.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor whose roll data the roll uses. |
| `selections` | `false` \| `object`[] | Result of [dialogUtils.selectHitDie](../wiki/dialogUtils#selecthitdie). |
| `options?` | \{ `roll?`: `boolean`; \} | Additional options. |
| `options.roll?` | `boolean` | Evaluate a roll of the spent dice. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<\{
  `count`: `number`;
  `formula`: `string`;
  `roll`:   \| [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)
     \| `undefined`;
\}\>

Formula is empty and roll undefined when nothing was spent.

***

### spendSpellSlots()

```ts
function spendSpellSlots(
   actor: Actor5e, 
   level: string | number, 
   options?: object
): Promise<void>;
```

Defined in: [utilities/actorUtils.mjs:350](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L350)

Spend spell slots of a given level or slot key (e.g. 2 or "pact").

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |
| `level` | `string` \| `number` | Spell level. |
| `options?` | \{ `amount?`: `number`; \} | Additional options. |
| `options.amount?` | `number` | Number of slots. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

***

### typeOrRace()

```ts
function typeOrRace(actor: Actor): string;
```

Defined in: [utilities/actorUtils.mjs:431](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/actorUtils.mjs#L431)

Get this actor's creature type, falling back to its race.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor to act on. |

#### Returns

`string`
