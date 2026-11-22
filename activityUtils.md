[CAT API](../wiki/API) / activityUtils

# activityUtils

Activity data, ranges, durations and cost checks.

## Interfaces

### DamageData

Defined in: [utilities/activityUtils.mjs:55](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/activityUtils.mjs#L55)

#### Properties

##### bonus?

```ts
bonus?: string | number;
```

Defined in: [utilities/activityUtils.mjs:58](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/activityUtils.mjs#L58)

What bonus to add to the roll

##### denomination?

```ts
denomination?: string | number;
```

Defined in: [utilities/activityUtils.mjs:57](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/activityUtils.mjs#L57)

How many faces on the dice

##### number?

```ts
number?: string | number;
```

Defined in: [utilities/activityUtils.mjs:56](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/activityUtils.mjs#L56)

The number of dice to roll

## Functions

### checkCosts()

```ts
function checkCosts(activity: BaseActivityData, scaling?: number): boolean;
```

Defined in: [utilities/activityUtils.mjs:317](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/activityUtils.mjs#L317)

Returns true when there are enough resources for the required costs on an activity, if any.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`BaseActivityData`](https://github.com/foundryvtt/dnd5e/blob/master/module/data/activity/base-activity.mjs) | Activity to check. |
| `scaling?` | `number` | Scaling level to check at. |

#### Returns

`boolean`

***

### correctSpellLink()

```ts
function correctSpellLink(activity: BaseActivityData, spell: Item): Promise<
  | Document
| undefined>;
```

Defined in: [utilities/activityUtils.mjs:307](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/activityUtils.mjs#L307)

Point a cast activity at a different copy of its spell.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`BaseActivityData`](https://github.com/foundryvtt/dnd5e/blob/master/module/data/activity/base-activity.mjs) | Activity to read from. |
| `spell` | [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html) | Spell the cast activity should point at. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)
  \| `undefined`\>

***

### getCheckDCModifiedActivityData()

```ts
function getCheckDCModifiedActivityData(activity: Activity, dc: string | number): object | undefined;
```

Defined in: [utilities/activityUtils.mjs:162](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/activityUtils.mjs#L162)

Get a new object of activity data with the existing activity's check DC replaced by a flat value.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | The activity to use as a base |
| `dc` | `string` \| `number` | The new check DC |

#### Returns

`object` \| `undefined`

Undefined when the activity has no check

***

### getConditions()

```ts
function getConditions(activity: Activity): Set<string>;
```

Defined in: [utilities/activityUtils.mjs:36](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/activityUtils.mjs#L36)

Get a set of status effect IDs which this activity may convey via its assigned Active Effects.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Activity to read from. |

#### Returns

[`Set`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)\<`string`\>

***

### getConsumptionModifiedActivityData()

```ts
function getConsumptionModifiedActivityData(
   activity: Activity, 
   value: string | number, 
   options?: object
): object | undefined;
```

Defined in: [utilities/activityUtils.mjs:136](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/activityUtils.mjs#L136)

Get a new object of activity data with the existing activity's consumption cost replaced.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | The activity to use as a base |
| `value` | `string` \| `number` | The new cost |
| `options?` | \{ `specificIndex?`: `number`; \} | Additional Options |
| `options.specificIndex?` | `number` | Which index of consumption targets to replace (defaults to 0) |

#### Returns

`object` \| `undefined`

Undefined when the activity has no such consumption target

***

### getDamageModifiedActivityData()

```ts
function getDamageModifiedActivityData(
   activity: Activity, 
   formulaOrObj: string | DamageData, 
   options?: object
): object;
```

Defined in: [utilities/activityUtils.mjs:70](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/activityUtils.mjs#L70)

Get a new object of activity data with the existing activity's damage data partially replaced.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | The activity to use as a base |
| `formulaOrObj` | `string` \| [`DamageData`](../wiki/activityUtils#damagedata) | What new damage to use |
| `options?` | \{ `specificIndex?`: `number`; `types?`: `string`[]; \} | Additional Options |
| `options.specificIndex?` | `number` | Which index of damage parts to replace (defaults to 0) |
| `options.types?` | `string`[] | What damage types to use (will use existing if not provided) |

#### Returns

`object`

***

### getDefaultDamageRolls()

```ts
function getDefaultDamageRolls(activity: BaseActivityData, options?: object): DamageRoll[];
```

Defined in: [utilities/activityUtils.mjs:285](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/activityUtils.mjs#L285)

The damage rolls this activity would produce, before any workflow changes.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`BaseActivityData`](https://github.com/foundryvtt/dnd5e/blob/master/module/data/activity/base-activity.mjs) | Activity to read from. |
| `options?` | \{ `attackMode?`: \| `"oneHanded"` \| `"twoHanded"` \| `"offhand"` \| `"ranged"` \| `"thrown"` \| `"thrown-offhand"`; `scaling?`: `number`; `simplify?`: `boolean`; \} | Additional options. |
| `options.attackMode?` | \| `"oneHanded"` \| `"twoHanded"` \| `"offhand"` \| `"ranged"` \| `"thrown"` \| `"thrown-offhand"` | A key from CONFIG.DND5E.attackModes. |
| `options.scaling?` | `number` | Scaling steps applied before the damage is read. |
| `options.simplify?` | `boolean` | Combine like dice terms, respecting damage type and properties. |

#### Returns

[`DamageRoll`](https://github.com/foundryvtt/dnd5e/blob/master/module/dice/damage-roll.mjs)[]

Unevaluated damage rolls.

***

### getDependencies()

```ts
function getDependencies(activity: Activity): Set<string>;
```

Defined in: [utilities/activityUtils.mjs:231](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/activityUtils.mjs#L231)

Get a set of the activity's "item use" consumption target IDs

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Activity to read from. |

#### Returns

[`Set`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)\<`string`\>

***

### getDuration()

```ts
function getDuration(activity: Activity): number | undefined;
```

Defined in: [utilities/activityUtils.mjs:196](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/activityUtils.mjs#L196)

Get the activity's duration in seconds.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Activity to read from. |

#### Returns

`number` \| `undefined`

***

### getEffectDuration()

```ts
function getEffectDuration(activity: Activity): object;
```

Defined in: [utilities/activityUtils.mjs:187](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/activityUtils.mjs#L187)

Get the activity's duration data.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Activity to read from. |

#### Returns

`object`

***

### getRange()

```ts
function getRange(activity: Activity, options?: object): number | undefined;
```

Defined in: [utilities/activityUtils.mjs:207](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/activityUtils.mjs#L207)

Get the activity's maximum range in feet. Touch ranges use the item's reach.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Activity to read from. |
| `options?` | \{ `token?`: [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html); \} | Additional options. |
| `options.token?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token measuring from. Defaults to the actor's token in the current scene. |

#### Returns

`number` \| `undefined`

***

### getRecoveryPools()

```ts
function getRecoveryPools(activity: Activity): object[];
```

Defined in: [utilities/activityUtils.mjs:245](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/activityUtils.mjs#L245)

Get the uses this activity restores through its negative consumption targets.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Activity to read from. |

#### Returns

`object`[]

Item uses resolve to the item, spell slots to the actor and its slot data.

***

### getSaveDC()

```ts
function getSaveDC(activity: Activity): number;
```

Defined in: [utilities/activityUtils.mjs:12](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/activityUtils.mjs#L12)

Get the save DC of the activity, if a save, otherwise infer a save DC from the activity's ability, default 10.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Activity to read from. |

#### Returns

`number`

***

### getSavedCastData()

```ts
function getSavedCastData(activity: Activity): object;
```

Defined in: [utilities/activityUtils.mjs:22](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/activityUtils.mjs#L22)

Get save DC, cast & base levels flagged on the activity (if present, else -1 for the latter values).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Activity to read from. |

#### Returns

`object`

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

***

### getSaveDCModifiedActivityData()

```ts
function getSaveDCModifiedActivityData(activity: Activity, dc: string | number): object | undefined;
```

Defined in: [utilities/activityUtils.mjs:149](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/activityUtils.mjs#L149)

Get a new object of activity data with the existing activity's save DC replaced by a flat value.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | The activity to use as a base |
| `dc` | `string` \| `number` | The new save DC |

#### Returns

`object` \| `undefined`

Undefined when the activity has no save

***

### getTemplateSize()

```ts
function getTemplateSize(activity: Activity): number | undefined;
```

Defined in: [utilities/activityUtils.mjs:221](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/activityUtils.mjs#L221)

Get the size of the activity's area in feet.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Activity to read from. |

#### Returns

`number` \| `undefined`

***

### hasDefaultIcon()

```ts
function hasDefaultIcon(activity: Activity): boolean;
```

Defined in: [utilities/activityUtils.mjs:263](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/activityUtils.mjs#L263)

Whether the activity still uses its type's default icon.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Activity to read from. |

#### Returns

`boolean`

***

### hasDefaultName()

```ts
function hasDefaultName(activity: Activity): boolean;
```

Defined in: [utilities/activityUtils.mjs:272](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/activityUtils.mjs#L272)

Whether the activity still uses the default name for its type.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Activity to read from. |

#### Returns

`boolean`

***

### syntheticActivity()

```ts
function syntheticActivity(activityData: object, item: Item): Activity;
```

Defined in: [utilities/activityUtils.mjs:175](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/activityUtils.mjs#L175)

Create an in-memory activity based on activity data & an item. Does not modify the item itself.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activityData` | `object` | Activity data to build an in-memory activity from. |
| `item` | [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html) | Item the in-memory activity belongs to. |

#### Returns

[`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs)
