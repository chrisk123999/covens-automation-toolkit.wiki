[CAT API](../wiki/API) / activityUtils

# activityUtils

> **activityUtils**: `object`

Defined in: [utilities/activityUtils.mjs:315](https://github.com/chrisk123999/covens-automation-toolkit/blob/fbc6e7f2e5c21b30bf216b1f7e4576964aa68d51/scripts/utilities/activityUtils.mjs#L315)

## Type Declaration

### checkCosts

> **checkCosts**: (`activity`, `scaling?`) => `boolean`

Returns true when there are enough resources for the required costs on an activity, if any.

#### Parameters

##### activity

`BaseActivityData`

##### scaling?

`number`

#### Returns

`boolean`

### correctSpellLink

> **correctSpellLink**: (`activity`, `spell`) => `Promise`\<`any`\>

Point a cast activity at a different copy of its spell.

#### Parameters

##### activity

`BaseActivityData`

Activity to read from.

##### spell

`Item`

Spell the cast activity should point at.

#### Returns

`Promise`\<`any`\>

### getCheckDCModifiedActivityData

> **getCheckDCModifiedActivityData**: (`activity`, `dc`) => `object` \| `undefined`

Get a new object of activity data with the existing activity's check DC replaced by a flat value.

#### Parameters

##### activity

`Activity`

The activity to use as a base

##### dc

`string` \| `number`

The new check DC

#### Returns

`object` \| `undefined`

Undefined when the activity has no check

### getConditions

> **getConditions**: (`activity`) => `Set`\<`string`\>

Get a set of status effect IDs which this activity may convey via its assigned Active Effects.

#### Parameters

##### activity

`Activity`

Activity to read from.

#### Returns

`Set`\<`string`\>

### getConsumptionModifiedActivityData

> **getConsumptionModifiedActivityData**: (`activity`, `value`, `options?`) => `object` \| `undefined`

Get a new object of activity data with the existing activity's consumption cost replaced.

#### Parameters

##### activity

`Activity`

The activity to use as a base

##### value

`string` \| `number`

The new cost

##### options?

Additional Options

###### specificIndex?

`number` = `0`

Which index of consumption targets to replace (defaults to 0)

#### Returns

`object` \| `undefined`

Undefined when the activity has no such consumption target

### getDamageModifiedActivityData

> **getDamageModifiedActivityData**: (`activity`, `formulaOrObj`, `options?`) => `object`

Get a new object of activity data with the existing activity's damage data partially replaced.

#### Parameters

##### activity

`Activity`

The activity to use as a base

##### formulaOrObj

`string` \| `DamageData`

What new damage to use

##### options?

Additional Options

###### types?

`string`[] = `[]`

What damage types to use (will use existing if not provided)

#### Returns

`object`

### getDefaultDamageRolls

> **getDefaultDamageRolls**: (`activity`, `options?`) => `DamageRoll`[]

The damage rolls this activity would produce, before any workflow changes.

#### Parameters

##### activity

`BaseActivityData`

Activity to read from.

##### options?

Additional options.

###### attackMode?

`"oneHanded"` \| `"twoHanded"` \| `"offhand"` \| `"ranged"` \| `"thrown"` \| `"thrown-offhand"`

A key from CONFIG.DND5E.attackModes.

###### scaling?

`number` = `0`

Scaling steps applied before the damage is read.

###### simplify?

`boolean` = `true`

Combine like dice terms, respecting damage type and properties.

#### Returns

`DamageRoll`[]

Unevaluated damage rolls.

### getDependencies

> **getDependencies**: (`activity`) => `Set`\<`string`\>

Get a set of the activity's "item use" consumption target IDs

#### Parameters

##### activity

`Activity`

Activity to read from.

#### Returns

`Set`\<`string`\>

### getDuration

> **getDuration**: (`activity`) => `number` \| `undefined`

Get the activity's duration in seconds.

#### Parameters

##### activity

`Activity`

Activity to read from.

#### Returns

`number` \| `undefined`

### getEffectDuration

> **getEffectDuration**: (`activity`) => `object`

Get the activity's duration data.

#### Parameters

##### activity

`Activity`

Activity to read from.

#### Returns

`object`

### getRange

> **getRange**: (`activity`, `options?`) => `number` \| `undefined`

Get the activity's maximum range in feet. Touch ranges use the item's reach.

#### Parameters

##### activity

`Activity`

Activity to read from.

##### options?

###### token?

`any`

Token measuring from. Defaults to the actor's token in the current scene.

#### Returns

`number` \| `undefined`

### getRecoveryPools

> **getRecoveryPools**: (`activity`) => `object`[]

Get the uses this activity restores through its negative consumption targets.

#### Parameters

##### activity

`Activity`

Activity to read from.

#### Returns

`object`[]

Item uses resolve to the item, spell slots to the actor and its slot data.

### getSaveDC

> **getSaveDC**: (`activity`) => `number`

Get the save DC of the activity, if a save, otherwise infer a save DC from the activity's ability, default 10.

#### Parameters

##### activity

`Activity`

Activity to read from.

#### Returns

`number`

### getSavedCastData

> **getSavedCastData**: (`activity`) => `object`

Get save DC, cast & base levels flagged on the activity (if present, else -1 for the latter values).

#### Parameters

##### activity

`Activity`

Activity to read from.

#### Returns

`object`

##### baseLevel

> **baseLevel**: `number`

##### castLevel

> **castLevel**: `number`

##### saveDC

> **saveDC**: `number`

### getSaveDCModifiedActivityData

> **getSaveDCModifiedActivityData**: (`activity`, `dc`) => `object` \| `undefined`

Get a new object of activity data with the existing activity's save DC replaced by a flat value.

#### Parameters

##### activity

`Activity`

The activity to use as a base

##### dc

`string` \| `number`

The new save DC

#### Returns

`object` \| `undefined`

Undefined when the activity has no save

### getTemplateSize

> **getTemplateSize**: (`activity`) => `number` \| `undefined`

Get the size of the activity's area in feet.

#### Parameters

##### activity

`Activity`

Activity to read from.

#### Returns

`number` \| `undefined`

### hasDefaultIcon

> **hasDefaultIcon**: (`activity`) => `boolean`

Whether the activity still uses its type's default icon.

#### Parameters

##### activity

`Activity`

Activity to read from.

#### Returns

`boolean`

### hasDefaultName

> **hasDefaultName**: (`activity`) => `boolean`

Whether the activity still uses the default name for its type.

#### Parameters

##### activity

`Activity`

Activity to read from.

#### Returns

`boolean`

### syntheticActivity

> **syntheticActivity**: (`activityData`, `item`) => `Activity`

Create an in-memory activity based on activity data & an item. Does not modify the item itself.

#### Parameters

##### activityData

`object`

Activity data to build an in-memory activity from.

##### item

`Item`

Item the in-memory activity belongs to.

#### Returns

`Activity`
