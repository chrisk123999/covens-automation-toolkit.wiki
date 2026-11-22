[CAT API](../wiki/API) / effectUtils

# effectUtils

Active effect creation, origins and concentration.

## Functions

### applyNoReactions()

```ts
function applyNoReactions(actor: Actor5e, options?: object): Promise<
  | ActiveEffect
| undefined>;
```

Defined in: [utilities/effectUtils.mjs:260](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/effectUtils.mjs#L260)

Apply the system's No Reactions effect, which midi and CAT read as the actor being unable to take reactions.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to apply it to. |
| `options?` | \{ `duration?`: `object`; `origin?`: `string`; `specialDuration?`: `string`[]; \} | Additional options. |
| `options.duration?` | `object` | Effect duration. |
| `options.origin?` | `string` | Uuid of the effect's origin. |
| `options.specialDuration?` | `string`[] | Removal triggers, such as `turnStart`. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html)
  \| `undefined`\>

***

### createEffects()

```ts
function createEffects(
   document: Document, 
   effectDatas: object[], 
   options?: object
): Promise<
  | ActiveEffect[]
| undefined>;
```

Defined in: [utilities/effectUtils.mjs:26](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/effectUtils.mjs#L26)

Create effects on a document, delegating to a GM when the user lacks permission.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document the effects are created on. |
| `effectDatas` | `object`[] | Effect data to create. |
| `options?` | \{ `catData?`: `any`; `effectOptions?`: `object`; `forceGM?`: `boolean`; `macros?`: `MacroGroup`[]; \} | Additional options. |
| `options.catData?` | `any` | Applied to every effect in the batch. See `CatEffectData` |
| `options.effectOptions?` | `object` | Passed to the creation, such as `keepId`. |
| `options.forceGM?` | `boolean` | Create through a GM even when the user has permission. |
| `options.macros?` | `MacroGroup`[] | Entries may carry an `effectIdentifier` to target one effect in the batch. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html)[]
  \| `undefined`\>

***

### createItemEffect()

```ts
function createItemEffect(
   actor: Actor, 
   item: Item, 
   effectId: string, 
   options?: object
): Promise<
  | ActiveEffect[]
| undefined>;
```

Defined in: [utilities/effectUtils.mjs:61](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/effectUtils.mjs#L61)

Create one of an item's effects on an actor, storing config values on the effect so they survive the item being consumed.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor the effect is created on. |
| `item` | [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html) | Item that owns the effect. |
| `effectId` | `string` | Id of the effect on the item. |
| `options?` | \{ `changeValues?`: `object`; `config?`: `object`; \} | Additional options. |
| `options.changeValues?` | `object` | New values for the effect's changes, keyed by change key. |
| `options.config?` | `object` | Config values, read back with [automationUtils.getOriginConfigValue](../wiki/automationUtils#getoriginconfigvalue). |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html)[]
  \| `undefined`\>

***

### durationToSeconds()

```ts
function durationToSeconds(duration?: EffectDurationData): number | undefined;
```

Defined in: [utilities/effectUtils.mjs:239](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/effectUtils.mjs#L239)

Convert effect duration data to seconds, using the world calendar. Open-ended durations return undefined.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `duration?` | `EffectDurationData` | Duration data with `value` and `units`. |

#### Returns

`number` \| `undefined`

***

### endConcentration()

```ts
function endConcentration(actor: Actor, item: Item): Promise<void>;
```

Defined in: [utilities/effectUtils.mjs:158](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/effectUtils.mjs#L158)

End the concentration this actor holds for an item, if any.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor holding the concentration. |
| `item` | [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html) | Item being concentrated on. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

***

### getActor()

```ts
function getActor(effect: ActiveEffect): 
  | Actor
  | undefined;
```

Defined in: [utilities/effectUtils.mjs:167](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/effectUtils.mjs#L167)

Get the actor this effect sits on, whether it is applied to the actor or to one of its items.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effect` | [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html) | Effect to read from. |

#### Returns

  \| [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html)
  \| `undefined`

***

### getCastData()

```ts
function getCastData(effect: ActiveEffect): object | undefined;
```

Defined in: [utilities/effectUtils.mjs:12](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/effectUtils.mjs#L12)

Get the cast data stashed on this effect by CAT or midi.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effect` | [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html) | Effect to read from. |

#### Returns

`object` \| `undefined`

***

### getConcentrationEffect()

```ts
function getConcentrationEffect(actor: Actor, item: Item): 
  | ActiveEffect
  | undefined;
```

Defined in: [utilities/effectUtils.mjs:149](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/effectUtils.mjs#L149)

Get the concentration effect this actor holds for an item.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor holding the concentration. |
| `item` | [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html) | Item being concentrated on. |

#### Returns

  \| [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html)
  \| `undefined`

***

### getConditions()

```ts
function getConditions(effect: ActiveEffect): Set<string>;
```

Defined in: [utilities/effectUtils.mjs:72](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/effectUtils.mjs#L72)

Collect the status condition keys this effect applies through `macro.CE`, `macro.CUB` or `StatusEffect` changes.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effect` | [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html) | Effect to read from. |

#### Returns

[`Set`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)\<`string`\>

***

### getImageConfig()

```ts
function getImageConfig(options?: object): object;
```

Defined in: [utilities/effectUtils.mjs:211](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/effectUtils.mjs#L211)

Macro config entries for the portrait and token images an effect applies. See [pushImageChanges](../wiki/effectUtils#pushimagechanges).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | \{ `avatarLabel?`: `string`; `identifier?`: `string`; `tokenLabel?`: `string`; \} | Additional options. |
| `options.avatarLabel?` | `string` | Label for the portrait image setting. |
| `options.identifier?` | `string` | Prefixes the image keys, for documents with more than one image set. |
| `options.tokenLabel?` | `string` | Label for the token image setting. |

#### Returns

`object`

***

### getOrigin()

```ts
function getOrigin(effect: ActiveEffect): Promise<
  | Activity
  | Item5e
  | Actor5e
  | ActiveEffect
  | RegionBehavior
| null>;
```

Defined in: [utilities/effectUtils.mjs:131](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/effectUtils.mjs#L131)

Retrieve the source Actor or Item, or null if it could not be determined.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effect` | [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html) | Effect to read. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs)
  \| [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs)
  \| [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs)
  \| [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html)
  \| [`RegionBehavior`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionBehavior.html)
  \| `null`\>

***

### getOriginActivity()

```ts
function getOriginActivity(effect: ActiveEffect): Promise<
  | Activity
| undefined>;
```

Defined in: [utilities/effectUtils.mjs:100](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/effectUtils.mjs#L100)

Resolve the activity that created this effect, preferring the stamped uuid.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effect` | [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html) | Effect to read from. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs)
  \| `undefined`\>

***

### getOriginActivitySync()

```ts
function getOriginActivitySync(effect: ActiveEffect): 
  | Activity
  | undefined;
```

Defined in: [utilities/effectUtils.mjs:116](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/effectUtils.mjs#L116)

Synchronous [getOriginActivity](../wiki/effectUtils#getoriginactivity), limited to documents already in memory.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effect` | [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html) | Effect to read from. |

#### Returns

  \| [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs)
  \| `undefined`

***

### getOriginSync()

```ts
function getOriginSync(effect: ActiveEffect): 
  | Activity
  | Item5e
  | Actor5e
  | null;
```

Defined in: [utilities/effectUtils.mjs:139](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/effectUtils.mjs#L139)

Synchronous [getOrigin](../wiki/effectUtils#getorigin), limited to documents already in memory.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effect` | [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html) | Effect to read. |

#### Returns

  \| [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs)
  \| [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs)
  \| [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs)
  \| `null`

***

### getSceneEffects()

```ts
function getSceneEffects(
   scene: Scene, 
   identifier: string, 
   options?: object
): ActiveEffect[];
```

Defined in: [utilities/effectUtils.mjs:180](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/effectUtils.mjs#L180)

Get every effect with this identifier on the scene's token actors, optionally limited to effects originating from a document.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene to search. |
| `identifier` | `string` | Effect identifier to match. |
| `options?` | \{ `origin?`: [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html); \} | Additional options. |
| `options.origin?` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Only effects whose origin is this document or one of its embedded documents. |

#### Returns

[`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html)[]

***

### pushImageChanges()

```ts
function pushImageChanges(
   effectData: object, 
   document: Document, 
   options?: object
): object;
```

Defined in: [utilities/effectUtils.mjs:226](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/effectUtils.mjs#L226)

Add the document's configured portrait and token images to effect data as override changes.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effectData` | `object` | Effect data to write into, which is mutated. |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | The document carrying [getImageConfig](../wiki/effectUtils#getimageconfig) values. |
| `options?` | \{ `identifier?`: `string`; \} | Additional options. |
| `options.identifier?` | `string` | The image set to use. |

#### Returns

`object`

The same effect data.

***

### resetDuration()

```ts
function resetDuration(effect: ActiveEffect): Promise<ActiveEffect>;
```

Defined in: [utilities/effectUtils.mjs:188](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/effectUtils.mjs#L188)

Set the effect start time to the current world time or combat turn.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effect` | [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html) | Effect to read from. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html)\>
