[CAT API](../wiki/API) / rollUtils

# rollUtils

Dice rolls, roll changes and roll requests.

## Interfaces

### DamageOptions

Defined in: [utilities/rollUtils.mjs:10](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/rollUtils.mjs#L10)

#### Properties

##### critOptions?

```ts
critOptions?: any;
```

Defined in: [utilities/rollUtils.mjs:15](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/rollUtils.mjs#L15)

##### flavor?

```ts
flavor?: string;
```

Defined in: [utilities/rollUtils.mjs:11](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/rollUtils.mjs#L11)

##### isCritical?

```ts
isCritical?: boolean;
```

Defined in: [utilities/rollUtils.mjs:12](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/rollUtils.mjs#L12)

Treat the roll as critical by applying `CritOptions`.

##### properties?

```ts
properties?: string[];
```

Defined in: [utilities/rollUtils.mjs:13](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/rollUtils.mjs#L13)

Mark relevant properties, such as 'mwak', 'mgc', 'sil'.

##### type?

```ts
type?: string;
```

Defined in: [utilities/rollUtils.mjs:14](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/rollUtils.mjs#L14)

***

### EvaluateOptions

Defined in: [utilities/rollUtils.mjs:19](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/rollUtils.mjs#L19)

#### Properties

##### maximize?

```ts
maximize?: boolean;
```

Defined in: [utilities/rollUtils.mjs:20](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/rollUtils.mjs#L20)

##### minimize?

```ts
minimize?: boolean;
```

Defined in: [utilities/rollUtils.mjs:21](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/rollUtils.mjs#L21)

## Functions

### addToRoll()

```ts
function addToRoll(
   roll: Roll, 
   formula: string | number, 
   options?: object
): Promise<Roll>;
```

Defined in: [utilities/rollUtils.mjs:159](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/rollUtils.mjs#L159)

Append a formula to an existing roll, preserving the original roll data.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `roll` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html) | Roll to work with. |
| `formula` | `string` \| `number` | Formula to roll. |
| `options?` | \{ `rollData?`: `object`; \} | Additional options. |
| `options.rollData?` | `object` | Roll data for the appended formula. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)\>

***

### contestedRoll()

```ts
function contestedRoll(params: object): Promise<number | undefined>;
```

Defined in: [utilities/rollUtils.mjs:323](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/rollUtils.mjs#L323)

Returns a number representing the target's roll total subtracted from the source's roll total, or undefined for actorless tokens and invalid abilities.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `params` | \{ `flavor`: `string`; `message`: `boolean`; `sourceAbilities`: `string`[]; `sourceRollType`: `"abil"` \| `"save"` \| `"test"` \| `"skill"`; `sourceToken`: [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html); `targetAbilities`: `string`[]; `targetRollType`: `"abil"` \| `"save"` \| `"test"` \| `"skill"`; `targetToken`: [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html); \} | Contest settings. |
| `params.flavor` | `string` | Text for the results chat card. |
| `params.message` | `boolean` | Display results in a chat card. |
| `params.sourceAbilities` | `string`[] | Abilities or skills the source may use; the best is chosen. |
| `params.sourceRollType` | `"abil"` \| `"save"` \| `"test"` \| `"skill"` | Kind of roll the source makes. |
| `params.sourceToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token making the contest. |
| `params.targetAbilities` | `string`[] | Abilities or skills the target may use; the best is chosen. |
| `params.targetRollType` | `"abil"` \| `"save"` \| `"test"` \| `"skill"` | Kind of roll the target makes. |
| `params.targetToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token opposing it. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`number` \| `undefined`\>

***

### damageRoll()

```ts
function damageRoll(
   formula: string | number, 
   document: Document, 
   options?: object, 
   evaluateOptions?: object
): Promise<DamageRoll>;
```

Defined in: [utilities/rollUtils.mjs:136](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/rollUtils.mjs#L136)

Roll damage from a formula, using a document for roll data.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `formula` | `string` \| `number` | Damage formula to roll. |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document supplying roll data, usually an item or activity. An active effect will provide parent data, with effect origin data under `@effect.source`. |
| `options?` | \{ `configured?`: `boolean`; `critOptions?`: \{ `bonusDamage?`: `string`; `bonusDice?`: `number`; `multiplier?`: `number`; `multiplyNumeric?`: `boolean`; `powerfulCritical?`: `boolean`; \}; `flavor?`: `string`; `isCritical?`: `boolean`; `properties?`: `string`[]; `type?`: `string`; `workflow?`: `Workflow`; \} | Additional options. |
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
| `options.workflow?` | `Workflow` | Add workflow data for formula evaluation. |
| `evaluateOptions?` | \{ `maximize?`: `boolean`; `minimize?`: `boolean`; \} | Evaluation options, such as maximize and minimize. |
| `evaluateOptions.maximize?` | `boolean` | Take the highest result on every die. |
| `evaluateOptions.minimize?` | `boolean` | Take the lowest result on every die. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`DamageRoll`](https://github.com/foundryvtt/dnd5e/blob/master/module/dice/damage-roll.mjs)\>

The evaluated roll.

***

### getChangedDamageRoll()

```ts
function getChangedDamageRoll(origRoll: DamageRoll, newType: string): Promise<DamageRoll>;
```

Defined in: [utilities/rollUtils.mjs:148](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/rollUtils.mjs#L148)

Rebuild a damage roll with every flavoured term retyped.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `origRoll` | [`DamageRoll`](https://github.com/foundryvtt/dnd5e/blob/master/module/dice/damage-roll.mjs) | Roll to rebuild. |
| `newType` | `string` | A key of CONFIG.DND5E.damageTypes. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`DamageRoll`](https://github.com/foundryvtt/dnd5e/blob/master/module/dice/damage-roll.mjs)\>

***

### getCriticalFormula()

```ts
function getCriticalFormula(
   formula: string, 
   document: Document, 
   options?: object
): string;
```

Defined in: [utilities/rollUtils.mjs:111](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/rollUtils.mjs#L111)

The formula this damage would use on a critical hit.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `formula` | `string` | Formula to roll. |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document supplying roll data. An active effect will provide parent data, with effect origin data under `@effect.source`. |
| `options?` | \{ `bonusDamage?`: `string`; `bonusDice?`: `number`; `multiplier?`: `number`; `multiplyNumeric?`: `boolean`; `powerfulCritical?`: `boolean`; `workflow?`: `Workflow`; \} | Additional options. |
| `options.bonusDamage?` | `string` | Formula added on a critical hit. |
| `options.bonusDice?` | `number` | Extra dice added on a critical hit. |
| `options.multiplier?` | `number` | How many times the dice are multiplied. |
| `options.multiplyNumeric?` | `boolean` | Also multiply flat terms. |
| `options.powerfulCritical?` | `boolean` | Maximize the extra dice. |
| `options.workflow?` | `Workflow` | Add workflow data for formula evaluation. |

#### Returns

`string`

***

### getRollsTotal()

```ts
function getRollsTotal(rolls: Roll[]): number;
```

Defined in: [utilities/rollUtils.mjs:94](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/rollUtils.mjs#L94)

Add up the totals of several rolls.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `rolls` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)[] | Rolls to work with. |

#### Returns

`number`

***

### hasDuplicateDie()

```ts
function hasDuplicateDie(rolls: Roll[]): boolean;
```

Defined in: [utilities/rollUtils.mjs:169](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/rollUtils.mjs#L169)

Whether any die result is repeated across the given rolls.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `rolls` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)[] | Rolls to work with. |

#### Returns

`boolean`

***

### maximizeRoll()

```ts
function maximizeRoll(roll: Roll): Promise<Roll>;
```

Defined in: [utilities/rollUtils.mjs:86](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/rollUtils.mjs#L86)

Re-evaluate a roll with every die at its highest result.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `roll` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html) | Roll to maximize. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)\>

A new evaluated roll of the same class.

***

### replaceD20()

```ts
function replaceD20(roll: Roll, number: number): Roll;
```

Defined in: [utilities/rollUtils.mjs:210](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/rollUtils.mjs#L210)

Set the active result of the first d20 in `roll` to a number, counted as a natural result so a 20 still crits.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `roll` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html) | Roll to work with. |
| `number` | `number` | Result the d20 shows. |

#### Returns

[`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)

***

### replaceRollShowDiscarded()

```ts
function replaceRollShowDiscarded(roll: Roll, newRoll: Roll): Roll;
```

Defined in: [utilities/rollUtils.mjs:188](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/rollUtils.mjs#L188)

Discard all terms in `roll`. Use the terms and total from `newRoll`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `roll` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html) | Roll to work with. |
| `newRoll` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html) | Roll whose results replace the original. |

#### Returns

[`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)

***

### requestRoll()

```ts
function requestRoll(
   actor: Actor, 
   request: "abil" | "check" | "save" | "test" | "skill" | "tool" | "deathSave", 
   ability: string, 
   options?: object
): Promise<D20Roll>;
```

Defined in: [utilities/rollUtils.mjs:274](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/rollUtils.mjs#L274)

Note - tools will roll '-1' if the associated item is not present on the character sheet.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor the roll is requested from. |
| `request` | `"abil"` \| `"check"` \| `"save"` \| `"test"` \| `"skill"` \| `"tool"` \| `"deathSave"` | Kind of roll to request. |
| `ability` | `string` | Use an ability, skill, or tool abbreviation. |
| `options?` | \{ `advantage?`: `boolean`; `disadvantage?`: `boolean`; `fast?`: `boolean`; `message?`: `boolean`; `mode?`: `"blind"` \| `"gm"` \| `"ic"` \| `"public"` \| `"self"`; `rollDC?`: `number`; \} | Additional options. |
| `options.advantage?` | `boolean` | Roll with advantage. |
| `options.disadvantage?` | `boolean` | Roll with disadvantage. |
| `options.fast?` | `boolean` | Fast forward. |
| `options.message?` | `boolean` | Create a chat card. |
| `options.mode?` | `"blind"` \| `"gm"` \| `"ic"` \| `"public"` \| `"self"` | Roll visibility mode. |
| `options.rollDC?` | `number` | DC the roll is checked against. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`D20Roll`](https://github.com/foundryvtt/dnd5e/blob/master/module/dice/d20-roll.mjs)\>

***

### rerollDice()

```ts
function rerollDice(
   rolls: Roll[], 
   resultKeys: string[], 
   keep?: "highest" | "lowest" | "replace"
): Promise<Roll[]>;
```

Defined in: [utilities/rollUtils.mjs:379](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/rollUtils.mjs#L379)

Reroll terms selected by [dialogUtils.selectDie](../wiki/dialogUtils#selectdie). Replace the roll, keep the highest, or take the lowest.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `rolls` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)[] | Rolls to reroll. |
| `resultKeys` | `string`[] | A set of selected roll results from [dialogUtils.selectDie](../wiki/dialogUtils#selectdie). |
| `keep?` | `"highest"` \| `"lowest"` \| `"replace"` | Replacement mode for rerolled terms. Default is `replace`. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)[]\>

The provided rolls, modified in place.

***

### resolveManualRolls()

```ts
function resolveManualRolls(
   rolls: Roll[], 
   actor: Actor, 
   label: string, 
   options?: object
): Promise<Roll[]>;
```

Defined in: [utilities/rollUtils.mjs:45](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/rollUtils.mjs#L45)

Replace rolls with manually entered results when manual rolls are enabled for the actor.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `rolls` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)[] | Rolls to work with. |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor the rolls belong to. |
| `label` | `string` | Shown as the heading of the manual roll prompt. |
| `options?` | \{ `rollClass?`: *typeof* [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html); \} | Additional options. |
| `options.rollClass?` | *typeof* [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html) | Roll class the manual rolls are rebuilt as. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)[]\>

***

### rollDice()

```ts
function rollDice(formula: string, options?: object): Promise<Roll>;
```

Defined in: [utilities/rollUtils.mjs:68](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/rollUtils.mjs#L68)

Roll a formula, optionally posting it to chat.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `formula` | `string` | Formula to roll. |
| `options?` | \{ `document?`: [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html); `flavor?`: `string`; `manual?`: `boolean`; `message?`: `boolean`; `mode?`: `"blind"` \| `"gm"` \| `"ic"` \| `"public"` \| `"self"`; `options?`: [`EvaluateOptions`](../wiki/rollUtils#evaluateoptions); `speaker?`: `object`; `workflow?`: `Workflow`; \} | Additional options. |
| `options.document?` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document supplying roll data. An active effect will provide parent data, with effect origin data under `@effect.source`. |
| `options.flavor?` | `string` | Flavour text for the chat card. |
| `options.manual?` | `boolean` | Prompt for a manually entered result when manual rolls are enabled. |
| `options.message?` | `boolean` | Post the roll to chat. |
| `options.mode?` | `"blind"` \| `"gm"` \| `"ic"` \| `"public"` \| `"self"` | Roll visibility mode. |
| `options.options?` | [`EvaluateOptions`](../wiki/rollUtils#evaluateoptions) | Evaluation options. |
| `options.speaker?` | `object` | Chat speaker data for the card. |
| `options.workflow?` | `Workflow` | Add workflow data for formula evaluation. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)\>

***

### rollDiceSync()

```ts
function rollDiceSync(formula: string, options?: object): Roll;
```

Defined in: [utilities/rollUtils.mjs:33](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/rollUtils.mjs#L33)

Roll a formula synchronously, for data preparation and other places that cannot await.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `formula` | `string` | Formula to roll. |
| `options?` | \{ `document?`: [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html); `options?`: [`EvaluateOptions`](../wiki/rollUtils#evaluateoptions) & `object`; `workflow?`: `Workflow`; \} | Additional options. |
| `options.document?` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document supplying roll data. An active effect will provide parent data, with effect origin data under `@effect.source`. |
| `options.options?` | [`EvaluateOptions`](../wiki/rollUtils#evaluateoptions) & `object` | Roll evaluation options. |
| `options.workflow?` | `Workflow` | Add workflow data for formula evaluation. |

#### Returns

[`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)

***

### setTotalWithBonus()

```ts
function setTotalWithBonus(roll: Roll, total: number): Roll;
```

Defined in: [utilities/rollUtils.mjs:224](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/rollUtils.mjs#L224)

Discards rolled terms and brings the total to the given value by adding a bonus.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `roll` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html) | An evaluated roll. |
| `total` | `number` | Total to force the roll to. |

#### Returns

[`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)

***

### shouldFastForward()

```ts
function shouldFastForward(rollType: "check" | "save" | "skill" | "tool" | "attack" | "damage", user?: User): boolean;
```

Defined in: [utilities/rollUtils.mjs:346](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/rollUtils.mjs#L346)

Whether midi's settings skip the roll dialog for this user.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `rollType` | `"check"` \| `"save"` \| `"skill"` \| `"tool"` \| `"attack"` \| `"damage"` | `undefined` | Kind of roll being made. |
| `user?` | [`User`](https://foundryvtt.com/api/v14/classes/foundry.documents.User.html) | `game.user` | User the roll belongs to. |

#### Returns

`boolean`

***

### simplify()

```ts
function simplify(roll: Roll): Roll;
```

Defined in: [utilities/rollUtils.mjs:355](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/rollUtils.mjs#L355)

Replaces deterministic parenthetical terms with their result, e.g. `(1+1)d6 -> 2d6`

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `roll` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html) | An unevaluated roll. |

#### Returns

[`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)
