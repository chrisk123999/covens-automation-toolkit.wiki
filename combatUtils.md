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

Defined in: [utilities/combatUtils.mjs:34](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/combatUtils.mjs#L34)

Replace this token's stamp with one for the current turn.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `stamps` | `object`[] | Stamps recorded so far. |
| `tokenId` | `string` | Token being stamped. |
| `combatData` | \{ `combatId`: `string`; `currentCombatantId`: `string`; `currentRound`: `number`; `inCombat`: `boolean`; \} | From [tokenUtils.getCombatData](../wiki/tokenUtils#getcombatdata). |
| `combatData.combatId` | `string` | Combat id. |
| `combatData.currentCombatantId` | `string` | Combatant whose turn it is. |
| `combatData.currentRound` | `number` | Round in progress. |
| `combatData.inCombat` | `boolean` | Whether the token is in an active combat. |

#### Returns

`object`[]

A new array, or the input unchanged outside combat.

***

### isOwnTurn()

```ts
function isOwnTurn(token: TokenDocument): boolean;
```

Defined in: [utilities/combatUtils.mjs:50](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/combatUtils.mjs#L50)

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

Defined in: [utilities/combatUtils.mjs:17](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/combatUtils.mjs#L17)

Whether this token already has a stamp for the turn in progress. Outside combat there are no turns, so nothing is ever stamped.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `stamps` | `object`[] | Stamps recorded so far. |
| `tokenId` | `string` | Token whose stamp is being checked. |
| `combatData` | \{ `combatId`: `string`; `currentCombatantId`: `string`; `currentRound`: `number`; `currentTurn`: `number`; `inCombat`: `boolean`; \} | From [tokenUtils.getCombatData](../wiki/tokenUtils#getcombatdata). Stamps written before combatant ids were recorded compare by turn. |
| `combatData.combatId` | `string` | Combat id. |
| `combatData.currentCombatantId` | `string` | Combatant whose turn it is. |
| `combatData.currentRound` | `number` | Round in progress. |
| `combatData.currentTurn` | `number` | Turn index in progress. |
| `combatData.inCombat` | `boolean` | Whether the token is in an active combat. |

#### Returns

`boolean`
