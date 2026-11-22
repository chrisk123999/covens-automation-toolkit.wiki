[CAT API](../wiki/API) / itemUtils

# itemUtils

```ts
itemUtils: object;
```

Defined in: [utilities/itemUtils.mjs:510](https://github.com/chrisk123999/covens-automation-toolkit/blob/b96e82c169680c47c571cf795576d64f3754b08e/scripts/utilities/itemUtils.mjs#L510)

## Type Declaration

### addDamageBonus

```ts
addDamageBonus: (itemData: object, bonus: string | number) => void;
```

Append a bonus to the first damage part of every activity in this item's data, in place.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `itemData` | `object` | Item source data to modify. |
| `bonus` | `string` \| `number` | Formula appended to each part. |

#### Returns

`void`

### attachCastActivity

```ts
attachCastActivity: (item: Item5e, activityData: object, spell: Item5e, parent: ActiveEffect, options?: object) => Promise<any>;
```

Add a copy of a cast activity to an item, casting a chosen spell, removed when its parent effect is deleted.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | Item that receives the activity. |
| `activityData` | `object` | Cast activity data to copy. |
| `spell` | `Item5e` | Spell the activity casts. |
| `parent` | `ActiveEffect` | Effect the activity depends on. |
| `options?` | \{ `caster?`: `any`; `updates?`: `object`; \} | Additional options. |
| `options.caster?` | `any` | Actor whose spell attack bonus and save DC the spell uses. |
| `options.updates?` | `object` | Merged into the copied activity data. |

#### Returns

`Promise`\<`any`\>

### canCast

```ts
canCast: (item: Item5e) => boolean;
```

Whether this spell could be cast right now, accounting for preparation, casting method and anything its linked activity would consume.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | Item to read from. |

#### Returns

`boolean`

False for anything that is not a spell.

### canUseMastery

```ts
canUseMastery: (item: Item5e, mastery?: string) => boolean;
```

Whether a weapon's wielder can use a mastery with it. Characters need it among the weapon's mastery options.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `item` | `Item5e` | `undefined` | Weapon to check. |
| `mastery?` | `string` | `item.system.mastery` | Mastery key. Defaults to the weapon's mastery. |

#### Returns

`boolean`

### createItems

```ts
createItems: (actor: Actor, itemDatas: object[], options?: object) => Promise<Item[]>;
```

Create items on an actor, optionally favoriting them and tying their lifetime to a parent document.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor` | Actor the items belong to. |
| `itemDatas` | `object`[] | Item data to create. |
| `options?` | \{ `favorite?`: `boolean`; `parentEntity?`: `any`; \} | Additional options. |
| `options.favorite?` | `boolean` | Add the created items to the actor's favorites. |
| `options.parentEntity?` | `any` | Delete the created items when this document is deleted. |

#### Returns

`Promise`\<`Item`[]\>

### deleteWorldItemsByFlag

```ts
deleteWorldItemsByFlag: (scope: string, key: string, value: any) => Promise<string[]>;
```

Delete every item in the world whose flag matches a value, delegating to a GM when the user is not one.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scope` | `string` | Flag scope, such as a module id. |
| `key` | `string` | Dot-separated flag path inside the scope. |
| `value` | `any` | Value the flag must equal. |

#### Returns

`Promise`\<`string`[]\>

Uuids of the deleted items.

### enchantItem

```ts
enchantItem: (item: Item5e, effectData: object, options?: object) => Promise<any>;
```

Apply an enchantment to an item. The effect data must carry an origin.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | Item on which to apply effects. |
| `effectData` | `object` | Coerced to an applied enchantment (`transfer` on, `disabled` off). |
| `options?` | \{ `effectOptions?`: `object`; `effects?`: `object`[]; `favoriteItems?`: `boolean`; `forceGM?`: `boolean`; `items?`: `object`[]; \} | Additional options. |
| `options.effectOptions?` | `object` | Passed to the creation when it goes through a GM. |
| `options.effects?` | `object`[] | Data for additional effects created on the actor, dependent on the enchantment. |
| `options.favoriteItems?` | `boolean` | Add created items to favorites on the character sheet. |
| `options.forceGM?` | `boolean` | Create through a GM even when the user has permission. |
| `options.items?` | `object`[] | Data for additional items created on the actor, dependent on the enchantment. |

#### Returns

`Promise`\<`any`\>

### getActivityByIdentifier

```ts
getActivityByIdentifier: (item: Item5e, identifier: string) => any;
```

Find one of this item's activities by its identifier, which midi derives from
`midiProperties.identifier`, falling back to a slug of the activity name.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | Item to read from. |
| `identifier` | `string` | Activity identifier to match. |

#### Returns

`any`

### getAdvancementSourceItem

```ts
getAdvancementSourceItem: (item: Item5e, options?: any) => any;
```

Fetch the class, race, feat, etc. that granted an item. Works on actor items only.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | Item to read from. |
| `options?` | `any` | Passed through to dnd5e's advancement lookup. |

#### Returns

`any`

### getAdvancementSourceKey

```ts
getAdvancementSourceKey: (item: Item5e) => string | undefined;
```

Fetch a key representing the class, race, feat, etc. that granted an item ('type:identifier').

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | Item to read from. |

#### Returns

`string` \| `undefined`

### getBaseWeaponLabel

```ts
getBaseWeaponLabel: (key: string) => string | undefined;
```

Label of a system base weapon.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | Base weapon key, such as 'longsword'. |

#### Returns

`string` \| `undefined`

### getDependencies

```ts
getDependencies: (item: Item5e) => Set<string>;
```

Collect the ids every activity on this item depends on.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | Item to read from. |

#### Returns

`Set`\<`string`\>

### getEquipmentState

```ts
getEquipmentState: (item: Item5e) => boolean;
```

Whether this item is currently active: equipped, attuned when attunement is required, and with its magic available when it is magical.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | Item to read from. |

#### Returns

`boolean`

True for items that cannot be equipped at all.

### getItemDamageTypes

```ts
getItemDamageTypes: (item: Item5e) => Set<string>;
```

Get every damage type an item can deal across its attack, damage and save activities, including flavor-declared types.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | Item to read from. |

#### Returns

`Set`\<`string`\>

### getMasteryLabel

```ts
getMasteryLabel: (mastery: string) => string;
```

Localized label of a weapon mastery.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `mastery` | `string` | Mastery key. |

#### Returns

`string`

### getRange

```ts
getRange: (item: Item5e) => object;
```

Get the item's range, long range and reach in feet.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | Item to read from. |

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

### getSaveDC

```ts
getSaveDC: (item: Item5e) => number;
```

Returns the DC of the first Save activity on an item, otherwise the save DC of the appropriate ability on the item, otherwise 10

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | Item to read from. |

#### Returns

`number`

### getSavedCastData

```ts
getSavedCastData: (item: Item5e) => object;
```

Get the cast data stashed on this item, with its current save DC.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | Item to read from. |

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

### getSpellAttackBonus

```ts
getSpellAttackBonus: (item: Item5e) => number;
```

The spell attack bonus this item's owner rolls with, including their ranged spell attack bonus.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | Item to read from. |

#### Returns

`number`

### getWorldItemsByFlag

```ts
getWorldItemsByFlag: (scope: string, key: string, value: any) => Item5e[];
```

Every item stored in the world whose flag matches a value: sidebar items, actor items and items on unlinked token deltas.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scope` | `string` | Flag scope, such as a module id. |
| `key` | `string` | Dot-separated flag path inside the scope. |
| `value` | `any` | Value the flag must equal. |

#### Returns

`Item5e`[]

### isMagical

```ts
isMagical: (item?: any) => boolean;
```

Whether the item counts as magical: a spell or an item with the magical property.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item?` | `any` | Item to check. |

#### Returns

`boolean`

### rehideActivities

```ts
rehideActivities: (item: Item5e, identifiers?: string[], options?: object) => Promise<void>;
```

Undo unhideActivities, dropping the whole enchantment once nothing is left revealed.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `item` | `Item5e` | `undefined` | Item to read from. |
| `identifiers?` | `string`[] | `[]` | Activity identifiers to act on. |
| `options?` | \{ `all?`: `boolean`; `favorite?`: `boolean`; \} | `{}` | Additional options. |
| `options.all?` | `boolean` | `false` | Re-hide everything, ignoring identifiers. |
| `options.favorite?` | `boolean` | `false` | Also drop the re-hidden activities from the actor's favorites. |

#### Returns

`Promise`\<`void`\>

### resolveDescriptionEnrichers

```ts
resolveDescriptionEnrichers: (html: string, item: Item5e) => string;
```

Bake an item's damage and save data into bare enrichers so a kept description still resolves after its activities are replaced.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `html` | `string` | Description html to work on. |
| `item` | `Item5e` | The item the description currently belongs to. |

#### Returns

`string`

### setDescriptionBlock

```ts
setDescriptionBlock: (item: Item5e, content: string) => Promise<void>;
```

Replace CAT's generated description block on an item, skipping the update when nothing changed.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | Item to read from. |
| `content` | `string` | Empty removes the block. |

#### Returns

`Promise`\<`void`\>

### stripDescriptionBlock

```ts
stripDescriptionBlock: (html: string) => string;
```

Remove CAT's generated description block from an item description.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `html` | `string` | Description html to work on. |

#### Returns

`string`

### syntheticItem

```ts
syntheticItem: (itemData: object, actor: Actor) => Item5e;
```

Build a prepared, unsaved item owned by an actor, for handing a modified copy to a workflow.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `itemData` | `object` | Item data to build an in-memory item from. |
| `actor` | `Actor` | Actor the items belong to. |

#### Returns

`Item5e`

### unhideActivities

```ts
unhideActivities: (item: Item5e, identifiers: string[], options?: object) => Promise<any>;
```

Reveal activities hidden by `flags.cat.hidden`, through a `catHiddenActivities` enchantment on the item.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | Item to read from. |
| `identifiers` | `string`[] | Activity identifiers to act on. |
| `options?` | \{ `favorite?`: `boolean`; `ids?`: `boolean`; \} | Additional options. |
| `options.favorite?` | `boolean` | Also add the revealed activities to the actor's favorites. |
| `options.ids?` | `boolean` | Treat identifiers as activity ids rather than identifiers. |

#### Returns

`Promise`\<`any`\>

The enchantment holding the overrides.
