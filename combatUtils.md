[CAT API](../wiki/API) / combatUtils

# combatUtils

Turn checks and per-turn stamps.

## Functions

### addTurnStamp()

```ts
function addTurnStamp(
   stamps: object[], 
   tokenId: string, 
   combatData: object
): object[];
```

Defined in: [utilities/combatUtils.mjs:25](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/combatUtils.mjs#L25)

Replace this token's stamp with one for the current turn.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `stamps` | `object`[] | Stamps recorded so far. |
| `tokenId` | `string` | Token being stamped. |
| `combatData` | \{ `combatId`: `string`; `currentCombatantId`: `string`; `currentRound`: `number`; `inCombat`: `boolean`; \} | From [tokenUtils.getCombatData](../wiki/tokenUtils#getcombatdata). |
| `combatData.combatId` | `string` | - |
| `combatData.currentCombatantId` | `string` | - |
| `combatData.currentRound` | `number` | - |
| `combatData.inCombat` | `boolean` | - |

#### Returns

`object`[]

A new array, or the input unchanged outside combat.

***

### isOwnTurn()

```ts
function isOwnTurn(token: TokenDocument): boolean;
```

Defined in: [utilities/combatUtils.mjs:41](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/combatUtils.mjs#L41)

Whether it is currently this token's turn.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token to check. |

#### Returns

`boolean`

True when the token is not in a combat.

***

### isStampedThisTurn()

```ts
function isStampedThisTurn(
   stamps: object[], 
   tokenId: string, 
   combatData: object
): boolean;
```

Defined in: [utilities/combatUtils.mjs:12](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/combatUtils.mjs#L12)

Whether this token already has a stamp for the turn in progress. Outside combat there are no turns, so nothing is ever stamped.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `stamps` | `object`[] | Stamps recorded so far. |
| `tokenId` | `string` | Token whose stamp is being checked. |
| `combatData` | \{ `combatId`: `string`; `currentCombatantId`: `string`; `currentRound`: `number`; `currentTurn`: `number`; `inCombat`: `boolean`; \} | From [tokenUtils.getCombatData](../wiki/tokenUtils#getcombatdata). Stamps written before combatant ids were recorded compare by turn. |
| `combatData.combatId` | `string` | - |
| `combatData.currentCombatantId` | `string` | - |
| `combatData.currentRound` | `number` | - |
| `combatData.currentTurn` | `number` | - |
| `combatData.inCombat` | `boolean` | - |

#### Returns

`boolean`
