[CAT API](../wiki/API) / effectUtils

# effectUtils

```ts
effectUtils: object;
```

Defined in: [utilities/effectUtils.mjs:263](https://github.com/chrisk123999/covens-automation-toolkit/blob/b96e82c169680c47c571cf795576d64f3754b08e/scripts/utilities/effectUtils.mjs#L263)

## Type Declaration

### applyNoReactions

```ts
applyNoReactions: (actor: Actor5e, options?: object) => Promise<any>;
```

Apply the system's No Reactions effect, which midi and CAT read as the actor being unable to take reactions.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to apply it to. |
| `options?` | \{ `duration?`: `object`; `origin?`: `string`; `specialDuration?`: `string`[]; \} | Additional options. |
| `options.duration?` | `object` | Effect duration. |
| `options.origin?` | `string` | Uuid of the effect's origin. |
| `options.specialDuration?` | `string`[] | Removal triggers, such as `turnStart`. |

#### Returns

`Promise`\<`any`\>

### createEffects

```ts
createEffects: (document: Document, effectDatas: object[], options?: object) => Promise<ActiveEffect[] | undefined>;
```

Create effects on a document, delegating to a GM when the user lacks permission.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `Document` | Document the effects are created on. |
| `effectDatas` | `object`[] | Effect data to create. |
| `options?` | \{ `catData?`: `any`; `effectOptions?`: `object`; `forceGM?`: `boolean`; `macros?`: `MacroGroup`[]; \} | Additional options. |
| `options.catData?` | `any` | Applied to every effect in the batch. See CatEffectData |
| `options.effectOptions?` | `object` | Passed to the creation, such as `keepId`. |
| `options.forceGM?` | `boolean` | Create through a GM even when the user has permission. |
| `options.macros?` | `MacroGroup`[] | Entries may carry an `effectIdentifier` to target one effect in the batch. |

#### Returns

`Promise`\<`ActiveEffect`[] \| `undefined`\>

### createItemEffect

```ts
createItemEffect: (actor: Actor, item: Item, effectId: string, options?: object) => Promise<ActiveEffect[] | undefined>;
```

Create one of an item's effects on an actor, storing config values on the effect so they survive the item being consumed.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor` | Actor the effect is created on. |
| `item` | `Item` | Item that owns the effect. |
| `effectId` | `string` | Id of the effect on the item. |
| `options?` | \{ `changeValues?`: `object`; `config?`: `object`; \} | Additional options. |
| `options.changeValues?` | `object` | New values for the effect's changes, keyed by change key. |
| `options.config?` | `object` | Config values, read back with [automationUtils.getOriginConfigValue](../wiki/automationUtils#getoriginconfigvalue). |

#### Returns

`Promise`\<`ActiveEffect`[] \| `undefined`\>

### durationToSeconds

```ts
durationToSeconds: (duration: EffectDurationData) => number | undefined;
```

Convert effect duration data to seconds, using the world calendar. Open-ended durations return undefined.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `duration?` | `EffectDurationData` | Duration data with `value` and `units`. |

#### Returns

`number` \| `undefined`

### endConcentration

```ts
endConcentration: (actor: Actor, item: Item) => Promise<void>;
```

End the concentration this actor holds for an item, if any.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor` | Actor holding the concentration. |
| `item` | `Item` | Item being concentrated on. |

#### Returns

`Promise`\<`void`\>

### getActor

```ts
getActor: (effect: ActiveEffect) => any;
```

Get the actor this effect sits on, whether it is applied to the actor or to one of its items.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effect` | `ActiveEffect` | Effect to read from. |

#### Returns

`any`

### getCastData

```ts
getCastData: (effect: ActiveEffect) => object | undefined;
```

Get the cast data stashed on this effect by CAT or midi.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effect` | `ActiveEffect` | Effect to read from. |

#### Returns

`object` \| `undefined`

### getConcentrationEffect

```ts
getConcentrationEffect: (actor: Actor, item: Item) => any;
```

Get the concentration effect this actor holds for an item.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor` | Actor holding the concentration. |
| `item` | `Item` | Item being concentrated on. |

#### Returns

`any`

### getConditions

```ts
getConditions: (effect: ActiveEffect) => Set<string>;
```

Collect the status condition keys this effect applies through `macro.CE`, `macro.CUB` or `StatusEffect` changes.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effect` | `ActiveEffect` | Effect to read from. |

#### Returns

`Set`\<`string`\>

### getImageConfig

```ts
getImageConfig: (options?: object) => object;
```

Macro config entries for the portrait and token images an effect applies. See pushImageChanges.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | \{ `avatarLabel?`: `string`; `identifier?`: `string`; `tokenLabel?`: `string`; \} | Additional options. |
| `options.avatarLabel?` | `string` | Label for the portrait image setting. |
| `options.identifier?` | `string` | Prefixes the image keys, for documents with more than one image set. |
| `options.tokenLabel?` | `string` | Label for the token image setting. |

#### Returns

`object`

### getOrigin

```ts
getOrigin: (effect: ActiveEffect) => Promise<any>;
```

Retrieve the source Actor or Item, or null if it could not be determined.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effect` | `ActiveEffect` | - |

#### Returns

`Promise`\<`any`\>

### getOriginActivity

```ts
getOriginActivity: (effect: ActiveEffect) => Promise<any>;
```

Resolve the activity that created this effect, preferring the stamped uuid.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effect` | `ActiveEffect` | Effect to read from. |

#### Returns

`Promise`\<`any`\>

### getOriginActivitySync

```ts
getOriginActivitySync: (effect: ActiveEffect) => any;
```

Synchronous getOriginActivity, limited to documents already in memory.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effect` | `ActiveEffect` | Effect to read from. |

#### Returns

`any`

### getOriginSync

```ts
getOriginSync: (effect: ActiveEffect) => any;
```

Synchronous getOrigin, limited to documents already in memory.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effect` | `ActiveEffect` | - |

#### Returns

`any`

### getSceneEffects

```ts
getSceneEffects: (scene: Scene, identifier: string, options?: object) => ActiveEffect[];
```

Get every effect with this identifier on the scene's token actors, optionally limited to effects originating from a document.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | `Scene` | Scene to search. |
| `identifier` | `string` | Effect identifier to match. |
| `options?` | \{ `origin?`: `any`; \} | - |
| `options.origin?` | `any` | Only effects whose origin is this document or one of its embedded documents. |

#### Returns

`ActiveEffect`[]

### pushImageChanges

```ts
pushImageChanges: (effectData: object, document: Document, options?: object) => object;
```

Add the document's configured portrait and token images to effect data as override changes.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effectData` | `object` | Effect data to write into, which is mutated. |
| `document` | `Document` | The document carrying getImageConfig values. |
| `options?` | \{ `identifier?`: `string`; \} | Additional options. |
| `options.identifier?` | `string` | The image set to use. |

#### Returns

`object`

The same effect data.

### resetDuration

```ts
resetDuration: (effect: ActiveEffect) => Promise<ActiveEffect>;
```

Set the effect start time to the current world time or combat turn.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effect` | `ActiveEffect` | Effect to read from. |

#### Returns

`Promise`\<`ActiveEffect`\>
