[CAT API](../wiki/API) / effectUtils

# effectUtils

Active effect creation, origins, conditions, durations and concentration.

## Functions

### [applyNoReactions()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/effectUtils.mjs#L329)

```ts
function applyNoReactions(actor: Actor5e, options?: object): Promise<
  | ActiveEffect
| undefined>;
```

Apply the system's No Reactions effect, which midi-qol and CAT read as the actor being unable to take reactions.
Created with [createEffects](../wiki/effectUtils#createeffects).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to apply it to. |
| `options?` | \{ `duration?`: `object`; `origin?`: `string`; `specialDuration?`: `string`[]; \} | Additional options. |
| `options.duration?` | `object` | Effect duration. |
| `options.origin?` | `string` | Uuid of the effect's origin. |
| `options.specialDuration?` | `string`[] | Removal triggers, such as `turnStart`. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html) \| `undefined`\>. The created effect. Undefined when the source effect can't be found.

#### Example

```ts
await effectUtils.applyNoReactions(target.actor, {origin: workflow.activity.uuid, specialDuration: ['turnStart']});
```

***

### [createEffects()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/effectUtils.mjs#L35)

```ts
function createEffects(
   document: Document, 
   effectDatas: object[], 
   options?: object
): Promise<
  | ActiveEffect[]
| undefined>;
```

Create effects on a document. Each effect is built with [dataUtils.buildEffectData](../wiki/dataUtils#buildeffectdata), and effects created on an
item have their range changes converted to the item's units. A user who doesn't own the document, or its actor, sends
the creation to a GM.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document the effects are created on. |
| `effectDatas` | `object`[] | Effect data to create. |
| `options?` | \{ `effectOptions?`: `object`; `forceGM?`: `boolean`; `macros?`: [`MacroGroup`](../wiki/dataUtils#macrogroup)[]; \} | Additional options. Also accepts any [CatEffectData](../wiki/dataUtils#cateffectdata) property, applied to every effect. |
| `options.effectOptions?` | `object` | Passed to the creation, such as `keepId`. |
| `options.forceGM?` | `boolean` | Create through a GM even when the user has permission. |
| `options.macros?` | [`MacroGroup`](../wiki/dataUtils#macrogroup)[] | Macros to add. An entry with an `effectIdentifier` is only added to the effect with that identifier. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html)[] \| `undefined`\>. The created effects. Undefined when the GM query fails.

#### Example

```ts
const [effect] = await effectUtils.createEffects(target.actor, [effectData], {rules: '2024', specialDuration: ['turnStart'], parentEntity: concentrationEffect});
```

***

### [createItemEffect()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/effectUtils.mjs#L75)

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

Copy one of an item's effects onto an actor with [documentUtils.getEffectData](../wiki/documentUtils#geteffectdata). Config values are stored on the
effect so they survive the item being consumed.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor the effect is created on. |
| `item` | [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html) | Item that owns the effect. |
| `effectId` | `string` | Id of the effect on the item. |
| `options?` | \{ `changeValues?`: `object`; `config?`: `object`; \} | Additional options. |
| `options.changeValues?` | `object` | New values for the effect's changes, keyed by change key. |
| `options.config?` | `object` | Config values, read back with [automationUtils.getOriginConfigValue](../wiki/automationUtils#getoriginconfigvalue). |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html)[] \| `undefined`\>. The created effects, from [createEffects](../wiki/effectUtils#createeffects). Undefined when the
                                              item has no effect with that id.

#### Example

```ts
await effectUtils.createItemEffect(actor, item, effectId, {changeValues: {'system.attributes.ac.bonus': '+2'}});
```

***

### [durationToSeconds()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/effectUtils.mjs#L305)

```ts
function durationToSeconds(duration?: EffectDurationData): number | undefined;
```

Convert effect duration data to seconds with the world calendar. Rounds and turns use the core round and turn times,
and months average the calendar's days per month. Undefined for open-ended or zero durations.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `duration?` | `EffectDurationData` | Duration data with `value` and `units`. |

**Returns:** `number` \| `undefined`

#### Example

```ts
effectUtils.durationToSeconds({value: 10, units: 'minutes'}); // 600
```

***

### [endConcentration()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/effectUtils.mjs#L190)

```ts
function endConcentration(actor: Actor, item: Item): Promise<void>;
```

End the concentration this actor holds for an item by deleting its concentration effect with
[documentUtils.deleteDocument](../wiki/documentUtils#deletedocument). Does nothing when there is none.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor holding the concentration. |
| `item` | [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html) | Item being concentrated on. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

#### Example

```ts
await effectUtils.endConcentration(actor, item);
```

***

### [getActor()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/effectUtils.mjs#L202)

```ts
function getActor(effect: ActiveEffect): 
  | Actor
  | undefined;
```

The actor this effect sits on, whether it is on the actor or on one of its items. Undefined for effects on unowned
items.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effect` | [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html) | Effect to read from. |

**Returns:** [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) \| `undefined`

#### Example

```ts
const actor = effectUtils.getActor(effect);
```

***

### [getCastData()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/effectUtils.mjs#L16)

```ts
function getCastData(effect: ActiveEffect): object | undefined;
```

The cast data stashed on this effect by CAT, falling back to midi-qol's.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effect` | [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html) | Effect to read from. |

**Returns:** `object` \| `undefined`

#### Example

```ts
const castLevel = effectUtils.getCastData(effect)?.castLevel;
```

***

### [getConcentrationEffect()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/effectUtils.mjs#L178)

```ts
function getConcentrationEffect(actor: Actor, item: Item): 
  | ActiveEffect
  | undefined;
```

The concentration effect this actor holds for an item, from midi-qol.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor holding the concentration. |
| `item` | [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html) | Item being concentrated on. |

**Returns:** [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html) \| `undefined`

#### Example

```ts
const concentrationEffect = effectUtils.getConcentrationEffect(workflow.actor, workflow.item);
```

***

### [getConditions()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/effectUtils.mjs#L90)

```ts
function getConditions(effect: ActiveEffect): Set<string>;
```

The status condition keys this effect applies, in lowercase. Collects `macro.CE`, `macro.StatusEffect` and
`StatusEffect` changes, the CAT `conditions` flag, and the effect's own statuses.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effect` | [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html) | Effect to read from. |

**Returns:** [`Set`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)\<`string`\>

#### Example

```ts
if (effectUtils.getConditions(effect).has('prone')) return;
```

***

### [getImageConfig()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/effectUtils.mjs#L270)

```ts
function getImageConfig(options?: object): object;
```

Macro config entries for the portrait image, token image and image priority an effect applies, in the `visuals`
category. Read back by [pushImageChanges](../wiki/effectUtils#pushimagechanges).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | \{ `avatarLabel?`: `string`; `identifier?`: `string`; `tokenLabel?`: `string`; \} | Additional options. |
| `options.avatarLabel?` | `string` | Label for the portrait image setting. |
| `options.identifier?` | `string` | Prefixes the image keys, for documents with more than one image set. |
| `options.tokenLabel?` | `string` | Label for the token image setting. |

**Returns:** `object`

#### Example

```ts
effectUtils.getImageConfig({identifier: 'wildShape'}); // keys wildShapeTokenImg, wildShapeAvatarImg, imgPriority
```

***

### [getOrigin()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/effectUtils.mjs#L155)

```ts
function getOrigin(effect: ActiveEffect): Promise<
  | Activity
  | Item5e
  | Actor5e
  | ActiveEffect
  | RegionBehavior
| null>;
```

The document this effect came from, resolved by the effect's own `getSource`. Null when it can't be found.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effect` | [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html) | Effect to read from. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) \| [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) \| [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) \| [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html) \| [`RegionBehavior`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionBehavior.html) \| `null`\>

#### Example

```ts
const origin = await effectUtils.getOrigin(effect);
```

***

### [getOriginActivity()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/effectUtils.mjs#L120)

```ts
function getOriginActivity(effect: ActiveEffect): Promise<
  | Activity
| undefined>;
```

The activity that created this effect. Reads the stamped activity uuid from the system, DAE or CAT. Otherwise, when
the origin is another effect, finds the activity that applies that effect.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effect` | [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html) | Effect to read from. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) \| `undefined`\>

#### Example

```ts
const activity = await effectUtils.getOriginActivity(effect);
const saveDC = activityUtils.getSaveDC(activity);
```

***

### [getOriginActivitySync()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/effectUtils.mjs#L138)

```ts
function getOriginActivitySync(effect: ActiveEffect): 
  | Activity
  | undefined;
```

Synchronous [getOriginActivity](../wiki/effectUtils#getoriginactivity), limited to documents already in memory.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effect` | [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html) | Effect to read from. |

**Returns:** [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) \| `undefined`

#### Example

```ts
const originActor = effectUtils.getOriginActivitySync(effect)?.actor;
```

***

### [getOriginSync()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/effectUtils.mjs#L166)

```ts
function getOriginSync(effect: ActiveEffect): 
  | Activity
  | Item5e
  | Actor5e
  | null;
```

The document this effect came from, limited to documents already in memory. Reads the activity, item or actor in
`system.origin`, then the effect's `origin` uuid.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effect` | [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html) | Effect to read from. |

**Returns:** [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) \| [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) \| [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) \| `null`

#### Example

```ts
const originItem = effectUtils.getOriginSync(effect)?.item;
```

***

### [getSceneEffects()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/effectUtils.mjs#L233)

```ts
function getSceneEffects(
   scene: Scene, 
   identifier: string, 
   options?: object
): ActiveEffect[];
```

Every effect with this identifier on the actors of the scene's tokens. Effects on their items are not searched.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene to search. |
| `identifier` | `string` | Effect identifier to match. |
| `options?` | \{ `origin?`: [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html); \} | Additional options. |
| `options.origin?` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Only effects whose origin is this document or one of its embedded documents. |

**Returns:** [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html)[]

#### Example

```ts
const marked = effectUtils.getSceneEffects(token.parent, 'huntersMark', {origin: actor});
```

***

### [isFromActor()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/effectUtils.mjs#L215)

```ts
function isFromActor(effect: ActiveEffect, sourceActor: Actor): boolean;
```

Whether an actor applied this effect, resolved from the effect's origin activity, item, actor or effect.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effect` | [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html) | Effect to check. |
| `sourceActor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor that must have applied it. |

**Returns:** `boolean`

#### Example

```ts
const mine = actorUtils.getEffects(target.actor).filter(effect => effectUtils.isFromActor(effect, actor));
```

***

### [pushImageChanges()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/effectUtils.mjs#L289)

```ts
function pushImageChanges(
   effectData: object, 
   document: Document, 
   options?: object
): object;
```

Add the document's configured portrait and token images to effect data as override changes. Images left blank are
skipped.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effectData` | `object` | Effect data to write into, which is mutated. |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | The document carrying [getImageConfig](../wiki/effectUtils#getimageconfig) values. |
| `options?` | \{ `identifier?`: `string`; \} | Additional options. |
| `options.identifier?` | `string` | The image set to use. |

**Returns:** `object`. The same effect data.

#### Example

```ts
effectUtils.pushImageChanges(effectData, item);
await effectUtils.createEffects(actor, [effectData]);
```

***

### [resetDuration()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/effectUtils.mjs#L244)

```ts
function resetDuration(effect: ActiveEffect): Promise<ActiveEffect>;
```

Restart the effect's duration from the current world time and combat turn, and clear its expired state. Written with
[documentUtils.update](../wiki/documentUtils#update).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effect` | [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html) | Effect to reset. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html)\>

#### Example

```ts
await effectUtils.resetDuration(effect);
```
