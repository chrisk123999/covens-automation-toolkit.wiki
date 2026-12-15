[CAT API](../wiki/API) / actorUtils

# actorUtils

Actor lookups and changes: effects, items, tokens, traits, spell slots, conditions, action economy and group
membership.

## Functions

### [addExhaustion()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L592)

```ts
function addExhaustion(actor: Actor5e, amount?: number): Promise<any>;
```

Raise the actor's exhaustion level, capped at the system's highest level. Nothing is updated when the level would not
change.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | `undefined` | Actor to update. |
| `amount?` | `number` | `1` | Levels to add. Defaults to `1`. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`any`\>. Undefined when no update was made.

#### Example

```ts
await actorUtils.addExhaustion(target.actor);
```

***

### [addFavorites()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L725)

```ts
function addFavorites(actor: Actor, entities: (
  | Activity
| Item)[]): Promise<void>;
```

Add items or activities to the actor's sheet favorites. A GM does it through [queryUtils.query](../wiki/queryUtils#query) when the user
does not own the actor. Does nothing for actor types without favorites.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor to update. |
| `entities` | ( \| [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) \| [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html))[] | Items or activities to add. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

#### Example

```ts
await actorUtils.addFavorites(actor, [item]);
```

***

### [applyConditions()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L371)

```ts
function applyConditions(
   actor: Actor5e, 
   conditions: string[], 
   options?: object
): Promise<
  | ActiveEffect[]
| undefined>;
```

Create the standard status effect for each condition on the actor. Conditions the actor is immune to, or already has
a status effect for, are skipped. Effects keep the status's fixed id.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to apply to. |
| `conditions` | `string`[] | Condition ids to apply. |
| `options?` | \{ `overlay?`: `boolean`; \} | Additional options. |
| `options.overlay?` | `boolean` | Show the status icon as a token overlay. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html)[] \| `undefined`\>. Created effects, or undefined when nothing was created.

#### Example

```ts
await actorUtils.applyConditions(target.actor, ['prone']);
```

***

### [checkTrait()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L206)

```ts
function checkTrait(
   actor: Actor5e, 
   type: string, 
   trait: string
): boolean;
```

Whether the actor's trait set of the given type contains a value. Returns false when the actor has no such trait.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to check. |
| `type` | `string` | Trait type, such as `dr` for damage resistances or `ci` for condition immunities. |
| `trait` | `string` | Trait value, such as `fire`. |

**Returns:** `boolean`

#### Example

```ts
if (actorUtils.checkTrait(actor, 'ci', 'frightened')) return;
```

***

### [confirmBonusAction()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L633)

```ts
function confirmBonusAction(
   actor: Actor5e, 
   title: string, 
   content: string, 
   options?: object
): Promise<boolean>;
```

Ask a user to spend the actor's bonus action with [dialogUtils.confirm](../wiki/dialogUtils#confirm), and mark it used on yes. Returns false
without asking when the bonus action is already used.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor whose bonus action is spent. |
| `title` | `string` | Window title. |
| `content` | `string` | Prompt text. |
| `options?` | \{ `userId?`: `string`; \} | Additional options. |
| `options.userId?` | `string` | User the dialog is shown to. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean`\>. Whether the bonus action was spent.

#### Example

```ts
const userId = queryUtils.firstOwner(actor, true);
if (!await actorUtils.confirmBonusAction(actor, item.name, 'Use your bonus action?', {userId})) return;
```

***

### [createActor()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L671)

```ts
function createActor(actorData: object): Promise<Actor5e>;
```

Create a world actor. Users without permission to create actors have a GM create it through [queryUtils.query](../wiki/queryUtils#query).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actorData` | `object` | Actor creation data. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs)\>

#### Example

```ts
const summon = await actorUtils.createActor(sourceActor.toObject());
```

***

### [getBestAbility()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L143)

```ts
function getBestAbility(actor: Actor5e, abilities?: string[]): string;
```

Pick the ability with the highest modifier from a list. Ties go to the earlier key, keys the actor doesn't have are
skipped, and the first key is returned when none exist.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to read from. |
| `abilities?` | `string`[] | Ability keys to compare. Defaults to all six. |

**Returns:** `string`. Ability key.

#### Example

```ts
const ability = actorUtils.getBestAbility(actor, ['str', 'dex']);
```

***

### [getBestSave()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L158)

```ts
function getBestSave(actor: Actor5e, abilities?: string[]): string;
```

Pick the ability with the highest saving throw bonus from a list. Ties go to the earlier key, keys the actor doesn't
have are skipped, and the first key is returned when none exist.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to read from. |
| `abilities?` | `string`[] | Ability keys to compare. Defaults to all six. |

**Returns:** `string`. Ability key.

#### Example

```ts
const save = actorUtils.getBestSave(actor, ['con', 'wis']);
```

***

### [getBestSkill()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L173)

```ts
function getBestSkill(actor: Actor5e, skills?: string[]): string;
```

Pick the skill with the highest total bonus from a list. Ties go to the earlier key, keys the actor doesn't have are
skipped, and the first key is returned when none exist.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to read from. |
| `skills?` | `string`[] | Skill keys to compare. Defaults to every skill in `CONFIG.DND5E.skills`. |

**Returns:** `string`. Skill key.

#### Example

```ts
const skill = actorUtils.getBestSkill(actor, ['ath', 'acr']);
```

***

### [getBestTool()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L188)

```ts
function getBestTool(actor: Actor5e, tools?: string[]): string;
```

Pick the tool with the highest check bonus from a list. A tool the actor has no proficiency entry for uses the
modifier of its default ability. Ties go to the earlier key, and the first key is returned when none can be scored.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to read from. |
| `tools?` | `string`[] | Tool keys to compare. Defaults to every tool in `CONFIG.DND5E.tools`. |

**Returns:** `string`. Tool key.

#### Example

```ts
const tool = actorUtils.getBestTool(actor, ['thief', 'tinker']);
```

***

### [getCastableSpells()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L526)

```ts
function getCastableSpells(actor: Actor5e, options?: object): Item[];
```

Get the actor's spells that it can cast right now, as decided by [itemUtils.canCast](../wiki/itemUtils#cancast). Pass `identifiers` to
check only those spells.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to search. |
| `options?` | \{ `identifiers?`: `string`[]; \} | Additional options. |
| `options.identifiers?` | `string`[] | Only spells with these identifiers. |

**Returns:** [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html)[]

#### Example

```ts
const spells = actorUtils.getCastableSpells(actor, {identifiers: ['shield', 'absorb-elements']});
```

***

### [getCR()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L703)

```ts
function getCR(actor: Actor): number;
```

Get the actor's challenge rating. Actors without one, such as player characters, get `4 × proficiency bonus - 7`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor to read from. |

**Returns:** `number`

#### Example

```ts
// A character with a +3 proficiency bonus
actorUtils.getCR(actor); // 5
```

***

### [getEffectByIdentifier()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L128)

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

Find the effect on an actor with the given CAT identifier, or every match with `multiple`. Searches the effects from
[getEffects](../wiki/actorUtils#geteffects), without item enchantments.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to search. |
| `identifier` | `string` | Identifier to match. |
| `options?` | \{ `multiple?`: `boolean`; \} | Additional options. |
| `options.multiple?` | `boolean` | Return every matching effect as an array. |

**Returns:** [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html) \| [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html)[] \| `undefined`. Undefined when nothing matches and `multiple` is off.

#### Example

```ts
const effect = actorUtils.getEffectByIdentifier(actor, 'hex');
if (effect) await documentUtils.deleteDocument(effect);
```

***

### [getEffectByStatusID()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L278)

```ts
function getEffectByStatusID(actor: Actor5e, id: string): 
  | ActiveEffect
  | undefined;
```

Get the effect created by toggling a status on the actor, matched by the status's fixed effect id. Effects that only
grant the status as one of several are not returned; see [getStatusSources](../wiki/actorUtils#getstatussources).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to search. |
| `id` | `string` | Status effect id, such as `prone`. |

**Returns:** [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html) \| `undefined`

#### Example

```ts
const prone = actorUtils.getEffectByStatusID(actor, 'prone');
```

***

### [getEffects()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L20)

```ts
function getEffects(actor: Actor5e, options?: object): ActiveEffect[];
```

Get every effect that applies to an actor, including effects transferred from its items. With `includeItemEffects`,
enchantments applied to the actor's items are added at the end.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to read from. |
| `options?` | \{ `includeItemEffects?`: `boolean`; \} | Additional options. |
| `options.includeItemEffects?` | `boolean` | Also include applied enchantments on the actor's items. |

**Returns:** [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html)[]

#### Example

```ts
const effects = actorUtils.getEffects(actor, {includeItemEffects: true});
```

***

### [getEncounterMembers()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L58)

```ts
function getEncounterMembers(actor: Actor5e): Promise<Actor5e[]>;
```

Resolve the member actors of an Encounter actor. Each member appears once regardless of its quantity, and members
whose uuid no longer resolves are dropped.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Encounter actor. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs)[]\>

#### Example

```ts
const members = await actorUtils.getEncounterMembers(encounter);
```

***

### [getEncounters()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L69)

```ts
function getEncounters(actor: Actor5e): Actor5e[];
```

Get every world Encounter actor that lists this actor as a member.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to look for. |

**Returns:** [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs)[]

#### Example

```ts
const encounters = actorUtils.getEncounters(actor);
```

***

### [getEquippedWeapons()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L660)

```ts
function getEquippedWeapons(actor: Actor5e): Item[];
```

Get the actor's equipped weapon items.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to search. |

**Returns:** [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html)[]

#### Example

```ts
const weapons = actorUtils.getEquippedWeapons(actor);
```

***

### [getEquivalentSpellSlotName()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L397)

```ts
function getEquivalentSpellSlotName(
   actor: Actor5e, 
   level: number, 
   options?: object
): string | undefined;
```

Get the `system.spells` key, such as `spell2` or `pact`, for slots of exactly this level, preferring a key that still
has a slot left. With `canCast`, returns the first key at this level or higher that still has a slot left.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to read from. |
| `level` | `number` | Spell level. |
| `options?` | \{ `canCast?`: `boolean`; \} | Additional options. |
| `options.canCast?` | `boolean` | Require an unspent slot, allowing higher levels. |

**Returns:** `string` \| `undefined`. Undefined when no slot qualifies.

#### Example

```ts
const slotKey = actorUtils.getEquivalentSpellSlotName(actor, 3, {canCast: true});
```

***

### [getFirstToken()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L112)

```ts
function getFirstToken(actor: Actor5e): 
  | TokenDocument
  | undefined;
```

Get the first of the actor's tokens on the viewed scene. See [getTokens](../wiki/actorUtils#gettokens).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to look for. |

**Returns:** [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) \| `undefined`. Undefined when the actor has no token on the scene.

#### Example

```ts
const token = actorUtils.getFirstToken(item.actor);
if (!token) return;
```

***

### [getGroups()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L34)

```ts
function getGroups(actor: Actor5e): Actor5e[];
```

Get every world Group actor that lists this actor as a member.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to look for. |

**Returns:** [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs)[]

#### Example

```ts
const party = actorUtils.getGroups(actor)[0];
```

***

### [getItemByIdentifier()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L335)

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

Find the item on an actor with the given identifier, or every match with `multiple`. An unknown `type` searches every
item.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to search. |
| `identifier` | `string` | Identifier to match. |
| `options?` | \{ `multiple?`: `boolean`; `type?`: `string`; \} | Additional options. |
| `options.multiple?` | `boolean` | Return every matching item as an array. |
| `options.type?` | `string` | Item type to limit the search to, a key of `CONFIG.Item.typeLabels`. |

**Returns:** [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html) \| [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html)[] \| `undefined`. Undefined when nothing matches and `multiple` is off.

#### Example

```ts
const rage = actorUtils.getItemByIdentifier(actor, 'rage', {type: 'feat'});
```

***

### [getItemByIdentifiers()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L353)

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

Find the item on an actor matching any of several identifiers, or every match with `multiple`. An unknown `type`
searches every item.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to search. |
| `identifiers` | `string`[] | Identifiers to match. |
| `options?` | \{ `multiple?`: `boolean`; `type?`: `string`; \} | Additional options. |
| `options.multiple?` | `boolean` | Return every matching item as an array. |
| `options.type?` | `string` | Item type to limit the search to, a key of `CONFIG.Item.typeLabels`. |

**Returns:** [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html) \| [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html)[] \| `undefined`. Undefined when nothing matches and `multiple` is off.

#### Example

```ts
const channelDivinity = actorUtils.getItemByIdentifiers(actor, ['channel-divinity', 'channel-divinity-paladin']);
```

***

### [getLevelOrCR()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L713)

```ts
function getLevelOrCR(actor: Actor): number;
```

Get the actor's character level, or its challenge rating when it has no levels.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor to read from. |

**Returns:** `number`. Zero when the actor has neither.

#### Example

```ts
const level = actorUtils.getLevelOrCR(target.actor);
```

***

### [getMaxCastLevel()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L687)

```ts
function getMaxCastLevel(actor: Actor): number;
```

Get the highest level of spell slot the actor has, counting pact slots. Spent slots still count.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor to read from. |

**Returns:** `number`. Zero when the actor has no slots.

#### Example

```ts
const maxLevel = actorUtils.getMaxCastLevel(actor);
```

***

### [getSavedCastData()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L46)

```ts
function getSavedCastData(actor: Actor5e): 
  | {
  baseLevel?: number;
  castLevel?: number;
  saveDC?: number;
}
  | undefined;
```

Get the cast data CAT stored in the actor's `cat.castData` flag.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to read from. |

#### Returns

\{
  `baseLevel?`: `number`;
  `castLevel?`: `number`;
  `saveDC?`: `number`;
\} \| `undefined`

Undefined when no cast data is stored.

#### Example

```ts
const castLevel = actorUtils.getSavedCastData(actor)?.castLevel;
```

***

### [getSense()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L264)

```ts
function getSense(actor: Actor5e, sense: string): number;
```

Get one of the actor's sense ranges in feet, converted from the actor's sense units.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to read from. |
| `sense` | `string` | Sense key, such as `darkvision`. |

**Returns:** `number`. Range in feet, or `0` when the actor lacks the sense.

#### Example

```ts
const darkvision = actorUtils.getSense(actor, 'darkvision');
```

***

### [getSize()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L228)

```ts
function getSize(actor: Actor, returnString?: boolean): string | number | undefined;
```

Get the actor's size, as a numeric rank by default or as the size key.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor to read from. |
| `returnString?` | `boolean` | Return the size key, such as `med`, instead of the rank. |

**Returns:** `string` \| `number` \| `undefined`

#### Example

```ts
if (actorUtils.getSize(target.actor) > actorUtils.getSize(actor) + 1) return;
```

***

### [getSpeed()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L252)

```ts
function getSpeed(actor: Actor5e, type?: string): number;
```

Get one of the actor's movement speeds in feet, converted from the actor's movement units.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | `undefined` | Actor to read from. |
| `type?` | `string` | `'walk'` | Movement type, such as `fly`, or `max` for the fastest. Defaults to `walk`. |

**Returns:** `number`. Speed in feet, or `0` when the actor lacks that movement type.

#### Example

```ts
const flySpeed = actorUtils.getSpeed(actor, 'fly');
```

***

### [getSpellSlotKey()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L415)

```ts
function getSpellSlotKey(actor: Actor, level: string | number): string | undefined;
```

Find the `system.spells` key for a slot level, including pact slots. A value that is already a key, such as `pact`,
is returned as is.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor to read from. |
| `level` | `string` \| `number` | Spell level or slot key. |

**Returns:** `string` \| `undefined`. Undefined when the actor has no spell slots or none of that level.

#### Example

```ts
actorUtils.getSpellSlotKey(actor, 2); // 'spell2'
```

***

### [getStatusSources()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L291)

```ts
function getStatusSources(actor: Actor5e, ids: string[]): ActiveEffect[];
```

Get the effects responsible for any of the given statuses on the actor. When the status effect was created by DAE to
display a condition, the effects granting that condition are returned instead.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to search. |
| `ids` | `string`[] | Status effect ids to look for. |

**Returns:** [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html)[]. List of status effects or parent effects granting statuses.

#### Example

```ts
const sources = actorUtils.getStatusSources(actor, ['grappled', 'restrained']);
```

***

### [getTokens()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L100)

```ts
function getTokens(actor: Actor5e): TokenDocument[];
```

Get the actor's tokens on the viewed scene, as documents. An unlinked token's actor returns only its own token.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to look for. |

**Returns:** [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[]. Empty when the actor has no token on the scene.

#### Example

```ts
const tokens = actorUtils.getTokens(actor);
```

***

### [getVehicles()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L83)

```ts
function getVehicles(actor: Actor5e, options?: object): Actor5e[];
```

Get every world Vehicle actor that holds this actor in one of the given positions. All three positions are checked by
default.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to look for. |
| `options?` | \{ `positions?`: `string`[]; \} | Additional options. |
| `options.positions?` | `string`[] | Any of `crew`, `passenger` and `draft`. |

**Returns:** [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs)[]

#### Example

```ts
const ships = actorUtils.getVehicles(actor, {positions: ['crew']});
```

***

### [hasAntimagic()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L539)

```ts
function hasAntimagic(actor?: any): boolean;
```

Whether the actor stands in an area of antimagic.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor?` | `any` | Actor to check. |

**Returns:** `boolean`. False when `actor` is undefined.

#### Example

```ts
if (actorUtils.hasAntimagic(target.actor)) return;
```

***

### [hasNoReactions()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L558)

```ts
function hasNoReactions(actor: Actor5e): boolean;
```

Whether the actor has the system's No Reactions effect, matched by its compendium source or icon.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to check. |

**Returns:** `boolean`

***

### [hasSpellSlots()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L217)

```ts
function hasSpellSlots(actor: Actor, atLeast?: number): boolean;
```

Whether the actor has at least one unspent spell slot of `atLeast` level or higher. Pact slots count.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | `undefined` | Actor to check. |
| `atLeast?` | `number` | `0` | Minimum slot level. Defaults to any level. |

**Returns:** `boolean`

#### Example

```ts
if (!actorUtils.hasSpellSlots(actor, 1)) return;
```

***

### [hasStatusFromActor()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L316)

```ts
function hasStatusFromActor(
   actor: Actor, 
   statusIds: string[], 
   sourceActor: Actor
): boolean;
```

Whether the actor has an effect granting any of these statuses that `sourceActor` applied. The applier is resolved
from the effect's origin activity, item, actor or effect.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor to check. |
| `statusIds` | `string`[] | Status ids to look for. |
| `sourceActor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor that must have applied the effect. |

**Returns:** `boolean`

#### Example

```ts
if (!actorUtils.hasStatusFromActor(target.actor, ['frightened'], actor)) return;
```

***

### [hasTools()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L801)

```ts
function hasTools(
   actor: Actor5e, 
   baseItems: string[], 
   options?: object
): boolean;
```

Whether the actor has one of these tools, either as a tool item of that base type or as a check activity on another
item tied to the tool. Only equipped items count by default.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to search. |
| `baseItems` | `string`[] | Tool keys from `CONFIG.DND5E.tools`. |
| `options?` | \{ `equipped?`: `boolean`; \} | Additional options. |
| `options.equipped?` | `boolean` | Only count equipped items. Defaults to true. |

**Returns:** `boolean`

#### Example

```ts
if (!actorUtils.hasTools(actor, ['thief'])) return;
```

***

### [hasUsedBonusAction()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L605)

```ts
function hasUsedBonusAction(actor: Actor5e): boolean;
```

Whether midi records the actor's bonus action as used.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to check. |

**Returns:** `boolean`

#### Example

```ts
if (actorUtils.hasUsedBonusAction(actor)) return;
```

***

### [hasUsedReaction()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L550)

```ts
function hasUsedReaction(actor: Actor5e): boolean;
```

Whether the actor cannot take a reaction: midi records its reaction as used, or it has the system's No Reactions
effect.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to check. |

**Returns:** `boolean`

#### Example

```ts
if (actorUtils.hasUsedReaction(target.actor)) return;
```

***

### [isBloodied()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L777)

```ts
function isBloodied(actor: Actor5e): boolean;
```

Whether the actor's hit points are at or below half its effective maximum, rounded down.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to check. |

**Returns:** `boolean`

#### Example

```ts
const bloodied = workflow.targets.filter(target => actorUtils.isBloodied(target.actor));
```

***

### [isMasteryEnabled()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L647)

```ts
function isMasteryEnabled(actor: Actor5e): boolean;
```

Whether CAT's Weapon Mastery setting applies masteries to this actor. The setting can cover player characters, NPCs
or both, and characters are actors of type `character`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to check. |

**Returns:** `boolean`

#### Example

```ts
if (!actorUtils.isMasteryEnabled(actor)) return;
```

***

### [isWithinSize()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L240)

```ts
function isWithinSize(actor: Actor, size?: string): boolean;
```

Whether the actor is no larger than a size.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor to check. |
| `size?` | `string` | Largest allowed size key. Empty allows any size. |

**Returns:** `boolean`

#### Example

```ts
if (!actorUtils.isWithinSize(target.actor, 'lg')) return;
```

***

### [isWounded()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L787)

```ts
function isWounded(actor: Actor5e): boolean;
```

Whether the actor's hit points are below its effective maximum.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to check. |

**Returns:** `boolean`

#### Example

```ts
const wounded = workflow.targets.filter(target => actorUtils.isWounded(target.actor));
```

***

### [recoverSpellSlots()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L451)

```ts
function recoverSpellSlots(
   actor: Actor5e, 
   level: string | number, 
   options?: object
): Promise<any>;
```

Recover spell slots of a level or slot key, never above the slot maximum. Inverse of [spendSpellSlots](../wiki/actorUtils#spendspellslots).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to update. |
| `level` | `string` \| `number` | Spell level or slot key, such as `2` or `pact`. |
| `options?` | \{ `amount?`: `number`; \} | Additional options. |
| `options.amount?` | `number` | Number of slots to recover. Defaults to `1`. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`any`\>. The updated actor, or undefined when nothing changed.

#### Example

```ts
await actorUtils.recoverSpellSlots(actor, 'pact', {amount: 2});
```

***

### [removeFavorites()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L755)

```ts
function removeFavorites(actor: Actor, entities: (
  | Activity
| Item)[]): Promise<void>;
```

Remove items or activities from the actor's sheet favorites. A GM does it through [queryUtils.query](../wiki/queryUtils#query) when the
user does not own the actor. Does nothing for actor types without favorites.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor to update. |
| `entities` | ( \| [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) \| [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html))[] | Items or activities to remove. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

#### Example

```ts
await actorUtils.removeFavorites(actor, [item]);
```

***

### [rollHitDie()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L510)

```ts
function rollHitDie(actor: Actor5e, options?: object): Promise<
  | Roll[]
| null>;
```

Roll one hit die from the actor and trigger hit die events. The highest available die is used
when no denomination is specified. A warning banner is shown when no hit dice remain.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor who rolls the die. |
| `options?` | \{ `denomination?`: `"d4"` \| `"d6"` \| `"d8"` \| `"d10"` \| `"d12"`; `heal?`: `boolean`; `message?`: `boolean`; `rollMode?`: `"public"` \| `"self"` \| `"gm"` \| `"blind"`; `spend?`: `boolean`; \} | Additional options. |
| `options.denomination?` | `"d4"` \| `"d6"` \| `"d8"` \| `"d10"` \| `"d12"` | The die to spend. Shows a warning if none are available. |
| `options.heal?` | `boolean` | The actor gains hit points equal to the amount rolled plus their con mod. |
| `options.message?` | `boolean` | Create the default chat card for the roll. |
| `options.rollMode?` | `"public"` \| `"self"` \| `"gm"` \| `"blind"` | Change the roll mode for the default chat card. |
| `options.spend?` | `boolean` | Spend the die. One must be available even when this is false. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)[] \| `null`\>. An array containing the roll, or null if no dice were available.

#### Example

```ts
const hd = actor.system.attributes.hd;
if (!hd.value) return;
let denomination = hd.largestAvailable || ('d' + hd.denomination);
if (hd.sizes?.filter(s => hd.bySize['d' + s]).size > 1) {
    const choice = (await dialogUtils.selectHitDie(actor))?.[0];
    if (!choice?.amount) return;
    denomination = choice.document.system.hd.denomination;
 }
 await actorUtils.rollHitDie(actor, {denomination});
```

***

### [setBonusActionUsed()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L616)

```ts
function setBonusActionUsed(actor: Actor): Promise<void>;
```

Mark the actor's bonus action as used through midi.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor to update. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

#### Example

```ts
await actorUtils.setBonusActionUsed(actor);
```

***

### [setReactionUsed()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L579)

```ts
function setReactionUsed(actor: Actor): Promise<void>;
```

Mark the actor's reaction as used through midi.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor to update. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

#### Example

```ts
await actorUtils.setReactionUsed(actor);
```

***

### [spendHitDice()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L471)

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

Spend the dice picked with [dialogUtils.selectHitDie](../wiki/dialogUtils#selecthitdie) and roll them with the actor's roll data. Class hit dice
are spent from the class; other items spend their uses and roll their configured `diceSize`. This does not trigger
hit die events.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor whose roll data the roll uses. |
| `selections` | `false` \| `object`[] | Result of [dialogUtils.selectHitDie](../wiki/dialogUtils#selecthitdie). |
| `options?` | \{ `roll?`: `boolean`; \} | Additional options. |
| `options.roll?` | `boolean` | Evaluate a roll of the spent dice. Defaults to true. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<\{
  `count`: `number`;
  `formula`: `string`;
  `roll`:   \| [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)
     \| `undefined`;
\}\>

Number of dice spent, their formula, and the evaluated roll. Formula is empty and
                                 roll undefined when nothing was spent.

#### Example

```ts
const selections = await dialogUtils.selectHitDie(actor);
const {roll} = await actorUtils.spendHitDice(actor, selections);
```

***

### [spendSpellSlots()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L432)

```ts
function spendSpellSlots(
   actor: Actor5e, 
   level: string | number, 
   options?: object
): Promise<any>;
```

Spend spell slots of a level or slot key, resolved with [getSpellSlotKey](../wiki/actorUtils#getspellslotkey). The remaining count is clamped
between `0` and the slot maximum. Nothing is updated when the count would not change.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to update. |
| `level` | `string` \| `number` | Spell level or slot key, such as `2` or `pact`. |
| `options?` | \{ `amount?`: `number`; \} | Additional options. |
| `options.amount?` | `number` | Number of slots to spend. Defaults to `1`. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`any`\>. The updated actor, or undefined when nothing changed.

#### Example

```ts
await actorUtils.spendSpellSlots(actor, workflow.castData.castLevel);
```

***

### [typeOrRace()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/actorUtils.mjs#L568)

```ts
function typeOrRace(actor: Actor): string;
```

Get the actor's creature type through midi, falling back to its race.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor to read from. |

**Returns:** `string`

#### Example

```ts
if (actorUtils.typeOrRace(target.actor) === 'undead') return;
```
