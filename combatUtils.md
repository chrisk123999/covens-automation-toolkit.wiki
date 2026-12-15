[CAT API](../wiki/API) / combatUtils

# combatUtils

Turn checks and per-turn stamps. A stamp records that a token already did something on the current combat turn, such
as triggering a once-per-turn effect.

## Functions

### [addTurnStamp()](https://github.com/chrisk123999/covens-automation-toolkit/blob/68ce5cd65ad7907a978c6b338e0978e773f41c2d/scripts/utilities/combatUtils.mjs#L45)

```ts
function addTurnStamp(
   stamps: object[], 
   tokenId: string, 
   combatData: object
): object[];
```

Replace this token's stamp with one for the current turn. Nothing is saved to any document.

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

**Returns:** `object`[]. A new array, or the input unchanged outside combat.

#### Example

```ts
const combatData = tokenUtils.getCombatData(token);
stamps = combatUtils.addTurnStamp(stamps, target.id, combatData);
```

***

### [isOwnTurn()](https://github.com/chrisk123999/covens-automation-toolkit/blob/68ce5cd65ad7907a978c6b338e0978e773f41c2d/scripts/utilities/combatUtils.mjs#L63)

```ts
function isOwnTurn(token: TokenDocument): boolean;
```

Whether it is currently this token's turn in its combat.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token to check. |

**Returns:** `boolean`. Also true when the token is not in a combat.

#### Example

```ts
if (!combatUtils.isOwnTurn(token)) return;
```

***

### [isStampedThisTurn()](https://github.com/chrisk123999/covens-automation-toolkit/blob/68ce5cd65ad7907a978c6b338e0978e773f41c2d/scripts/utilities/combatUtils.mjs#L23)

```ts
function isStampedThisTurn(
   stamps: object[], 
   tokenId: string, 
   combatData: object
): boolean;
```

Whether this token already has a stamp for the turn in progress. Outside combat there are no turns, so nothing is
ever stamped. Stamps written before combatant ids were recorded compare by turn index.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `stamps` | `object`[] | Stamps recorded so far. |
| `tokenId` | `string` | Token whose stamp is being checked. |
| `combatData` | \{ `combatId`: `string`; `currentCombatantId`: `string`; `currentRound`: `number`; `currentTurn`: `number`; `inCombat`: `boolean`; \} | From [tokenUtils.getCombatData](../wiki/tokenUtils#getcombatdata). |
| `combatData.combatId` | `string` | Combat id. |
| `combatData.currentCombatantId` | `string` | Combatant whose turn it is. |
| `combatData.currentRound` | `number` | Round in progress. |
| `combatData.currentTurn` | `number` | Turn index in progress. |
| `combatData.inCombat` | `boolean` | Whether the token is in an active combat. |

**Returns:** `boolean`

#### Example

```ts
const combatData = tokenUtils.getCombatData(token);
if (combatUtils.isStampedThisTurn(stamps, target.id, combatData)) return;
```
