[CAT API](../wiki/API) / effectUtils

# effectUtils

> **effectUtils**: `object`

Defined in: [utilities/effectUtils.mjs:263](https://github.com/chrisk123999/covens-automation-toolkit/blob/fbc6e7f2e5c21b30bf216b1f7e4576964aa68d51/scripts/utilities/effectUtils.mjs#L263)

## Type Declaration

### applyNoReactions

> **applyNoReactions**: (`actor`, `options?`) => `Promise`\<`any`\>

Apply the system's No Reactions effect, which midi and CAT read as the actor being unable to take reactions.

#### Parameters

##### actor

`Actor5e`

Actor to apply it to.

##### options?

Additional options.

###### duration?

`object`

Effect duration.

###### origin?

`string`

Uuid of the effect's origin.

###### specialDuration?

`string`[]

Removal triggers, such as `turnStart`.

#### Returns

`Promise`\<`any`\>

### createEffects

> **createEffects**: (`document`, `effectDatas`, `options?`) => `Promise`\<`ActiveEffect`[] \| `undefined`\>

Create effects on a document, delegating to a GM when the user lacks permission.

#### Parameters

##### document

`Document`

Document the effects are created on.

##### effectDatas

`object`[]

Effect data to create.

##### options?

Additional options.

###### catData?

`any`

Applied to every effect in the batch. See CatEffectData

###### effectOptions?

`object`

Passed to the creation, such as `keepId`.

###### forceGM?

`boolean` = `false`

Create through a GM even when the user has permission.

###### macros?

`MacroGroup`[]

Entries may carry an `effectIdentifier` to target one effect in the batch.

#### Returns

`Promise`\<`ActiveEffect`[] \| `undefined`\>

### createItemEffect

> **createItemEffect**: (`actor`, `item`, `effectId`, `options?`) => `Promise`\<`ActiveEffect`[] \| `undefined`\>

Create one of an item's effects on an actor, storing config values on the effect so they survive the item being consumed.

#### Parameters

##### actor

`Actor`

Actor the effect is created on.

##### item

`Item`

Item that owns the effect.

##### effectId

`string`

Id of the effect on the item.

##### options?

Additional options.

###### changeValues?

`object` = `{}`

New values for the effect's changes, keyed by change key.

###### config?

`object`

Config values, read back with [automationUtils.getOriginConfigValue](../wiki/Variable.automationUtils#getoriginconfigvalue).

#### Returns

`Promise`\<`ActiveEffect`[] \| `undefined`\>

### durationToSeconds

> **durationToSeconds**: (`duration`) => `number` \| `undefined`

Convert effect duration data to seconds, using the world calendar. Open-ended durations return undefined.

#### Parameters

##### duration?

`EffectDurationData` = `{}`

Duration data with `value` and `units`.

#### Returns

`number` \| `undefined`

### endConcentration

> **endConcentration**: (`actor`, `item`) => `Promise`\<`void`\>

End the concentration this actor holds for an item, if any.

#### Parameters

##### actor

`Actor`

Actor holding the concentration.

##### item

`Item`

Item being concentrated on.

#### Returns

`Promise`\<`void`\>

### getActor

> **getActor**: (`effect`) => `any`

Get the actor this effect sits on, whether it is applied to the actor or to one of its items.

#### Parameters

##### effect

`ActiveEffect`

Effect to read from.

#### Returns

`any`

### getCastData

> **getCastData**: (`effect`) => `object` \| `undefined`

Get the cast data stashed on this effect by CAT or midi.

#### Parameters

##### effect

`ActiveEffect`

Effect to read from.

#### Returns

`object` \| `undefined`

### getConcentrationEffect

> **getConcentrationEffect**: (`actor`, `item`) => `any`

Get the concentration effect this actor holds for an item.

#### Parameters

##### actor

`Actor`

Actor holding the concentration.

##### item

`Item`

Item being concentrated on.

#### Returns

`any`

### getConditions

> **getConditions**: (`effect`) => `Set`\<`string`\>

Collect the status condition keys this effect applies through `macro.CE`, `macro.CUB` or `StatusEffect` changes.

#### Parameters

##### effect

`ActiveEffect`

Effect to read from.

#### Returns

`Set`\<`string`\>

### getImageConfig

> **getImageConfig**: (`options?`) => `object`

Macro config entries for the portrait and token images an effect applies. See pushImageChanges.

#### Parameters

##### options?

Additional options.

###### avatarLabel?

`string` = `'CAT.Config.AvatarImg'`

Label for the portrait image setting.

###### identifier?

`string`

Prefixes the image keys, for documents with more than one image set.

###### tokenLabel?

`string` = `'CAT.Config.TokenImg'`

Label for the token image setting.

#### Returns

`object`

### getOrigin

> **getOrigin**: (`effect`) => `Promise`\<`any`\>

Retrieve the source Actor or Item, or null if it could not be determined.

#### Parameters

##### effect

`ActiveEffect`

#### Returns

`Promise`\<`any`\>

### getOriginActivity

> **getOriginActivity**: (`effect`) => `Promise`\<`any`\>

Resolve the activity that created this effect, preferring the stamped uuid.

#### Parameters

##### effect

`ActiveEffect`

Effect to read from.

#### Returns

`Promise`\<`any`\>

### getOriginActivitySync

> **getOriginActivitySync**: (`effect`) => `any`

Synchronous getOriginActivity, limited to documents already in memory.

#### Parameters

##### effect

`ActiveEffect`

Effect to read from.

#### Returns

`any`

### getOriginSync

> **getOriginSync**: (`effect`) => `any`

Synchronous getOrigin, limited to documents already in memory.

#### Parameters

##### effect

`ActiveEffect`

#### Returns

`any`

### getSceneEffects

> **getSceneEffects**: (`scene`, `identifier`, `options?`) => `ActiveEffect`[]

Get every effect with this identifier on the scene's token actors, optionally limited to effects originating from a document.

#### Parameters

##### scene

`Scene`

Scene to search.

##### identifier

`string`

Effect identifier to match.

##### options?

###### origin?

`any`

Only effects whose origin is this document or one of its embedded documents.

#### Returns

`ActiveEffect`[]

### pushImageChanges

> **pushImageChanges**: (`effectData`, `document`, `options?`) => `object`

Add the document's configured portrait and token images to effect data as override changes.

#### Parameters

##### effectData

`object`

Effect data to write into, which is mutated.

##### document

`Document`

The document carrying getImageConfig values.

##### options?

Additional options.

###### identifier?

`string`

The image set to use.

#### Returns

`object`

The same effect data.

### resetDuration

> **resetDuration**: (`effect`) => `Promise`\<`ActiveEffect`\>

Set the effect start time to the current world time or combat turn.

#### Parameters

##### effect

`ActiveEffect`

Effect to read from.

#### Returns

`Promise`\<`ActiveEffect`\>
