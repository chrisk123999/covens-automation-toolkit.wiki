[CAT API](../wiki/API) / activityUtils

# activityUtils

```ts
activityUtils: object;
```

Defined in: [utilities/activityUtils.mjs:315](https://github.com/chrisk123999/covens-automation-toolkit/blob/b96e82c169680c47c571cf795576d64f3754b08e/scripts/utilities/activityUtils.mjs#L315)

## Type Declaration

### checkCosts

```ts
checkCosts: (activity: BaseActivityData, scaling?: number) => boolean;
```

Returns true when there are enough resources for the required costs on an activity, if any.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | `BaseActivityData` | - |
| `scaling?` | `number` | - |

#### Returns

`boolean`

### correctSpellLink

```ts
correctSpellLink: (activity: BaseActivityData, spell: Item) => Promise<any>;
```

Point a cast activity at a different copy of its spell.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | `BaseActivityData` | Activity to read from. |
| `spell` | `Item` | Spell the cast activity should point at. |

#### Returns

`Promise`\<`any`\>

### getCheckDCModifiedActivityData

```ts
getCheckDCModifiedActivityData: (activity: Activity, dc: string | number) => object | undefined;
```

Get a new object of activity data with the existing activity's check DC replaced by a flat value.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | `Activity` | The activity to use as a base |
| `dc` | `string` \| `number` | The new check DC |

#### Returns

`object` \| `undefined`

Undefined when the activity has no check

### getConditions

```ts
getConditions: (activity: Activity) => Set<string>;
```

Get a set of status effect IDs which this activity may convey via its assigned Active Effects.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | `Activity` | Activity to read from. |

#### Returns

`Set`\<`string`\>

### getConsumptionModifiedActivityData

```ts
getConsumptionModifiedActivityData: (activity: Activity, value: string | number, options?: object) => object | undefined;
```

Get a new object of activity data with the existing activity's consumption cost replaced.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | `Activity` | The activity to use as a base |
| `value` | `string` \| `number` | The new cost |
| `options?` | \{ `specificIndex?`: `number`; \} | Additional Options |
| `options.specificIndex?` | `number` | Which index of consumption targets to replace (defaults to 0) |

#### Returns

`object` \| `undefined`

Undefined when the activity has no such consumption target

### getDamageModifiedActivityData

```ts
getDamageModifiedActivityData: (activity: Activity, formulaOrObj: string | DamageData, options?: object) => object;
```

Get a new object of activity data with the existing activity's damage data partially replaced.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | `Activity` | The activity to use as a base |
| `formulaOrObj` | `string` \| `DamageData` | What new damage to use |
| `options?` | \{ `types?`: `string`[]; \} | Additional Options |
| `options.types?` | `string`[] | What damage types to use (will use existing if not provided) |

#### Returns

`object`

### getDefaultDamageRolls

```ts
getDefaultDamageRolls: (activity: BaseActivityData, options?: object) => DamageRoll[];
```

The damage rolls this activity would produce, before any workflow changes.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | `BaseActivityData` | Activity to read from. |
| `options?` | \{ `attackMode?`: \| `"oneHanded"` \| `"twoHanded"` \| `"offhand"` \| `"ranged"` \| `"thrown"` \| `"thrown-offhand"`; `scaling?`: `number`; `simplify?`: `boolean`; \} | Additional options. |
| `options.attackMode?` | \| `"oneHanded"` \| `"twoHanded"` \| `"offhand"` \| `"ranged"` \| `"thrown"` \| `"thrown-offhand"` | A key from CONFIG.DND5E.attackModes. |
| `options.scaling?` | `number` | Scaling steps applied before the damage is read. |
| `options.simplify?` | `boolean` | Combine like dice terms, respecting damage type and properties. |

#### Returns

`DamageRoll`[]

Unevaluated damage rolls.

### getDependencies

```ts
getDependencies: (activity: Activity) => Set<string>;
```

Get a set of the activity's "item use" consumption target IDs

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | `Activity` | Activity to read from. |

#### Returns

`Set`\<`string`\>

### getDuration

```ts
getDuration: (activity: Activity) => number | undefined;
```

Get the activity's duration in seconds.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | `Activity` | Activity to read from. |

#### Returns

`number` \| `undefined`

### getEffectDuration

```ts
getEffectDuration: (activity: Activity) => object;
```

Get the activity's duration data.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | `Activity` | Activity to read from. |

#### Returns

`object`

### getRange

```ts
getRange: (activity: Activity, options?: object) => number | undefined;
```

Get the activity's maximum range in feet. Touch ranges use the item's reach.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | `Activity` | Activity to read from. |
| `options?` | \{ `token?`: `any`; \} | - |
| `options.token?` | `any` | Token measuring from. Defaults to the actor's token in the current scene. |

#### Returns

`number` \| `undefined`

### getRecoveryPools

```ts
getRecoveryPools: (activity: Activity) => object[];
```

Get the uses this activity restores through its negative consumption targets.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | `Activity` | Activity to read from. |

#### Returns

`object`[]

Item uses resolve to the item, spell slots to the actor and its slot data.

### getSaveDC

```ts
getSaveDC: (activity: Activity) => number;
```

Get the save DC of the activity, if a save, otherwise infer a save DC from the activity's ability, default 10.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | `Activity` | Activity to read from. |

#### Returns

`number`

### getSavedCastData

```ts
getSavedCastData: (activity: Activity) => object;
```

Get save DC, cast & base levels flagged on the activity (if present, else -1 for the latter values).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | `Activity` | Activity to read from. |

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

### getSaveDCModifiedActivityData

```ts
getSaveDCModifiedActivityData: (activity: Activity, dc: string | number) => object | undefined;
```

Get a new object of activity data with the existing activity's save DC replaced by a flat value.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | `Activity` | The activity to use as a base |
| `dc` | `string` \| `number` | The new save DC |

#### Returns

`object` \| `undefined`

Undefined when the activity has no save

### getTemplateSize

```ts
getTemplateSize: (activity: Activity) => number | undefined;
```

Get the size of the activity's area in feet.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | `Activity` | Activity to read from. |

#### Returns

`number` \| `undefined`

### hasDefaultIcon

```ts
hasDefaultIcon: (activity: Activity) => boolean;
```

Whether the activity still uses its type's default icon.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | `Activity` | Activity to read from. |

#### Returns

`boolean`

### hasDefaultName

```ts
hasDefaultName: (activity: Activity) => boolean;
```

Whether the activity still uses the default name for its type.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | `Activity` | Activity to read from. |

#### Returns

`boolean`

### syntheticActivity

```ts
syntheticActivity: (activityData: object, item: Item) => Activity;
```

Create an in-memory activity based on activity data & an item. Does not modify the item itself.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activityData` | `object` | Activity data to build an in-memory activity from. |
| `item` | `Item` | Item the in-memory activity belongs to. |

#### Returns

`Activity`
