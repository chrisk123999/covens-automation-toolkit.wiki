[CAT API](../wiki/API) / rollUtils

# rollUtils

Dice rolls, changes to rolls that have already been made, and roll requests sent to another actor's owner.

## Interfaces

### [DamageOptions](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/rollUtils.mjs#L10)

#### Properties

##### [critOptions?](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/rollUtils.mjs#L15)

```ts
critOptions?: any;
```

Critical hit handling.

##### [flavor?](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/rollUtils.mjs#L11)

```ts
flavor?: string;
```

Flavor text shown on the roll.

##### [isCritical?](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/rollUtils.mjs#L12)

```ts
isCritical?: boolean;
```

Treat the roll as critical by applying `CritOptions`.

##### [properties?](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/rollUtils.mjs#L13)

```ts
properties?: string[];
```

Mark relevant properties, such as 'mwak', 'mgc', 'sil'.

##### [type?](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/rollUtils.mjs#L14)

```ts
type?: string;
```

Damage type, a key of `CONFIG.DND5E.damageTypes`.

***

### [EvaluateOptions](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/rollUtils.mjs#L19)

#### Properties

##### [maximize?](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/rollUtils.mjs#L20)

```ts
maximize?: boolean;
```

Take the highest result on every die.

##### [minimize?](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/rollUtils.mjs#L21)

```ts
minimize?: boolean;
```

Take the lowest result on every die.

## Functions

### [addToRoll()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/rollUtils.mjs#L200)

```ts
function addToRoll(
   roll: Roll, 
   formula: string | number, 
   options?: object
): Promise<Roll>;
```

Roll a formula and add it to an evaluated roll with midi-qol's `addRollToAsync`. The result keeps the original roll's
data.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `roll` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html) | Evaluated roll to add to. |
| `formula` | `string` \| `number` | Formula to add. |
| `options?` | \{ `rollData?`: `object`; \} | Additional options. |
| `options.rollData?` | `object` | Roll data for the added formula. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)\>. A new combined roll.

#### Example

```ts
const newRoll = await rollUtils.addToRoll(workflow.attackRoll, '1d4', {rollData: actor.getRollData()});
```

***

### [contestedRoll()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/rollUtils.mjs#L392)

```ts
function contestedRoll(params: object): Promise<number | undefined>;
```

Run a contested roll between two tokens through midi-qol. Each side rolls with its best ability, save or skill from
the choices given. Returns the source's total minus the target's, or undefined when either token has no actor.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `params` | \{ `flavor`: `string`; `message`: `boolean`; `sourceAbilities`: `string`[]; `sourceRollType`: `"abil"` \| `"save"` \| `"test"` \| `"skill"`; `sourceToken`: [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html); `targetAbilities`: `string`[]; `targetRollType`: `"abil"` \| `"save"` \| `"test"` \| `"skill"`; `targetToken`: [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html); \} | Contest settings. |
| `params.flavor` | `string` | Text for the results chat card. |
| `params.message` | `boolean` | Display results in a chat card. |
| `params.sourceAbilities` | `string`[] | Abilities or skills the source may use. The best is chosen. |
| `params.sourceRollType` | `"abil"` \| `"save"` \| `"test"` \| `"skill"` | Kind of roll the source makes. |
| `params.sourceToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token making the contest. |
| `params.targetAbilities` | `string`[] | Abilities or skills the target may use. The best is chosen. |
| `params.targetRollType` | `"abil"` \| `"save"` \| `"test"` \| `"skill"` | Kind of roll the target makes. |
| `params.targetToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token opposing it. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`number` \| `undefined`\>

#### Example

```ts
const result = await rollUtils.contestedRoll({
    sourceToken: workflow.token.document, targetToken: target.document, sourceRollType: 'skill', targetRollType: 'skill',
    sourceAbilities: ['ath'], targetAbilities: ['ath', 'acr'], message: true, flavor: item.name
});
if (result > 0) await effectUtils.createEffects(target.actor, [effectData]);
```

***

### [damageRoll()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/rollUtils.mjs#L166)

```ts
function damageRoll(
   formula: string | number, 
   document: Document, 
   options?: object, 
   evaluateOptions?: object
): Promise<DamageRoll>;
```

Roll damage from a formula as the system's damage roll, with roll data from [dataUtils.getFormulaData](../wiki/dataUtils#getformuladata). Nothing
is posted to chat.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `formula` | `string` \| `number` | Damage formula to roll. |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document supplying roll data, usually an item or activity. An active effect provides its parent's data, with its origin's data under `@effect.source`. |
| `options?` | \{ `configured?`: `boolean`; `critOptions?`: \{ `bonusDamage?`: `string`; `bonusDice?`: `number`; `multiplier?`: `number`; `multiplyNumeric?`: `boolean`; `powerfulCritical?`: `boolean`; \}; `flavor?`: `string`; `isCritical?`: `boolean`; `properties?`: `string`[]; `type?`: `string`; `workflow?`: `Workflow`; \} | Additional options. |
| `options.configured?` | `boolean` | The formula is already crit-scaled, so skip configuration. |
| `options.critOptions?` | \{ `bonusDamage?`: `string`; `bonusDice?`: `number`; `multiplier?`: `number`; `multiplyNumeric?`: `boolean`; `powerfulCritical?`: `boolean`; \} | Critical handling, matching the system's damage roll critical config. |
| `options.critOptions.bonusDamage?` | `string` | Formula added on a critical hit. |
| `options.critOptions.bonusDice?` | `number` | Extra dice added on a critical hit. |
| `options.critOptions.multiplier?` | `number` | How many times the dice are multiplied. Defaults to `2`. |
| `options.critOptions.multiplyNumeric?` | `boolean` | Also multiply flat terms. |
| `options.critOptions.powerfulCritical?` | `boolean` | Maximize the extra dice. |
| `options.flavor?` | `string` | Flavor shown on the roll. |
| `options.isCritical?` | `boolean` | Roll this as a critical hit. |
| `options.properties?` | `string`[] | Item properties carried onto the roll. |
| `options.type?` | `string` | Damage type. |
| `options.workflow?` | `Workflow` | Adds workflow data to the roll data. |
| `evaluateOptions?` | \{ `maximize?`: `boolean`; `minimize?`: `boolean`; \} | Evaluation options. |
| `evaluateOptions.maximize?` | `boolean` | Take the highest result on every die. |
| `evaluateOptions.minimize?` | `boolean` | Take the lowest result on every die. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`DamageRoll`](https://github.com/foundryvtt/dnd5e/blob/master/module/dice/damage-roll.mjs)\>. The evaluated roll.

#### Example

```ts
const roll = await rollUtils.damageRoll('2d6', workflow.activity, {type: 'fire', isCritical: workflow.isCritical});
```

***

### [getChangedDamageRoll()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/rollUtils.mjs#L181)

```ts
function getChangedDamageRoll(origRoll: DamageRoll, newType: string): Promise<DamageRoll>;
```

Copy an evaluated damage roll with a different damage type. Every term with a flavor gets the new type, and the
roll's `type` option changes. The dice results and total are kept.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `origRoll` | [`DamageRoll`](https://github.com/foundryvtt/dnd5e/blob/master/module/dice/damage-roll.mjs) | Roll to copy. |
| `newType` | `string` | A key of `CONFIG.DND5E.damageTypes`. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`DamageRoll`](https://github.com/foundryvtt/dnd5e/blob/master/module/dice/damage-roll.mjs)\>

#### Example

```ts
workflow.damageRolls[0] = await rollUtils.getChangedDamageRoll(workflow.damageRolls[0], 'radiant');
```

***

### [getCriticalFormula()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/rollUtils.mjs#L135)

```ts
function getCriticalFormula(
   formula: string, 
   document: Document, 
   options?: object
): string;
```

The formula a damage roll would use on a critical hit, built by the system's damage roll. Nothing is rolled.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `formula` | `string` | Damage formula. |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document supplying roll data. An active effect provides its parent's data, with its origin's data under `@effect.source`. |
| `options?` | \{ `bonusDamage?`: `string`; `bonusDice?`: `number`; `multiplier?`: `number`; `multiplyNumeric?`: `boolean`; `powerfulCritical?`: `boolean`; `workflow?`: `Workflow`; \} | Additional options. |
| `options.bonusDamage?` | `string` | Formula added on a critical hit. |
| `options.bonusDice?` | `number` | Extra dice added on a critical hit. |
| `options.multiplier?` | `number` | How many times the dice are multiplied. Defaults to `2`. |
| `options.multiplyNumeric?` | `boolean` | Also multiply flat terms. |
| `options.powerfulCritical?` | `boolean` | Maximize the extra dice. |
| `options.workflow?` | `Workflow` | Adds workflow data to the roll data. |

**Returns:** `string`

#### Example

```ts
rollUtils.getCriticalFormula('1d8 + 3', item); // '2d8 + 3'
```

***

### [getRollsTotal()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/rollUtils.mjs#L115)

```ts
function getRollsTotal(rolls: Roll[]): number;
```

Add up the totals of several rolls.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `rolls` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)[] | Evaluated rolls. |

**Returns:** `number`

#### Example

```ts
const damage = rollUtils.getRollsTotal(workflow.damageRolls);
```

***

### [hasDuplicateDie()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/rollUtils.mjs#L212)

```ts
function hasDuplicateDie(rolls: Roll[]): boolean;
```

Whether any active die result appears more than once across the given rolls.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `rolls` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)[] | Evaluated rolls. |

**Returns:** `boolean`

#### Example

```ts
const doubles = rollUtils.hasDuplicateDie(workflow.damageRolls);
```

***

### [maximizeRoll()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/rollUtils.mjs#L105)

```ts
function maximizeRoll(roll: Roll): Promise<Roll>;
```

Roll the same formula again with every die at its highest result. The original roll is not changed.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `roll` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html) | Roll to copy. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)\>. A new evaluated roll of the same class.

#### Example

```ts
const maxRoll = await rollUtils.maximizeRoll(workflow.damageRolls[0]);
```

***

### [replaceD20()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/rollUtils.mjs#L260)

```ts
function replaceD20(roll: Roll, number: number): Roll;
```

Set the active result of the first d20 in a roll to a number and recalculate the total. The result counts as natural,
so a 20 still crits. Changes `roll` in place, and does nothing when the roll has no d20.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `roll` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html) | Evaluated roll to change. |
| `number` | `number` | Result the d20 shows. |

**Returns:** [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html). The same roll.

#### Example

```ts
rollUtils.replaceD20(workflow.attackRoll, 20);
```

***

### [replaceRollShowDiscarded()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/rollUtils.mjs#L235)

```ts
function replaceRollShowDiscarded(roll: Roll, newRoll: Roll): Roll;
```

Replace a roll's result with another roll's, keeping the old dice visible as discarded. The new roll's terms are
appended, and the formula and total are taken from it. Changes `roll` in place.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `roll` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html) | Evaluated roll to change. |
| `newRoll` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html) | Evaluated roll whose results replace the original. |

**Returns:** [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html). The same roll.

#### Example

```ts
const newRoll = await rollUtils.rollDice(workflow.attackRoll.formula, {document: workflow.activity});
rollUtils.replaceRollShowDiscarded(workflow.attackRoll, newRoll);
```

***

### [requestRoll()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/rollUtils.mjs#L334)

```ts
function requestRoll(
   actor: Actor, 
   request: "abil" | "check" | "save" | "test" | "skill" | "tool" | "deathSave", 
   ability: string, 
   options?: object
): Promise<
  | D20Roll
| undefined>;
```

Ask an actor's owner to make an ability check, save, skill check, tool check or death save, through midi-qol. The
request goes to the active player who owns the actor, or to the GM. A tool check rolls `-1` when the actor doesn't
have the tool.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor making the roll. |
| `request` | `"abil"` \| `"check"` \| `"save"` \| `"test"` \| `"skill"` \| `"tool"` \| `"deathSave"` | Kind of roll. `abil` and `test` are ability checks. |
| `ability` | `string` | Ability, skill or tool key. |
| `options?` | \{ `advantage?`: `boolean`; `disadvantage?`: `boolean`; `fast?`: `boolean`; `message?`: `boolean`; `mode?`: `"public"` \| `"self"` \| `"gm"` \| `"blind"` \| `"ic"`; `rollDC?`: `number`; \} | Additional options. |
| `options.advantage?` | `boolean` | Roll with advantage. |
| `options.disadvantage?` | `boolean` | Roll with disadvantage. |
| `options.fast?` | `boolean` | Skip the roll dialog. Defaults to the owner's midi-qol fast forward setting, from [shouldFastForward](../wiki/rollUtils#shouldfastforward). |
| `options.message?` | `boolean` | Create a chat card. Defaults to `true`. |
| `options.mode?` | `"public"` \| `"self"` \| `"gm"` \| `"blind"` \| `"ic"` | Roll visibility mode. Defaults to `public`. |
| `options.rollDC?` | `number` | DC the roll is checked against. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`D20Roll`](https://github.com/foundryvtt/dnd5e/blob/master/module/dice/d20-roll.mjs) \| `undefined`\>. Undefined when no roll comes back.

#### Example

```ts
const roll = await rollUtils.requestRoll(target.actor, 'save', 'dex', {rollDC: 15});
if (roll?.total >= 15) return;
```

***

### [rerollDice()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/rollUtils.mjs#L460)

```ts
function rerollDice(
   rolls: Roll[], 
   resultKeys: string[], 
   keep?: "highest" | "lowest" | "replace"
): Promise<Roll[]>;
```

Reroll the dice picked with [dialogUtils.selectDie](../wiki/dialogUtils#selectdie) and recalculate the totals. The new result replaces the old
one, or the higher or lower of the two is kept.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `rolls` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)[] | Evaluated rolls the dice were picked from. |
| `resultKeys` | `string`[] | Selected dice, as returned by [dialogUtils.selectDie](../wiki/dialogUtils#selectdie). |
| `keep?` | `"highest"` \| `"lowest"` \| `"replace"` | Which result to keep. Defaults to `replace`. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)[]\>. The provided rolls, modified in place.

#### Example

```ts
const selection = await dialogUtils.selectDie(workflow.damageRolls, item.name, content);
if (selection?.length) await rollUtils.rerollDice(workflow.damageRolls, selection, 'highest');
```

***

### [resolveManualRolls()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/rollUtils.mjs#L55)

```ts
function resolveManualRolls(
   rolls: Roll[], 
   actor: Actor, 
   label: string, 
   options?: object
): Promise<Roll[]>;
```

Prompt the current user to enter roll results by hand, when CAT's manual rolls settings apply to this user and actor.
Otherwise the rolls are returned unchanged. Rolls with `options.cat.noManualRoll` are never prompted.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `rolls` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)[] | Unevaluated rolls. |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor the rolls belong to. |
| `label` | `string` | Heading of the manual roll prompt. |
| `options?` | \{ `rollClass?`: *typeof* [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html); \} | Additional options. |
| `options.rollClass?` | *typeof* [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html) | Roll class the prompted rolls are rebuilt as. Defaults to the system's damage roll. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)[]\>. The original rolls, or new rolls with the prompted ones
                                                       evaluated.

#### Example

```ts
const rolls = await rollUtils.resolveManualRolls([roll], actor, item.name);
```

***

### [rollDice()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/rollUtils.mjs#L85)

```ts
function rollDice(formula: string, options?: object): Promise<
  | Roll
  | {
  message: ChatMessage;
  roll: Roll;
}>;
```

Roll a formula, with roll data from [dataUtils.getFormulaData](../wiki/dataUtils#getformuladata). With `message` set, the roll is posted to chat
and the result is an object holding both the message and the roll.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `formula` | `string` | Formula to roll. |
| `options?` | \{ `document?`: [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html); `flavor?`: `string`; `manual?`: `boolean`; `message?`: `boolean`; `mode?`: `"public"` \| `"self"` \| `"gm"` \| `"blind"` \| `"ic"`; `options?`: [`EvaluateOptions`](../wiki/rollUtils#evaluateoptions); `speaker?`: `object`; `workflow?`: `Workflow`; \} | Additional options. |
| `options.document?` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document supplying roll data. An active effect provides its parent's data, with its origin's data under `@effect.source`. |
| `options.flavor?` | `string` | Flavor text for the chat card and the manual roll prompt. |
| `options.manual?` | `boolean` | Prompt for a hand-entered result through [resolveManualRolls](../wiki/rollUtils#resolvemanualrolls). |
| `options.message?` | `boolean` | Post the roll to chat. |
| `options.mode?` | `"public"` \| `"self"` \| `"gm"` \| `"blind"` \| `"ic"` | Visibility of the chat card. Defaults to `public`. |
| `options.options?` | [`EvaluateOptions`](../wiki/rollUtils#evaluateoptions) | Evaluation options. |
| `options.speaker?` | `object` | Chat speaker data for the card. |
| `options.workflow?` | `Workflow` | Adds workflow data to the roll data. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html) \| \{
  `message`: [`ChatMessage`](https://foundryvtt.com/api/v14/classes/foundry.documents.ChatMessage.html);
  `roll`: [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html);
\}\>

#### Example

```ts
const roll = await rollUtils.rollDice('1d8 + @mod', {document: item});
const {roll: d4} = await rollUtils.rollDice('1d4', {document: actor, message: true, flavor: item.name});
```

***

### [rollDiceSync()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/rollUtils.mjs#L38)

```ts
function rollDiceSync(formula: string, options?: object): Roll;
```

Roll a formula synchronously, for data preparation and other places that cannot await. Roll data comes from
[dataUtils.getFormulaData](../wiki/dataUtils#getformuladata). Dice are rolled unless `strict` is set, which throws on them instead.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `formula` | `string` | Formula to roll. |
| `options?` | \{ `document?`: [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html); `options?`: [`EvaluateOptions`](../wiki/rollUtils#evaluateoptions) & `object`; `workflow?`: `Workflow`; \} | Additional options. |
| `options.document?` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document supplying roll data. An active effect provides its parent's data, with its origin's data under `@effect.source`. |
| `options.options?` | [`EvaluateOptions`](../wiki/rollUtils#evaluateoptions) & `object` | Roll evaluation options. |
| `options.workflow?` | `Workflow` | Adds workflow data to the roll data. |

**Returns:** [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html). The evaluated roll.

#### Example

```ts
const bonus = rollUtils.rollDiceSync('@prof', {document: actor}).total;
```

***

### [setTotalWithBonus()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/rollUtils.mjs#L277)

```ts
function setTotalWithBonus(roll: Roll, total: number): Roll;
```

Force a roll's total by discarding every die result and adding a flat bonus that covers the difference. Flat terms
stay counted. Changes `roll` in place.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `roll` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html) | Evaluated roll to change. |
| `total` | `number` | Total to force the roll to. |

**Returns:** [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html). The same roll.

#### Example

```ts
rollUtils.setTotalWithBonus(workflow.damageRolls[0], 12);
```

***

### [shouldFastForward()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/rollUtils.mjs#L419)

```ts
function shouldFastForward(rollType: "check" | "save" | "skill" | "tool" | "attack" | "damage", user?: User): boolean;
```

Whether midi-qol's fast forward settings skip the roll dialog for this kind of roll. GMs use the GM setting and
players use the player setting.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `rollType` | `"check"` \| `"save"` \| `"skill"` \| `"tool"` \| `"attack"` \| `"damage"` | `undefined` | Kind of roll being made. |
| `user?` | [`User`](https://foundryvtt.com/api/v14/classes/foundry.documents.User.html) | `game.user` | User making the roll. Defaults to the current user. |

**Returns:** `boolean`

#### Example

```ts
const fast = rollUtils.shouldFastForward('save', queryUtils.firstOwner(target.actor));
```

***

### [simplify()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/rollUtils.mjs#L431)

```ts
function simplify(roll: Roll): Roll;
```

Replace deterministic dice counts with their result, such as `(1+1)d6` to `2d6`.
An evaluated roll is returned unchanged.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `roll` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html) | An unevaluated roll. |

**Returns:** [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html). The roll cloned with a simplified formula.

#### Example

```ts
rollUtils.simplify(new Roll('(1+1)d6')).formula; // '2d6'
```
