[CAT API](../wiki/API) / combatUtils

# combatUtils

> **combatUtils**: `object`

Defined in: [utilities/combatUtils.mjs:42](https://github.com/chrisk123999/covens-automation-toolkit/blob/fbc6e7f2e5c21b30bf216b1f7e4576964aa68d51/scripts/utilities/combatUtils.mjs#L42)

## Type Declaration

### addTurnStamp

> **addTurnStamp**: (`stamps`, `tokenId`, `combatData`) => `object`[]

Replace this token's stamp with one for the current turn.

#### Parameters

##### stamps

`object`[]

Stamps recorded so far.

##### tokenId

`string`

Token being stamped.

##### combatData

From tokenUtils.getCombatData.

###### combatId

`string`

###### currentCombatantId

`string`

###### currentRound

`number`

###### inCombat

`boolean`

#### Returns

`object`[]

A new array, or the input unchanged outside combat.

### isOwnTurn

> **isOwnTurn**: (`token`) => `boolean`

Whether it is currently this token's turn.

#### Parameters

##### token

`TokenDocument`

Token to check.

#### Returns

`boolean`

True when the token is not in a combat.

### isStampedThisTurn

> **isStampedThisTurn**: (`stamps`, `tokenId`, `combatData`) => `boolean`

Whether this token already has a stamp for the turn in progress. Outside combat there are no turns, so nothing is ever stamped.

#### Parameters

##### stamps

`object`[]

Stamps recorded so far.

##### tokenId

`string`

Token whose stamp is being checked.

##### combatData

From tokenUtils.getCombatData. Stamps written before combatant ids were recorded compare by turn.

###### combatId

`string`

###### currentCombatantId

`string`

###### currentRound

`number`

###### currentTurn

`number`

###### inCombat

`boolean`

#### Returns

`boolean`
