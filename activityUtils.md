[CAT API](../wiki/API) / activityUtils

# activityUtils

Activity reads and data copies: save DCs, cast data, conditions, damage, ranges, durations and consumption.

## Interfaces

### [DamageData](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/activityUtils.mjs#L65)

#### Properties

##### [bonus?](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/activityUtils.mjs#L68)

```ts
bonus?: string | number;
```

What bonus to add to the roll

##### [denomination?](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/activityUtils.mjs#L67)

```ts
denomination?: string | number;
```

How many faces on the dice

##### [number?](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/activityUtils.mjs#L66)

```ts
number?: string | number;
```

The number of dice to roll

## Functions

### [checkCosts()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/activityUtils.mjs#L372)

```ts
function checkCosts(activity: BaseActivityData, scaling?: number): boolean;
```

Whether the actor can pay every consumption cost on the activity. Activities without costs return true.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`BaseActivityData`](https://github.com/foundryvtt/dnd5e/blob/master/module/data/activity/base-activity.mjs) | Activity to check. |
| `scaling?` | `number` | Scaling steps to check the costs at. |

**Returns:** `boolean`

#### Example

```ts
if (!activityUtils.checkCosts(activity)) return;
```

***

### [correctSpellLink()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/activityUtils.mjs#L360)

```ts
function correctSpellLink(activity: BaseActivityData, spell: Item): Promise<
  | Document
| undefined>;
```

Point a cast activity at a different copy of its spell, by updating `spell.uuid` through
[documentUtils.update](../wiki/documentUtils#update).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`BaseActivityData`](https://github.com/foundryvtt/dnd5e/blob/master/module/data/activity/base-activity.mjs) | Cast activity to update. |
| `spell` | [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html) | Spell the activity should cast. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) \| `undefined`\>

#### Example

```ts
await activityUtils.correctSpellLink(castActivity, actor.items.getName('Fireball'));
```

***

### [getCheckDCModifiedActivityData()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/activityUtils.mjs#L187)

```ts
function getCheckDCModifiedActivityData(activity: Activity, dc: string | number): object | undefined;
```

Copy the activity's data with its check DC replaced by a flat formula.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Activity to copy. |
| `dc` | `string` \| `number` | New check DC. |

**Returns:** `object` \| `undefined`. Activity data. Undefined when the activity has no check.

#### Example

```ts
const activityData = activityUtils.getCheckDCModifiedActivityData(activity, 15);
```

***

### [getConditions()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/activityUtils.mjs#L46)

```ts
function getConditions(activity: Activity): Set<string>;
```

The status effect ids this activity can apply. Covers the conditions in its effects, midi-qol's activity statuses,
and the conditions of its linked `otherActivity`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Activity to read from. |

**Returns:** [`Set`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)\<`string`\>

#### Example

```ts
if (activityUtils.getConditions(workflow.activity).has('frightened')) return;
```

***

### [getConsumptionModifiedActivityData()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/activityUtils.mjs#L157)

```ts
function getConsumptionModifiedActivityData(
   activity: Activity, 
   value: string | number, 
   options?: object
): object | undefined;
```

Copy the activity's data with one consumption target's amount replaced.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Activity to copy. |
| `value` | `string` \| `number` | New amount, stored as a string. |
| `options?` | \{ `specificIndex?`: `number`; \} | Additional options. |
| `options.specificIndex?` | `number` | Index of the consumption target to replace. Defaults to `0`. |

**Returns:** `object` \| `undefined`. Activity data. Undefined when the activity has no consumption target at that
                                         index.

#### Example

```ts
const activityData = activityUtils.getConsumptionModifiedActivityData(activity, 2);
```

***

### [getDamageModifiedActivityData()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/activityUtils.mjs#L85)

```ts
function getDamageModifiedActivityData(
   activity: Activity, 
   formulaOrObj: string | DamageData, 
   options?: object
): object;
```

Copy the activity's data with one damage or healing part replaced. A formula string, or a part that already uses a
custom formula, is written as a custom formula. When the activity only includes the item's base damage, that base
becomes a real part with `@mod` and the item's magical bonus added. Otherwise a missing part at `specificIndex` is
added.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Activity to copy. |
| `formulaOrObj` | `string` \| [`DamageData`](../wiki/activityUtils#damagedata) | New formula, or new dice and bonus. |
| `options?` | \{ `specificIndex?`: `number`; `types?`: `string`[]; \} | Additional options. |
| `options.specificIndex?` | `number` | Index of the damage part to replace. Defaults to `0`. |
| `options.types?` | `string`[] | New damage or healing types. The existing types are kept when empty. |

**Returns:** `object`. Activity data, for [syntheticActivity](../wiki/activityUtils#syntheticactivity) or a synthetic roll.

#### Example

```ts
const activityData = activityUtils.getDamageModifiedActivityData(activity, '2d8', {types: ['radiant']});
```

***

### [getDefaultDamageRolls()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/activityUtils.mjs#L335)

```ts
function getDefaultDamageRolls(activity: BaseActivityData, options?: object): DamageRoll[];
```

The damage rolls the activity would produce, before any workflow changes. By default like dice terms are combined and
a leading `+` is dropped.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`BaseActivityData`](https://github.com/foundryvtt/dnd5e/blob/master/module/data/activity/base-activity.mjs) | Activity to read from. |
| `options?` | \{ `attackMode?`: \| `"oneHanded"` \| `"twoHanded"` \| `"offhand"` \| `"ranged"` \| `"thrown"` \| `"thrown-offhand"`; `scaling?`: `number`; `simplify?`: `boolean`; \} | Additional options. |
| `options.attackMode?` | \| `"oneHanded"` \| `"twoHanded"` \| `"offhand"` \| `"ranged"` \| `"thrown"` \| `"thrown-offhand"` | A key from `CONFIG.DND5E.attackModes`. |
| `options.scaling?` | `number` | Scaling steps applied before the damage is read. Defaults to `0`. |
| `options.simplify?` | `boolean` | Combine like dice terms, respecting damage type and properties. Defaults to `true`. |

**Returns:** [`DamageRoll`](https://github.com/foundryvtt/dnd5e/blob/master/module/dice/damage-roll.mjs)[]. Unevaluated damage rolls.

#### Example

```ts
const formula = activityUtils.getDefaultDamageRolls(activity, {attackMode: 'twoHanded'})[0]?.formula;
```

***

### [getDependencies()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/activityUtils.mjs#L271)

```ts
function getDependencies(activity: Activity): Set<string>;
```

The ids of the items whose uses this activity consumes.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Activity to read from. |

**Returns:** [`Set`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)\<`string`\>

#### Example

```ts
const usesItem = actor.items.get(activityUtils.getDependencies(activity).first());
```

***

### [getDuration()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/activityUtils.mjs#L229)

```ts
function getDuration(activity: Activity): number | undefined;
```

The activity's duration in seconds, converted with [effectUtils.durationToSeconds](../wiki/effectUtils#durationtoseconds). Undefined for open-ended
durations.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Activity to read from. |

**Returns:** `number` \| `undefined`

#### Example

```ts
activityUtils.getDuration(activity); // 60 for a 1 minute duration
```

***

### [getEffectDuration()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/activityUtils.mjs#L217)

```ts
function getEffectDuration(activity: Activity): EffectDurationData;
```

The activity's duration as effect duration data, from the system's `getEffectData`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Activity to read from. |

**Returns:** `EffectDurationData`

#### Example

```ts
const effectData = documentUtils.getEffectData(item, effectId, {duration: activityUtils.getEffectDuration(workflow.activity)});
```

***

### [getRange()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/activityUtils.mjs#L243)

```ts
function getRange(activity: Activity, options?: object): number | undefined;
```

The activity's maximum range in feet. Feet and meter ranges use midi-qol's range check, which prefers the long range.
Touch ranges use the item's reach. Undefined for units that aren't lengths, such as `self`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Activity to read from. |
| `options?` | \{ `token?`: [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html); \} | Additional options. |
| `options.token?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token measuring from. Defaults to the activity's actor. |

**Returns:** `number` \| `undefined`

#### Example

```ts
const range = activityUtils.getRange(activity, {token: workflow.token.document});
```

***

### [getRecoveryPools()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/activityUtils.mjs#L289)

```ts
function getRecoveryPools(activity: Activity): object[];
```

The uses this activity restores through consumption targets with a negative cost. Only item uses and spell slots are
returned.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Activity to read from. |

**Returns:** `object`[]. Item uses resolve to the item, spell slots to the actor and
                                                       its slot data.

#### Example

```ts
const [{document, uses}] = activityUtils.getRecoveryPools(activity);
```

***

### [getSaveDC()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/activityUtils.mjs#L16)

```ts
function getSaveDC(activity: Activity): number;
```

The activity's save DC. Activities other than saves use the DC of the actor's ability for the activity, and `10` when
the activity has no ability.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Activity to read from. |

**Returns:** `number`

#### Example

```ts
const saveDC = activityUtils.getSaveDC(workflow.activity);
```

***

### [getSavedCastData()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/activityUtils.mjs#L29)

```ts
function getSavedCastData(activity: Activity): object;
```

The cast data stashed on the activity. Cast and base level are `-1` when nothing is stashed, and the save DC comes
from [getSaveDC](../wiki/activityUtils#getsavedc).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Activity to read from. |

**Returns:** `object`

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
const {castLevel, baseLevel} = activityUtils.getSavedCastData(activity);
```

***

### [getSaveDCModifiedActivityData()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/activityUtils.mjs#L172)

```ts
function getSaveDCModifiedActivityData(activity: Activity, dc: string | number): object | undefined;
```

Copy the activity's data with its save DC replaced by a flat formula.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Activity to copy. |
| `dc` | `string` \| `number` | New save DC. |

**Returns:** `object` \| `undefined`. Activity data. Undefined when the activity has no save.

#### Example

```ts
const activityData = activityUtils.getSaveDCModifiedActivityData(activity, itemUtils.getSaveDC(item));
```

***

### [getTemplateSize()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/activityUtils.mjs#L259)

```ts
function getTemplateSize(activity: Activity): number | undefined;
```

The size of the activity's area in feet. Undefined when the activity has no area.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Activity to read from. |

**Returns:** `number` \| `undefined`

#### Example

```ts
activityUtils.getTemplateSize(activity); // 20 for a 20 ft radius sphere
```

***

### [hasDefaultIcon()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/activityUtils.mjs#L307)

```ts
function hasDefaultIcon(activity: Activity): boolean;
```

Whether the activity still uses its type's default icon.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Activity to read from. |

**Returns:** `boolean`

***

### [hasDefaultName()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/activityUtils.mjs#L316)

```ts
function hasDefaultName(activity: Activity): boolean;
```

Whether the activity still uses its type's default name.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Activity to read from. |

**Returns:** `boolean`

***

### [syntheticActivity()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/activityUtils.mjs#L203)

```ts
function syntheticActivity(activityData: object, item: Item): Activity;
```

Build an in-memory activity from activity data, on an in-memory copy of the item. The item itself is not changed.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activityData` | `object` | Activity data. Its `_id` decides which activity it adds or replaces. |
| `item` | [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html) | Item the activity belongs to. |

**Returns:** [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs)

#### Example

```ts
const activityData = activityUtils.getDamageModifiedActivityData(activity, '3d6');
const synthetic = activityUtils.syntheticActivity(activityData, activity.item);
```
