[CAT API](../wiki/API) / summonUtils

# summonUtils

> **summonUtils**: `object`

Defined in: [utilities/summonUtils.mjs:204](https://github.com/chrisk123999/covens-automation-toolkit/blob/fbc6e7f2e5c21b30bf216b1f7e4576964aa68d51/scripts/utilities/summonUtils.mjs#L204)

## Type Declaration

### createSummon

> **createSummon**: (`ownerActor`, `sourceActor`, `options?`) => `Promise`\<`Summon`\>

Create a summon's sidebar actor, ready to be placed on the canvas.

#### Parameters

##### ownerActor

`Actor5e`

Actor the summon belongs to.

##### sourceActor

`Actor5e`

Actor the summon is copied from.

##### options?

Additional options.

###### animation?

`object`

Animation played when it is placed and removed.

###### avatarImg?

`string`

Replaces the source actor's portrait.

###### created?

`number` = `game.time.worldTime`

World time the summon was created at, used for its duration.

###### dismissAtZero?

`boolean`

Prompt to dismiss the summon when it drops to zero hit points.

###### disposition?

`number`

Token disposition. Defaults to the owner's.

###### duration?

`number`

Seconds the summon lasts. Without one it lasts until dismissed.

###### identifier?

`string`

Summon identifier. Defaults to the source actor's.

###### initiative?

`"follows"` \| `"separate"` \| `"standard"`

How the summon takes its turn.

###### items?

`object`[]

Item data added to the summon, replacing the source actor's own.

###### lockRotation?

`boolean`

Lock the token's rotation.

###### name?

`string`

Replaces the source actor's name.

###### parent?

`any`

Document the summon depends on, such as a concentration effect.

###### placeAlpha?

`number`

Opacity the token fades in from when placed.

###### ring?

`boolean`

Enable the dynamic token ring.

###### scale?

`number`

Token image scale, applied after the size's scale.

###### size?

`string`

Creature size to resize the token to.

###### sounds?

`object`

Sounds played when it is placed, removed and killed.

###### sourceDocument?

`any`

Item or activity that summoned it.

###### tokenImg?

`string`

Replaces the source actor's token image.

###### updates?

`object`

Merged over the created actor's data.

###### workflowOptions?

`object`

Workflow options of the use that summoned it, readable by summon passes as `summon.workflowOptions`.

#### Returns

`Promise`\<`Summon`\>

The summon, whose token is placed separately.

### deleteSummon

> **deleteSummon**: (`summon`, `options?`) => `Promise`\<`void`\>

Remove a summon's tokens and delete its actor.

#### Parameters

##### summon

`Summon`

Summon to delete.

##### options?

Additional options.

###### postAnimation?

`Function`

Runs after the tokens are removed.

###### preAnimation?

`Function`

Runs before the tokens are removed.

#### Returns

`Promise`\<`void`\>

### getSummonData

> **getSummonData**: (`actor`) => `any`

The summon an actor is, rather than the summons it owns.

#### Parameters

##### actor

`Actor5e`

Actor to look up.

#### Returns

`any`

Undefined when the actor is not a summon.

### getSummons

> **getSummons**: (`actor`) => `Summon`[]

Every summon belonging to this actor.

#### Parameters

##### actor

`Actor5e`

Actor whose summons are wanted.

#### Returns

`Summon`[]

### getSummonsByIdentifier

> **getSummonsByIdentifier**: (`identifier`, `options?`) => `Summon`[]

Every summon matching an identifier, which defaults to the source actor's.

#### Parameters

##### identifier

`string`

Summon identifier to match.

##### options?

Additional options.

###### actor?

`any`

Only summons belonging to this actor.

#### Returns

`Summon`[]

### getSummonsBySource

> **getSummonsBySource**: (`document`) => `Summon`[]

Every summon created by this item or activity, across all owners.

#### Parameters

##### document

`Document`

Item or activity that did the summoning.

#### Returns

`Summon`[]

### makeDependentOnParent

> **makeDependentOnParent**: (`actor`, `documents`) => `Promise`\<`void`\>

Tie documents to the parent of a summoned actor, such as its spell's concentration, so they end with it.

#### Parameters

##### actor

`Actor5e`

Summoned actor.

##### documents

`Document`[]

Documents to tie.

#### Returns

`Promise`\<`void`\>

### placeAllSourceSummons

> **placeAllSourceSummons**: (`document`, `range`, `options?`) => `Promise`\<`TokenDocument`[] \| `undefined`\>

Place every unplaced summon created by this item or activity.

#### Parameters

##### document

`Document`

Item or activity that did the summoning.

##### range

`number`

Feet each crosshair is bounded to.

##### options?

Additional options.

###### token?

`any`

Origin of the range check.

#### Returns

`Promise`\<`TokenDocument`[] \| `undefined`\>

### placeSummon

> **placeSummon**: (`summon`, `range`, `options?`) => `Promise`\<`any`\>

Place a summon on the canvas with a crosshair.

#### Parameters

##### summon

`Summon`

Summon to place.

##### range

`number`

Feet the crosshair is bounded to.

##### options?

Additional options.

###### alpha?

`number`

Opacity the token fades in from.

###### postAnimation?

`Function`

Runs after the token appears.

###### preAnimation?

`Function`

Runs before the token appears.

###### token?

`any`

Origin of the range check. Defaults to the owner's token.

###### userId?

`string`

User who aims the crosshair. Defaults to the current user.

#### Returns

`Promise`\<`any`\>

Undefined when the crosshair is cancelled.

### placeSummons

> **placeSummons**: (`summons`, `range`, `options?`) => `Promise`\<`TokenDocument`[] \| `undefined`\>

Place several summons in turn, stopping if one is cancelled.

#### Parameters

##### summons

`Summon`[]

Summons to place.

##### range

`number`

Feet each crosshair is bounded to.

##### options?

Additional options.

###### token?

`any`

Origin of the range check. Defaults to each summon's owner.

###### userId?

`string`

User who aims the crosshairs. Defaults to the current user.

#### Returns

`Promise`\<`TokenDocument`[] \| `undefined`\>

The tokens placed before any cancellation.

### recallAllSourceSummons

> **recallAllSourceSummons**: (`document`) => `Promise`\<`void`[]\>

Take every summon created by this item or activity off the canvas, keeping their actors.

#### Parameters

##### document

`Document`

Item or activity that did the summoning.

#### Returns

`Promise`\<`void`[]\>

### removeSummon

> **removeSummon**: (`summon`, `options?`) => `Promise`\<`void`\>

Remove a summon's token from the canvas, keeping its actor.

#### Parameters

##### summon

`Summon`

Summon to remove.

##### options?

Additional options.

###### postAnimation?

`Function`

Runs after the token is removed.

###### preAnimation?

`Function`

Runs before the token is removed.

#### Returns

`Promise`\<`void`\>

### spawnSummon

> **spawnSummon**: (`summon`, `scene`, `location`, `options?`) => `Promise`\<`any`\>

Place a summon at a known position, without a crosshair.

#### Parameters

##### summon

`Summon`

Summon to place.

##### scene

`Scene`

Scene to place it on.

##### location

Canvas position to place it at.

###### x

`number`

###### y

`number`

##### options?

Additional options.

###### alpha?

`number`

Opacity the token fades in from.

###### elevation?

`number`

Token elevation. Defaults to the owner's.

###### postAnimation?

`Function`

Runs after the token appears.

###### preAnimation?

`Function`

Runs before the token appears.

#### Returns

`Promise`\<`any`\>
