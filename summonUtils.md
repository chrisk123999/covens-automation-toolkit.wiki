[CAT API](../wiki/API) / summonUtils

# summonUtils

Summon creation, placement and lookups.

## Functions

### createSummon()

```ts
function createSummon(
   ownerActor: Actor5e, 
   sourceActor: Actor5e, 
   options?: object
): Promise<Summon>;
```

Defined in: [utilities/summonUtils.mjs:35](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/summonUtils.mjs#L35)

Create a summon's sidebar actor, ready to be placed on the canvas.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `ownerActor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor the summon belongs to. |
| `sourceActor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor the summon is copied from. |
| `options?` | \{ `animation?`: `object`; `avatarImg?`: `string`; `created?`: `number`; `dismissAtZero?`: `boolean`; `disposition?`: `number`; `duration?`: `number`; `identifier?`: `string`; `initiative?`: `"follows"` \| `"separate"` \| `"standard"`; `items?`: `object`[]; `lockRotation?`: `boolean`; `name?`: `string`; `parent?`: [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html); `placeAlpha?`: `number`; `ring?`: `boolean`; `scale?`: `number`; `size?`: `string`; `sounds?`: `object`; `sourceDocument?`: [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html); `tokenImg?`: `string`; `updates?`: `object`; `workflowOptions?`: `object`; \} | Additional options. |
| `options.animation?` | `object` | Animation played when it is placed and removed. |
| `options.avatarImg?` | `string` | Replaces the source actor's portrait. |
| `options.created?` | `number` | World time the summon was created at, used for its duration. |
| `options.dismissAtZero?` | `boolean` | Prompt to dismiss the summon when it drops to zero hit points. |
| `options.disposition?` | `number` | Token disposition. Defaults to the owner's. |
| `options.duration?` | `number` | Seconds the summon lasts. Without one it lasts until dismissed. |
| `options.identifier?` | `string` | Summon identifier. Defaults to the source actor's. |
| `options.initiative?` | `"follows"` \| `"separate"` \| `"standard"` | How the summon takes its turn. |
| `options.items?` | `object`[] | Item data added to the summon, replacing the source actor's own. |
| `options.lockRotation?` | `boolean` | Lock the token's rotation. |
| `options.name?` | `string` | Replaces the source actor's name. |
| `options.parent?` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document the summon depends on, such as a concentration effect. |
| `options.placeAlpha?` | `number` | Opacity the token fades in from when placed. |
| `options.ring?` | `boolean` | Enable the dynamic token ring. |
| `options.scale?` | `number` | Token image scale, applied after the size's scale. |
| `options.size?` | `string` | Creature size to resize the token to. |
| `options.sounds?` | `object` | Sounds played when it is placed, removed and killed. |
| `options.sourceDocument?` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Item or activity that summoned it. |
| `options.tokenImg?` | `string` | Replaces the source actor's token image. |
| `options.updates?` | `object` | Merged over the created actor's data. |
| `options.workflowOptions?` | `object` | Workflow options of the use that summoned it, readable by summon passes as `summon.workflowOptions`. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`Summon`\>

The summon, whose token is placed separately.

***

### deleteSummon()

```ts
function deleteSummon(summon: Summon, options?: object): Promise<void>;
```

Defined in: [utilities/summonUtils.mjs:121](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/summonUtils.mjs#L121)

Remove a summon's tokens and delete its actor.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `summon` | `Summon` | Summon to delete. |
| `options?` | \{ `postAnimation?`: [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function); `preAnimation?`: [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function); \} | Additional options. |
| `options.postAnimation?` | [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) | Runs after the tokens are removed. |
| `options.preAnimation?` | [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) | Runs before the tokens are removed. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

***

### getSummonData()

```ts
function getSummonData(actor: Actor5e): Summon | undefined;
```

Defined in: [utilities/summonUtils.mjs:148](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/summonUtils.mjs#L148)

The summon an actor is, rather than the summons it owns.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to look up. |

#### Returns

`Summon` \| `undefined`

Undefined when the actor is not a summon.

***

### getSummons()

```ts
function getSummons(actor: Actor5e): Summon[];
```

Defined in: [utilities/summonUtils.mjs:140](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/summonUtils.mjs#L140)

Every summon belonging to this actor.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor whose summons are wanted. |

#### Returns

`Summon`[]

***

### getSummonsByIdentifier()

```ts
function getSummonsByIdentifier(identifier: string, options?: object): Summon[];
```

Defined in: [utilities/summonUtils.mjs:197](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/summonUtils.mjs#L197)

Every summon matching an identifier, which defaults to the source actor's.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `identifier` | `string` | Summon identifier to match. |
| `options?` | \{ `actor?`: [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs); \} | Additional options. |
| `options.actor?` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Only summons belonging to this actor. |

#### Returns

`Summon`[]

***

### getSummonsBySource()

```ts
function getSummonsBySource(document: Document): Summon[];
```

Defined in: [utilities/summonUtils.mjs:156](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/summonUtils.mjs#L156)

Every summon created by this item or activity, across all owners.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Item or activity that did the summoning. |

#### Returns

`Summon`[]

***

### makeDependentOnParent()

```ts
function makeDependentOnParent(actor: Actor5e, documents: Document[]): Promise<void>;
```

Defined in: [utilities/summonUtils.mjs:206](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/summonUtils.mjs#L206)

Tie documents to the parent of a summoned actor, such as its spell's concentration, so they end with it.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Summoned actor. |
| `documents` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)[] | Documents to tie. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

***

### placeAllSourceSummons()

```ts
function placeAllSourceSummons(
   document: Document, 
   range: number, 
   options?: object
): Promise<
  | TokenDocument[]
| undefined>;
```

Defined in: [utilities/summonUtils.mjs:179](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/summonUtils.mjs#L179)

Place every unplaced summon created by this item or activity.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Item or activity that did the summoning. |
| `range` | `number` | Feet each crosshair is bounded to. |
| `options?` | \{ `token?`: [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html); \} | Additional options. |
| `options.token?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Origin of the range check. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[]
  \| `undefined`\>

***

### placeSummon()

```ts
function placeSummon(
   summon: Summon, 
   range: number, 
   options?: object
): Promise<
  | TokenDocument
| undefined>;
```

Defined in: [utilities/summonUtils.mjs:93](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/summonUtils.mjs#L93)

Place a summon on the canvas with a crosshair.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `summon` | `Summon` | Summon to place. |
| `range` | `number` | Feet the crosshair is bounded to. |
| `options?` | \{ `alpha?`: `number`; `postAnimation?`: [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function); `preAnimation?`: [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function); `token?`: [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html); `userId?`: `string`; \} | Additional options. |
| `options.alpha?` | `number` | Opacity the token fades in from. |
| `options.postAnimation?` | [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) | Runs after the token appears. |
| `options.preAnimation?` | [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) | Runs before the token appears. |
| `options.token?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Origin of the range check. Defaults to the owner's token. |
| `options.userId?` | `string` | User who aims the crosshair. Defaults to the current user. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)
  \| `undefined`\>

Undefined when the crosshair is cancelled.

***

### placeSummons()

```ts
function placeSummons(
   summons: Summon[], 
   range: number, 
   options?: object
): Promise<
  | TokenDocument[]
| undefined>;
```

Defined in: [utilities/summonUtils.mjs:168](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/summonUtils.mjs#L168)

Place several summons in turn, stopping if one is cancelled.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `summons` | `Summon`[] | Summons to place. |
| `range` | `number` | Feet each crosshair is bounded to. |
| `options?` | \{ `token?`: [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html); `userId?`: `string`; \} | Additional options. |
| `options.token?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Origin of the range check. Defaults to each summon's owner. |
| `options.userId?` | `string` | User who aims the crosshairs. Defaults to the current user. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[]
  \| `undefined`\>

The tokens placed before any cancellation.

***

### recallAllSourceSummons()

```ts
function recallAllSourceSummons(document: Document): Promise<void[]>;
```

Defined in: [utilities/summonUtils.mjs:187](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/summonUtils.mjs#L187)

Take every summon created by this item or activity off the canvas, keeping their actors.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Item or activity that did the summoning. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`[]\>

***

### removeSummon()

```ts
function removeSummon(summon: Summon, options?: object): Promise<void>;
```

Defined in: [utilities/summonUtils.mjs:132](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/summonUtils.mjs#L132)

Remove a summon's token from the canvas, keeping its actor.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `summon` | `Summon` | Summon to remove. |
| `options?` | \{ `postAnimation?`: [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function); `preAnimation?`: [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function); \} | Additional options. |
| `options.postAnimation?` | [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) | Runs after the token is removed. |
| `options.preAnimation?` | [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) | Runs before the token is removed. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

***

### spawnSummon()

```ts
function spawnSummon(
   summon: Summon, 
   scene: Scene, 
   location: object, 
   options?: object
): Promise<
  | TokenDocument
| undefined>;
```

Defined in: [utilities/summonUtils.mjs:110](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/summonUtils.mjs#L110)

Place a summon at a known position, without a crosshair.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `summon` | `Summon` | Summon to place. |
| `scene` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene to place it on. |
| `location` | \{ `x`: `number`; `y`: `number`; \} | Canvas position to place it at. |
| `location.x` | `number` | Canvas x in pixels. |
| `location.y` | `number` | Canvas y in pixels. |
| `options?` | \{ `alpha?`: `number`; `elevation?`: `number`; `postAnimation?`: [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function); `preAnimation?`: [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function); \} | Additional options. |
| `options.alpha?` | `number` | Opacity the token fades in from. |
| `options.elevation?` | `number` | Token elevation. Defaults to the owner's. |
| `options.postAnimation?` | [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) | Runs after the token appears. |
| `options.preAnimation?` | [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) | Runs before the token appears. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)
  \| `undefined`\>
