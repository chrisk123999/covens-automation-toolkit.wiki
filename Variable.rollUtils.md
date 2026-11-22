[CAT API](../wiki/API) / rollUtils

# rollUtils

> **rollUtils**: `object`

Defined in: [utilities/rollUtils.mjs:404](https://github.com/chrisk123999/covens-automation-toolkit/blob/fbc6e7f2e5c21b30bf216b1f7e4576964aa68d51/scripts/utilities/rollUtils.mjs#L404)

## Type Declaration

### addToRoll

> **addToRoll**: (`roll`, `formula`, `options?`) => `Promise`\<`Roll`\>

Append a formula to an existing roll, preserving the original roll data.

#### Parameters

##### roll

`Roll`

Roll to work with.

##### formula

`string` \| `number`

Formula to roll.

##### options?

Additional options.

###### rollData?

`object`

Roll data for the appended formula.

#### Returns

`Promise`\<`Roll`\>

### contestedRoll

> **contestedRoll**: (`params`) => `Promise`\<`number` \| `undefined`\>

Returns a number representing the target's roll total subtracted from the source's roll total, or undefined for actorless tokens and invalid abilities.

#### Parameters

##### params

Contest settings.

###### flavor

`string`

Text for the results chat card.

###### message

`boolean`

Display results in a chat card.

###### sourceAbilities

`string`[]

Abilities or skills the source may use; the best is chosen.

###### sourceRollType

`"abil"` \| `"save"` \| `"test"` \| `"skill"`

Kind of roll the source makes.

###### sourceToken

`TokenDocument`

Token making the contest.

###### targetAbilities

`string`[]

Abilities or skills the target may use; the best is chosen.

###### targetRollType

`"abil"` \| `"save"` \| `"test"` \| `"skill"`

Kind of roll the target makes.

###### targetToken

`TokenDocument`

Token opposing it.

#### Returns

`Promise`\<`number` \| `undefined`\>

### damageRoll

> **damageRoll**: (`formula`, `document`, `options?`, `evaluateOptions?`) => `Promise`\<`DamageRoll`\>

Roll damage from a formula, using a document for roll data.

#### Parameters

##### formula

`string` \| `number`

Damage formula to roll.

##### document

`Document`

Document supplying roll data, usually an item or activity. An active effect will provide parent data, with effect origin data under `@effect.source`.

##### options?

Additional options.

###### configured?

`boolean`

Formula is already crit-scaled; skip configuration.

###### critOptions?

\{ `bonusDamage?`: `string`; `bonusDice?`: `number`; `multiplier?`: `number`; `multiplyNumeric?`: `boolean`; `powerfulCritical?`: `boolean`; \} = `{}`

Critical handling, matching dnd5e's DamageRoll critical config.

###### critOptions.bonusDamage?

`string`

Formula added on a critical hit.

###### critOptions.bonusDice?

`number`

Extra dice added on a critical hit.

###### critOptions.multiplier?

`number`

How many times the dice are multiplied.

###### critOptions.multiplyNumeric?

`boolean`

Also multiply flat terms.

###### critOptions.powerfulCritical?

`boolean`

Maximize the extra dice.

###### flavor?

`string`

Flavour shown on the roll.

###### isCritical?

`boolean`

Roll this as a critical hit.

###### properties?

`string`[]

Item properties carried onto the roll.

###### type?

`string`

Damage type.

###### workflow?

`any`

Add workflow data for formula evaluation.

##### evaluateOptions?

Evaluation options, such as maximize and minimize.

###### maximize?

`boolean`

Take the highest result on every die.

###### minimize?

`boolean`

Take the lowest result on every die.

#### Returns

`Promise`\<`DamageRoll`\>

The evaluated roll.

### getChangedDamageRoll

> **getChangedDamageRoll**: (`origRoll`, `newType`) => `Promise`\<`DamageRoll`\>

Rebuild a damage roll with every flavoured term retyped.

#### Parameters

##### origRoll

`DamageRoll`

Roll to rebuild.

##### newType

`string`

A key of CONFIG.DND5E.damageTypes.

#### Returns

`Promise`\<`DamageRoll`\>

### getCriticalFormula

> **getCriticalFormula**: (`formula`, `document`, `options?`) => `string`

The formula this damage would use on a critical hit.

#### Parameters

##### formula

`string`

Formula to roll.

##### document

`Document`

Document supplying roll data. An active effect will provide parent data, with effect origin data under `@effect.source`.

##### options?

###### bonusDamage?

`string`

Formula added on a critical hit.

###### bonusDice?

`number`

Extra dice added on a critical hit.

###### multiplier?

`number` = `2`

How many times the dice are multiplied.

###### multiplyNumeric?

`boolean`

Also multiply flat terms.

###### powerfulCritical?

`boolean`

Maximize the extra dice.

###### workflow?

`any`

Add workflow data for formula evaluation.

#### Returns

`string`

### getRollsTotal

> **getRollsTotal**: (`rolls`) => `number`

Add up the totals of several rolls.

#### Parameters

##### rolls

`Roll`[]

Rolls to work with.

#### Returns

`number`

### hasDuplicateDie

> **hasDuplicateDie**: (`rolls`) => `boolean`

Whether any die result is repeated across the given rolls.

#### Parameters

##### rolls

`Roll`[]

Rolls to work with.

#### Returns

`boolean`

### maximizeRoll

> **maximizeRoll**: (`roll`) => `Promise`\<`Roll`\>

Re-evaluate a roll with every die at its highest result.

#### Parameters

##### roll

`Roll`

Roll to maximize.

#### Returns

`Promise`\<`Roll`\>

A new evaluated roll of the same class.

### replaceD20

> **replaceD20**: (`roll`, `number`) => `Roll`

Set the active result of the first d20 in roll to a number, counted as a natural result so a 20 still crits.

#### Parameters

##### roll

`Roll`

Roll to work with.

##### number

`number`

Result the d20 shows.

#### Returns

`Roll`

### replaceRollShowDiscarded

> **replaceRollShowDiscarded**: (`roll`, `newRoll`) => `Roll`

Discard all terms in roll. Use the terms and total from newRoll.

#### Parameters

##### roll

`Roll`

Roll to work with.

##### newRoll

`Roll`

Roll whose results replace the original.

#### Returns

`Roll`

### requestRoll

> **requestRoll**: (`actor`, `request`, `ability`, `token?`) => `Promise`\<`D20Roll`\>

Note - tools will roll '-1' if the associated item is not present on the character sheet.

#### Parameters

##### actor

`any`

##### request

`"abil"` \| `"check"` \| `"save"` \| `"test"` \| `"skill"` \| `"tool"` \| `"deathSave"`

Kind of roll to request.

##### ability

`string`

Use an ability, skill, or tool abbreviation.

##### token?

Actor the roll is requested from.

###### advantage?

`boolean`

###### disadvantage?

`boolean`

###### fast?

`boolean`

###### message?

`boolean` = `true`

###### mode?

`"blind"` \| `"gm"` \| `"ic"` \| `"public"` \| `"self"` = `'public'`

###### rollDC?

`number`

#### Returns

`Promise`\<`D20Roll`\>

### rerollDice

> **rerollDice**: (`rolls`, `resultKeys`, `keep?`) => `Promise`\<`Roll`[]\>

Reroll terms selected by `dialogUtils.selectDie`. Replace the roll, keep the highest, or take the lowest.

#### Parameters

##### rolls

`Roll`[]

##### resultKeys

`string`[]

A set of selected roll results from `dialogUtils.selectDie`.

##### keep?

`"highest"` \| `"lowest"` \| `"replace"`

Replacement mode for rerolled terms. Default is `replace`.

#### Returns

`Promise`\<`Roll`[]\>

The provided rolls, modified in place.

### resolveManualRolls

> **resolveManualRolls**: (`rolls`, `actor`, `label`, `options?`) => `Promise`\<`Roll`[]\>

Replace rolls with manually entered results when manual rolls are enabled for the actor.

#### Parameters

##### rolls

`Roll`[]

Rolls to work with.

##### actor

`Actor`

Actor the rolls belong to.

##### label

`string`

Shown as the heading of the manual roll prompt.

##### options?

Additional options.

###### rollClass?

`any` = `CONFIG.Dice.DamageRoll`

Roll class the manual rolls are rebuilt as.

#### Returns

`Promise`\<`Roll`[]\>

### rollDice

> **rollDice**: (`formula`, `options?`) => `Promise`\<`Roll`\>

Roll a formula, optionally posting it to chat.

#### Parameters

##### formula

`string`

Formula to roll.

##### options?

Additional options.

###### document?

`any`

Document supplying roll data. An active effect will provide parent data, with effect origin data under `@effect.source`.

###### flavor?

`string`

Flavour text for the chat card.

###### manual?

`boolean` = `false`

Prompt for a manually entered result when manual rolls are enabled.

###### message?

`boolean`

Post the roll to chat.

###### mode?

`"blind"` \| `"gm"` \| `"ic"` \| `"public"` \| `"self"` = `'public'`

Roll visibility mode.

###### options?

`EvaluateOptions` = `{}`

Evaluation options.

###### speaker?

`object`

Chat speaker data for the card.

###### workflow?

`any`

Add workflow data for formula evaluation.

#### Returns

`Promise`\<`Roll`\>

### rollDiceSync

> **rollDiceSync**: (`formula`, `options?`) => `Roll`

Roll a formula synchronously, for data preparation and other places that cannot await.

#### Parameters

##### formula

`string`

Formula to roll.

##### options?

Additional options.

###### document?

`any`

Document supplying roll data. An active effect will provide parent data, with effect origin data under `@effect.source`.

###### options?

`EvaluateOptions` & `object` = `{}`

###### workflow?

`any`

Add workflow data for formula evaluation.

#### Returns

`Roll`

### setTotalWithBonus

> **setTotalWithBonus**: (`roll`, `total`) => `Roll`

Discards rolled terms and brings the total to the given value by adding a bonus.

#### Parameters

##### roll

`Roll`

An evaluated roll.

##### total

`number`

Total to force the roll to.

#### Returns

`Roll`

### shouldFastForward

> **shouldFastForward**: (`rollType`, `user`) => `boolean`

Whether midi's settings skip the roll dialog for this user.

#### Parameters

##### rollType

`"damage"` \| `"attack"` \| `"check"` \| `"save"` \| `"skill"` \| `"tool"`

Kind of roll being made.

##### user?

`User` = `game.user`

User the roll belongs to.

#### Returns

`boolean`

### simplify

> **simplify**: (`roll`) => `Roll`

Replaces deterministic parenthetical terms with their result, e.g. `(1+1)d6 -> 2d6`

#### Parameters

##### roll

`Roll`

An unevaluated roll.

#### Returns

`Roll`
