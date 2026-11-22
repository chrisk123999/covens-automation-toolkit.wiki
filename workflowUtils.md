[CAT API](../wiki/API) / workflowUtils

# workflowUtils

Midi workflow use, rolls and properties.

## Interfaces

### HitData

Defined in: [events/workflow.mjs:51](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/events/workflow.mjs#L51)

#### Properties

##### ac

```ts
ac: number;
```

Defined in: [events/workflow.mjs:54](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/events/workflow.mjs#L54)

##### hitOverriden

```ts
hitOverriden: boolean;
```

Defined in: [events/workflow.mjs:53](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/events/workflow.mjs#L53)

##### isHit

```ts
isHit: boolean;
```

Defined in: [events/workflow.mjs:55](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/events/workflow.mjs#L55)

##### isHitEC

```ts
isHitEC: boolean;
```

Defined in: [events/workflow.mjs:56](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/events/workflow.mjs#L56)

##### target

```ts
target: TokenDocument;
```

Defined in: [events/workflow.mjs:52](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/events/workflow.mjs#L52)

## Functions

### addAttackRollPart()

```ts
function addAttackRollPart(workflow: Workflow, formula: string | number): void;
```

Defined in: [utilities/workflowUtils.mjs:598](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L598)

Add a part to the workflow's attack roll formula before it is rolled.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |
| `formula` | `string` \| `number` | Formula to add, such as '-1d4'. |

#### Returns

`void`

***

### addMacroConditions()

```ts
function addMacroConditions(workflow: Workflow, conditions: string | string[]): void;
```

Defined in: [utilities/workflowUtils.mjs:471](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L471)

Mark the workflow with conditions that may be applied programmatically. Used for condition resistance and vulnerability.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |
| `conditions` | `string` \| `string`[] | Condition ids to flag. |

#### Returns

`void`

***

### addTargetAC()

```ts
function addTargetAC(
   workflow: Workflow, 
   actor: Actor5e, 
   amount: number
): void;
```

Defined in: [utilities/workflowUtils.mjs:699](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L699)

Raise a target's AC against the workflow's attack roll only. Use before midi checks hits.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Targeted actor. |
| `amount` | `number` | AC to add. |

#### Returns

`void`

***

### applyDamage()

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

Defined in: [utilities/workflowUtils.mjs:757](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L757)

Apply damage directly to tokens, without a workflow.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `tokens` | \| [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] \| [`Set`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)\<[`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)\> | Tokens taking the damage. |
| `value` | `number` | Damage to apply. |
| `damageType` | `string` | Damage type to apply it as. |
| `options?` | \{ `properties?`: `string`[]; \} | Additional options. |
| `options.properties?` | `string`[] | Damage properties, such as falling. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`[]\>

ChatMessage uuids

***

### applyWorkflowDamage()

```ts
function applyWorkflowDamage(
   sourceToken: TokenDocument, 
   damageRoll: Roll, 
   damageType: string, 
   targets: TokenDocument[], 
   options?: object
): DamageOnlyWorkflow;
```

Defined in: [utilities/workflowUtils.mjs:727](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L727)

Apply an already-evaluated roll as damage from a source token, with its own chat card.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `sourceToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token dealing the damage. |
| `damageRoll` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html) | Evaluated roll to apply. |
| `damageType` | `string` | Damage type to apply it as. |
| `targets` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] | Tokens the use is aimed at. |
| `options?` | \{ `flavor?`: `string`; `itemCardUuid?`: `string`; `sourceItem?`: [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs); \} | Additional options. |
| `options.flavor?` | `string` | Flavour text for the chat card. |
| `options.itemCardUuid?` | `string` | 'new' posts a fresh card. |
| `options.sourceItem?` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Names and illustrates the card. |

#### Returns

`DamageOnlyWorkflow`

***

### bonusAC()

```ts
function bonusAC(
   workflow: Workflow, 
   hitData: HitData, 
   value: number, 
   attribution?: object
): void;
```

Defined in: [utilities/workflowUtils.mjs:868](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L868)

Change the AC for a target with optional attribution in the chat card.
Use within `bonusAC` or `changeHit` macro passes only.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |
| `hitData` | [`HitData`](../wiki/workflowUtils#hitdata) | Token hit data provided by the `bonusAC` and `changeHit` macro passes. |
| `value` | `number` | Added to target AC. |
| `attribution?` | \{ `document?`: [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html); `icon?`: `string`; `img?`: `string`; `tooltip?`: `string`; \} | Chat card attribution. |
| `attribution.document?` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | `tooltip` and `img` are taken from this document unless overrides are provided. |
| `attribution.icon?` | `string` | CSS class for a font awesome icon. |
| `attribution.img?` | `string` | Filepath for an image icon. |
| `attribution.tooltip?` | `string` | Localized string tooltip on the icon. |

#### Returns

`void`

***

### bonusAttack()

```ts
function bonusAttack(workflow: Workflow, formula: string | number): Promise<void>;
```

Defined in: [utilities/workflowUtils.mjs:589](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L589)

Add a term to the workflow's attack roll.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |
| `formula` | `string` \| `number` | Formula to roll. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

***

### bonusDamage()

```ts
function bonusDamage(
   workflow: Workflow, 
   formula: string | number, 
   options?: object
): Promise<void>;
```

Defined in: [utilities/workflowUtils.mjs:526](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L526)

Append an extra damage roll to a workflow after its damage has been rolled.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |
| `formula` | `string` \| `number` | Formula to roll. |
| `options?` | \{ `damageType?`: `string`; `ignoreCrit?`: `boolean`; `source?`: `string`; \} | Additional options. |
| `options.damageType?` | `string` | Defaults to the workflow's own damage type. |
| `options.ignoreCrit?` | `boolean` | Do not double the dice on a critical hit. |
| `options.source?` | `string` | What granted this damage, shown as attribution on manual rolls. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

***

### changeHit()

```ts
function changeHit(
   workflow: Workflow, 
   hitData: HitData, 
   value: boolean, 
   attribution?: object
): void;
```

Defined in: [utilities/workflowUtils.mjs:896](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L896)

Change the hit state for a target with optional attribution in the chat card.
Use within `bonusAC` or `changeHit` macro passes only.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |
| `hitData` | [`HitData`](../wiki/workflowUtils#hitdata) | Token hit data provided by the `bonusAC` and `changeHit` macro passes. |
| `value` | `boolean` | The hit is set to this value. |
| `attribution?` | \{ `document?`: [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html); `icon?`: `string`; `img?`: `string`; `tooltip?`: `string`; \} | Chat card attribution. |
| `attribution.document?` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | `tooltip` and `img` are taken from this document unless overrides are provided. |
| `attribution.icon?` | `string` | CSS class for a font awesome icon. |
| `attribution.img?` | `string` | Filepath for an image icon. |
| `attribution.tooltip?` | `string` | Localized string tooltip on the icon. |

#### Returns

`void`

***

### completeActivityUse()

```ts
function completeActivityUse(
   activity: Activity, 
   targets?: TokenDocument[], 
   options?: object
): Promise<Workflow | undefined>;
```

Defined in: [utilities/workflowUtils.mjs:64](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L64)

Use an activity through midi, rolling as the actor's owner when the current user lacks permission.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | `undefined` | Activity to use. |
| `targets?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] | `[]` | Tokens the use is aimed at. |
| `options?` | \{ `atLevel?`: `number`; `autoDamage?`: `boolean`; `config?`: `object`; `consumeResources?`: `boolean`; `dialog?`: `object`; `fast?`: `boolean`; `message?`: `object`; `options?`: `object`; `spellSlot?`: `boolean`; `userId?`: `string`; \} | `{}` | Additional options. |
| `options.atLevel?` | `number` | `undefined` | Cast at this spell level, if the actor has an equivalent slot. |
| `options.autoDamage?` | `boolean` | `true` | Roll damage by midi's autoRollDamage setting, or on hit when it is off. |
| `options.config?` | `object` | `{}` | Merged over the usage config. |
| `options.consumeResources?` | `boolean` | `undefined` | `true` spends the resources the activity consumes. An array of indices uses those specific consumption targets only. |
| `options.dialog?` | `object` | `{}` | Usage dialog configuration. |
| `options.fast?` | `boolean` | `false` | Skip the attack and damage prompts. |
| `options.message?` | `object` | `{}` | Chat message configuration. |
| `options.options?` | `object` | `{}` | Merged over midi's workflow options. |
| `options.spellSlot?` | `boolean` | `true` | Spend a spell slot. |
| `options.userId?` | `string` | `undefined` | User the roll is performed as. Defaults to the actor's first owner. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`Workflow` \| `undefined`\>

Undefined when midi declines the use.

***

### completeItemUse()

```ts
function completeItemUse(
   item: Item5e, 
   targets?: TokenDocument[], 
   options?: object
): Promise<Workflow | undefined>;
```

Defined in: [utilities/workflowUtils.mjs:195](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L195)

Use an item through midi, rolling as the actor's owner when the current user lacks permission. Sets returned by midi across clients are rebuilt, since they arrive as arrays.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | `undefined` | Item to use. |
| `targets?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] | `[]` | Tokens the use is aimed at. |
| `options?` | \{ `atLevel?`: `number`; `autoDamage?`: `boolean`; `config?`: `object`; `consumeResources?`: `boolean`; `dialog?`: `object`; `fast?`: `boolean`; `message?`: `object`; `options?`: `object`; `spellSlot?`: `boolean`; `userId?`: `string`; \} | `{}` | Additional options. |
| `options.atLevel?` | `number` | `undefined` | Cast at this spell level, if the actor has an equivalent slot. |
| `options.autoDamage?` | `boolean` | `true` | Roll damage by midi's autoRollDamage setting, or on hit when it is off. |
| `options.config?` | `object` | `{}` | Merged over the usage config. |
| `options.consumeResources?` | `boolean` | `true` | Spend the resources the activity consumes. |
| `options.dialog?` | `object` | `{}` | Usage dialog configuration. |
| `options.fast?` | `boolean` | `false` | Skip the attack and damage prompts. |
| `options.message?` | `object` | `{}` | Chat message configuration. |
| `options.options?` | `object` | `{}` | Merged over midi's workflow options. |
| `options.spellSlot?` | `boolean` | `true` | Spend a spell slot. |
| `options.userId?` | `string` | `undefined` | User the roll is performed as. Defaults to the actor's first owner. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`Workflow` \| `undefined`\>

Undefined when midi declines the use.

***

### expandAttackCriticalRange()

```ts
function expandAttackCriticalRange(workflow: Workflow, amount?: number): void;
```

Defined in: [utilities/workflowUtils.mjs:712](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L712)

Lower the critical threshold of the workflow's attack roll before it is rolled.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `workflow` | `Workflow` | `undefined` | Workflow in progress. |
| `amount?` | `number` | `1` | How far to lower the threshold. |

#### Returns

`void`

***

### getActionType()

```ts
function getActionType(workflow: Workflow): string | undefined;
```

Defined in: [utilities/workflowUtils.mjs:20](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L20)

The activity's action type for the attack mode in play, such as mwak or rsak.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |

#### Returns

`string` \| `undefined`

Undefined when the workflow has no activity.

***

### getCastLevel()

```ts
function getCastLevel(workflow: Workflow): number | undefined;
```

Defined in: [utilities/workflowUtils.mjs:546](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L546)

The level this was cast at, falling back to the item's base level.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |

#### Returns

`number` \| `undefined`

Undefined when no cast data is available.

***

### getConfigActivity()

```ts
function getConfigActivity(config: object): Promise<
  | Activity
| undefined>;
```

Defined in: [utilities/workflowUtils.mjs:513](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L513)

The activity a roll was requested by, from CAT's workflow data or midi-qol's save request.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `config` | `object` | Roll configuration. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs)
  \| `undefined`\>

***

### getDamageDealt()

```ts
function getDamageDealt(workflow: Workflow, token?: Token): number;
```

Defined in: [utilities/workflowUtils.mjs:744](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L744)

Hit points and temporary hit points the workflow's damage actually removed.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow whose damage has been applied. |
| `token?` | [`Token`](https://foundryvtt.com/api/v14/classes/foundry.canvas.placeables.Token.html) | Only count damage to this token's actor. |

#### Returns

`number`

***

### getDamageTypes()

```ts
function getDamageTypes(damageRolls: Roll[]): Set<string>;
```

Defined in: [utilities/workflowUtils.mjs:538](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L538)

Every damage type present across these rolls.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `damageRolls` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)[] | Rolls to read the types from. |

#### Returns

[`Set`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)\<`string`\>

***

### getMacroConditions()

```ts
function getMacroConditions(workflow: Workflow): Set<string>;
```

Defined in: [utilities/workflowUtils.mjs:482](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L482)

Conditions flagged by [addMacroConditions](../wiki/workflowUtils#addmacroconditions) as applied programmatically.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |

#### Returns

[`Set`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)\<`string`\>

***

### getPreTargetingTargets()

```ts
function getPreTargetingTargets(config: object): TokenDocument[];
```

Defined in: [utilities/workflowUtils.mjs:503](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L503)

The tokens an activity is about to target, read in a pre-targeting pass: midi-qol's requested targets, else the user's targets.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `config` | `object` | Activity use config. |

#### Returns

[`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[]

***

### getRange()

```ts
function getRange(workflow: Workflow): number | undefined;
```

Defined in: [utilities/workflowUtils.mjs:556](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L556)

Get midi-qol's measured range for the workflow in feet.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |

#### Returns

`number` \| `undefined`

***

### getSaveSource()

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

Defined in: [utilities/workflowUtils.mjs:490](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L490)

The activity, item and actor that forced this saving throw, read from the save config.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `config` | `object` | Save roll config. |

#### Returns

  \| \{
  `activity`:   \| [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs)
     \| `undefined`;
  `actor`: [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html);
  `item`: [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs);
\}
  \| `undefined`

Undefined when no source actor is found.

***

### getScaledDuration()

```ts
function getScaledDuration(workflow: Workflow): number;
```

Defined in: [utilities/workflowUtils.mjs:917](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L917)

How long a spell lasts once scaled by the level it was cast at, capped at a day.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |

#### Returns

`number`

Duration in seconds.

***

### getWorkflowProperty()

```ts
function getWorkflowProperty(workflow: object | Workflow, path: string): any;
```

Defined in: [utilities/workflowUtils.mjs:463](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L463)

Read a value stashed by [setWorkflowProperty](../wiki/workflowUtils#setworkflowproperty).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `object` \| `Workflow` | Workflow in progress. |
| `path` | `string` | Dot path below workflowOptions.cat. |

#### Returns

`any`

***

### grantRollModifier()

```ts
function grantRollModifier(
   options: object, 
   type: "adv" | "dis" | "succeed" | "fail", 
   tokenID: string, 
   attributionID: string, 
   attributionDisplay?: string
): void;
```

Defined in: [utilities/workflowUtils.mjs:849](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L849)

Grant a target the given modifier for their D20 roll. This is useful: - for passing this information into synthetic item rolls - for setting modifers on particular targets during a workflow

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `options` | `object` | `undefined` | Options object for synthetic item rolls, or MidiQOL Workflow. |
| `type` | `"adv"` \| `"dis"` \| `"succeed"` \| `"fail"` | `undefined` | Attack category to test for. |
| `tokenID` | `string` | `undefined` | Token the modifier applies to. |
| `attributionID` | `string` | `undefined` | Identifier for MidiQOL's roll attribution system. |
| `attributionDisplay?` | `string` | `attributionID` | Localized label for display on the chat card. |

#### Returns

`void`

#### Example

```ts
// Modern Blight Spell
workflowUtils.grantRollModifier(workflow, 'fail', workflow.targets.documents[0].id, 'creature-type', 'Plant Creature');
// Grapple an incapacitated target
const options = {};
workflowUtils.grantRollModifier(options, 'fail', target.id, 'incapacitated', 'Incapacitated');
await workflowUtils.syntheticItemRoll(grappleItem, actor, [target], {options});
```

***

### isAttackType()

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

Defined in: [utilities/workflowUtils.mjs:30](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L30)

Whether this workflow is an attack of the given category.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `workflow` | `Workflow` | `undefined` | Workflow in progress. |
| `type?` | \| `"attack"` \| `"meleeAttack"` \| `"rangedAttack"` \| `"weaponAttack"` \| `"spellAttack"` \| `"rangedWeaponAttack"` \| `"meleeWeaponAttack"` \| `"rangedSpellAttack"` \| `"meleeSpellAttack"` | `'attack'` | Attack category to test for. |

#### Returns

`boolean`

***

### isSustainedRoll()

```ts
function isSustainedRoll(workflow: Workflow): boolean;
```

Defined in: [utilities/workflowUtils.mjs:423](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L423)

Whether this roll is a continuation rather than a fresh use: over time effects, automation-only activities, and spells cast without spending a slot.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |

#### Returns

`boolean`

***

### modifyDamageAppliedFlat()

```ts
function modifyDamageAppliedFlat(
   ditem: object, 
   modificationAmount: number, 
   options?: object
): void;
```

Defined in: [utilities/workflowUtils.mjs:346](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L346)

Add or subtract a flat amount of damage on one target, recalculating the resulting hit points. Use in the `damageFlatReductions` or `damagePercentReductions` macro passes.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `ditem` | `object` | Midi damage item, from `workflow.damageList`. |
| `modificationAmount` | `number` | Negative to reduce damage. Reductions are capped at the damage dealt. |
| `options?` | \{ `multiplier?`: `number` \| `"auto"`; `type?`: `string`; \} | Additional options. |
| `options.multiplier?` | `number` \| `"auto"` | 'auto' applies the target's immunity, resistance and vulnerability. |
| `options.type?` | `string` | Damage type of the modification. |

#### Returns

`void`

***

### negateDamageItemDamage()

```ts
function negateDamageItemDamage(ditem: object): void;
```

Defined in: [utilities/workflowUtils.mjs:333](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L333)

Zero every damage total on a damage item, leaving hit points untouched.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `ditem` | `object` | Midi damage item, from workflow.damageList. |

#### Returns

`void`

***

### preventZeroHP()

```ts
function preventZeroHP(ditem: object, options?: object): void;
```

Defined in: [utilities/workflowUtils.mjs:790](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L790)

Rewrite a damage item so the target survives on the given hit points.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `ditem` | `object` | Midi damage item, from workflow.damageList. |
| `options?` | \{ `actor?`: [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs); `deathOnly?`: `boolean`; `killedOutright?`: `boolean`; `targetHP?`: `number`; \} | Additional options. |
| `options.actor?` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Required by deathOnly and killedOutright. |
| `options.deathOnly?` | `boolean` | Only intervene when the damage would kill outright. |
| `options.killedOutright?` | `boolean` | Only intervene when the damage would not kill outright. |
| `options.targetHP?` | `number` | Hit points the target is left on. |

#### Returns

`void`

***

### refundUse()

```ts
function refundUse(workflow: Workflow): Promise<boolean>;
```

Defined in: [utilities/workflowUtils.mjs:410](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L410)

Refund what a use consumed, from the deltas the system recorded on its usage card.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow whose use is refunded. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean`\>

Whether anything was refunded.

***

### removeAttackDisadvantage()

```ts
function removeAttackDisadvantage(workflow: Workflow, source: string): void;
```

Defined in: [utilities/workflowUtils.mjs:685](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L685)

Remove one source of disadvantage midi added to the workflow's attack roll, such as 'range' or 'nearbyFoe'.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |
| `source` | `string` | Midi's source key. |

#### Returns

`void`

***

### removeTargets()

```ts
function removeTargets(
   workflow: Workflow, 
   tokens: TokenDocument[], 
   userId?: string
): Promise<void>;
```

Defined in: [utilities/workflowUtils.mjs:778](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L778)

Drop tokens from the workflow's targets, and from the user's own targeting.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `workflow` | `Workflow` | `undefined` | Workflow in progress. |
| `tokens` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] | `undefined` | Tokens to drop. |
| `userId?` | `string` | `game.user.id` | User whose targets are set. Defaults to the current user. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

***

### rerollDamageDice()

```ts
function rerollDamageDice(
   workflow: Workflow, 
   selection: string[], 
   document: Item5e
): Promise<void>;
```

Defined in: [utilities/workflowUtils.mjs:609](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L609)

Reroll the chosen damage dice of a workflow in place and post the new results.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow whose damage rolls change. |
| `selection` | `string`[] | Die keys from [dialogUtils.selectDie](../wiki/dialogUtils#selectdie). |
| `document` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item that supplies roll data and names the reroll. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

***

### rerollKeepDamage()

```ts
function rerollKeepDamage(
   workflow: Workflow, 
   document: Item5e, 
   options?: object
): Promise<boolean>;
```

Defined in: [utilities/workflowUtils.mjs:654](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L654)

Roll the workflow's damage rolls a second time and keep one set.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow whose damage rolls change. |
| `document` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item that names the reroll. |
| `options?` | \{ `count?`: `number`; `keep?`: `""` \| `"higher"`; \} | Additional options. |
| `options.count?` | `number` | Only reroll this many rolls from the start of the damage rolls. |
| `options.keep?` | `""` \| `"higher"` | Keep the higher total, or ask which to keep. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean`\>

True when the second set was kept.

***

### rollConfiguredSource()

```ts
function rollConfiguredSource(
   bonus: RollBonus, 
   config: object, 
   targets?: Token5e[]
): Promise<void | Workflow>;
```

Defined in: [utilities/workflowUtils.mjs:929](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L929)

Use the item or activity a bonus is configured to roll.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `bonus` | `RollBonus` | `undefined` | Bonus carrying the source document. |
| `config` | `object` | `undefined` | Generic macro config, supplying rollItem, rollActivity and consume. |
| `targets?` | [`Token5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/canvas/token.mjs)[] | `[]` | Targets the use is rolled against. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void` \| `Workflow`\>

***

### setActivity()

```ts
function setActivity(workflow: Workflow, activityData: object): void;
```

Defined in: [utilities/workflowUtils.mjs:581](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L581)

Swap the workflow's activity for a modified copy, by cloning its item in memory.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |
| `activityData` | `object` | Replacement data for the activity currently in use. |

#### Returns

`void`

***

### setDamageItemDamage()

```ts
function setDamageItemDamage(
   ditem: object, 
   damageAmount: number, 
   adjustRaw?: boolean
): void;
```

Defined in: [utilities/workflowUtils.mjs:441](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L441)

Replace a damage item's total, splitting it across temporary and real hit points.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `ditem` | `object` | `undefined` | Midi damage item, from workflow.damageList. |
| `damageAmount` | `number` | `undefined` | Replacement damage total. |
| `adjustRaw?` | `boolean` | `true` | Also overwrite the raw damage detail, which drives the damage card. |

#### Returns

`void`

***

### setItem()

```ts
function setItem(workflow: Workflow, item: Item5e): void;
```

Defined in: [utilities/workflowUtils.mjs:572](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L572)

Swap the workflow's item for a modified copy, in memory.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Replacement item, holding an activity with the current activity's id. |

#### Returns

`void`

***

### setNotSustainedRoll()

```ts
function setNotSustainedRoll(workflow: Workflow): void;
```

Defined in: [utilities/workflowUtils.mjs:432](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L432)

Treat this workflow as the initial cast of a spell.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |

#### Returns

`void`

***

### setWorkflowProperty()

```ts
function setWorkflowProperty(
   workflow: object | Workflow, 
   path: string, 
   value: any
): void;
```

Defined in: [utilities/workflowUtils.mjs:454](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L454)

Stash a value on the workflow under CAT's namespace, for reading in a later pass.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `object` \| `Workflow` | The workflow, or an options object for a synthetic roll. |
| `path` | `string` | Dot path below workflowOptions.cat. |
| `value` | `any` | Value to stash, or damage to apply. |

#### Returns

`void`

***

### specialItemUse()

```ts
function specialItemUse(
   item: Item5e, 
   targets: TokenDocument[], 
   sourceFeature: Item5e, 
   options?: object
): Promise<Workflow | undefined>;
```

Defined in: [utilities/workflowUtils.mjs:301](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L301)

[syntheticItemRoll](../wiki/workflowUtils#syntheticitemroll) with the item's activation types overridden to special for the use, through a temporary enchantment.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to use. |
| `targets` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] | Tokens the use is aimed at. |
| `sourceFeature` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Feature granting the special use. Names the enchantment and is its origin. |
| `options?` | \{ `activity?`: [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs); `consumeResources?`: `boolean`; \} | Additional options. |
| `options.activity?` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Use this activity of the item rather than the item itself. |
| `options.consumeResources?` | `boolean` | Spend the resources the activity consumes. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`Workflow` \| `undefined`\>

***

### spendScaledCost()

```ts
function spendScaledCost(
   item: Item5e, 
   activityIdentifier: string, 
   amount: number
): Promise<Workflow | undefined>;
```

Defined in: [utilities/workflowUtils.mjs:172](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L172)

Spend an activity's consumption at a scaled amount without triggering its parent.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to use. |
| `activityIdentifier` | `string` | The hidden cost activity. |
| `amount` | `number` | Scaling amount the consumption is multiplied by. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`Workflow` \| `undefined`\>

***

### syntheticActivityDataRoll()

```ts
function syntheticActivityDataRoll(
   activityData: object, 
   item: Item5e, 
   targets?: TokenDocument[], 
   options?: object
): Promise<Workflow | undefined>;
```

Defined in: [utilities/workflowUtils.mjs:145](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L145)

[syntheticActivityRoll](../wiki/workflowUtils#syntheticactivityroll) for activity data that is not on the item, such as a modified copy.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activityData` | `object` | Activity data to roll, which need not exist on the item. |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item the in-memory activity belongs to. |
| `targets?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] | Tokens the use is aimed at. |
| `options?` | \{ `atLevel?`: `number`; `config?`: `object`; `consumeResources?`: `boolean`; `dialog?`: `object`; `fast?`: `boolean`; `message?`: `object`; `options?`: `object`; `spellSlot?`: `boolean`; `userId?`: `string`; \} | Additional options. |
| `options.atLevel?` | `number` | Cast at this spell level, if the actor has an equivalent slot. |
| `options.config?` | `object` | Merged over the usage config. |
| `options.consumeResources?` | `boolean` | `true` spends the resources the activity consumes. An array of indices uses those specific consumption targets only. |
| `options.dialog?` | `object` | Usage dialog configuration. |
| `options.fast?` | `boolean` | Skip the attack and damage prompts. |
| `options.message?` | `object` | Chat message configuration. |
| `options.options?` | `object` | Merged over midi's workflow options. |
| `options.spellSlot?` | `boolean` | Spend a spell slot. |
| `options.userId?` | `string` | User the roll is performed as. Defaults to the actor's first owner. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`Workflow` \| `undefined`\>

***

### syntheticActivityRoll()

```ts
function syntheticActivityRoll(
   activity: Activity, 
   targets?: TokenDocument[], 
   options?: object
): Promise<Workflow | undefined>;
```

Defined in: [utilities/workflowUtils.mjs:125](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L125)

[completeActivityUse](../wiki/workflowUtils#completeactivityuse) with the prompts skipped and damage rolled automatically.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | `undefined` | Activity to use. |
| `targets?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] | `[]` | Tokens the use is aimed at. |
| `options?` | \{ `atLevel?`: `number`; `config?`: `object`; `consumeResources?`: `boolean` \| `number`[]; `dialog?`: `object`; `fast?`: `boolean`; `message?`: `object`; `options?`: `object`; `spellSlot?`: `boolean`; `userId?`: `string`; \} | `{}` | Additional options. |
| `options.atLevel?` | `number` | `undefined` | Cast at this spell level, if the actor has an equivalent slot. |
| `options.config?` | `object` | `{}` | Merged over the usage config. |
| `options.consumeResources?` | `boolean` \| `number`[] | `undefined` | `true` spends the resources the activity consumes. An array of indices uses those specific consumption targets only. |
| `options.dialog?` | `object` | `{}` | Usage dialog configuration. |
| `options.fast?` | `boolean` | `true` | Skip the attack and damage prompts. |
| `options.message?` | `object` | `{}` | Chat message configuration. |
| `options.options?` | `object` | `{}` | Merged over midi's workflow options. |
| `options.spellSlot?` | `boolean` | `true` | Spend a spell slot. |
| `options.userId?` | `string` | `undefined` | User the roll is performed as. Defaults to the actor's first owner. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`Workflow` \| `undefined`\>

***

### syntheticItemDataRoll()

```ts
function syntheticItemDataRoll(
   itemData: object, 
   actor: Actor5e, 
   targets?: TokenDocument[], 
   options?: object
): Promise<Workflow | undefined>;
```

Defined in: [utilities/workflowUtils.mjs:271](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L271)

[syntheticItemRoll](../wiki/workflowUtils#syntheticitemroll) for item data that is not on the actor, such as a compendium copy.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `itemData` | `object` | `undefined` | Item data to roll, which need not exist on the actor. |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | `undefined` | Actor the in-memory item belongs to. |
| `targets?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] | `[]` | Tokens the use is aimed at. |
| `options?` | \{ `atLevel?`: `number`; `config?`: `object`; `consumeResources?`: `boolean`; `dialog?`: `object`; `fast?`: `boolean`; `message?`: `object`; `options?`: `object`; `spellSlot?`: `boolean`; `userId?`: `string`; \} | `{}` | Additional options. |
| `options.atLevel?` | `number` | `undefined` | Cast at this spell level, if the actor has an equivalent slot. |
| `options.config?` | `object` | `{}` | Merged over the usage config. |
| `options.consumeResources?` | `boolean` | `true` | Spend the resources the activity consumes. |
| `options.dialog?` | `object` | `{}` | Usage dialog configuration. |
| `options.fast?` | `boolean` | `true` | Skip the attack and damage prompts. |
| `options.message?` | `object` | `{}` | Chat message configuration. |
| `options.options?` | `object` | `{}` | Merged over midi's workflow options. |
| `options.spellSlot?` | `boolean` | `true` | Spend a spell slot. |
| `options.userId?` | `string` | `undefined` | User the roll is performed as. Defaults to the actor's first owner. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`Workflow` \| `undefined`\>

***

### syntheticItemRoll()

```ts
function syntheticItemRoll(
   item: Item5e, 
   targets?: TokenDocument[], 
   options?: object
): Promise<Workflow | undefined>;
```

Defined in: [utilities/workflowUtils.mjs:251](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L251)

[completeItemUse](../wiki/workflowUtils#completeitemuse) with the prompts skipped and damage rolled automatically.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | `undefined` | Item to use. |
| `targets?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] | `[]` | Tokens the use is aimed at. |
| `options?` | \{ `atLevel?`: `number`; `config?`: `object`; `consumeResources?`: `boolean`; `dialog?`: `object`; `fast?`: `boolean`; `message?`: `object`; `options?`: `object`; `spellSlot?`: `boolean`; `userId?`: `string`; \} | `{}` | Additional options. |
| `options.atLevel?` | `number` | `undefined` | Cast at this spell level, if the actor has an equivalent slot. |
| `options.config?` | `object` | `{}` | Merged over the usage config. |
| `options.consumeResources?` | `boolean` | `true` | Spend the resources the activity consumes. |
| `options.dialog?` | `object` | `{}` | Usage dialog configuration. |
| `options.fast?` | `boolean` | `true` | Skip the attack and damage prompts. |
| `options.message?` | `object` | `{}` | Chat message configuration. |
| `options.options?` | `object` | `{}` | Merged over midi's workflow options. |
| `options.spellSlot?` | `boolean` | `true` | Spend a spell slot. |
| `options.userId?` | `string` | `undefined` | User the roll is performed as. Defaults to the actor's first owner. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`Workflow` \| `undefined`\>

***

### updateTargets()

```ts
function updateTargets(
   workflow: Workflow, 
   targets: 
  | TokenDocument[]
  | Set<TokenDocument>, 
   userId?: string
): Promise<void>;
```

Defined in: [utilities/workflowUtils.mjs:766](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/workflowUtils.mjs#L766)

Replace the workflow's targets, and the user's own targeting.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `workflow` | `Workflow` | `undefined` | Workflow in progress. |
| `targets` | \| [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] \| [`Set`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)\<[`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)\> | `undefined` | Tokens the use is aimed at. |
| `userId?` | `string` | `game.user.id` | User whose targets are set. Defaults to the current user. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>
