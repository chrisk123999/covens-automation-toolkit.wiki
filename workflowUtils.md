[CAT API](../wiki/API) / workflowUtils

# workflowUtils

```ts
workflowUtils: object;
```

Defined in: [utilities/workflowUtils.mjs:932](https://github.com/chrisk123999/covens-automation-toolkit/blob/b96e82c169680c47c571cf795576d64f3754b08e/scripts/utilities/workflowUtils.mjs#L932)

## Type Declaration

### addAttackRollPart

```ts
addAttackRollPart: (workflow: Workflow, formula: string | number) => void;
```

Add a part to the workflow's attack roll formula before it is rolled.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |
| `formula` | `string` \| `number` | Formula to add, such as '-1d4'. |

#### Returns

`void`

### addMacroConditions

```ts
addMacroConditions: (workflow: Workflow, conditions: string | string[]) => void;
```

Mark the workflow with conditions that may be applied programmatically. Used for condition resistance and vulnerability.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |
| `conditions` | `string` \| `string`[] | Condition ids to flag. |

#### Returns

`void`

### addTargetAC

```ts
addTargetAC: (workflow: Workflow, actor: Actor5e, amount: number) => void;
```

Raise a target's AC against the workflow's attack roll only. Use before midi checks hits.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |
| `actor` | `Actor5e` | Targeted actor. |
| `amount` | `number` | AC to add. |

#### Returns

`void`

### applyDamage

```ts
applyDamage: (tokens: TokenDocument[] | Set<TokenDocument>, value: number, damageType: string, options?: object) => Promise<string[]>;
```

Apply damage directly to tokens, without a workflow.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `tokens` | `TokenDocument`[] \| `Set`\<`TokenDocument`\> | Tokens taking the damage. |
| `value` | `number` | Damage to apply. |
| `damageType` | `string` | Damage type to apply it as. |
| `options?` | \{ `properties?`: `string`[]; \} | Additional options. |
| `options.properties?` | `string`[] | Damage properties, such as falling. |

#### Returns

`Promise`\<`string`[]\>

ChatMessage uuids

### applyWorkflowDamage

```ts
applyWorkflowDamage: (sourceToken: TokenDocument, damageRoll: Roll, damageType: string, targets: TokenDocument[], options?: object) => DamageOnlyWorkflow;
```

Apply an already-evaluated roll as damage from a source token, with its own chat card.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `sourceToken` | `TokenDocument` | Token dealing the damage. |
| `damageRoll` | `Roll` | Evaluated roll to apply. |
| `damageType` | `string` | Damage type to apply it as. |
| `targets` | `TokenDocument`[] | Tokens the use is aimed at. |
| `options?` | \{ `flavor?`: `string`; `itemCardUuid?`: `string`; `sourceItem?`: `any`; \} | Additional options. |
| `options.flavor?` | `string` | Flavour text for the chat card. |
| `options.itemCardUuid?` | `string` | 'new' posts a fresh card. |
| `options.sourceItem?` | `any` | Names and illustrates the card. |

#### Returns

`DamageOnlyWorkflow`

### bonusAC

```ts
bonusAC: (workflow: Workflow, hitData: HitData, value: number, attribution?: object) => void;
```

Change the AC for a target with optional attribution in the chat card.
Use within `bonusAC` or `changeHit` macro passes only.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | - |
| `hitData` | `HitData` | Token hit data provided by the `bonusAC` and `changeHit` macro passes. |
| `value` | `number` | Added to target AC. |
| `attribution?` | \{ `document?`: `any`; `icon?`: `string`; `img?`: `string`; `tooltip?`: `string`; \} | - |
| `attribution.document?` | `any` | tooltip and img are taken from this document unless overrides are provided. |
| `attribution.icon?` | `string` | CSS class for a font awesome icon. |
| `attribution.img?` | `string` | Filepath for an image icon. |
| `attribution.tooltip?` | `string` | Localized string tooltip on the icon. |

#### Returns

`void`

### bonusAttack

```ts
bonusAttack: (workflow: Workflow, formula: string | number) => Promise<void>;
```

Add a term to the workflow's attack roll.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |
| `formula` | `string` \| `number` | Formula to roll. |

#### Returns

`Promise`\<`void`\>

### bonusDamage

```ts
bonusDamage: (workflow: Workflow, formula: string | number, options?: object) => Promise<void>;
```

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

`Promise`\<`void`\>

### changeHit

```ts
changeHit: (workflow: Workflow, hitData: HitData, value: boolean, attribution?: object) => void;
```

Change the hit state for a target with optional attribution in the chat card.
Use within `bonusAC` or `changeHit` macro passes only.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | - |
| `hitData` | `HitData` | Token hit data provided by the `bonusAC` and `changeHit` macro passes. |
| `value` | `boolean` | The hit is set to this value. |
| `attribution?` | \{ `document?`: `any`; `icon?`: `string`; `img?`: `string`; `tooltip?`: `string`; \} | - |
| `attribution.document?` | `any` | tooltip and img are taken from this document unless overrides are provided. |
| `attribution.icon?` | `string` | CSS class for a font awesome icon. |
| `attribution.img?` | `string` | Filepath for an image icon. |
| `attribution.tooltip?` | `string` | Localized string tooltip on the icon. |

#### Returns

`void`

### completeActivityUse

```ts
completeActivityUse: (activity: Activity, targets?: TokenDocument[], options?: object) => Promise<any>;
```

Use an activity through midi, rolling as the actor's owner when the current user lacks permission.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `activity` | `Activity` | `undefined` | Activity to use. |
| `targets?` | `TokenDocument`[] | `[]` | Tokens the use is aimed at. |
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

`Promise`\<`any`\>

Undefined when midi declines the use.

### completeItemUse

```ts
completeItemUse: (item: Item5e, targets?: TokenDocument[], options?: object) => Promise<any>;
```

Use an item through midi, rolling as the actor's owner when the current user lacks permission. Sets returned by midi across clients are rebuilt, since they arrive as arrays.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `item` | `Item5e` | `undefined` | Item to use. |
| `targets?` | `TokenDocument`[] | `[]` | Tokens the use is aimed at. |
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

`Promise`\<`any`\>

Undefined when midi declines the use.

### expandAttackCriticalRange

```ts
expandAttackCriticalRange: (workflow: Workflow, amount?: number) => void;
```

Lower the critical threshold of the workflow's attack roll before it is rolled.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `workflow` | `Workflow` | `undefined` | Workflow in progress. |
| `amount?` | `number` | `1` | How far to lower the threshold. |

#### Returns

`void`

### getActionType

```ts
getActionType: (workflow: Workflow) => string | undefined;
```

The activity's action type for the attack mode in play, such as mwak or rsak.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |

#### Returns

`string` \| `undefined`

Undefined when the workflow has no activity.

### getCastLevel

```ts
getCastLevel: (workflow: Workflow) => number | undefined;
```

The level this was cast at, falling back to the item's base level.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |

#### Returns

`number` \| `undefined`

Undefined when no cast data is available.

### getConfigActivity

```ts
getConfigActivity: (config: object) => Promise<any>;
```

The activity a roll was requested by, from CAT's workflow data or midi-qol's save request.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `config` | `object` | Roll configuration. |

#### Returns

`Promise`\<`any`\>

### getDamageDealt

```ts
getDamageDealt: (workflow: Workflow, token?: any) => number;
```

Hit points and temporary hit points the workflow's damage actually removed.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow whose damage has been applied. |
| `token?` | `any` | Only count damage to this token's actor. |

#### Returns

`number`

### getDamageTypes

```ts
getDamageTypes: (damageRolls: Roll[]) => Set<string>;
```

Every damage type present across these rolls.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `damageRolls` | `Roll`[] | Rolls to read the types from. |

#### Returns

`Set`\<`string`\>

### getMacroConditions

```ts
getMacroConditions: (workflow: Workflow) => Set<string>;
```

Conditions flagged by addMacroConditions as applied programmatically.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |

#### Returns

`Set`\<`string`\>

### getPreTargetingTargets

```ts
getPreTargetingTargets: (config: object) => TokenDocument[];
```

The tokens an activity is about to target, read in a pre-targeting pass: midi-qol's requested targets, else the user's targets.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `config` | `object` | Activity use config. |

#### Returns

`TokenDocument`[]

### getRange

```ts
getRange: (workflow: Workflow) => number | undefined;
```

Get midi-qol's measured range for the workflow in feet.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |

#### Returns

`number` \| `undefined`

### getSaveSource

```ts
getSaveSource: (config: object) => 
  | {
  activity: any;
  actor: Actor;
  item: Item5e;
}
  | undefined;
```

The activity, item and actor that forced this saving throw, read from the save config.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `config` | `object` | Save roll config. |

#### Returns

  \| \{
  `activity`: `any`;
  `actor`: `Actor`;
  `item`: `Item5e`;
\}
  \| `undefined`

Undefined when no source actor is found.

### getScaledDuration

```ts
getScaledDuration: (workflow: Workflow) => number;
```

How long a spell lasts once scaled by the level it was cast at, capped at a day.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |

#### Returns

`number`

Duration in seconds.

### getWorkflowProperty

```ts
getWorkflowProperty: (workflow: any, path: string) => any;
```

Read a value stashed by setWorkflowProperty.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `any` | Workflow in progress. |
| `path` | `string` | Dot path below workflowOptions.cat. |

#### Returns

`any`

### grantRollModifier

```ts
grantRollModifier: (options: object, type: "adv" | "dis" | "succeed" | "fail", tokenID: string, attributionID: string, attributionDisplay?: string) => void;
```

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

### isAttackType

```ts
isAttackType: (workflow: Workflow, type: 
  | "attack"
  | "meleeAttack"
  | "rangedAttack"
  | "weaponAttack"
  | "spellAttack"
  | "rangedWeaponAttack"
  | "meleeWeaponAttack"
  | "rangedSpellAttack"
  | "meleeSpellAttack") => boolean;
```

Whether this workflow is an attack of the given category.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `workflow` | `Workflow` | `undefined` | Workflow in progress. |
| `type?` | \| `"attack"` \| `"meleeAttack"` \| `"rangedAttack"` \| `"weaponAttack"` \| `"spellAttack"` \| `"rangedWeaponAttack"` \| `"meleeWeaponAttack"` \| `"rangedSpellAttack"` \| `"meleeSpellAttack"` | `'attack'` | Attack category to test for. |

#### Returns

`boolean`

### isSustainedRoll

```ts
isSustainedRoll: (workflow: Workflow) => boolean;
```

Whether this roll is a continuation rather than a fresh use: over time effects, automation-only activities, and spells cast without spending a slot.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |

#### Returns

`boolean`

### modifyDamageAppliedFlat

```ts
modifyDamageAppliedFlat: (ditem: object, modificationAmount: number, options?: object) => void;
```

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

### negateDamageItemDamage

```ts
negateDamageItemDamage: (ditem: object) => void;
```

Zero every damage total on a damage item, leaving hit points untouched.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `ditem` | `object` | Midi damage item, from workflow.damageList. |

#### Returns

`void`

### preventZeroHP

```ts
preventZeroHP: (ditem: object, options?: object) => void;
```

Rewrite a damage item so the target survives on the given hit points.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `ditem` | `object` | Midi damage item, from workflow.damageList. |
| `options?` | \{ `actor?`: `any`; `deathOnly?`: `boolean`; `killedOutright?`: `boolean`; `targetHP?`: `number`; \} | Additional options. |
| `options.actor?` | `any` | Required by deathOnly and killedOutright. |
| `options.deathOnly?` | `boolean` | Only intervene when the damage would kill outright. |
| `options.killedOutright?` | `boolean` | Only intervene when the damage would not kill outright. |
| `options.targetHP?` | `number` | Hit points the target is left on. |

#### Returns

`void`

### refundUse

```ts
refundUse: (workflow: Workflow) => Promise<boolean>;
```

Refund what a use consumed, from the deltas the system recorded on its usage card.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow whose use is refunded. |

#### Returns

`Promise`\<`boolean`\>

Whether anything was refunded.

### removeAttackDisadvantage

```ts
removeAttackDisadvantage: (workflow: Workflow, source: string) => void;
```

Remove one source of disadvantage midi added to the workflow's attack roll, such as 'range' or 'nearbyFoe'.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |
| `source` | `string` | Midi's source key. |

#### Returns

`void`

### removeTargets

```ts
removeTargets: (workflow: Workflow, tokens: TokenDocument[], userId: string) => Promise<void>;
```

Drop tokens from the workflow's targets, and from the user's own targeting.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `workflow` | `Workflow` | `undefined` | Workflow in progress. |
| `tokens` | `TokenDocument`[] | `undefined` | Tokens to drop. |
| `userId?` | `string` | `game.user.id` | User whose targets are set. Defaults to the current user. |

#### Returns

`Promise`\<`void`\>

### rerollDamageDice

```ts
rerollDamageDice: (workflow: Workflow, selection: string[], document: Item5e) => Promise<void>;
```

Reroll the chosen damage dice of a workflow in place and post the new results.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow whose damage rolls change. |
| `selection` | `string`[] | Die keys from dialogUtils.selectDie. |
| `document` | `Item5e` | Item that supplies roll data and names the reroll. |

#### Returns

`Promise`\<`void`\>

### rerollKeepDamage

```ts
rerollKeepDamage: (workflow: Workflow, document: Item5e, options?: object) => Promise<boolean>;
```

Roll the workflow's damage rolls a second time and keep one set.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow whose damage rolls change. |
| `document` | `Item5e` | Item that names the reroll. |
| `options?` | \{ `count?`: `number`; `keep?`: `""` \| `"higher"`; \} | Additional options. |
| `options.count?` | `number` | Only reroll this many rolls from the start of the damage rolls. |
| `options.keep?` | `""` \| `"higher"` | Keep the higher total, or ask which to keep. |

#### Returns

`Promise`\<`boolean`\>

True when the second set was kept.

### rollConfiguredSource

```ts
rollConfiguredSource: (bonus: RollBonus, config: object, targets?: Token5e[]) => Promise<any>;
```

Use the item or activity a bonus is configured to roll.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `bonus` | `RollBonus` | `undefined` | Bonus carrying the source document. |
| `config` | `object` | `undefined` | Generic macro config, supplying rollItem, rollActivity and consume. |
| `targets?` | `Token5e`[] | `[]` | Targets the use is rolled against. |

#### Returns

`Promise`\<`any`\>

### setActivity

```ts
setActivity: (workflow: Workflow, activityData: object) => void;
```

Swap the workflow's activity for a modified copy, by cloning its item in memory.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |
| `activityData` | `object` | Replacement data for the activity currently in use. |

#### Returns

`void`

### setDamageItemDamage

```ts
setDamageItemDamage: (ditem: object, damageAmount: number, adjustRaw?: boolean) => void;
```

Replace a damage item's total, splitting it across temporary and real hit points.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `ditem` | `object` | `undefined` | Midi damage item, from workflow.damageList. |
| `damageAmount` | `number` | `undefined` | Replacement damage total. |
| `adjustRaw?` | `boolean` | `true` | Also overwrite the raw damage detail, which drives the damage card. |

#### Returns

`void`

### setItem

```ts
setItem: (workflow: Workflow, item: Item5e) => void;
```

Swap the workflow's item for a modified copy, in memory.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | Workflow in progress. |
| `item` | `Item5e` | Replacement item, holding an activity with the current activity's id. |

#### Returns

`void`

### setNotSustainedRoll

```ts
setNotSustainedRoll: (workflow: Workflow) => void;
```

Treat this workflow as the initial cast of a spell.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `Workflow` | - |

#### Returns

`void`

### setWorkflowProperty

```ts
setWorkflowProperty: (workflow: any, path: string, value: any) => void;
```

Stash a value on the workflow under CAT's namespace, for reading in a later pass.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workflow` | `any` | The workflow, or an options object for a synthetic roll. |
| `path` | `string` | Dot path below workflowOptions.cat. |
| `value` | `any` | Value to stash, or damage to apply. |

#### Returns

`void`

### specialItemUse

```ts
specialItemUse: (item: Item5e, targets: TokenDocument[], sourceFeature: Item5e, options?: object) => Promise<any>;
```

syntheticItemRoll with the item's activation types overridden to special for the use, through a temporary enchantment.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | Item to use. |
| `targets` | `TokenDocument`[] | Tokens the use is aimed at. |
| `sourceFeature` | `Item5e` | Feature granting the special use. Names the enchantment and is its origin. |
| `options?` | \{ `activity?`: `any`; `consumeResources?`: `boolean`; \} | Additional options. |
| `options.activity?` | `any` | Use this activity of the item rather than the item itself. |
| `options.consumeResources?` | `boolean` | Spend the resources the activity consumes. |

#### Returns

`Promise`\<`any`\>

### spendScaledCost

```ts
spendScaledCost: (item: Item5e, activityIdentifier: string, amount: number) => Promise<any>;
```

Spend an activity's consumption at a scaled amount without triggering its parent.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | Item to use. |
| `activityIdentifier` | `string` | The hidden cost activity. |
| `amount` | `number` | Scaling amount the consumption is multiplied by. |

#### Returns

`Promise`\<`any`\>

### syntheticActivityDataRoll

```ts
syntheticActivityDataRoll: (activityData: object, item: Item5e, targets?: TokenDocument[], options?: object) => Promise<any>;
```

syntheticActivityRoll for activity data that is not on the item, such as a modified copy.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activityData` | `object` | Activity data to roll, which need not exist on the item. |
| `item` | `Item5e` | Item the in-memory activity belongs to. |
| `targets?` | `TokenDocument`[] | Tokens the use is aimed at. |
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

`Promise`\<`any`\>

### syntheticActivityRoll

```ts
syntheticActivityRoll: (activity: Activity, targets?: TokenDocument[], options?: object) => Promise<any>;
```

completeActivityUse with the prompts skipped and damage rolled automatically.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `activity` | `Activity` | `undefined` | Activity to use. |
| `targets?` | `TokenDocument`[] | `[]` | Tokens the use is aimed at. |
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

`Promise`\<`any`\>

### syntheticItemDataRoll

```ts
syntheticItemDataRoll: (itemData: object, actor: Actor5e, targets?: TokenDocument[], options?: object) => Promise<any>;
```

syntheticItemRoll for item data that is not on the actor, such as a compendium copy.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `itemData` | `object` | `undefined` | Item data to roll, which need not exist on the actor. |
| `actor` | `Actor5e` | `undefined` | Actor the in-memory item belongs to. |
| `targets?` | `TokenDocument`[] | `[]` | Tokens the use is aimed at. |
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

`Promise`\<`any`\>

### syntheticItemRoll

```ts
syntheticItemRoll: (item: Item5e, targets?: TokenDocument[], options?: object) => Promise<any>;
```

completeItemUse with the prompts skipped and damage rolled automatically.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `item` | `Item5e` | `undefined` | Item to use. |
| `targets?` | `TokenDocument`[] | `[]` | Tokens the use is aimed at. |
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

`Promise`\<`any`\>

### updateTargets

```ts
updateTargets: (workflow: Workflow, targets: TokenDocument[] | Set<TokenDocument>, userId: string) => Promise<void>;
```

Replace the workflow's targets, and the user's own targeting.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `workflow` | `Workflow` | `undefined` | Workflow in progress. |
| `targets` | `TokenDocument`[] \| `Set`\<`TokenDocument`\> | `undefined` | Tokens the use is aimed at. |
| `userId?` | `string` | `game.user.id` | User whose targets are set. Defaults to the current user. |

#### Returns

`Promise`\<`void`\>
