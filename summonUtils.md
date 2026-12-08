[CAT API](../wiki/API) / summonUtils

# summonUtils

Summon creation, placement and lookups. A summon is a linked sidebar actor copied from a source actor and tracked as
a `Summon` with its owner, source item and duration.

## Functions

### [createSummon()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/summonUtils.mjs#L53)

```ts
function createSummon(
   ownerActor: Actor5e, 
   sourceActor: Actor5e, 
   options?: object
): Promise<Summon>;
```

Create a summon's sidebar actor, ready to be placed on the canvas with [placeSummon](../wiki/summonUtils#placesummon) or [spawnSummon](../wiki/summonUtils#spawnsummon).
The actor is copied from the source actor, linked to its token, given the owner's ownership and filed in a summons
folder for the owner. The summon's `preCreate` and `create` passes run. With `parent`, the actor depends on it and is
deleted with it.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `ownerActor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor the summon belongs to. |
| `sourceActor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor the summon is copied from. |
| `options?` | \{ `animation?`: `object`; `avatarImg?`: `string`; `created?`: `number`; `dismissAtZero?`: `boolean`; `disposition?`: `number`; `duration?`: `number`; `identifier?`: `string`; `initiative?`: `"follows"` \| `"separate"` \| `"standard"`; `items?`: `object`[]; `lockRotation?`: `boolean`; `name?`: `string`; `parent?`: [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html); `placeAlpha?`: `number`; `ring?`: `boolean`; `scale?`: `number`; `size?`: `string`; `sounds?`: `object`; `sourceDocument?`: [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html); `tokenImg?`: `string`; `updates?`: `object`; `workflowOptions?`: `object`; \} | Additional options. |
| `options.animation?` | `object` | Animation played when it is placed and removed. |
| `options.avatarImg?` | `string` | Replaces the source actor's portrait. |
| `options.created?` | `number` | World time the summon was created at, used for its duration. Defaults to the current world time. |
| `options.dismissAtZero?` | `boolean` | Prompt to dismiss the summon when it drops to zero hit points. |
| `options.disposition?` | `number` | Token disposition. Defaults to the owner's. |
| `options.duration?` | `number` | Seconds the summon lasts, plus 6 more. It is deleted once that time passes. Without one it lasts until dismissed. |
| `options.identifier?` | `string` | Summon identifier. Defaults to the source actor's. |
| `options.initiative?` | `"follows"` \| `"separate"` \| `"standard"` | How the summon takes its turn. |
| `options.items?` | `object`[] | Items added to the summon, as item data or `{uuid}` entries. A source actor item with the same identifier is replaced. |
| `options.lockRotation?` | `boolean` | Lock the token's rotation. |
| `options.name?` | `string` | Replaces the source actor's name. |
| `options.parent?` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document the summon depends on, such as a concentration effect. |
| `options.placeAlpha?` | `number` | Opacity the token fades in from when placed. |
| `options.ring?` | `boolean` | Enable the dynamic token ring. |
| `options.scale?` | `number` | Token image scale. Replaces the scale set by `size`. |
| `options.size?` | `string` | Creature size key, such as `lg`. Sets the actor's size and resizes its token. |
| `options.sounds?` | `object` | Sounds played when it is placed, removed and killed. |
| `options.sourceDocument?` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Item or activity that summoned it. |
| `options.tokenImg?` | `string` | Replaces the source actor's token image. |
| `options.updates?` | `object` | Merged over the created actor's data. |
| `options.workflowOptions?` | `object` | Workflow options of the use that summoned it, readable by summon passes as `summon.workflowOptions`. Not saved on the actor, so they are gone after a reload. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`Summon`\>. The summon, whose token is placed separately.

#### Example

```ts
const summon = await summonUtils.createSummon(actor, sourceActor, {duration: 3600, parent: effect, sourceDocument: activity, initiative: 'follows'});
await summonUtils.placeSummon(summon, 30);
```

***

### [deleteSummon()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/summonUtils.mjs#L154)

```ts
function deleteSummon(summon: Summon, options?: object): Promise<void>;
```

Delete a summon: its tokens on every scene, its actor, and documents its effects created on other actors or regions.
The owner's summons folder is deleted once it is empty. The summon's `preDelete` and `deleted` passes run. A summon
already being deleted is skipped.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `summon` | `Summon` | Summon to delete. |
| `options?` | \{ `postAnimation?`: [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function); `preAnimation?`: [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function); \} | Additional options. |
| `options.postAnimation?` | [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) | Runs after each token on the viewed scene is removed. |
| `options.preAnimation?` | [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) | Runs before each token on the viewed scene is removed. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

#### Example

```ts
await Promise.all(summonUtils.getSummonsBySource(item).map(summon => summonUtils.deleteSummon(summon)));
```

***

### [getSummonData()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/summonUtils.mjs#L189)

```ts
function getSummonData(actor: Actor5e): Summon | undefined;
```

The summon an actor is, rather than the summons it owns.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to look up. |

**Returns:** `Summon` \| `undefined`. Undefined when the actor is not a summon.

#### Example

```ts
const owner = summonUtils.getSummonData(target.actor)?.owner;
```

***

### [getSummons()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/summonUtils.mjs#L179)

```ts
function getSummons(actor: Actor5e): Summon[];
```

Every summon belonging to this actor whose summoned actor still exists, placed or not.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor whose summons are wanted. |

**Returns:** `Summon`[]

#### Example

```ts
const placed = summonUtils.getSummons(actor).filter(summon => summon.token);
```

***

### [getSummonsByIdentifier()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/summonUtils.mjs#L258)

```ts
function getSummonsByIdentifier(identifier: string, options?: object): Summon[];
```

Every summon with this identifier. A summon's identifier is the one given to [createSummon](../wiki/summonUtils#createsummon), or the source
actor's identifier otherwise.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `identifier` | `string` | Summon identifier to match. |
| `options?` | \{ `actor?`: [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs); \} | Additional options. |
| `options.actor?` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Only summons belonging to this actor. |

**Returns:** `Summon`[]

#### Example

```ts
const [familiar] = summonUtils.getSummonsByIdentifier('find-familiar', {actor});
```

***

### [getSummonsBySource()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/summonUtils.mjs#L200)

```ts
function getSummonsBySource(document: Document): Summon[];
```

Every summon created by this item or activity, across all owners. Matches the exact document passed as
`sourceDocument`, so an item does not match summons created by its activities.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Item or activity that did the summoning. |

**Returns:** `Summon`[]. Empty when no document is given.

#### Example

```ts
const summons = summonUtils.getSummonsBySource(activity);
```

***

### [makeDependentOnParent()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/summonUtils.mjs#L270)

```ts
function makeDependentOnParent(actor: Actor5e, documents: Document[]): Promise<void>;
```

Make documents depend on the `parent` a summoned actor was created with, such as its spell's concentration effect, so
they are deleted with it. Does nothing when the actor is not a summon or has no parent.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Summoned actor. |
| `documents` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)[] | Documents to tie. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

#### Example

```ts
await summonUtils.makeDependentOnParent(summonToken.actor, [region]);
```

***

### [placeAllSourceSummons()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/summonUtils.mjs#L235)

```ts
function placeAllSourceSummons(
   document: Document, 
   range: number, 
   options?: object
): Promise<
  | TokenDocument[]
| undefined>;
```

Place every summon created by this item or activity with [placeSummons](../wiki/summonUtils#placesummons), aimed by the current user. Summons
already on the canvas are skipped, and placing stops at the first one that is cancelled.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Item or activity that did the summoning. |
| `range` | `number` | Range in feet each crosshair is bounded to. |
| `options?` | \{ `token?`: [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html); \} | Additional options. |
| `options.token?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Origin of the range check. Defaults to each summon's owner token. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] \| `undefined`\>. The tokens placed. Undefined when the document has no
                                                          summons.

#### Example

```ts
await summonUtils.placeAllSourceSummons(activity, 30, {token});
```

***

### [placeSummon()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/summonUtils.mjs#L118)

```ts
function placeSummon(
   summon: Summon, 
   range: number, 
   options?: object
): Promise<
  | TokenDocument
| undefined>;
```

Prompt a user to place a summon with a crosshair, then place it with [spawnSummon](../wiki/summonUtils#spawnsummon). The crosshair only accepts
spaces the origin token can see. When the token can reach surfaces on other levels, the user picks a level first.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `summon` | `Summon` | Summon to place. |
| `range` | `number` | Range in feet the crosshair is bounded to. |
| `options?` | \{ `alpha?`: `number`; `postAnimation?`: [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function); `preAnimation?`: [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function); `token?`: [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html); `userId?`: `string`; \} | Additional options. |
| `options.alpha?` | `number` | Opacity the token fades in from. |
| `options.postAnimation?` | [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) | Runs after the token appears. |
| `options.preAnimation?` | [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) | Runs before the token appears. |
| `options.token?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Origin of the range check. Defaults to the owner's token. |
| `options.userId?` | `string` | User who aims the crosshair, through a query to their client. Defaults to the current user. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) \| `undefined`\>. Undefined when the crosshair is cancelled, there is no
                                                          origin token or the summon is already on the canvas.

#### Example

```ts
const summonToken = await summonUtils.placeSummon(summon, 30, {token});
if (!summonToken) return;
```

***

### [placeSummons()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/summonUtils.mjs#L218)

```ts
function placeSummons(
   summons: Summon[], 
   range: number, 
   options?: object
): Promise<
  | TokenDocument[]
| undefined>;
```

Place several summons in turn with [placeSummon](../wiki/summonUtils#placesummon). Summons already on the canvas are skipped, and placing stops
at the first one that is cancelled.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `summons` | `Summon`[] | Summons to place. |
| `range` | `number` | Range in feet each crosshair is bounded to. |
| `options?` | \{ `token?`: [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html); `userId?`: `string`; \} | Additional options. |
| `options.token?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Origin of the range check. Defaults to each summon's owner token. |
| `options.userId?` | `string` | User who aims the crosshairs. Defaults to the current user. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] \| `undefined`\>. The tokens placed before stopping. Undefined when `summons`
                                                          is empty.

#### Example

```ts
const tokens = await summonUtils.placeSummons(summons, 60, {token});
```

***

### [recallAllSourceSummons()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/summonUtils.mjs#L245)

```ts
function recallAllSourceSummons(document: Document): Promise<void[]>;
```

Take every summon created by this item or activity off the canvas with [removeSummon](../wiki/summonUtils#removesummon), keeping their actors.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Item or activity that did the summoning. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`[]\>

#### Example

```ts
await summonUtils.recallAllSourceSummons(activity);
```

***

### [removeSummon()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/summonUtils.mjs#L169)

```ts
function removeSummon(summon: Summon, options?: object): Promise<void>;
```

Remove a summon's token from the canvas, keeping its actor so it can be placed again. The summon's `remove` pass and
removal animation run. Does nothing when the summon has no token.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `summon` | `Summon` | Summon to remove. |
| `options?` | \{ `postAnimation?`: [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function); `preAnimation?`: [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function); \} | Additional options. |
| `options.postAnimation?` | [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) | Runs after the token is removed. |
| `options.preAnimation?` | [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) | Runs before the token is removed. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

#### Example

```ts
const summon = summonUtils.getSummonData(target.actor);
if (summon) await summonUtils.removeSummon(summon);
```

***

### [spawnSummon()](https://github.com/chrisk123999/covens-automation-toolkit/blob/7ee9ecd28f636c40c9d49edb1d79cc33c790d451/scripts/utilities/summonUtils.mjs#L139)

```ts
function spawnSummon(
   summon: Summon, 
   scene: Scene, 
   location: Point, 
   options?: object
): Promise<
  | TokenDocument
| undefined>;
```

Place a summon at a known position, without a crosshair. The token is created on the owner token's level and plays
the summon's animation. When the owner's combat has started and the summon's initiative is `follows` or `standard`,
it is added to the combat. The token's bars are hidden when the actor has no max hit points or 1000 or more.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `summon` | `Summon` | Summon to place. |
| `scene` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene to place it on. |
| `location` | [`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html) | Top-left corner of the token, in canvas pixels. |
| `options?` | \{ `alpha?`: `number`; `elevation?`: `number`; `postAnimation?`: [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function); `preAnimation?`: [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function); \} | Additional options. |
| `options.alpha?` | `number` | Opacity the token fades in from, up to fully opaque. Defaults to the summon's `placeAlpha`. |
| `options.elevation?` | `number` | Token elevation in scene units. Defaults to the owner token's. |
| `options.postAnimation?` | [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) | Runs after the token appears. |
| `options.preAnimation?` | [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) | Runs before the token appears. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) \| `undefined`\>

#### Example

```ts
const {x, y} = token;
await summonUtils.spawnSummon(summon, canvas.scene, {x, y}, {elevation: token.elevation});
```
