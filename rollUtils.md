[CAT API](../wiki/API) / rollUtils

# rollUtils

```ts
rollUtils: object;
```

Defined in: [utilities/rollUtils.mjs:404](https://github.com/chrisk123999/covens-automation-toolkit/blob/b96e82c169680c47c571cf795576d64f3754b08e/scripts/utilities/rollUtils.mjs#L404)

## Type Declaration

### addToRoll

```ts
addToRoll: (roll: Roll, formula: string | number, options?: object) => Promise<Roll>;
```

Append a formula to an existing roll, preserving the original roll data.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `roll` | `Roll` | Roll to work with. |
| `formula` | `string` \| `number` | Formula to roll. |
| `options?` | \{ `rollData?`: `object`; \} | Additional options. |
| `options.rollData?` | `object` | Roll data for the appended formula. |

#### Returns

`Promise`\<`Roll`\>

### contestedRoll

```ts
contestedRoll: (params: object) => Promise<number | undefined>;
```

Returns a number representing the target's roll total subtracted from the source's roll total, or undefined for actorless tokens and invalid abilities.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `params` | \{ `flavor`: `string`; `message`: `boolean`; `sourceAbilities`: `string`[]; `sourceRollType`: `"abil"` \| `"save"` \| `"test"` \| `"skill"`; `sourceToken`: `TokenDocument`; `targetAbilities`: `string`[]; `targetRollType`: `"abil"` \| `"save"` \| `"test"` \| `"skill"`; `targetToken`: `TokenDocument`; \} | Contest settings. |
| `params.flavor` | `string` | Text for the results chat card. |
| `params.message` | `boolean` | Display results in a chat card. |
| `params.sourceAbilities` | `string`[] | Abilities or skills the source may use; the best is chosen. |
| `params.sourceRollType` | `"abil"` \| `"save"` \| `"test"` \| `"skill"` | Kind of roll the source makes. |
| `params.sourceToken` | `TokenDocument` | Token making the contest. |
| `params.targetAbilities` | `string`[] | Abilities or skills the target may use; the best is chosen. |
| `params.targetRollType` | `"abil"` \| `"save"` \| `"test"` \| `"skill"` | Kind of roll the target makes. |
| `params.targetToken` | `TokenDocument` | Token opposing it. |

#### Returns

`Promise`\<`number` \| `undefined`\>

### damageRoll

```ts
damageRoll: (formula: string | number, document: Document, options?: object, evaluateOptions?: object) => Promise<DamageRoll>;
```

Roll damage from a formula, using a document for roll data.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `formula` | `string` \| `number` | Damage formula to roll. |
| `document` | `Document` | Document supplying roll data, usually an item or activity. An active effect will provide parent data, with effect origin data under `@effect.source`. |
| `options?` | \{ `configured?`: `boolean`; `critOptions?`: \{ `bonusDamage?`: `string`; `bonusDice?`: `number`; `multiplier?`: `number`; `multiplyNumeric?`: `boolean`; `powerfulCritical?`: `boolean`; \}; `flavor?`: `string`; `isCritical?`: `boolean`; `properties?`: `string`[]; `type?`: `string`; `workflow?`: `any`; \} | Additional options. |
| `options.configured?` | `boolean` | Formula is already crit-scaled; skip configuration. |
| `options.critOptions?` | \{ `bonusDamage?`: `string`; `bonusDice?`: `number`; `multiplier?`: `number`; `multiplyNumeric?`: `boolean`; `powerfulCritical?`: `boolean`; \} | Critical handling, matching dnd5e's DamageRoll critical config. |
| `options.critOptions.bonusDamage?` | `string` | Formula added on a critical hit. |
| `options.critOptions.bonusDice?` | `number` | Extra dice added on a critical hit. |
| `options.critOptions.multiplier?` | `number` | How many times the dice are multiplied. |
| `options.critOptions.multiplyNumeric?` | `boolean` | Also multiply flat terms. |
| `options.critOptions.powerfulCritical?` | `boolean` | Maximize the extra dice. |
| `options.flavor?` | `string` | Flavour shown on the roll. |
| `options.isCritical?` | `boolean` | Roll this as a critical hit. |
| `options.properties?` | `string`[] | Item properties carried onto the roll. |
| `options.type?` | `string` | Damage type. |
| `options.workflow?` | `any` | Add workflow data for formula evaluation. |
| `evaluateOptions?` | \{ `maximize?`: `boolean`; `minimize?`: `boolean`; \} | Evaluation options, such as maximize and minimize. |
| `evaluateOptions.maximize?` | `boolean` | Take the highest result on every die. |
| `evaluateOptions.minimize?` | `boolean` | Take the lowest result on every die. |

#### Returns

`Promise`\<`DamageRoll`\>

The evaluated roll.

### getChangedDamageRoll

```ts
getChangedDamageRoll: (origRoll: DamageRoll, newType: string) => Promise<DamageRoll>;
```

Rebuild a damage roll with every flavoured term retyped.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `origRoll` | `DamageRoll` | Roll to rebuild. |
| `newType` | `string` | A key of CONFIG.DND5E.damageTypes. |

#### Returns

`Promise`\<`DamageRoll`\>

### getCriticalFormula

```ts
getCriticalFormula: (formula: string, document: Document, options?: object) => string;
```

The formula this damage would use on a critical hit.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `formula` | `string` | Formula to roll. |
| `document` | `Document` | Document supplying roll data. An active effect will provide parent data, with effect origin data under `@effect.source`. |
| `options?` | \{ `bonusDamage?`: `string`; `bonusDice?`: `number`; `multiplier?`: `number`; `multiplyNumeric?`: `boolean`; `powerfulCritical?`: `boolean`; `workflow?`: `any`; \} | - |
| `options.bonusDamage?` | `string` | Formula added on a critical hit. |
| `options.bonusDice?` | `number` | Extra dice added on a critical hit. |
| `options.multiplier?` | `number` | How many times the dice are multiplied. |
| `options.multiplyNumeric?` | `boolean` | Also multiply flat terms. |
| `options.powerfulCritical?` | `boolean` | Maximize the extra dice. |
| `options.workflow?` | `any` | Add workflow data for formula evaluation. |

#### Returns

`string`

### getRollsTotal

```ts
getRollsTotal: (rolls: Roll[]) => number;
```

Add up the totals of several rolls.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `rolls` | `Roll`[] | Rolls to work with. |

#### Returns

`number`

### hasDuplicateDie

```ts
hasDuplicateDie: (rolls: Roll[]) => boolean;
```

Whether any die result is repeated across the given rolls.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `rolls` | `Roll`[] | Rolls to work with. |

#### Returns

`boolean`

### maximizeRoll

```ts
maximizeRoll: (roll: Roll) => Promise<Roll>;
```

Re-evaluate a roll with every die at its highest result.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `roll` | `Roll` | Roll to maximize. |

#### Returns

`Promise`\<`Roll`\>

A new evaluated roll of the same class.

### replaceD20

```ts
replaceD20: (roll: Roll, number: number) => Roll;
```

Set the active result of the first d20 in roll to a number, counted as a natural result so a 20 still crits.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `roll` | `Roll` | Roll to work with. |
| `number` | `number` | Result the d20 shows. |

#### Returns

`Roll`

### replaceRollShowDiscarded

```ts
replaceRollShowDiscarded: (roll: Roll, newRoll: Roll) => Roll;
```

Discard all terms in roll. Use the terms and total from newRoll.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `roll` | `Roll` | Roll to work with. |
| `newRoll` | `Roll` | Roll whose results replace the original. |

#### Returns

`Roll`

### requestRoll

```ts
requestRoll: (actor: any, request: "abil" | "check" | "save" | "test" | "skill" | "tool" | "deathSave", ability: string, token?: object) => Promise<D20Roll>;
```

Note - tools will roll '-1' if the associated item is not present on the character sheet.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `any` | - |
| `request` | `"abil"` \| `"check"` \| `"save"` \| `"test"` \| `"skill"` \| `"tool"` \| `"deathSave"` | Kind of roll to request. |
| `ability` | `string` | Use an ability, skill, or tool abbreviation. |
| `token?` | \{ `advantage?`: `boolean`; `disadvantage?`: `boolean`; `fast?`: `boolean`; `message?`: `boolean`; `mode?`: `"blind"` \| `"gm"` \| `"ic"` \| `"public"` \| `"self"`; `rollDC?`: `number`; \} | Actor the roll is requested from. |
| `token.advantage?` | `boolean` | - |
| `token.disadvantage?` | `boolean` | - |
| `token.fast?` | `boolean` | - |
| `token.message?` | `boolean` | - |
| `token.mode?` | `"blind"` \| `"gm"` \| `"ic"` \| `"public"` \| `"self"` | - |
| `token.rollDC?` | `number` | - |

#### Returns

`Promise`\<`D20Roll`\>

### rerollDice

```ts
rerollDice: (rolls: Roll[], resultKeys: string[], keep?: "highest" | "lowest" | "replace") => Promise<Roll[]>;
```

Reroll terms selected by `dialogUtils.selectDie`. Replace the roll, keep the highest, or take the lowest.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `rolls` | `Roll`[] | - |
| `resultKeys` | `string`[] | A set of selected roll results from `dialogUtils.selectDie`. |
| `keep?` | `"highest"` \| `"lowest"` \| `"replace"` | Replacement mode for rerolled terms. Default is `replace`. |

#### Returns

`Promise`\<`Roll`[]\>

The provided rolls, modified in place.

### resolveManualRolls

```ts
resolveManualRolls: (rolls: Roll[], actor: Actor, label: string, options?: object) => Promise<Roll[]>;
```

Replace rolls with manually entered results when manual rolls are enabled for the actor.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `rolls` | `Roll`[] | Rolls to work with. |
| `actor` | `Actor` | Actor the rolls belong to. |
| `label` | `string` | Shown as the heading of the manual roll prompt. |
| `options?` | \{ `rollClass?`: `any`; \} | Additional options. |
| `options.rollClass?` | `any` | Roll class the manual rolls are rebuilt as. |

#### Returns

`Promise`\<`Roll`[]\>

### rollDice

```ts
rollDice: (formula: string, options?: object) => Promise<Roll>;
```

Roll a formula, optionally posting it to chat.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `formula` | `string` | Formula to roll. |
| `options?` | \{ `document?`: `any`; `flavor?`: `string`; `manual?`: `boolean`; `message?`: `boolean`; `mode?`: `"blind"` \| `"gm"` \| `"ic"` \| `"public"` \| `"self"`; `options?`: `EvaluateOptions`; `speaker?`: `object`; `workflow?`: `any`; \} | Additional options. |
| `options.document?` | `any` | Document supplying roll data. An active effect will provide parent data, with effect origin data under `@effect.source`. |
| `options.flavor?` | `string` | Flavour text for the chat card. |
| `options.manual?` | `boolean` | Prompt for a manually entered result when manual rolls are enabled. |
| `options.message?` | `boolean` | Post the roll to chat. |
| `options.mode?` | `"blind"` \| `"gm"` \| `"ic"` \| `"public"` \| `"self"` | Roll visibility mode. |
| `options.options?` | `EvaluateOptions` | Evaluation options. |
| `options.speaker?` | `object` | Chat speaker data for the card. |
| `options.workflow?` | `any` | Add workflow data for formula evaluation. |

#### Returns

`Promise`\<`Roll`\>

### rollDiceSync

```ts
rollDiceSync: (formula: string, options?: object) => Roll;
```

Roll a formula synchronously, for data preparation and other places that cannot await.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `formula` | `string` | Formula to roll. |
| `options?` | \{ `document?`: `any`; `options?`: `EvaluateOptions` & `object`; `workflow?`: `any`; \} | Additional options. |
| `options.document?` | `any` | Document supplying roll data. An active effect will provide parent data, with effect origin data under `@effect.source`. |
| `options.options?` | `EvaluateOptions` & `object` | - |
| `options.workflow?` | `any` | Add workflow data for formula evaluation. |

#### Returns

`Roll`

### setTotalWithBonus

```ts
setTotalWithBonus: (roll: Roll, total: number) => Roll;
```

Discards rolled terms and brings the total to the given value by adding a bonus.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `roll` | `Roll` | An evaluated roll. |
| `total` | `number` | Total to force the roll to. |

#### Returns

`Roll`

### shouldFastForward

```ts
shouldFastForward: (rollType: "damage" | "attack" | "check" | "save" | "skill" | "tool", user: User) => boolean;
```

Whether midi's settings skip the roll dialog for this user.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `rollType` | `"damage"` \| `"attack"` \| `"check"` \| `"save"` \| `"skill"` \| `"tool"` | `undefined` | Kind of roll being made. |
| `user?` | `User` | `game.user` | User the roll belongs to. |

#### Returns

`boolean`

### simplify

```ts
simplify: (roll: Roll) => Roll;
```

Replaces deterministic parenthetical terms with their result, e.g. `(1+1)d6 -> 2d6`

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `roll` | `Roll` | An unevaluated roll. |

#### Returns

`Roll`
