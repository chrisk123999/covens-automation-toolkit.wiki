[CAT API](../wiki/API) / summonUtils

# summonUtils

```ts
summonUtils: object;
```

Defined in: [utilities/summonUtils.mjs:204](https://github.com/chrisk123999/covens-automation-toolkit/blob/b96e82c169680c47c571cf795576d64f3754b08e/scripts/utilities/summonUtils.mjs#L204)

## Type Declaration

### createSummon

```ts
createSummon: (ownerActor: Actor5e, sourceActor: Actor5e, options?: object) => Promise<Summon>;
```

Create a summon's sidebar actor, ready to be placed on the canvas.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `ownerActor` | `Actor5e` | Actor the summon belongs to. |
| `sourceActor` | `Actor5e` | Actor the summon is copied from. |
| `options?` | \{ `animation?`: `object`; `avatarImg?`: `string`; `created?`: `number`; `dismissAtZero?`: `boolean`; `disposition?`: `number`; `duration?`: `number`; `identifier?`: `string`; `initiative?`: `"follows"` \| `"separate"` \| `"standard"`; `items?`: `object`[]; `lockRotation?`: `boolean`; `name?`: `string`; `parent?`: `any`; `placeAlpha?`: `number`; `ring?`: `boolean`; `scale?`: `number`; `size?`: `string`; `sounds?`: `object`; `sourceDocument?`: `any`; `tokenImg?`: `string`; `updates?`: `object`; `workflowOptions?`: `object`; \} | Additional options. |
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
| `options.parent?` | `any` | Document the summon depends on, such as a concentration effect. |
| `options.placeAlpha?` | `number` | Opacity the token fades in from when placed. |
| `options.ring?` | `boolean` | Enable the dynamic token ring. |
| `options.scale?` | `number` | Token image scale, applied after the size's scale. |
| `options.size?` | `string` | Creature size to resize the token to. |
| `options.sounds?` | `object` | Sounds played when it is placed, removed and killed. |
| `options.sourceDocument?` | `any` | Item or activity that summoned it. |
| `options.tokenImg?` | `string` | Replaces the source actor's token image. |
| `options.updates?` | `object` | Merged over the created actor's data. |
| `options.workflowOptions?` | `object` | Workflow options of the use that summoned it, readable by summon passes as `summon.workflowOptions`. |

#### Returns

`Promise`\<`Summon`\>

The summon, whose token is placed separately.

### deleteSummon

```ts
deleteSummon: (summon: Summon, options?: object) => Promise<void>;
```

Remove a summon's tokens and delete its actor.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `summon` | `Summon` | Summon to delete. |
| `options?` | \{ `postAnimation?`: `Function`; `preAnimation?`: `Function`; \} | Additional options. |
| `options.postAnimation?` | `Function` | Runs after the tokens are removed. |
| `options.preAnimation?` | `Function` | Runs before the tokens are removed. |

#### Returns

`Promise`\<`void`\>

### getSummonData

```ts
getSummonData: (actor: Actor5e) => any;
```

The summon an actor is, rather than the summons it owns.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to look up. |

#### Returns

`any`

Undefined when the actor is not a summon.

### getSummons

```ts
getSummons: (actor: Actor5e) => Summon[];
```

Every summon belonging to this actor.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor whose summons are wanted. |

#### Returns

`Summon`[]

### getSummonsByIdentifier

```ts
getSummonsByIdentifier: (identifier: string, options?: object) => Summon[];
```

Every summon matching an identifier, which defaults to the source actor's.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `identifier` | `string` | Summon identifier to match. |
| `options?` | \{ `actor?`: `any`; \} | Additional options. |
| `options.actor?` | `any` | Only summons belonging to this actor. |

#### Returns

`Summon`[]

### getSummonsBySource

```ts
getSummonsBySource: (document: Document) => Summon[];
```

Every summon created by this item or activity, across all owners.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `Document` | Item or activity that did the summoning. |

#### Returns

`Summon`[]

### makeDependentOnParent

```ts
makeDependentOnParent: (actor: Actor5e, documents: Document[]) => Promise<void>;
```

Tie documents to the parent of a summoned actor, such as its spell's concentration, so they end with it.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Summoned actor. |
| `documents` | `Document`[] | Documents to tie. |

#### Returns

`Promise`\<`void`\>

### placeAllSourceSummons

```ts
placeAllSourceSummons: (document: Document, range: number, options?: object) => Promise<TokenDocument[] | undefined>;
```

Place every unplaced summon created by this item or activity.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `Document` | Item or activity that did the summoning. |
| `range` | `number` | Feet each crosshair is bounded to. |
| `options?` | \{ `token?`: `any`; \} | Additional options. |
| `options.token?` | `any` | Origin of the range check. |

#### Returns

`Promise`\<`TokenDocument`[] \| `undefined`\>

### placeSummon

```ts
placeSummon: (summon: Summon, range: number, options?: object) => Promise<any>;
```

Place a summon on the canvas with a crosshair.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `summon` | `Summon` | Summon to place. |
| `range` | `number` | Feet the crosshair is bounded to. |
| `options?` | \{ `alpha?`: `number`; `postAnimation?`: `Function`; `preAnimation?`: `Function`; `token?`: `any`; `userId?`: `string`; \} | Additional options. |
| `options.alpha?` | `number` | Opacity the token fades in from. |
| `options.postAnimation?` | `Function` | Runs after the token appears. |
| `options.preAnimation?` | `Function` | Runs before the token appears. |
| `options.token?` | `any` | Origin of the range check. Defaults to the owner's token. |
| `options.userId?` | `string` | User who aims the crosshair. Defaults to the current user. |

#### Returns

`Promise`\<`any`\>

Undefined when the crosshair is cancelled.

### placeSummons

```ts
placeSummons: (summons: Summon[], range: number, options?: object) => Promise<TokenDocument[] | undefined>;
```

Place several summons in turn, stopping if one is cancelled.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `summons` | `Summon`[] | Summons to place. |
| `range` | `number` | Feet each crosshair is bounded to. |
| `options?` | \{ `token?`: `any`; `userId?`: `string`; \} | Additional options. |
| `options.token?` | `any` | Origin of the range check. Defaults to each summon's owner. |
| `options.userId?` | `string` | User who aims the crosshairs. Defaults to the current user. |

#### Returns

`Promise`\<`TokenDocument`[] \| `undefined`\>

The tokens placed before any cancellation.

### recallAllSourceSummons

```ts
recallAllSourceSummons: (document: Document) => Promise<void[]>;
```

Take every summon created by this item or activity off the canvas, keeping their actors.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `Document` | Item or activity that did the summoning. |

#### Returns

`Promise`\<`void`[]\>

### removeSummon

```ts
removeSummon: (summon: Summon, options?: object) => Promise<void>;
```

Remove a summon's token from the canvas, keeping its actor.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `summon` | `Summon` | Summon to remove. |
| `options?` | \{ `postAnimation?`: `Function`; `preAnimation?`: `Function`; \} | Additional options. |
| `options.postAnimation?` | `Function` | Runs after the token is removed. |
| `options.preAnimation?` | `Function` | Runs before the token is removed. |

#### Returns

`Promise`\<`void`\>

### spawnSummon

```ts
spawnSummon: (summon: Summon, scene: Scene, location: object, options?: object) => Promise<any>;
```

Place a summon at a known position, without a crosshair.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `summon` | `Summon` | Summon to place. |
| `scene` | `Scene` | Scene to place it on. |
| `location` | \{ `x`: `number`; `y`: `number`; \} | Canvas position to place it at. |
| `location.x` | `number` | - |
| `location.y` | `number` | - |
| `options?` | \{ `alpha?`: `number`; `elevation?`: `number`; `postAnimation?`: `Function`; `preAnimation?`: `Function`; \} | Additional options. |
| `options.alpha?` | `number` | Opacity the token fades in from. |
| `options.elevation?` | `number` | Token elevation. Defaults to the owner's. |
| `options.postAnimation?` | `Function` | Runs after the token appears. |
| `options.preAnimation?` | `Function` | Runs before the token appears. |

#### Returns

`Promise`\<`any`\>
