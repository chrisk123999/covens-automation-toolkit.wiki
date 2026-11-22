[CAT API](../wiki/API) / itemUtils

# itemUtils

Item lookups, creation, activities and descriptions.

## Functions

### addDamageBonus()

```ts
function addDamageBonus(itemData: object, bonus: string | number): void;
```

Defined in: [utilities/itemUtils.mjs:436](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/itemUtils.mjs#L436)

Append a bonus to the first damage part of every activity in this item's data, in place.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `itemData` | `object` | Item source data to modify. |
| `bonus` | `string` \| `number` | Formula appended to each part. |

#### Returns

`void`

***

### attachCastActivity()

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

Defined in: [utilities/itemUtils.mjs:454](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/itemUtils.mjs#L454)

Add a copy of a cast activity to an item, casting a chosen spell, removed when its parent effect is deleted.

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

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs)
  \| `undefined`\>

***

### canCast()

```ts
function canCast(item: Item5e): boolean;
```

Defined in: [utilities/itemUtils.mjs:383](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/itemUtils.mjs#L383)

Whether this spell could be cast right now, accounting for preparation, casting method and anything its linked activity would consume.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to read from. |

#### Returns

`boolean`

False for anything that is not a spell.

***

### canUseMastery()

```ts
function canUseMastery(item: Item5e, mastery?: string): boolean;
```

Defined in: [utilities/itemUtils.mjs:492](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/itemUtils.mjs#L492)

Whether a weapon's wielder can use a mastery with it. Characters need it among the weapon's mastery options.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | `undefined` | Weapon to check. |
| `mastery?` | `string` | `item.system.mastery` | Mastery key. Defaults to the weapon's mastery. |

#### Returns

`boolean`

***

### createItems()

```ts
function createItems(
   actor: Actor, 
   itemDatas: object[], 
   options?: object
): Promise<Item[]>;
```

Defined in: [utilities/itemUtils.mjs:104](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/itemUtils.mjs#L104)

Create items on an actor, optionally favoriting them and tying their lifetime to a parent document.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor the items belong to. |
| `itemDatas` | `object`[] | Item data to create. |
| `options?` | \{ `favorite?`: `boolean`; `parentEntity?`: [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html); \} | Additional options. |
| `options.favorite?` | `boolean` | Add the created items to the actor's favorites. |
| `options.parentEntity?` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Delete the created items when this document is deleted. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html)[]\>

***

### deleteWorldItemsByFlag()

```ts
function deleteWorldItemsByFlag(
   scope: string, 
   key: string, 
   value: any
): Promise<string[]>;
```

Defined in: [utilities/itemUtils.mjs:131](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/itemUtils.mjs#L131)

Delete every item in the world whose flag matches a value, delegating to a GM when the user is not one.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scope` | `string` | Flag scope, such as a module id. |
| `key` | `string` | Dot-separated flag path inside the scope. |
| `value` | `any` | Value the flag must equal. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`[]\>

Uuids of the deleted items.

***

### enchantItem()

```ts
function enchantItem(
   item: Item5e, 
   effectData: object, 
   options?: object
): Promise<
  | ActiveEffect
| undefined>;
```

Defined in: [utilities/itemUtils.mjs:68](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/itemUtils.mjs#L68)

Apply an enchantment to an item. The effect data must carry an origin.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item on which to apply effects. |
| `effectData` | `object` | Coerced to an applied enchantment (`transfer` on, `disabled` off). |
| `options?` | \{ `effectOptions?`: `object`; `effects?`: `object`[]; `favoriteItems?`: `boolean`; `forceGM?`: `boolean`; `items?`: `object`[]; \} | Additional options. |
| `options.effectOptions?` | `object` | Passed to the creation when it goes through a GM. |
| `options.effects?` | `object`[] | Data for additional effects created on the actor, dependent on the enchantment. |
| `options.favoriteItems?` | `boolean` | Add created `items` to favorites on the character sheet. |
| `options.forceGM?` | `boolean` | Create through a GM even when the user has permission. |
| `options.items?` | `object`[] | Data for additional items created on the actor, dependent on the enchantment. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html)
  \| `undefined`\>

***

### getActivityByIdentifier()

```ts
function getActivityByIdentifier(item: Item5e, identifier: string): 
  | Activity
  | undefined;
```

Defined in: [utilities/itemUtils.mjs:40](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/itemUtils.mjs#L40)

Find one of this item's activities by its identifier, which midi derives from
`midiProperties.identifier`, falling back to a slug of the activity name.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to read from. |
| `identifier` | `string` | Activity identifier to match. |

#### Returns

  \| [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs)
  \| `undefined`

***

### getAdvancementSourceItem()

```ts
function getAdvancementSourceItem(item: Item5e, options?: object): any;
```

Defined in: [utilities/itemUtils.mjs:266](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/itemUtils.mjs#L266)

Fetch the class, race, feat, etc. that granted an item. Works on actor items only.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to read from. |
| `options?` | \{ `subclass?`: `boolean`; \} | Passed through to dnd5e's advancement lookup. |
| `options.subclass?` | `boolean` | If true and the advancement source resolves to a subclass, return the base class instead. Default false. |

#### Returns

`any`

***

### getAdvancementSourceKey()

```ts
function getAdvancementSourceKey(item: Item5e): string | undefined;
```

Defined in: [utilities/itemUtils.mjs:253](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/itemUtils.mjs#L253)

Fetch a key representing the class, race, feat, etc. that granted an item ('type:identifier').

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to read from. |

#### Returns

`string` \| `undefined`

***

### getBaseWeaponLabel()

```ts
function getBaseWeaponLabel(key: string): string | undefined;
```

Defined in: [utilities/itemUtils.mjs:475](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/itemUtils.mjs#L475)

Label of a system base weapon.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | Base weapon key, such as 'longsword'. |

#### Returns

`string` \| `undefined`

***

### getDependencies()

```ts
function getDependencies(item: Item5e): Set<string>;
```

Defined in: [utilities/itemUtils.mjs:372](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/itemUtils.mjs#L372)

Collect the ids every activity on this item depends on.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to read from. |

#### Returns

[`Set`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)\<`string`\>

***

### getEquipmentState()

```ts
function getEquipmentState(item: Item5e): boolean;
```

Defined in: [utilities/itemUtils.mjs:285](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/itemUtils.mjs#L285)

Whether this item is currently active: equipped, attuned when attunement is required, and with its magic available when it is magical.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to read from. |

#### Returns

`boolean`

True for items that cannot be equipped at all.

***

### getItemDamageTypes()

```ts
function getItemDamageTypes(item: Item5e): Set<string>;
```

Defined in: [utilities/itemUtils.mjs:297](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/itemUtils.mjs#L297)

Get every damage type an item can deal across its attack, damage and save activities, including flavor-declared types.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to read from. |

#### Returns

[`Set`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)\<`string`\>

***

### getMasteryLabel()

```ts
function getMasteryLabel(mastery: string): string;
```

Defined in: [utilities/itemUtils.mjs:483](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/itemUtils.mjs#L483)

Localized label of a weapon mastery.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `mastery` | `string` | Mastery key. |

#### Returns

`string`

***

### getRange()

```ts
function getRange(item: Item5e): object;
```

Defined in: [utilities/itemUtils.mjs:502](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/itemUtils.mjs#L502)

Get the item's range, long range and reach in feet.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to read from. |

#### Returns

`object`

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

***

### getSaveDC()

```ts
function getSaveDC(item: Item5e): number;
```

Defined in: [utilities/itemUtils.mjs:16](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/itemUtils.mjs#L16)

Returns the DC of the first Save activity on an item, otherwise the save DC of the appropriate ability on the item, otherwise 10

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to read from. |

#### Returns

`number`

***

### getSavedCastData()

```ts
function getSavedCastData(item: Item5e): object;
```

Defined in: [utilities/itemUtils.mjs:25](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/itemUtils.mjs#L25)

Get the cast data stashed on this item, with its current save DC.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to read from. |

#### Returns

`object`

Levels are -1 when nothing is stashed.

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

***

### getSpellAttackBonus()

```ts
function getSpellAttackBonus(item: Item5e): number;
```

Defined in: [utilities/itemUtils.mjs:422](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/itemUtils.mjs#L422)

The spell attack bonus this item's owner rolls with, including their ranged spell attack bonus.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to read from. |

#### Returns

`number`

***

### getWorldItemsByFlag()

```ts
function getWorldItemsByFlag(
   scope: string, 
   key: string, 
   value: any
): Item5e[];
```

Defined in: [utilities/itemUtils.mjs:117](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/itemUtils.mjs#L117)

Every item stored in the world whose flag matches a value: sidebar items, actor items and items on unlinked token deltas.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scope` | `string` | Flag scope, such as a module id. |
| `key` | `string` | Dot-separated flag path inside the scope. |
| `value` | `any` | Value the flag must equal. |

#### Returns

[`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs)[]

***

### isMagical()

```ts
function isMagical(item?: any): boolean;
```

Defined in: [utilities/itemUtils.mjs:511](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/itemUtils.mjs#L511)

Whether the item counts as magical: a spell or an item with the magical property.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item?` | `any` | Item to check. |

#### Returns

`boolean`

***

### rehideActivities()

```ts
function rehideActivities(
   item: Item5e, 
   identifiers?: string[], 
   options?: object
): Promise<void>;
```

Defined in: [utilities/itemUtils.mjs:212](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/itemUtils.mjs#L212)

Undo [unhideActivities](../wiki/itemUtils#unhideactivities), dropping the whole enchantment once nothing is left revealed.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | `undefined` | Item to read from. |
| `identifiers?` | `string`[] | `[]` | Activity identifiers to act on. |
| `options?` | \{ `all?`: `boolean`; `favorite?`: `boolean`; \} | `{}` | Additional options. |
| `options.all?` | `boolean` | `false` | Re-hide everything, ignoring `identifiers`. |
| `options.favorite?` | `boolean` | `false` | Also drop the re-hidden activities from the actor's favorites. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

***

### resolveDescriptionEnrichers()

```ts
function resolveDescriptionEnrichers(html: string, item: Item5e): string;
```

Defined in: [utilities/itemUtils.mjs:321](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/itemUtils.mjs#L321)

Bake an item's damage and save data into bare enrichers so a kept description still resolves after its activities are replaced.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `html` | `string` | Description html to work on. |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | The item the description currently belongs to. |

#### Returns

`string`

***

### setDescriptionBlock()

```ts
function setDescriptionBlock(item: Item5e, content: string): Promise<void>;
```

Defined in: [utilities/itemUtils.mjs:352](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/itemUtils.mjs#L352)

Replace CAT's generated description block on an item, skipping the update when nothing changed.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to read from. |
| `content` | `string` | Empty removes the block. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

***

### stripDescriptionBlock()

```ts
function stripDescriptionBlock(html: string): string;
```

Defined in: [utilities/itemUtils.mjs:308](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/itemUtils.mjs#L308)

Remove CAT's generated description block from an item description.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `html` | `string` | Description html to work on. |

#### Returns

`string`

***

### syntheticItem()

```ts
function syntheticItem(itemData: object, actor: Actor): Item5e;
```

Defined in: [utilities/itemUtils.mjs:49](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/itemUtils.mjs#L49)

Build a prepared, unsaved item owned by an actor, for handing a modified copy to a workflow.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `itemData` | `object` | Item data to build an in-memory item from. |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor the items belong to. |

#### Returns

[`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs)

***

### unhideActivities()

```ts
function unhideActivities(
   item: Item5e, 
   identifiers: string[], 
   options?: object
): Promise<
  | ActiveEffect
| undefined>;
```

Defined in: [utilities/itemUtils.mjs:149](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/itemUtils.mjs#L149)

Reveal activities hidden by `flags.cat.hidden`, through a `catHiddenActivities` enchantment on the item.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to read from. |
| `identifiers` | `string`[] | Activity identifiers to act on. |
| `options?` | \{ `favorite?`: `boolean`; `ids?`: `boolean`; \} | Additional options. |
| `options.favorite?` | `boolean` | Also add the revealed activities to the actor's favorites. |
| `options.ids?` | `boolean` | Treat `identifiers` as activity ids rather than identifiers. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html)
  \| `undefined`\>

The enchantment holding the overrides.
