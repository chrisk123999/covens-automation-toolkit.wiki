[CAT API](../wiki/API) / itemUtils

# itemUtils

Item lookups, creation, enchantments, hidden activities and CAT description blocks. Ranges come back in feet.

## Functions

### [addDamageBonus()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L538)

```ts
function addDamageBonus(itemData: object, bonus: string | number): void;
```

Add a bonus to the first damage part of every activity in item data. Modifies `itemData` in place and does not update
any document.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `itemData` | `object` | Item source data, such as from `item.toObject()`. |
| `bonus` | `string` \| `number` | Formula added to each part's existing bonus. |

**Returns:** `void`

#### Example

```ts
const itemData = item.toObject();
itemUtils.addDamageBonus(itemData, '1d6');
```

***

### [attachCastActivity()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L560)

```ts
function attachCastActivity(
   item: Item5e, 
   activityData: object, 
   spell: Item5e, 
   parent: ActiveEffect, 
   options?: object
): Promise<
  | Activity
| undefined>;
```

Add a copy of a cast activity to an item, set to cast a chosen spell, then update the item. The copy gets a new id
and no spent uses, is visible, and is removed when `parent` is deleted.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item that receives the activity. |
| `activityData` | `object` | Cast activity data to copy. |
| `spell` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Spell the activity casts. |
| `parent` | [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html) | Effect the activity depends on. |
| `options?` | \{ `caster?`: [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs); `updates?`: `object`; \} | Additional options. |
| `options.caster?` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor whose spell attack bonus and save DC the spell uses. |
| `options.updates?` | `object` | Merged into the copied activity data. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) \| `undefined`\>. The new activity.

#### Example

```ts
const activityData = itemUtils.getActivityByIdentifier(item, 'cast').toObject();
await itemUtils.attachCastActivity(item, activityData, spell, effect, {caster: actor});
```

***

### [canCast()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L475)

```ts
function canCast(item: Item5e): boolean;
```

Whether the owner could cast a spell right now. Checks preparation, limited uses and an available spell slot of the
spell's level or higher. Spells cast through a linked activity count as innate and check the item uses, activity uses
and materials that activity consumes instead.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Spell to check. |

**Returns:** `boolean`. False for anything that isn't a spell on an actor.

#### Example

```ts
const castable = actor.items.filter(item => itemUtils.canCast(item));
```

***

### [canUseMastery()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L605)

```ts
function canUseMastery(item: Item5e, mastery?: string): boolean;
```

Whether a weapon's owner can use a mastery with it. Requires a weapon on an actor with mastery enabled. Characters
need the mastery among the weapon's mastery options, and other actors need it to be the weapon's mastery.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | `undefined` | Weapon to check. |
| `mastery?` | `string` | `item.system.mastery` | Mastery key. Defaults to the weapon's mastery. |

**Returns:** `boolean`

#### Example

```ts
if (!itemUtils.canUseMastery(workflow.item, 'topple')) return;
```

***

### [createItems()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L129)

```ts
function createItems(
   actor: Actor, 
   itemDatas: object[], 
   options?: object
): Promise<Item[]>;
```

Create items on an actor through [documentUtils.createEmbeddedDocuments](../wiki/documentUtils#createembeddeddocuments).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor to receive the items. |
| `itemDatas` | `object`[] | Item data to create. |
| `options?` | \{ `favorite?`: `boolean`; `parentEntity?`: [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html); \} | Additional options. |
| `options.favorite?` | `boolean` | Add the created items to the actor's favorites. Defaults to false. |
| `options.parentEntity?` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Delete the created items when this document is deleted. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html)[]\>

#### Example

```ts
const [created] = await itemUtils.createItems(actor, [itemData], {favorite: true, parentEntity: effect});
```

***

### [deleteWorldItemsByFlag()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L162)

```ts
function deleteWorldItemsByFlag(
   scope: string, 
   key: string, 
   value: any
): Promise<string[]>;
```

Delete every item found by [getWorldItemsByFlag](../wiki/itemUtils#getworlditemsbyflag). Non-GM users route the deletion through a GM query that waits
up to 30 seconds.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scope` | `string` | Flag scope, such as a module id. |
| `key` | `string` | Dot-separated flag path inside the scope. |
| `value` | `any` | Value the flag must equal. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`[]\>. Uuids of the deleted items. Empty when the GM query fails.

#### Example

```ts
await itemUtils.deleteWorldItemsByFlag('cat', 'sourceUuid', item.uuid);
```

***

### [enchantItem()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L90)

```ts
function enchantItem(
   item: Item5e, 
   effectData: object, 
   options?: object
): Promise<
  | ActiveEffect
| undefined>;
```

Create an enchantment on an item through [effectUtils.createEffects](../wiki/effectUtils#createeffects). `effectData` is modified in place into an
applied enchantment, with `transfer` on and `disabled` off. Logs an error and creates nothing when `effectData` has
no `origin`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to enchant. |
| `effectData` | `object` | Enchantment effect data. Must have an `origin`. |
| `options?` | \{ `effectOptions?`: `object`; `effects?`: (`string` \| `object`)[]; `favoriteItems?`: `boolean`; `forceGM?`: `boolean`; `items?`: (`string` \| `object`)[]; \} | Additional options. |
| `options.effectOptions?` | `object` | Passed to the enchantment's creation. |
| `options.effects?` | (`string` \| `object`)[] | Rider effects. Objects are created on `item` and deleted with the enchantment. Strings are stored as dnd5e enchantment effect riders. |
| `options.favoriteItems?` | `boolean` | Add created rider items to the actor's favorites. |
| `options.forceGM?` | `boolean` | Create through a GM even when the user has permission. |
| `options.items?` | (`string` \| `object`)[] | Rider items. Objects are created on the item's actor and deleted with the enchantment. Strings are stored as dnd5e enchantment item riders. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html) \| `undefined`\>. The enchantment, or undefined when nothing was created.

#### Example

```ts
const effectData = {name: item.name, img: item.img, origin: item.uuid, system: {changes: [{key: 'name', type: 'override', value: 'Flaming Sword'}]}};
await itemUtils.enchantItem(weapon, effectData);
```

***

### [getActivityByIdentifier()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L49)

```ts
function getActivityByIdentifier(item: Item5e, identifier: string): 
  | Activity
  | undefined;
```

Find one of an item's activities by its identifier. Midi-qol reads the identifier from `midiProperties.identifier`,
falling back to a slug of the activity name.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to read from. |
| `identifier` | `string` | Activity identifier to match. |

**Returns:** [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) \| `undefined`

#### Example

```ts
const activity = itemUtils.getActivityByIdentifier(item, 'dismiss');
```

***

### [getAdvancementSourceItem()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L317)

```ts
function getAdvancementSourceItem(item: Item5e, options?: object): any;
```

Get the item on the same actor that granted this one, found from [getAdvancementSourceKey](../wiki/itemUtils#getadvancementsourcekey). A subclass source
returns its class unless `subclass` is true.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to read from. |
| `options?` | \{ `subclass?`: `boolean`; \} | Additional options. |
| `options.subclass?` | `boolean` | Return a subclass source as the subclass rather than its class. Defaults to false. |

**Returns:** `any`. Undefined for items not on an actor or with no source found.

#### Example

```ts
const classItem = itemUtils.getAdvancementSourceItem(item);
const subclassItem = itemUtils.getAdvancementSourceItem(item, {subclass: true});
```

***

### [getAdvancementSourceKey()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L299)

```ts
function getAdvancementSourceKey(item: Item5e): string | undefined;
```

Get a `type:identifier` key for the item that granted this one, such as `class:wizard`. Reads `system.sourceItem`
first, then the root of the item's advancement origin. Items not on an actor return their
`flags.cat.automation.sourceType` instead.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to read from. |

**Returns:** `string` \| `undefined`. Undefined when no source is found.

#### Example

```ts
if (itemUtils.getAdvancementSourceKey(item) !== 'class:wizard') return;
```

***

### [getBaseWeaponLabel()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L583)

```ts
function getBaseWeaponLabel(key: string): string | undefined;
```

Get the label of a system base weapon.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | Base weapon key, such as `longsword`. |

**Returns:** `string` \| `undefined`. Undefined for unknown keys.

#### Example

```ts
const label = itemUtils.getBaseWeaponLabel(item.system.type.baseItem);
```

***

### [getDependencies()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L460)

```ts
function getDependencies(item: Item5e): Set<string>;
```

Collect the dependency ids of every activity on an item from [activityUtils.getDependencies](../wiki/activityUtils#getdependencies).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to read from. |

**Returns:** [`Set`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)\<`string`\>. Empty for items without activities.

***

### [getDescriptionBlock()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L449)

```ts
function getDescriptionBlock(html: string): string;
```

The content of the first `cat-description` block in description HTML.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `html` | `string` | Description HTML. |

**Returns:** `string`. The block's inner HTML, or an empty string when there is none.

#### Example

```ts
const notes = itemUtils.getDescriptionBlock(source.system.description.value);
```

***

### [getEquipmentState()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L339)

```ts
function getEquipmentState(item: Item5e): boolean;
```

Whether an item is in effect. It must be equipped, attuned when attunement is required, and have its magic available
when it has the magical property.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to read from. |

**Returns:** `boolean`. True for item types that can't be equipped.

#### Example

```ts
if (!itemUtils.getEquipmentState(item)) return;
```

***

### [getItemDamageTypes()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L354)

```ts
function getItemDamageTypes(item: Item5e): Set<string>;
```

Get every damage type in the damage parts of an item's attack, damage and save activities. Includes types written as
roll flavor in a formula, such as `1d6[fire]`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to read from. |

**Returns:** [`Set`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)\<`string`\>. Empty for items without activities.

#### Example

```ts
if (itemUtils.getItemDamageTypes(item).has('fire')) return;
```

***

### [getMasteryLabel()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L593)

```ts
function getMasteryLabel(mastery: string): string;
```

Get the localized label of a weapon mastery.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `mastery` | `string` | Mastery key, such as `topple`. |

**Returns:** `string`. The key itself for unknown masteries.

#### Example

```ts
const label = itemUtils.getMasteryLabel(item.system.mastery);
```

***

### [getRange()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L619)

```ts
function getRange(item: Item5e): object;
```

Get an item's range, long range and reach in feet, converted from the item's range units with
[distanceUtils.lengthToFeet](../wiki/distanceUtils#lengthtofeet).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to read from. |

**Returns:** `object`. Each is undefined when empty or when the units aren't a length, such as `touch` or `self`.

##### long

```ts
long: number | undefined;
```

##### reach

```ts
reach: number | undefined;
```

##### value

```ts
value: number | undefined;
```

#### Example

```ts
const {value, long} = itemUtils.getRange(item);
```

***

### [getSaveDC()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L19)

```ts
function getSaveDC(item: Item5e): number;
```

Get an item's save DC. Uses the DC of its first save activity, then the owner's DC for the item's ability, then the
owner's spell save DC, then `10`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to read from. |

**Returns:** `number`

#### Example

```ts
const dc = itemUtils.getSaveDC(item);
```

***

### [getSavedCastData()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L32)

```ts
function getSavedCastData(item: Item5e): object;
```

Read the cast data CAT stored in the item's `flags.cat.castData`, with the item's current save DC from
[getSaveDC](../wiki/itemUtils#getsavedc).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to read from. |

**Returns:** `object`. Levels are `-1` when nothing is stored.

##### baseLevel

```ts
baseLevel: number;
```

##### castLevel

```ts
castLevel: number;
```

##### saveDC

```ts
saveDC: number;
```

##### school

```ts
school: string | undefined;
```

#### Example

```ts
const {castLevel, saveDC} = itemUtils.getSavedCastData(item);
```

***

### [getSpellAttackBonus()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L518)

```ts
function getSpellAttackBonus(item: Item5e): number | undefined;
```

Get the spell attack bonus the item's owner rolls with: proficiency, the ability modifier and attack bonuses. Uses
the item's ability, then the actor's spellcasting ability, then Intelligence. Adds the melee spell attack bonus when
the item's first attack is a melee attack, otherwise the ranged one. Undefined for an item without an actor.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item on an actor. |

**Returns:** `number` \| `undefined`

#### Example

```ts
const attackBonus = itemUtils.getSpellAttackBonus(item);
```

***

### [getWorldItemsByFlag()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L145)

```ts
function getWorldItemsByFlag(
   scope: string, 
   key: string, 
   value: any
): Item5e[];
```

Find every item in the world whose flag strictly equals a value. Searches sidebar items, items on world actors and
items added to unlinked tokens. Compendium items are not searched.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scope` | `string` | Flag scope, such as a module id. |
| `key` | `string` | Dot-separated flag path inside the scope. |
| `value` | `any` | Value the flag must equal. |

**Returns:** [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs)[]

#### Example

```ts
const copies = itemUtils.getWorldItemsByFlag('cat', 'sourceUuid', item.uuid);
```

***

### [isMagical()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L630)

```ts
function isMagical(item?: any): boolean;
```

Whether an item counts as magical: a spell, or an item with the magical property.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item?` | `any` | Item to check. |

**Returns:** `boolean`. False when `item` is undefined.

#### Example

```ts
if (itemUtils.isMagical(workflow.item)) return;
```

***

### [isSpell()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L641)

```ts
function isSpell(item?: any): boolean;
```

Whether an item counts as a spell: a spell, or an item with the Spell Feature property. A spell feature is something a
spell grants, such as the breath from Dragon's Breath, that features like Elemental Adept treat as the spell itself.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item?` | `any` | Item to check. |

**Returns:** `boolean`. False when `item` is undefined.

#### Example

```ts
if (!itemUtils.isSpell(workflow.item)) return;
```

***

### [rehideActivities()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L254)

```ts
function rehideActivities(
   item: Item5e, 
   identifiers?: string[], 
   options?: object
): Promise<
  | ActiveEffect
| undefined>;
```

Hide activities revealed by [unhideActivities](../wiki/itemUtils#unhideactivities) again. The `catHiddenActivities` enchantment is deleted once
nothing is left revealed. Calls for the same item run one at a time.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | `undefined` | Item with the revealed activities. |
| `identifiers?` | `string`[] | `[]` | Activity identifiers to hide. |
| `options?` | \{ `all?`: `boolean`; `favorite?`: `boolean`; \} | `{}` | Additional options. |
| `options.all?` | `boolean` | `false` | Delete the enchantment, hiding everything and ignoring `identifiers`. Defaults to false. |
| `options.favorite?` | `boolean` | `false` | Also remove the hidden activities from the actor's favorites. Ignored with `all`. Defaults to false. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html) \| `undefined`\>. The remaining enchantment, or undefined when it was deleted or never
                                            existed.

#### Example

```ts
await itemUtils.rehideActivities(item, ['dismiss'], {favorite: true});
```

***

### [replaceDescriptionBlock()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L430)

```ts
function replaceDescriptionBlock(html: string, content: string): string;
```

Replace CAT's generated `cat-description` block at the end of description HTML. Produces the same HTML as
[setDescriptionBlock](../wiki/itemUtils#setdescriptionblock) without updating any document.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `html` | `string` | Description HTML. |
| `content` | `string` | HTML for the block. Empty removes the block. |

**Returns:** `string`. The updated HTML.

#### Example

```ts
const description = itemUtils.replaceDescriptionBlock(item.system.description.value, '<p>Automated by CAT.</p>');
```

***

### [resolveDescriptionEnrichers()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L381)

```ts
function resolveDescriptionEnrichers(html: string, item: Item5e): string;
```

Fill bare `[[/damage]]` and `[[/save]]` enrichers in description HTML with the item's damage parts and save ability
and DC. A kept description then still resolves after the item's activities are replaced. Uses the first activity with
damage parts and the first with a save ability.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `html` | `string` | Description HTML. |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item the description belongs to. |

**Returns:** `string`. The updated HTML. Does not update any document.

#### Example

```ts
const description = itemUtils.resolveDescriptionEnrichers(item.system.description.value, item);
```

***

### [setDescriptionBlock()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L415)

```ts
function setDescriptionBlock(item: Item5e, content: string): Promise<void>;
```

Replace CAT's generated `cat-description` block at the end of an item's description, then update the item. Skips the
update when nothing changed.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to update. |
| `content` | `string` | HTML for the block. Empty removes the block. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

#### Example

```ts
await itemUtils.setDescriptionBlock(item, '<p>Automated by CAT.</p>');
```

***

### [stripDescriptionBlock()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L367)

```ts
function stripDescriptionBlock(html: string): string;
```

Remove CAT's generated `cat-description` blocks from description HTML. Does not update any document.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `html` | `string` | Description HTML. |

**Returns:** `string`. The HTML without the blocks, or `html` unchanged when it has none.

#### Example

```ts
const description = itemUtils.stripDescriptionBlock(item.system.description.value);
```

***

### [syntheticItem()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L63)

```ts
function syntheticItem(itemData: object, actor: Actor): Item5e;
```

Build an unsaved item owned by an actor, with its data prepared and active effects applied. Nothing is created in the
world.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `itemData` | `object` | Item data to build from. |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor that owns the item. |

**Returns:** [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs)

#### Example

```ts
const itemData = item.toObject();
itemData.system.damage.base.number = 2;
const modifiedItem = itemUtils.syntheticItem(itemData, actor);
```

***

### [unhideActivities()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/itemUtils.mjs#L185)

```ts
function unhideActivities(
   item: Item5e, 
   identifiers: string[], 
   options?: object
): Promise<
  | ActiveEffect
| undefined>;
```

Reveal activities hidden by `flags.cat.hidden`. The overrides live on one `catHiddenActivities` enchantment on the
item, created through [enchantItem](../wiki/itemUtils#enchantitem) or updated when it exists. Calls for the same item run one at a time.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item with the hidden activities. |
| `identifiers` | `string`[] | Activity identifiers to reveal. Unknown ones are skipped. |
| `options?` | \{ `favorite?`: `boolean`; `ids?`: `boolean`; \} | Additional options. |
| `options.favorite?` | `boolean` | Also add the revealed activities to the actor's favorites. Defaults to false. |
| `options.ids?` | `boolean` | Treat `identifiers` as activity ids. Defaults to false. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html) \| `undefined`\>. The enchantment holding the overrides, or undefined when no activity
                                            matched.

#### Example

```ts
await itemUtils.unhideActivities(item, ['dismiss'], {favorite: true});
```
