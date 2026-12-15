[CAT API](../wiki/API) / workflowUtils

# workflowUtils

Midi-qol workflows (`MidiQOL.Workflow`): using items and activities through midi, and changing a workflow's targets,
rolls and damage while it runs.

## Interfaces

### [HitData](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/events/workflow.mjs#L81)

#### Properties

##### [ac](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/events/workflow.mjs#L84)

```ts
ac: number;
```

##### [hitOverriden](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/events/workflow.mjs#L83)

```ts
hitOverriden: boolean;
```

##### [isHit](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/events/workflow.mjs#L85)

```ts
isHit: boolean;
```

##### [isHitEC](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/events/workflow.mjs#L86)

```ts
isHitEC: boolean;
```

##### [target](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/events/workflow.mjs#L82)

```ts
target: TokenDocument;
```

## Functions

### [addAttackRollPart()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L761)

```ts
function addAttackRollPart(workflow: object | Workflow, formula: string | number): void;
```

Queue a part for the workflow's attack roll formula, applied when the attack is rolled. Use before the attack roll;
[bonusAttack](../wiki/workflowUtils#bonusattack) changes a roll already made.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `object` \| `Workflow` | Workflow in progress, or an options object for a synthetic roll. |
| `formula` | `string` \| `number` | Formula to add, such as `'-1d4'`. |

**Returns:** `void`

#### Example

```ts
workflowUtils.addAttackRollPart(workflow, '-1d4');
```

***

### [addMacroConditions()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L592)

```ts
function addMacroConditions(workflow: object | Workflow, conditions: string | string[]): void;
```

Flag conditions a macro may apply during the workflow. CAT reads the flags for condition resistance and
vulnerability. Adds to any conditions already flagged.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `object` \| `Workflow` | Workflow in progress, or an options object for a synthetic roll. |
| `conditions` | `string` \| `string`[] | Condition ids to flag. |

**Returns:** `void`

#### Example

```ts
workflowUtils.addMacroConditions(workflow, ['prone', 'restrained']);
```

***

### [addTargetAC()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L875)

```ts
function addTargetAC(
   workflow: Workflow, 
   actor: Actor5e, 
   amount: number
): void;
```

Raise a target's AC against the workflow's attack only, by editing the AC stored on the usage card's targets in
memory. Use before midi checks hits. Does nothing when the card has no AC for that actor.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Targeted actor. |
| `amount` | `number` | AC to add. Negative to lower it. |

**Returns:** `void`

#### Example

```ts
workflowUtils.addTargetAC(workflow, target.actor, 5);
```

***

### [applyDamage()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L947)

```ts
function applyDamage(
   tokens: 
  | TokenDocument[]
  | Set<TokenDocument>, 
   value: number, 
   damageType: string, 
   options?: object
): Promise<string[]>;
```

Apply a flat amount of damage to tokens through `MidiQOL.applyTokenDamage`, without a workflow or roll.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `tokens` | \| [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] \| [`Set`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)\<[`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)\> | Tokens taking the damage. |
| `value` | `number` | Damage to apply. |
| `damageType` | `string` | Damage type to apply it as. |
| `options?` | \{ `properties?`: `string`[]; \} | Additional options. |
| `options.properties?` | `string`[] | Damage properties, such as `mgc`. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`[]\>. ChatMessage uuids.

#### Example

```ts
await workflowUtils.applyDamage([target.document], 10, 'bludgeoning');
```

***

### [applyWorkflowDamage()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L911)

```ts
function applyWorkflowDamage(
   sourceToken: TokenDocument, 
   damageRoll: Roll, 
   damageType: string, 
   targets: 
  | TokenDocument[]
  | Set<TokenDocument>, 
   options?: object
): DamageOnlyWorkflow;
```

Apply an evaluated roll as damage from a token through a midi `DamageOnlyWorkflow`, outside any item use.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `sourceToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token dealing the damage. |
| `damageRoll` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html) | Evaluated roll to apply. Its total is the damage. |
| `damageType` | `string` | Damage type to apply it as. |
| `targets` | \| [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] \| [`Set`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)\<[`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)\> | Tokens taking the damage. |
| `options?` | \{ `flavor?`: `string`; `itemCardUuid?`: `string`; `sourceItem?`: [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs); \} | Additional options. |
| `options.flavor?` | `string` | Flavor text for the chat card. |
| `options.itemCardUuid?` | `string` | Chat card to add the damage to. Defaults to `'new'`, which posts a fresh card. |
| `options.sourceItem?` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item whose name, image and type the card shows. |

**Returns:** `DamageOnlyWorkflow`

#### Example

```ts
const roll = await new CONFIG.Dice.DamageRoll('2d6', {}, {type: 'fire'}).evaluate();
workflowUtils.applyWorkflowDamage(token, roll, 'fire', [target.document], {sourceItem: item});
```

***

### [bonusAC()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L1110)

```ts
function bonusAC(
   workflow: Workflow, 
   hitData: HitData, 
   value: number, 
   attribution?: object
): void;
```

Change a target's AC against the attack, with an optional icon on the chat card. Use only in the `bonusAC` or
`changeHit` macro passes. No icon is added when no `document`, `icon`, `img` or `tooltip` is given; a tooltip alone
gets a bolt icon.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |
| `hitData` | [`HitData`](../wiki/workflowUtils#hitdata) | Hit data for one target, from the `bonusAC` or `changeHit` macro pass. |
| `value` | `number` | Amount added to the target's AC. Negative to lower it. |
| `attribution?` | \{ `document?`: [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html); `icon?`: `string`; `img?`: `string`; `tooltip?`: `string`; \} | Chat card attribution. |
| `attribution.document?` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Supplies `img` and a tooltip of its name and the bonus, unless those are given. |
| `attribution.icon?` | `string` | CSS class of a Font Awesome icon. |
| `attribution.img?` | `string` | Image path for the icon. |
| `attribution.tooltip?` | `string` | Localized tooltip on the icon. |

**Returns:** `void`

#### Example

```ts
workflowUtils.bonusAC(workflow, hitData, 5, {document: item});
```

***

### [bonusAttack()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L749)

```ts
function bonusAttack(workflow: Workflow, formula: string | number): Promise<void>;
```

Add a formula to the workflow's attack roll after it has been rolled, through [rollUtils.addToRoll](../wiki/rollUtils#addtoroll). Any dice
in the formula are rolled.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |
| `formula` | `string` \| `number` | Formula to add, using the activity's roll data. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

#### Example

```ts
await workflowUtils.bonusAttack(workflow, '1d4');
```

***

### [bonusDamage()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L663)

```ts
function bonusDamage(
   workflow: Workflow, 
   formula: string | number, 
   options?: object
): Promise<void>;
```

Roll an extra damage roll and append it to the workflow's damage rolls. Use after the workflow's damage has been
rolled. On a critical hit the formula is made critical with [rollUtils.getCriticalFormula](../wiki/rollUtils#getcriticalformula) unless `ignoreCrit`
is set.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |
| `formula` | `string` \| `number` | Formula to roll, using the activity's roll data. |
| `options?` | \{ `damageType?`: `string`; `ignoreCrit?`: `boolean`; `source?`: `string`; \} | Additional options. |
| `options.damageType?` | `string` | Damage type of the roll. Defaults to the workflow's default damage type. |
| `options.ignoreCrit?` | `boolean` | Skip the critical formula on a critical hit. |
| `options.source?` | `string` | What granted this damage, shown as attribution on manual rolls. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

#### Example

```ts
await workflowUtils.bonusDamage(workflow, '2d8', {damageType: 'radiant', source: item.name});
```

***

### [changeHit()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L1143)

```ts
function changeHit(
   workflow: Workflow, 
   hitData: HitData, 
   value: boolean, 
   attribution?: object
): void;
```

Force the attack to hit or miss a target, with an optional icon on the chat card. Use only in the `bonusAC` or
`changeHit` macro passes. No icon is added when no `document`, `icon`, `img` or `tooltip` is given; a tooltip alone
gets a bolt icon.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |
| `hitData` | [`HitData`](../wiki/workflowUtils#hitdata) | Hit data for one target, from the `bonusAC` or `changeHit` macro pass. |
| `value` | `boolean` | True for a hit, false for a miss. |
| `attribution?` | \{ `document?`: [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html); `icon?`: `string`; `img?`: `string`; `tooltip?`: `string`; \} | Chat card attribution. |
| `attribution.document?` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Supplies `img` and a tooltip of its name and the result, unless those are given. |
| `attribution.icon?` | `string` | CSS class of a Font Awesome icon. |
| `attribution.img?` | `string` | Image path for the icon. |
| `attribution.tooltip?` | `string` | Localized tooltip on the icon. |

**Returns:** `void`

#### Example

```ts
workflowUtils.changeHit(workflow, hitData, false, {document: item});
```

***

### [completeActivityUse()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L81)

```ts
function completeActivityUse(
   activity: Activity, 
   targets?: TokenDocument[], 
   options?: object
): Promise<Workflow | undefined>;
```

Use an activity through `MidiQOL.completeActivityUse` without the usage dialog. The roll runs as `userId`, or as the
actor's first active player owner with the GM as fallback. Unless `consumeResources` is given, every consumption
target is spent except combat-only ones outside combat; cast activities skip this default.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | `undefined` | Activity to use. |
| `targets?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] | `[]` | Tokens the use is aimed at. |
| `options?` | \{ `atLevel?`: `string` \| `number`; `autoDamage?`: `boolean`; `config?`: `object`; `consumeResources?`: `boolean` \| `number`[]; `dialog?`: `object`; `fast?`: `boolean`; `message?`: `object`; `options?`: `object`; `spellSlot?`: `boolean`; `userId?`: `string`; \} | `{}` | Additional options. |
| `options.atLevel?` | `string` \| `number` | `undefined` | Spell level or spell slot key to cast at. Ignored when the actor has no equivalent slot. |
| `options.autoDamage?` | `boolean` | `true` | Roll damage by midi's autoRollDamage setting, or on hit when that setting is off. Defaults to true. |
| `options.config?` | `object` | `{}` | Merged over the usage config. |
| `options.consumeResources?` | `boolean` \| `number`[] | `undefined` | `true` or `false` spends all or none of the activity's consumption. An array of indices spends only those consumption targets. |
| `options.dialog?` | `object` | `{}` | Usage dialog configuration. |
| `options.fast?` | `boolean` | `false` | Roll the attack automatically and skip the damage prompt. Defaults to false. |
| `options.message?` | `object` | `{}` | Chat message configuration. |
| `options.options?` | `object` | `{}` | Merged over midi's options. Its `asUser` is filled in when missing. |
| `options.spellSlot?` | `boolean` | `true` | Spend a spell slot. Defaults to true. |
| `options.userId?` | `string` | `undefined` | Id of the user the roll runs as. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`Workflow` \| `undefined`\>. Undefined when midi declines the use.

#### Example

```ts
const workflow = await workflowUtils.completeActivityUse(activity, [target.document], {consumeResources: false});
```

***

### [completeItemUse()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L238)

```ts
function completeItemUse(
   item: Item5e, 
   targets?: TokenDocument[], 
   options?: object
): Promise<Workflow | undefined>;
```

Use an item through `MidiQOL.completeItemUse` without the usage dialog. The roll runs as `userId`, or as the actor's
first active player owner with the GM as fallback.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | `undefined` | Item to use. |
| `targets?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] | `[]` | Tokens the use is aimed at. |
| `options?` | \{ `atLevel?`: `string` \| `number`; `autoDamage?`: `boolean`; `config?`: `object`; `consumeResources?`: `boolean`; `dialog?`: `object`; `fast?`: `boolean`; `message?`: `object`; `options?`: `object`; `spellSlot?`: `boolean`; `userId?`: `string`; \} | `{}` | Additional options. |
| `options.atLevel?` | `string` \| `number` | `undefined` | Spell level or spell slot key to cast at. Ignored when the actor has no equivalent slot.. |
| `options.autoDamage?` | `boolean` | `true` | Roll damage by midi's autoRollDamage setting, or on hit when that setting is off. Defaults to true. |
| `options.config?` | `object` | `{}` | Merged over the usage config. |
| `options.consumeResources?` | `boolean` | `true` | Spend the resources the activity consumes. Defaults to true. |
| `options.dialog?` | `object` | `{}` | Usage dialog configuration. |
| `options.fast?` | `boolean` | `false` | Roll the attack automatically and skip the damage prompt. Defaults to false. |
| `options.message?` | `object` | `{}` | Chat message configuration. |
| `options.options?` | `object` | `{}` | Merged over midi's options. Its `asUser` is filled in when missing. |
| `options.spellSlot?` | `boolean` | `true` | Spend a spell slot. Defaults to true. |
| `options.userId?` | `string` | `undefined` | Id of the user the roll runs as. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`Workflow` \| `undefined`\>. Undefined when midi declines the use.

#### Example

```ts
await workflowUtils.completeItemUse(item, [target.document], {consumeResources: false, spellSlot: false});
```

***

### [damageMultiplier()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L1201)

```ts
function damageMultiplier(ditem: object, damageTypes?: object[]): void;
```

Modify the damage item for a target by granting absorption, resistance, vulnerability, or immunity to the specified damage types.
Use in `damagePercentReductions` macro passes. Applies to the current workflow only. Skipped when a multiplier is already present or would be ignored.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `ditem` | `object` | `undefined` | Midi damage item. |
| `damageTypes?` | `object`[] | `[]` | - |

**Returns:** `void`

#### Example

```ts
workflowUtils.damageMultiplierThisRoll(ditem, [{type: 'fire', multiplier: 'resistance'}]);
```

***

### [dropToZero()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L957)

```ts
function dropToZero(tokens: 
  | TokenDocument[]
| Set<TokenDocument>): Promise<void>;
```

Drop tokens to 0 hit points by applying untyped damage equal to their current and temporary hit points.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `tokens` | \| [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] \| [`Set`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)\<[`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)\> | Tokens to drop. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

#### Example

```ts
await workflowUtils.dropToZero(workflow.failedSaves.documents);
```

***

### [expandAttackCriticalRange()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L891)

```ts
function expandAttackCriticalRange(workflow: object | Workflow, amount?: number): void;
```

Lower the critical threshold of the workflow's attack roll. Use before the attack is rolled. Repeated calls stack.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `workflow` | `object` \| `Workflow` | `undefined` | Workflow in progress, or an options object for a synthetic roll. |
| `amount?` | `number` | `1` | How far to lower the threshold. Defaults to 1. |

**Returns:** `void`

#### Example

```ts
// Crit on 19 or 20
workflowUtils.expandAttackCriticalRange(workflow);
```

***

### [getActionType()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L24)

```ts
function getActionType(workflow: Workflow): string | undefined;
```

The activity's action type for the workflow's attack mode, such as `mwak` or `rsak`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |

**Returns:** `string` \| `undefined`. Undefined when the workflow has no activity.

#### Example

```ts
if (workflowUtils.getActionType(workflow) !== 'mwak') return;
```

***

### [getCastLevel()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L688)

```ts
function getCastLevel(workflow: Workflow): number | undefined;
```

The spell level the workflow's item was cast at, from the workflow's cast data or the item's saved cast data. Returns
the higher of the cast level and the base level.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |

**Returns:** `number` \| `undefined`. Undefined when no cast data or cast level is available.

#### Example

```ts
const extraDice = workflowUtils.getCastLevel(workflow) - 1;
```

***

### [getConfigActivity()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L646)

```ts
function getConfigActivity(config: object): Promise<
  | Activity
| undefined>;
```

The activity that requested a roll, loaded by uuid from CAT's stored `activityUuid` or midi's `saveActivityUuid`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `config` | `object` | Roll configuration. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) \| `undefined`\>. Undefined when the config holds neither uuid.

#### Example

```ts
const activity = await workflowUtils.getConfigActivity(config);
```

***

### [getDamageDealt()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L931)

```ts
function getDamageDealt(workflow: Workflow, token?: TokenDocument): number;
```

Hit points and temporary hit points the workflow's damage removed, summed across its damage list. Healing counts as
zero.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow whose damage has been applied. |
| `token?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Only count damage to this token's actor. |

**Returns:** `number`. `0` when the workflow has no damage list.

#### Example

```ts
const dealt = workflowUtils.getDamageDealt(workflow, target.document);
```

***

### [getDamageTypes()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L677)

```ts
function getDamageTypes(damageRolls: Roll[]): Set<string>;
```

Every damage type across a set of damage rolls, read from each roll's `options.type`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `damageRolls` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)[] | Rolls to read the types from. |

**Returns:** [`Set`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)\<`string`\>

#### Example

```ts
if (!workflowUtils.getDamageTypes(workflow.damageRolls).has('fire')) return;
```

***

### [getMacroConditions()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L605)

```ts
function getMacroConditions(workflow: object | Workflow): Set<string>;
```

Conditions flagged by [addMacroConditions](../wiki/workflowUtils#addmacroconditions).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `object` \| `Workflow` | Workflow in progress, or a roll config carrying `workflowOptions`. |

**Returns:** [`Set`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)\<`string`\>. Condition ids. Empty when none are flagged.

#### Example

```ts
if (workflowUtils.getMacroConditions(workflow).has('frightened')) return;
```

***

### [getPreTargetingTargets()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L634)

```ts
function getPreTargetingTargets(config: object): TokenDocument[];
```

The tokens an activity is about to target, for use in a pre-targeting pass. Returns midi's requested `targetUuids`
when the config has any, otherwise the current user's targets.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `config` | `object` | Activity use config. |

**Returns:** [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[]. Uuids that no longer resolve are dropped.

#### Example

```ts
const targets = workflowUtils.getPreTargetingTargets(config);
```

***

### [getRange()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L704)

```ts
function getRange(workflow: Workflow): number | undefined;
```

The workflow's range in feet, converted from midi's `rangeDetails.range` using the activity's range units. Touch
activities return the item's reach.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |

**Returns:** `number` \| `undefined`. Range in feet. Midi's value is returned unconverted when the workflow has no
                                    activity, and undefined when midi measured no range.

#### Example

```ts
const range = workflowUtils.getRange(workflow);
const nearby = tokenUtils.findNearby(workflow.token.document, range, {disposition: 'enemy'});
```

***

### [getSaveSource()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L618)

```ts
function getSaveSource(config: object): 
  | {
  activity:   | Activity
     | undefined;
  actor: Actor;
  item: Item5e;
}
  | undefined;
```

The activity, item and actor that requested a saving throw, read from the save roll config. Checks CAT's stored
activity, then midi's workflow, then midi's save activity and item uuids.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `config` | `object` | Save roll config. |

#### Returns

\{
  `activity`:   \| [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs)
     \| `undefined`;
  `actor`: [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html);
  `item`: [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs);
\} \| `undefined`

Undefined when no source actor is found.

#### Example

```ts
const source = workflowUtils.getSaveSource(config);
if (source?.item.type !== 'spell') return;
```

***

### [getScaledDuration()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L1168)

```ts
function getScaledDuration(workflow: Workflow): number;
```

A spell duration that grows with cast level: one hour per unit at levels 1 and 2, eight hours at levels 3 and 4, and
24 hours above. The unit count is the item's `system.duration.value`, and the result is capped at 24 hours.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |

**Returns:** `number`. Duration in seconds.

#### Example

```ts
// Cast at level 3 with a duration value of 1
workflowUtils.getScaledDuration(workflow); // 28800
```

***

### [getWorkflow()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L568)

```ts
function getWorkflow(workflowId: string): Workflow | undefined;
```

The midi workflow a roll's `workflowId` points at. The id is either a usage card's uuid or, while the use is still
running, the activity's uuid.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflowId` | `string` | Card uuid or activity uuid. |

**Returns:** `Workflow` \| `undefined`. Undefined when no workflow matches.

#### Example

```ts
const workflow = workflowUtils.getWorkflow(roll.options.workflowId);
```

***

### [getWorkflowProperty()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L581)

```ts
function getWorkflowProperty(workflow: object | Workflow, path: string): any;
```

Read a value stored by [setWorkflowProperty](../wiki/workflowUtils#setworkflowproperty).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `object` \| `Workflow` | Workflow in progress, or a roll config carrying `workflowOptions`. |
| `path` | `string` | Dot path below `workflowOptions.cat`. |

**Returns:** `any`. Undefined when nothing is stored at the path.

#### Example

```ts
if (workflowUtils.getWorkflowProperty(workflow, 'divineSmite.used')) return;
```

***

### [grantRollModifier()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L1086)

```ts
function grantRollModifier(
   options: object | Workflow, 
   type: "fail" | "adv" | "dis" | "succeed", 
   tokenID: string, 
   attributionID: string, 
   attributionDisplay?: string
): void;
```

Give one target a modifier on the d20 roll it makes during the workflow, with attribution shown on the chat card.
Pass an options object to carry the modifier into a synthetic roll.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `options` | `object` \| `Workflow` | `undefined` | Workflow in progress, or an options object for a synthetic roll. |
| `type` | `"fail"` \| `"adv"` \| `"dis"` \| `"succeed"` | `undefined` | Modifier to grant. |
| `tokenID` | `string` | `undefined` | Id of the token the modifier applies to. |
| `attributionID` | `string` | `undefined` | Key for midi's roll attribution. |
| `attributionDisplay?` | `string` | `attributionID` | Localized label shown on the chat card. Defaults to `attributionID`. |

**Returns:** `void`

#### Example

```ts
// Blight on a plant creature
workflowUtils.grantRollModifier(workflow, 'fail', workflow.targets.documents[0].id, 'creature-type', 'Plant Creature');
// Grapple an incapacitated target
const options = {};
workflowUtils.grantRollModifier(options, 'fail', target.id, 'incapacitated', 'Incapacitated');
await workflowUtils.syntheticItemRoll(grappleItem, [target], {options});
```

***

### [isAttackType()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L38)

```ts
function isAttackType(workflow: Workflow, type?: 
  | "attack"
  | "meleeAttack"
  | "rangedAttack"
  | "weaponAttack"
  | "spellAttack"
  | "rangedWeaponAttack"
  | "meleeWeaponAttack"
  | "rangedSpellAttack"
  | "meleeSpellAttack"): boolean;
```

Whether the workflow's action type, from [getActionType](../wiki/workflowUtils#getactiontype), falls in an attack category. False when the workflow
has no activity or the category is unknown.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `workflow` | `Workflow` | `undefined` | Workflow in progress. |
| `type?` | \| `"attack"` \| `"meleeAttack"` \| `"rangedAttack"` \| `"weaponAttack"` \| `"spellAttack"` \| `"rangedWeaponAttack"` \| `"meleeWeaponAttack"` \| `"rangedSpellAttack"` \| `"meleeSpellAttack"` | `'attack'` | Attack category to test for. Defaults to `attack`, which matches any attack. |

**Returns:** `boolean`

#### Example

```ts
if (!workflowUtils.isAttackType(workflow, 'meleeWeaponAttack')) return;
```

***

### [isSustainedRoll()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L515)

```ts
function isSustainedRoll(workflow: Workflow): boolean;
```

Whether the workflow continues an earlier use rather than starting a fresh one. True for over time rolls,
automation-only activities and spell activities that spend no slot. Always false after [setNotSustainedRoll](../wiki/workflowUtils#setnotsustainedroll).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |

**Returns:** `boolean`

#### Example

```ts
if (workflowUtils.isSustainedRoll(workflow)) return;
```

***

### [modifyDamageAppliedFlat()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L418)

```ts
function modifyDamageAppliedFlat(
   ditem: object, 
   modificationAmount: number, 
   options?: object
): void;
```

Add or subtract a flat amount of damage on one target and recalculate its resulting hit points. Use in the
`damageFlatReductions` or `damagePercentReductions` macro passes. A reduction with no `type` is spread across the
damage types the target actually takes, in order, and never drops below zero.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `ditem` | `object` | Midi damage item, from `workflow.damageList`. |
| `modificationAmount` | `number` | Damage to add. Negative to reduce damage. |
| `options?` | \{ `multiplier?`: `number` \| `"auto"`; `type?`: `string`; \} | Additional options. |
| `options.multiplier?` | `number` \| `"auto"` | Multiplier for the modification. `'auto'` applies the target's save multiplier, immunity, resistance and vulnerability. Defaults to 1. |
| `options.type?` | `string` | Damage type of the modification. Defaults to `none`. |

**Returns:** `void`

#### Example

```ts
// Reduce the damage by 3
workflowUtils.modifyDamageAppliedFlat(ditem, -3);
// Add radiant damage, adjusted by the target's defenses
workflowUtils.modifyDamageAppliedFlat(ditem, roll.total, {type: 'radiant', multiplier: 'auto'});
```

***

### [negateDamageItemDamage()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L397)

```ts
function negateDamageItemDamage(ditem: object): void;
```

Zero every damage entry on a damage item and recalculate it, so the target takes no damage.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `ditem` | `object` | Midi damage item, from `workflow.damageList`. |

**Returns:** `void`

#### Example

```ts
const ditem = workflow.damageList.find(i => i.actorUuid === actor.uuid);
workflowUtils.negateDamageItemDamage(ditem);
```

***

### [preventZeroHP()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L1026)

```ts
function preventZeroHP(ditem: object, options?: object): void;
```

Rewrite a damage item so the target ends on `targetHP` hit points. A target above `targetHP` also loses all its
temporary hit points. A target below `targetHP` is healed up to it. Killing outright means the damage leaves the
target at or below its negative maximum hit points.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `ditem` | `object` | Midi damage item, from `workflow.damageList`. |
| `options?` | \{ `actor?`: [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs); `deathOnly?`: `boolean`; `killedOutright?`: `boolean`; `targetHP?`: `number`; \} | Additional options. |
| `options.actor?` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Damaged actor. Required by `deathOnly` and `killedOutright`; without it nothing changes. |
| `options.deathOnly?` | `boolean` | Only intervene when the damage would kill outright. |
| `options.killedOutright?` | `boolean` | Only intervene when the damage would not kill outright. |
| `options.targetHP?` | `number` | Hit points the target is left on. Defaults to 1. |

**Returns:** `void`

#### Example

```ts
if (ditem.newHP > 0) return;
workflowUtils.preventZeroHP(ditem);
```

***

### [refundUse()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L486)

```ts
function refundUse(workflow: Workflow): Promise<boolean>;
```

Refund what a use consumed, from the deltas the system recorded on its usage card. The deltas are then cleared from
the card so the refund cannot repeat.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow whose use is refunded. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean`\>. False when the card has no deltas or the workflow has no activity.

#### Example

```ts
if (!workflow.targets.size) await workflowUtils.refundUse(workflow);
```

***

### [removeAttackDisadvantage()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L858)

```ts
function removeAttackDisadvantage(workflow: Workflow, source: string): void;
```

Remove one source of disadvantage midi added to the workflow's attack roll, such as `range` or `nearbyFoe`. Does
nothing when that source is not present. Use before the attack is rolled.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |
| `source` | `string` | Midi's attribution key for the source. |

**Returns:** `void`

#### Example

```ts
workflowUtils.removeAttackDisadvantage(workflow, 'nearbyFoe');
```

***

### [removeTargets()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L988)

```ts
function removeTargets(
   workflow: Workflow, 
   tokens: TokenDocument[], 
   userId?: string
): Promise<void>;
```

Drop tokens from the workflow's targets through [updateTargets](../wiki/workflowUtils#updatetargets), which also resets the user's canvas targets.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `workflow` | `Workflow` | `undefined` | Workflow in progress. |
| `tokens` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] | `undefined` | Tokens to drop. |
| `userId?` | `string` | `game.user.id` | Id of the user whose canvas targets are set. Defaults to the current user. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

#### Example

```ts
await workflowUtils.removeTargets(workflow, [workflow.token.document]);
```

***

### [rerollDamageDice()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L776)

```ts
function rerollDamageDice(
   workflow: Workflow, 
   selection: string[], 
   document: Item5e
): Promise<void>;
```

Reroll chosen damage dice of the workflow in place and post the new results to chat. Each chosen die keeps its new
result. Manual rolls are resolved through [rollUtils.resolveManualRolls](../wiki/rollUtils#resolvemanualrolls).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow whose damage rolls change. |
| `selection` | `string`[] | Die keys from [dialogUtils.selectDie](../wiki/dialogUtils#selectdie). Keys that don't resolve are skipped. |
| `document` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item that supplies roll data and names the reroll. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

#### Example

```ts
const selection = await dialogUtils.selectDie(workflow.damageRolls, item.name, 'Reroll which dice?', {max: 2});
if (selection) await workflowUtils.rerollDamageDice(workflow, selection, item);
```

***

### [rerollKeepDamage()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L824)

```ts
function rerollKeepDamage(
   workflow: Workflow, 
   document: Item5e, 
   options?: object
): Promise<boolean>;
```

Roll the workflow's damage rolls a second time and keep one set. With `keep` empty, the current user picks a set in a
dialog. The discarded dice stay on the kept rolls, marked as discarded.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow whose damage rolls change. |
| `document` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item that names the reroll and the dialog. |
| `options?` | \{ `count?`: `number`; `keep?`: `""` \| `"higher"`; \} | Additional options. |
| `options.count?` | `number` | Only reroll this many rolls from the start of the damage rolls. Defaults to all. |
| `options.keep?` | `""` \| `"higher"` | `'higher'` keeps the higher total without asking. Defaults to `''`. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean`\>. True when the second set was kept. False when the rolls have no dice.

#### Example

```ts
await workflowUtils.rerollKeepDamage(workflow, item, {keep: 'higher'});
```

***

### [restoreActionEconomy()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L501)

```ts
function restoreActionEconomy(workflow: Workflow): Promise<void>;
```

Clear the bonus action or reaction a use marked as spent, when the actor still had it before the use started.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow whose action economy is restored. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

#### Example

```ts
await workflowUtils.restoreActionEconomy(workflow);
```

***

### [retarget()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L1001)

```ts
function retarget(
   workflow: Workflow, 
   token: TokenDocument, 
   options?: object
): Promise<void>;
```

Drop a target and offer another enemy in range. The use goes on with no target if none is picked.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Target to drop. |
| `options?` | \{ `content?`: `string`; `title?`: `string`; \} | Additional options. |
| `options.content?` | `string` | Dialog prompt. |
| `options.title?` | `string` | Dialog title. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

#### Example

```ts
await workflowUtils.retarget(workflow, sourceToken, {title: effect.name, content: 'CHRISPREMADES.Macros.Legacy.UnbreakableMajesty'});
```

***

### [rollConfiguredSource()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L1185)

```ts
function rollConfiguredSource(
   bonus: RollBonus, 
   config: object, 
   targets?: Token5e[]
): Promise<Workflow | undefined>;
```

Use the item or activity a roll bonus is configured to roll. `config.rollItem` uses the whole item through
[completeItemUse](../wiki/workflowUtils#completeitemuse). Otherwise `config.rollActivity` names an activity id on the item, used through
[completeActivityUse](../wiki/workflowUtils#completeactivityuse) with `config.consume` as `consumeResources`.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `bonus` | `RollBonus` | `undefined` | Bonus carrying the source document or activity. |
| `config` | `object` | `undefined` | Generic macro config, supplying `rollItem`, `rollActivity` and `consume`. |
| `targets?` | [`Token5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/canvas/token.mjs)[] | `[]` | Targets the use is rolled against. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`Workflow` \| `undefined`\>. The workflow, or undefined when nothing was rolled.

#### Example

```ts
await workflowUtils.rollConfiguredSource(bonus, config, [token]);
```

***

### [setActivity()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L738)

```ts
function setActivity(workflow: Workflow, activityData: object): void;
```

Swap the workflow's activity for a modified copy. The item is cloned in memory with the new activity data and passed
to [setItem](../wiki/workflowUtils#setitem).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |
| `activityData` | `object` | Replacement data for the activity in use. |

**Returns:** `void`

#### Example

```ts
const activityData = workflow.activity.toObject();
activityData.damage.parts[0].types = ['force'];
workflowUtils.setActivity(workflow, activityData);
```

***

### [setDamageItemDamage()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L540)

```ts
function setDamageItemDamage(
   ditem: object, 
   damageAmount: number, 
   adjustRaw?: boolean
): void;
```

Replace the damage a target takes with a single total, then recalculate its resulting hit points and temporary hit
points. The total goes on the first damage entry and every other entry is zeroed.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `ditem` | `object` | `undefined` | Midi damage item, from `workflow.damageList`. |
| `damageAmount` | `number` | `undefined` | Replacement damage total. |
| `adjustRaw?` | `boolean` | `true` | Also overwrite the raw damage entries shown on the damage card. Defaults to true. |

**Returns:** `void`

#### Example

```ts
workflowUtils.setDamageItemDamage(ditem, Math.floor(ditem.totalDamage / 2));
```

***

### [setItem()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L724)

```ts
function setItem(workflow: Workflow, item: Item5e): void;
```

Swap the workflow's item for a modified copy in memory. The workflow's activity is replaced with the copy's activity
of the same id.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Replacement item, holding an activity with the current activity's id. |

**Returns:** `void`

#### Example

```ts
const clone = workflow.item.clone({'system.properties': ['mgc']}, {keepId: true});
workflowUtils.setItem(workflow, clone);
```

***

### [setNotSustainedRoll()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L528)

```ts
function setNotSustainedRoll(workflow: object | Workflow): void;
```

Mark the workflow as a fresh use, so [isSustainedRoll](../wiki/workflowUtils#issustainedroll) returns false for it.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `object` \| `Workflow` | Workflow in progress, or an options object for a synthetic roll. |

**Returns:** `void`

#### Example

```ts
const options = {};
workflowUtils.setNotSustainedRoll(options);
await workflowUtils.syntheticItemRoll(item, [target.document], {options});
```

***

### [setWorkflowProperty()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L557)

```ts
function setWorkflowProperty(
   workflow: object | Workflow, 
   path: string, 
   value: any
): void;
```

Store a value on the workflow at `workflowOptions.cat.<path>`, for reading in a later pass with
[getWorkflowProperty](../wiki/workflowUtils#getworkflowproperty). Passing an options object for a synthetic roll carries the value into that roll's
workflow.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `object` \| `Workflow` | Workflow in progress, or an options object for a synthetic roll. |
| `path` | `string` | Dot path below `workflowOptions.cat`. |
| `value` | `any` | Value to store. |

**Returns:** `void`

#### Example

```ts
workflowUtils.setWorkflowProperty(workflow, 'divineSmite.used', true);
```

***

### [specialItemUse()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L361)

```ts
function specialItemUse(
   item: Item5e, 
   targets: TokenDocument[], 
   sourceFeature: Item5e, 
   options?: object
): Promise<Workflow | undefined>;
```

Use an item with every activation type set to `special`. A temporary enchantment from `sourceFeature` makes the
change and is deleted once the roll finishes. Rolls through [syntheticActivityRoll](../wiki/workflowUtils#syntheticactivityroll) or
[syntheticItemRoll](../wiki/workflowUtils#syntheticitemroll).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to use. |
| `targets` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] | Tokens the use is aimed at. |
| `sourceFeature` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Feature granting the special use. Names the enchantment and is its origin. |
| `options?` | \{ `activity?`: [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs); `consumeResources?`: `boolean`; `scaling?`: `number`; `spellSlot?`: `boolean`; \} | Additional options. |
| `options.activity?` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Use this activity of the item rather than the item itself. |
| `options.consumeResources?` | `boolean` | Spend the resources the use consumes. Defaults to false. |
| `options.scaling?` | `number` | Scaling for the item use. |
| `options.spellSlot?` | `boolean` | Spend a spell slot. Defaults to true. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`Workflow` \| `undefined`\>

#### Example

```ts
await workflowUtils.specialItemUse(weapon, [target.document], item, {activity: weapon.system.activities.contents[0]});
```

***

### [spendScaledCost()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L206)

```ts
function spendScaledCost(
   item: Item5e, 
   activityIdentifier: string, 
   amount: number
): Promise<Workflow | undefined>;
```

Roll a cost activity of an item with its consumption scaled by `amount`, so the cost is spent through midi with no
targets. Shows a warning when the activity is missing.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item holding the cost activity. |
| `activityIdentifier` | `string` | Identifier of the cost activity, usually hidden. |
| `amount` | `number` | Scaling amount for the consumption, passed to [activityUtils.getConsumptionModifiedActivityData](../wiki/activityUtils#getconsumptionmodifiedactivitydata). |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`Workflow` \| `undefined`\>

#### Example

```ts
await workflowUtils.spendScaledCost(item, 'spend-dice', diceCount);
```

***

### [syntheticActivityDataRoll()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L175)

```ts
function syntheticActivityDataRoll(
   activityData: object, 
   item: Item5e, 
   targets?: TokenDocument[], 
   options?: object
): Promise<Workflow | undefined>;
```

[syntheticActivityRoll](../wiki/workflowUtils#syntheticactivityroll) for activity data that is not saved on the item, such as a modified copy. The activity
is built in memory on `item`. When the rolling user is another client, the roll runs there through a query and the
result's token sets are restored; with `fast` on, the query times out after midi's reaction timeout.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `activityData` | `object` | `undefined` | Activity data to roll. |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | `undefined` | Item the in-memory activity belongs to. |
| `targets?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] | `[]` | Tokens the use is aimed at. |
| `options?` | \{ `atLevel?`: `number`; `config?`: `object`; `consumeResources?`: `boolean` \| `number`[]; `dialog?`: `object`; `fast?`: `boolean`; `message?`: `object`; `options?`: `object`; `spellSlot?`: `boolean`; `userId?`: `string`; \} | `{}` | Additional options. |
| `options.atLevel?` | `number` | `undefined` | Spell level to cast at. Ignored when the actor has no equivalent slot. |
| `options.config?` | `object` | `{}` | Merged over the usage config. |
| `options.consumeResources?` | `boolean` \| `number`[] | `undefined` | `true` or `false` spends all or none of the activity's consumption. An array of indices spends only those consumption targets. |
| `options.dialog?` | `object` | `{}` | Usage dialog configuration. |
| `options.fast?` | `boolean` | `true` | Roll the attack automatically and skip the damage prompt. Defaults to true. |
| `options.message?` | `object` | `{}` | Chat message configuration. |
| `options.options?` | `object` | `{}` | Merged over midi's options. |
| `options.spellSlot?` | `boolean` | `true` | Spend a spell slot. Defaults to true. |
| `options.userId?` | `string` | `undefined` | Id of the user the roll runs as. Defaults to the actor's first owner. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`Workflow` \| `undefined`\>

#### Example

```ts
const activityData = activity.toObject();
activityData.damage.parts[0].bonus = '@mod';
await workflowUtils.syntheticActivityDataRoll(activityData, item, [target.document]);
```

***

### [syntheticActivityRoll()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L145)

```ts
function syntheticActivityRoll(
   activity: Activity, 
   targets?: TokenDocument[], 
   options?: object
): Promise<Workflow | undefined>;
```

[completeActivityUse](../wiki/workflowUtils#completeactivityuse) with `fast` defaulting to true and `autoDamage` always on.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | `undefined` | Activity to use. |
| `targets?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] | `[]` | Tokens the use is aimed at. |
| `options?` | \{ `atLevel?`: `number`; `config?`: `object`; `consumeResources?`: `boolean` \| `number`[]; `dialog?`: `object`; `fast?`: `boolean`; `message?`: `object`; `options?`: `object`; `spellSlot?`: `boolean`; `userId?`: `string`; \} | `{}` | Additional options. |
| `options.atLevel?` | `number` | `undefined` | Spell level to cast at. Ignored when the actor has no equivalent slot. |
| `options.config?` | `object` | `{}` | Merged over the usage config. |
| `options.consumeResources?` | `boolean` \| `number`[] | `undefined` | `true` or `false` spends all or none of the activity's consumption. An array of indices spends only those consumption targets. |
| `options.dialog?` | `object` | `{}` | Usage dialog configuration. |
| `options.fast?` | `boolean` | `true` | Roll the attack automatically and skip the damage prompt. Defaults to true. |
| `options.message?` | `object` | `{}` | Chat message configuration. |
| `options.options?` | `object` | `{}` | Merged over midi's options. |
| `options.spellSlot?` | `boolean` | `true` | Spend a spell slot. Defaults to true. |
| `options.userId?` | `string` | `undefined` | Id of the user the roll runs as. Defaults to the actor's first owner. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`Workflow` \| `undefined`\>. Undefined when midi declines the use.

#### Example

```ts
const activity = itemUtils.getActivityByIdentifier(item, 'explode');
await workflowUtils.syntheticActivityRoll(activity, Array.from(workflow.targets));
```

***

### [syntheticItemDataRoll()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L323)

```ts
function syntheticItemDataRoll(
   itemData: object, 
   actor: Actor5e, 
   targets?: TokenDocument[], 
   options?: object
): Promise<Workflow | undefined>;
```

[syntheticItemRoll](../wiki/workflowUtils#syntheticitemroll) for item data that is not on the actor, such as a compendium copy. The item is built in
memory on `actor` and never created. When the rolling user is another client, the roll runs there through a query and
the result's token sets are restored; with `fast` on, the query times out after midi's reaction timeout.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `itemData` | `object` | `undefined` | Item data to roll. |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | `undefined` | Actor the in-memory item belongs to. |
| `targets?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] | `[]` | Tokens the use is aimed at. |
| `options?` | \{ `atLevel?`: `number`; `config?`: `object`; `consumeResources?`: `boolean`; `dialog?`: `object`; `fast?`: `boolean`; `message?`: `object`; `options?`: `object`; `spellSlot?`: `boolean`; `userId?`: `string`; \} | `{}` | Additional options. |
| `options.atLevel?` | `number` | `undefined` | Spell level to cast at. Ignored when the actor has no equivalent slot. |
| `options.config?` | `object` | `{}` | Merged over the usage config. |
| `options.consumeResources?` | `boolean` | `true` | Spend the resources the activity consumes. Defaults to true. |
| `options.dialog?` | `object` | `{}` | Usage dialog configuration. |
| `options.fast?` | `boolean` | `true` | Roll the attack automatically and skip the damage prompt. Defaults to true. |
| `options.message?` | `object` | `{}` | Chat message configuration. |
| `options.options?` | `object` | `{}` | Merged over midi's options. |
| `options.spellSlot?` | `boolean` | `true` | Spend a spell slot. Defaults to true. |
| `options.userId?` | `string` | `undefined` | Id of the user the roll runs as. Defaults to the actor's first owner. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`Workflow` \| `undefined`\>

#### Example

```ts
const itemData = item.toObject();
itemData.name = 'Overcharged ' + item.name;
await workflowUtils.syntheticItemDataRoll(itemData, actor, [target.document]);
```

***

### [syntheticItemRoll()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L295)

```ts
function syntheticItemRoll(
   item: Item5e, 
   targets?: TokenDocument[], 
   options?: object
): Promise<Workflow | undefined>;
```

[completeItemUse](../wiki/workflowUtils#completeitemuse) with `fast` defaulting to true and `autoDamage` always on.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | `undefined` | Item to use. |
| `targets?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] | `[]` | Tokens the use is aimed at. |
| `options?` | \{ `atLevel?`: `number`; `config?`: `object`; `consumeResources?`: `boolean`; `dialog?`: `object`; `fast?`: `boolean`; `message?`: `object`; `options?`: `object`; `spellSlot?`: `boolean`; `userId?`: `string`; \} | `{}` | Additional options. |
| `options.atLevel?` | `number` | `undefined` | Spell level to cast at. Ignored when the actor has no equivalent slot. |
| `options.config?` | `object` | `{}` | Merged over the usage config. |
| `options.consumeResources?` | `boolean` | `true` | Spend the resources the activity consumes. Defaults to true. |
| `options.dialog?` | `object` | `{}` | Usage dialog configuration. |
| `options.fast?` | `boolean` | `true` | Roll the attack automatically and skip the damage prompt. Defaults to true. |
| `options.message?` | `object` | `{}` | Chat message configuration. |
| `options.options?` | `object` | `{}` | Merged over midi's options. |
| `options.spellSlot?` | `boolean` | `true` | Spend a spell slot. Defaults to true. |
| `options.userId?` | `string` | `undefined` | Id of the user the roll runs as. Defaults to the actor's first owner. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`Workflow` \| `undefined`\>. Undefined when midi declines the use.

#### Example

```ts
const workflow = await workflowUtils.syntheticItemRoll(item, [target.document]);
if (!workflow?.failedSaves.size) return;
```

***

### [updateTargets()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/workflowUtils.mjs#L973)

```ts
function updateTargets(
   workflow: Workflow, 
   targets: 
  | TokenDocument[]
  | Set<TokenDocument>, 
   userId?: string
): Promise<void>;
```

Replace the workflow's targets and set the same tokens as a user's canvas targets. Another user's targets are set on
their client through a query.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `workflow` | `Workflow` | `undefined` | Workflow in progress. |
| `targets` | \| [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] \| [`Set`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)\<[`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)\> | `undefined` | New targets. |
| `userId?` | `string` | `game.user.id` | Id of the user whose canvas targets are set. Defaults to the current user. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

#### Example

```ts
await workflowUtils.updateTargets(workflow, [target.document]);
```
