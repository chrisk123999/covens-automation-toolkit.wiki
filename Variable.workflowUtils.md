[CAT API](../wiki/API) / workflowUtils

# workflowUtils

> **workflowUtils**: `object`

Defined in: [utilities/workflowUtils.mjs:932](https://github.com/chrisk123999/covens-automation-toolkit/blob/fbc6e7f2e5c21b30bf216b1f7e4576964aa68d51/scripts/utilities/workflowUtils.mjs#L932)

## Type Declaration

### addAttackRollPart

> **addAttackRollPart**: (`workflow`, `formula`) => `void`

Add a part to the workflow's attack roll formula before it is rolled.

#### Parameters

##### workflow

`Workflow`

Workflow in progress.

##### formula

`string` \| `number`

Formula to add, such as '-1d4'.

#### Returns

`void`

### addMacroConditions

> **addMacroConditions**: (`workflow`, `conditions`) => `void`

Mark the workflow with conditions that may be applied programmatically. Used for condition resistance and vulnerability.

#### Parameters

##### workflow

`Workflow`

Workflow in progress.

##### conditions

`string` \| `string`[]

Condition ids to flag.

#### Returns

`void`

### addTargetAC

> **addTargetAC**: (`workflow`, `actor`, `amount`) => `void`

Raise a target's AC against the workflow's attack roll only. Use before midi checks hits.

#### Parameters

##### workflow

`Workflow`

Workflow in progress.

##### actor

`Actor5e`

Targeted actor.

##### amount

`number`

AC to add.

#### Returns

`void`

### applyDamage

> **applyDamage**: (`tokens`, `value`, `damageType`, `options?`) => `Promise`\<`string`[]\>

Apply damage directly to tokens, without a workflow.

#### Parameters

##### tokens

`TokenDocument`[] \| `Set`\<`TokenDocument`\>

Tokens taking the damage.

##### value

`number`

Damage to apply.

##### damageType

`string`

Damage type to apply it as.

##### options?

Additional options.

###### properties?

`string`[] = `[]`

Damage properties, such as falling.

#### Returns

`Promise`\<`string`[]\>

ChatMessage uuids

### applyWorkflowDamage

> **applyWorkflowDamage**: (`sourceToken`, `damageRoll`, `damageType`, `targets`, `options?`) => `DamageOnlyWorkflow`

Apply an already-evaluated roll as damage from a source token, with its own chat card.

#### Parameters

##### sourceToken

`TokenDocument`

Token dealing the damage.

##### damageRoll

`Roll`

Evaluated roll to apply.

##### damageType

`string`

Damage type to apply it as.

##### targets

`TokenDocument`[]

Tokens the use is aimed at.

##### options?

Additional options.

###### flavor?

`string`

Flavour text for the chat card.

###### itemCardUuid?

`string` = `'new'`

'new' posts a fresh card.

###### sourceItem?

`any`

Names and illustrates the card.

#### Returns

`DamageOnlyWorkflow`

### bonusAC

> **bonusAC**: (`workflow`, `hitData`, `value`, `attribution?`) => `void`

Change the AC for a target with optional attribution in the chat card.
Use within `bonusAC` or `changeHit` macro passes only.

#### Parameters

##### workflow

`Workflow`

##### hitData

`HitData`

Token hit data provided by the `bonusAC` and `changeHit` macro passes.

##### value

`number`

Added to target AC.

##### attribution?

###### document?

`any`

tooltip and img are taken from this document unless overrides are provided.

###### icon?

`string`

CSS class for a font awesome icon.

###### img?

`string`

Filepath for an image icon.

###### tooltip?

`string`

Localized string tooltip on the icon.

#### Returns

`void`

### bonusAttack

> **bonusAttack**: (`workflow`, `formula`) => `Promise`\<`void`\>

Add a term to the workflow's attack roll.

#### Parameters

##### workflow

`Workflow`

Workflow in progress.

##### formula

`string` \| `number`

Formula to roll.

#### Returns

`Promise`\<`void`\>

### bonusDamage

> **bonusDamage**: (`workflow`, `formula`, `options?`) => `Promise`\<`void`\>

Append an extra damage roll to a workflow after its damage has been rolled.

#### Parameters

##### workflow

`Workflow`

Workflow in progress.

##### formula

`string` \| `number`

Formula to roll.

##### options?

Additional options.

###### damageType?

`string` = `workflow.defaultDamageType`

Defaults to the workflow's own damage type.

###### ignoreCrit?

`boolean` = `false`

Do not double the dice on a critical hit.

###### source?

`string`

What granted this damage, shown as attribution on manual rolls.

#### Returns

`Promise`\<`void`\>

### changeHit

> **changeHit**: (`workflow`, `hitData`, `value`, `attribution?`) => `void`

Change the hit state for a target with optional attribution in the chat card.
Use within `bonusAC` or `changeHit` macro passes only.

#### Parameters

##### workflow

`Workflow`

##### hitData

`HitData`

Token hit data provided by the `bonusAC` and `changeHit` macro passes.

##### value

`boolean`

The hit is set to this value.

##### attribution?

###### document?

`any`

tooltip and img are taken from this document unless overrides are provided.

###### icon?

`string`

CSS class for a font awesome icon.

###### img?

`string`

Filepath for an image icon.

###### tooltip?

`string`

Localized string tooltip on the icon.

#### Returns

`void`

### completeActivityUse

> **completeActivityUse**: (`activity`, `targets?`, `options?`) => `Promise`\<`any`\>

Use an activity through midi, rolling as the actor's owner when the current user lacks permission.

#### Parameters

##### activity

`Activity`

Activity to use.

##### targets?

`TokenDocument`[] = `[]`

Tokens the use is aimed at.

##### options?

Additional options.

###### atLevel?

`number`

Cast at this spell level, if the actor has an equivalent slot.

###### autoDamage?

`boolean` = `true`

Roll damage by midi's autoRollDamage setting, or on hit when it is off.

###### config?

`object` = `{}`

Merged over the usage config.

###### consumeResources?

`boolean`

`true` spends the resources the activity consumes. An array of indices uses those specific consumption targets only.

###### dialog?

`object` = `{}`

Usage dialog configuration.

###### fast?

`boolean` = `false`

Skip the attack and damage prompts.

###### message?

`object` = `{}`

Chat message configuration.

###### options?

`object` = `{}`

Merged over midi's workflow options.

###### spellSlot?

`boolean` = `true`

Spend a spell slot.

###### userId?

`string`

User the roll is performed as. Defaults to the actor's first owner.

#### Returns

`Promise`\<`any`\>

Undefined when midi declines the use.

### completeItemUse

> **completeItemUse**: (`item`, `targets?`, `options?`) => `Promise`\<`any`\>

Use an item through midi, rolling as the actor's owner when the current user lacks permission. Sets returned by midi across clients are rebuilt, since they arrive as arrays.

#### Parameters

##### item

`Item5e`

Item to use.

##### targets?

`TokenDocument`[] = `[]`

Tokens the use is aimed at.

##### options?

Additional options.

###### atLevel?

`number`

Cast at this spell level, if the actor has an equivalent slot.

###### autoDamage?

`boolean` = `true`

Roll damage by midi's autoRollDamage setting, or on hit when it is off.

###### config?

`object` = `{}`

Merged over the usage config.

###### consumeResources?

`boolean` = `true`

Spend the resources the activity consumes.

###### dialog?

`object` = `{}`

Usage dialog configuration.

###### fast?

`boolean` = `false`

Skip the attack and damage prompts.

###### message?

`object` = `{}`

Chat message configuration.

###### options?

`object` = `{}`

Merged over midi's workflow options.

###### spellSlot?

`boolean` = `true`

Spend a spell slot.

###### userId?

`string`

User the roll is performed as. Defaults to the actor's first owner.

#### Returns

`Promise`\<`any`\>

Undefined when midi declines the use.

### expandAttackCriticalRange

> **expandAttackCriticalRange**: (`workflow`, `amount?`) => `void`

Lower the critical threshold of the workflow's attack roll before it is rolled.

#### Parameters

##### workflow

`Workflow`

Workflow in progress.

##### amount?

`number` = `1`

How far to lower the threshold.

#### Returns

`void`

### getActionType

> **getActionType**: (`workflow`) => `string` \| `undefined`

The activity's action type for the attack mode in play, such as mwak or rsak.

#### Parameters

##### workflow

`Workflow`

Workflow in progress.

#### Returns

`string` \| `undefined`

Undefined when the workflow has no activity.

### getCastLevel

> **getCastLevel**: (`workflow`) => `number` \| `undefined`

The level this was cast at, falling back to the item's base level.

#### Parameters

##### workflow

`Workflow`

Workflow in progress.

#### Returns

`number` \| `undefined`

Undefined when no cast data is available.

### getConfigActivity

> **getConfigActivity**: (`config`) => `Promise`\<`any`\>

The activity a roll was requested by, from CAT's workflow data or midi-qol's save request.

#### Parameters

##### config

`object`

Roll configuration.

#### Returns

`Promise`\<`any`\>

### getDamageDealt

> **getDamageDealt**: (`workflow`, `token?`) => `number`

Hit points and temporary hit points the workflow's damage actually removed.

#### Parameters

##### workflow

`Workflow`

Workflow whose damage has been applied.

##### token?

`any`

Only count damage to this token's actor.

#### Returns

`number`

### getDamageTypes

> **getDamageTypes**: (`damageRolls`) => `Set`\<`string`\>

Every damage type present across these rolls.

#### Parameters

##### damageRolls

`Roll`[]

Rolls to read the types from.

#### Returns

`Set`\<`string`\>

### getMacroConditions

> **getMacroConditions**: (`workflow`) => `Set`\<`string`\>

Conditions flagged by addMacroConditions as applied programmatically.

#### Parameters

##### workflow

`Workflow`

Workflow in progress.

#### Returns

`Set`\<`string`\>

### getPreTargetingTargets

> **getPreTargetingTargets**: (`config`) => `TokenDocument`[]

The tokens an activity is about to target, read in a pre-targeting pass: midi-qol's requested targets, else the user's targets.

#### Parameters

##### config

`object`

Activity use config.

#### Returns

`TokenDocument`[]

### getRange

> **getRange**: (`workflow`) => `number` \| `undefined`

Get midi-qol's measured range for the workflow in feet.

#### Parameters

##### workflow

`Workflow`

Workflow in progress.

#### Returns

`number` \| `undefined`

### getSaveSource

> **getSaveSource**: (`config`) => \{ `activity`: `any`; `actor`: `Actor`; `item`: `Item5e`; \} \| `undefined`

The activity, item and actor that forced this saving throw, read from the save config.

#### Parameters

##### config

`object`

Save roll config.

#### Returns

\{ `activity`: `any`; `actor`: `Actor`; `item`: `Item5e`; \} \| `undefined`

Undefined when no source actor is found.

### getScaledDuration

> **getScaledDuration**: (`workflow`) => `number`

How long a spell lasts once scaled by the level it was cast at, capped at a day.

#### Parameters

##### workflow

`Workflow`

Workflow in progress.

#### Returns

`number`

Duration in seconds.

### getWorkflowProperty

> **getWorkflowProperty**: (`workflow`, `path`) => `any`

Read a value stashed by setWorkflowProperty.

#### Parameters

##### workflow

`any`

Workflow in progress.

##### path

`string`

Dot path below workflowOptions.cat.

#### Returns

`any`

### grantRollModifier

> **grantRollModifier**: (`options`, `type`, `tokenID`, `attributionID`, `attributionDisplay?`) => `void`

Grant a target the given modifier for their D20 roll. This is useful: - for passing this information into synthetic item rolls - for setting modifers on particular targets during a workflow

#### Parameters

##### options

`object`

Options object for synthetic item rolls, or MidiQOL Workflow.

##### type

`"adv"` \| `"dis"` \| `"succeed"` \| `"fail"`

Attack category to test for.

##### tokenID

`string`

Token the modifier applies to.

##### attributionID

`string`

Identifier for MidiQOL's roll attribution system.

##### attributionDisplay?

`string` = `attributionID`

Localized label for display on the chat card.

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

> **isAttackType**: (`workflow`, `type`) => `boolean`

Whether this workflow is an attack of the given category.

#### Parameters

##### workflow

`Workflow`

Workflow in progress.

##### type?

`"attack"` \| `"meleeAttack"` \| `"rangedAttack"` \| `"weaponAttack"` \| `"spellAttack"` \| `"rangedWeaponAttack"` \| `"meleeWeaponAttack"` \| `"rangedSpellAttack"` \| `"meleeSpellAttack"` = `'attack'`

Attack category to test for.

#### Returns

`boolean`

### isSustainedRoll

> **isSustainedRoll**: (`workflow`) => `boolean`

Whether this roll is a continuation rather than a fresh use: over time effects, automation-only activities, and spells cast without spending a slot.

#### Parameters

##### workflow

`Workflow`

Workflow in progress.

#### Returns

`boolean`

### modifyDamageAppliedFlat

> **modifyDamageAppliedFlat**: (`ditem`, `modificationAmount`, `options?`) => `void`

Add or subtract a flat amount of damage on one target, recalculating the resulting hit points. Use in the `damageFlatReductions` or `damagePercentReductions` macro passes.

#### Parameters

##### ditem

`object`

Midi damage item, from `workflow.damageList`.

##### modificationAmount

`number`

Negative to reduce damage. Reductions are capped at the damage dealt.

##### options?

Additional options.

###### multiplier?

`number` \| `"auto"` = `1`

'auto' applies the target's immunity, resistance and vulnerability.

###### type?

`string` = `'none'`

Damage type of the modification.

#### Returns

`void`

### negateDamageItemDamage

> **negateDamageItemDamage**: (`ditem`) => `void`

Zero every damage total on a damage item, leaving hit points untouched.

#### Parameters

##### ditem

`object`

Midi damage item, from workflow.damageList.

#### Returns

`void`

### preventZeroHP

> **preventZeroHP**: (`ditem`, `options?`) => `void`

Rewrite a damage item so the target survives on the given hit points.

#### Parameters

##### ditem

`object`

Midi damage item, from workflow.damageList.

##### options?

Additional options.

###### actor?

`any`

Required by deathOnly and killedOutright.

###### deathOnly?

`boolean` = `false`

Only intervene when the damage would kill outright.

###### killedOutright?

`boolean` = `false`

Only intervene when the damage would not kill outright.

###### targetHP?

`number` = `1`

Hit points the target is left on.

#### Returns

`void`

### refundUse

> **refundUse**: (`workflow`) => `Promise`\<`boolean`\>

Refund what a use consumed, from the deltas the system recorded on its usage card.

#### Parameters

##### workflow

`Workflow`

Workflow whose use is refunded.

#### Returns

`Promise`\<`boolean`\>

Whether anything was refunded.

### removeAttackDisadvantage

> **removeAttackDisadvantage**: (`workflow`, `source`) => `void`

Remove one source of disadvantage midi added to the workflow's attack roll, such as 'range' or 'nearbyFoe'.

#### Parameters

##### workflow

`Workflow`

Workflow in progress.

##### source

`string`

Midi's source key.

#### Returns

`void`

### removeTargets

> **removeTargets**: (`workflow`, `tokens`, `userId`) => `Promise`\<`void`\>

Drop tokens from the workflow's targets, and from the user's own targeting.

#### Parameters

##### workflow

`Workflow`

Workflow in progress.

##### tokens

`TokenDocument`[]

Tokens to drop.

##### userId?

`string` = `game.user.id`

User whose targets are set. Defaults to the current user.

#### Returns

`Promise`\<`void`\>

### rerollDamageDice

> **rerollDamageDice**: (`workflow`, `selection`, `document`) => `Promise`\<`void`\>

Reroll the chosen damage dice of a workflow in place and post the new results.

#### Parameters

##### workflow

`Workflow`

Workflow whose damage rolls change.

##### selection

`string`[]

Die keys from dialogUtils.selectDie.

##### document

`Item5e`

Item that supplies roll data and names the reroll.

#### Returns

`Promise`\<`void`\>

### rerollKeepDamage

> **rerollKeepDamage**: (`workflow`, `document`, `options?`) => `Promise`\<`boolean`\>

Roll the workflow's damage rolls a second time and keep one set.

#### Parameters

##### workflow

`Workflow`

Workflow whose damage rolls change.

##### document

`Item5e`

Item that names the reroll.

##### options?

Additional options.

###### count?

`number`

Only reroll this many rolls from the start of the damage rolls.

###### keep?

`""` \| `"higher"` = `''`

Keep the higher total, or ask which to keep.

#### Returns

`Promise`\<`boolean`\>

True when the second set was kept.

### rollConfiguredSource

> **rollConfiguredSource**: (`bonus`, `config`, `targets?`) => `Promise`\<`any`\>

Use the item or activity a bonus is configured to roll.

#### Parameters

##### bonus

`RollBonus`

Bonus carrying the source document.

##### config

`object`

Generic macro config, supplying rollItem, rollActivity and consume.

##### targets?

`Token5e`[] = `[]`

Targets the use is rolled against.

#### Returns

`Promise`\<`any`\>

### setActivity

> **setActivity**: (`workflow`, `activityData`) => `void`

Swap the workflow's activity for a modified copy, by cloning its item in memory.

#### Parameters

##### workflow

`Workflow`

Workflow in progress.

##### activityData

`object`

Replacement data for the activity currently in use.

#### Returns

`void`

### setDamageItemDamage

> **setDamageItemDamage**: (`ditem`, `damageAmount`, `adjustRaw?`) => `void`

Replace a damage item's total, splitting it across temporary and real hit points.

#### Parameters

##### ditem

`object`

Midi damage item, from workflow.damageList.

##### damageAmount

`number`

Replacement damage total.

##### adjustRaw?

`boolean` = `true`

Also overwrite the raw damage detail, which drives the damage card.

#### Returns

`void`

### setItem

> **setItem**: (`workflow`, `item`) => `void`

Swap the workflow's item for a modified copy, in memory.

#### Parameters

##### workflow

`Workflow`

Workflow in progress.

##### item

`Item5e`

Replacement item, holding an activity with the current activity's id.

#### Returns

`void`

### setNotSustainedRoll

> **setNotSustainedRoll**: (`workflow`) => `void`

Treat this workflow as the initial cast of a spell.

#### Parameters

##### workflow

`Workflow`

#### Returns

`void`

### setWorkflowProperty

> **setWorkflowProperty**: (`workflow`, `path`, `value`) => `void`

Stash a value on the workflow under CAT's namespace, for reading in a later pass.

#### Parameters

##### workflow

`any`

The workflow, or an options object for a synthetic roll.

##### path

`string`

Dot path below workflowOptions.cat.

##### value

`any`

Value to stash, or damage to apply.

#### Returns

`void`

### specialItemUse

> **specialItemUse**: (`item`, `targets`, `sourceFeature`, `options?`) => `Promise`\<`any`\>

syntheticItemRoll with the item's activation types overridden to special for the use, through a temporary enchantment.

#### Parameters

##### item

`Item5e`

Item to use.

##### targets

`TokenDocument`[]

Tokens the use is aimed at.

##### sourceFeature

`Item5e`

Feature granting the special use. Names the enchantment and is its origin.

##### options?

Additional options.

###### activity?

`any`

Use this activity of the item rather than the item itself.

###### consumeResources?

`boolean` = `false`

Spend the resources the activity consumes.

#### Returns

`Promise`\<`any`\>

### spendScaledCost

> **spendScaledCost**: (`item`, `activityIdentifier`, `amount`) => `Promise`\<`any`\>

Spend an activity's consumption at a scaled amount without triggering its parent.

#### Parameters

##### item

`Item5e`

Item to use.

##### activityIdentifier

`string`

The hidden cost activity.

##### amount

`number`

Scaling amount the consumption is multiplied by.

#### Returns

`Promise`\<`any`\>

### syntheticActivityDataRoll

> **syntheticActivityDataRoll**: (`activityData`, `item`, `targets?`, `options?`) => `Promise`\<`any`\>

syntheticActivityRoll for activity data that is not on the item, such as a modified copy.

#### Parameters

##### activityData

`object`

Activity data to roll, which need not exist on the item.

##### item

`Item5e`

Item the in-memory activity belongs to.

##### targets?

`TokenDocument`[]

Tokens the use is aimed at.

##### options?

Additional options.

###### atLevel?

`number`

Cast at this spell level, if the actor has an equivalent slot.

###### config?

`object` = `{}`

Merged over the usage config.

###### consumeResources?

`boolean`

`true` spends the resources the activity consumes. An array of indices uses those specific consumption targets only.

###### dialog?

`object` = `{}`

Usage dialog configuration.

###### fast?

`boolean` = `true`

Skip the attack and damage prompts.

###### message?

`object` = `{}`

Chat message configuration.

###### options?

`object` = `{}`

Merged over midi's workflow options.

###### spellSlot?

`boolean` = `true`

Spend a spell slot.

###### userId?

`string`

User the roll is performed as. Defaults to the actor's first owner.

#### Returns

`Promise`\<`any`\>

### syntheticActivityRoll

> **syntheticActivityRoll**: (`activity`, `targets?`, `options?`) => `Promise`\<`any`\>

completeActivityUse with the prompts skipped and damage rolled automatically.

#### Parameters

##### activity

`Activity`

Activity to use.

##### targets?

`TokenDocument`[] = `[]`

Tokens the use is aimed at.

##### options?

Additional options.

###### atLevel?

`number`

Cast at this spell level, if the actor has an equivalent slot.

###### config?

`object` = `{}`

Merged over the usage config.

###### consumeResources?

`boolean` \| `number`[]

`true` spends the resources the activity consumes. An array of indices uses those specific consumption targets only.

###### dialog?

`object` = `{}`

Usage dialog configuration.

###### fast?

`boolean` = `true`

Skip the attack and damage prompts.

###### message?

`object` = `{}`

Chat message configuration.

###### options?

`object` = `{}`

Merged over midi's workflow options.

###### spellSlot?

`boolean` = `true`

Spend a spell slot.

###### userId?

`string`

User the roll is performed as. Defaults to the actor's first owner.

#### Returns

`Promise`\<`any`\>

### syntheticItemDataRoll

> **syntheticItemDataRoll**: (`itemData`, `actor`, `targets?`, `options?`) => `Promise`\<`any`\>

syntheticItemRoll for item data that is not on the actor, such as a compendium copy.

#### Parameters

##### itemData

`object`

Item data to roll, which need not exist on the actor.

##### actor

`Actor5e`

Actor the in-memory item belongs to.

##### targets?

`TokenDocument`[] = `[]`

Tokens the use is aimed at.

##### options?

Additional options.

###### atLevel?

`number`

Cast at this spell level, if the actor has an equivalent slot.

###### config?

`object` = `{}`

Merged over the usage config.

###### consumeResources?

`boolean` = `true`

Spend the resources the activity consumes.

###### dialog?

`object` = `{}`

Usage dialog configuration.

###### fast?

`boolean` = `true`

Skip the attack and damage prompts.

###### message?

`object` = `{}`

Chat message configuration.

###### options?

`object` = `{}`

Merged over midi's workflow options.

###### spellSlot?

`boolean` = `true`

Spend a spell slot.

###### userId?

`string`

User the roll is performed as. Defaults to the actor's first owner.

#### Returns

`Promise`\<`any`\>

### syntheticItemRoll

> **syntheticItemRoll**: (`item`, `targets?`, `options?`) => `Promise`\<`any`\>

completeItemUse with the prompts skipped and damage rolled automatically.

#### Parameters

##### item

`Item5e`

Item to use.

##### targets?

`TokenDocument`[] = `[]`

Tokens the use is aimed at.

##### options?

Additional options.

###### atLevel?

`number`

Cast at this spell level, if the actor has an equivalent slot.

###### config?

`object` = `{}`

Merged over the usage config.

###### consumeResources?

`boolean` = `true`

Spend the resources the activity consumes.

###### dialog?

`object` = `{}`

Usage dialog configuration.

###### fast?

`boolean` = `true`

Skip the attack and damage prompts.

###### message?

`object` = `{}`

Chat message configuration.

###### options?

`object` = `{}`

Merged over midi's workflow options.

###### spellSlot?

`boolean` = `true`

Spend a spell slot.

###### userId?

`string`

User the roll is performed as. Defaults to the actor's first owner.

#### Returns

`Promise`\<`any`\>

### updateTargets

> **updateTargets**: (`workflow`, `targets`, `userId`) => `Promise`\<`void`\>

Replace the workflow's targets, and the user's own targeting.

#### Parameters

##### workflow

`Workflow`

Workflow in progress.

##### targets

`TokenDocument`[] \| `Set`\<`TokenDocument`\>

Tokens the use is aimed at.

##### userId?

`string` = `game.user.id`

User whose targets are set. Defaults to the current user.

#### Returns

`Promise`\<`void`\>
