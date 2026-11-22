[CAT API](../wiki/API) / combatUtils

# combatUtils

```ts
combatUtils: object;
```

Defined in: [utilities/combatUtils.mjs:42](https://github.com/chrisk123999/covens-automation-toolkit/blob/b96e82c169680c47c571cf795576d64f3754b08e/scripts/utilities/combatUtils.mjs#L42)

## Type Declaration

### addTurnStamp

```ts
addTurnStamp: (stamps: object[], tokenId: string, combatData: object) => object[];
```

Replace this token's stamp with one for the current turn.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `stamps` | `object`[] | Stamps recorded so far. |
| `tokenId` | `string` | Token being stamped. |
| `combatData` | \{ `combatId`: `string`; `currentCombatantId`: `string`; `currentRound`: `number`; `inCombat`: `boolean`; \} | From tokenUtils.getCombatData. |
| `combatData.combatId` | `string` | - |
| `combatData.currentCombatantId` | `string` | - |
| `combatData.currentRound` | `number` | - |
| `combatData.inCombat` | `boolean` | - |

#### Returns

`object`[]

A new array, or the input unchanged outside combat.

### isOwnTurn

```ts
isOwnTurn: (token: TokenDocument) => boolean;
```

Whether it is currently this token's turn.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | `TokenDocument` | Token to check. |

#### Returns

`boolean`

True when the token is not in a combat.

### isStampedThisTurn

```ts
isStampedThisTurn: (stamps: object[], tokenId: string, combatData: object) => boolean;
```

Whether this token already has a stamp for the turn in progress. Outside combat there are no turns, so nothing is ever stamped.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `stamps` | `object`[] | Stamps recorded so far. |
| `tokenId` | `string` | Token whose stamp is being checked. |
| `combatData` | \{ `combatId`: `string`; `currentCombatantId`: `string`; `currentRound`: `number`; `currentTurn`: `number`; `inCombat`: `boolean`; \} | From tokenUtils.getCombatData. Stamps written before combatant ids were recorded compare by turn. |
| `combatData.combatId` | `string` | - |
| `combatData.currentCombatantId` | `string` | - |
| `combatData.currentRound` | `number` | - |
| `combatData.currentTurn` | `number` | - |
| `combatData.inCombat` | `boolean` | - |

#### Returns

`boolean`
