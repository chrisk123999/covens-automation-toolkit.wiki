[CAT API](../wiki/API) / dialogUtils

# dialogUtils

> **dialogUtils**: `object`

Defined in: [utilities/dialogUtils.mjs:1001](https://github.com/chrisk123999/covens-automation-toolkit/blob/fbc6e7f2e5c21b30bf216b1f7e4576964aa68d51/scripts/utilities/dialogUtils.mjs#L1001)

## Type Declaration

### abilityDialog

> **abilityDialog**: (`title`, `content`, `actor`, `abilities`, `options?`) => `Promise`\<`string` \| `false`\>

Prompt the actor's owner to pick one of their abilities.

#### Parameters

##### title

`string`

Window title.

##### content

`string`

Text shown above the buttons.

##### actor

`Actor5e`

Actor whose abilities are offered.

##### abilities

`string`[]

Ability keys to offer.

##### options?

Additional options.

###### userId?

`string` = `game.user.id`

User shown the dialog.

#### Returns

`Promise`\<`string` \| `false`\>

The chosen ability key, or false if dismissed.

### buildBonusInputs

> **buildBonusInputs**: (`bonuses`, `options?`) => `Promise`\<\{ `hasOptional`: `boolean`; `inputs`: `any`[]; \} \| `undefined`\>

Builds the input tree for one optional bonus dialog phase.

#### Parameters

##### bonuses

`DamageBonus`[] \| `D20Bonus`[]

Bonuses offered in this phase.

##### options?

Additional options.

###### committed?

`DamageBonus`[] \| `D20Bonus`[] = `[]`

Bonuses already applied in earlier phases.

###### damageRolls?

`Roll`[]

Damage roll(s) already built for this workflow.

###### missed?

`boolean`

True once the roll is known to have failed.

###### outcome?

`string`

Localized hit/miss or success/failure label, once it is known.

###### rolls?

`Roll`[]

The d20 roll(s) to which selected bonuses will be added.

###### spent?

`any`

Resources committed in earlier phases.

###### workflow?

`any`

Workflow the bonuses belong to.

#### Returns

`Promise`\<\{ `hasOptional`: `boolean`; `inputs`: `any`[]; \} \| `undefined`\>

### buttonDialog

> **buttonDialog**: (`title`, `content`, `buttons`, `options?`) => `Promise`\<`any`\>

Prompt with a row of buttons.

#### Parameters

##### title

`string`

Window title.

##### content

`string`

Text shown above the inputs.

##### buttons

\[`string`, `any`, `object`\][]

Label, value, then options such as `image`.

##### options?

Additional options.

###### displayAsRows?

`boolean` = `true`

Lay the buttons out in rows.

###### sort?

`"alphabetical"` \| `null` = `null`

How the entries are ordered.

###### timeoutValue?

`any`

Value chosen when the prompt timer runs out, instead of dismissing.

###### userId?

`string` = `game.user.id`

User the dialog is shown to.

#### Returns

`Promise`\<`any`\>

The chosen value, or false if dismissed.

### clearRemembered

> **clearRemembered**: (`scopeId?`) => `void`

Forget remembered dialog choices.

#### Parameters

##### scopeId?

`string`

Combat or workflow id. Clears every choice when omitted.

#### Returns

`void`

### confirm

> **confirm**: (`title`, `content`, `options?`) => `Promise`\<`boolean` \| `undefined`\>

Ask a yes or no question.

#### Parameters

##### title

`string`

Window title.

##### content

`string`

Text shown above the inputs.

##### options?

Additional options.

###### buttons?

`string` \| `any`[] = `'yesNo'`

Button set for the dialog.

###### timer?

`boolean` = `true`

Run the prompt timer.

###### userId?

`string` = `game.user.id`

User the dialog is shown to.

#### Returns

`Promise`\<`boolean` \| `undefined`\>

### confirmRecoverUses

> **confirmRecoverUses**: (`document`, `documentWithUses`, `options?`) => `Promise`\<`boolean` \| `undefined`\>

Ask whether to use a document to recover another document's uses.

#### Parameters

##### document

`Document`

Document being used, which names and illustrates the prompt.

##### documentWithUses

`Document`

Document whose uses are recovered.

##### options?

Additional options.

###### buttons?

`string` \| `any`[] = `'yesNo'`

Button set for the dialog.

###### spent?

`number`

Override the spent count shown.

###### userId?

`string` = `game.user.id`

User the dialog is shown to.

#### Returns

`Promise`\<`boolean` \| `undefined`\>

### confirmUseExtraCost

> **confirmUseExtraCost**: (`document`, `quantity`, `resource`, `options?`) => `Promise`\<`boolean` \| `undefined`\>

Ask whether to use a document at an additional resource cost.

#### Parameters

##### document

`Document`

Document being used, which names and illustrates the prompt.

##### quantity

`number`

How much of the resource would be spent.

##### resource

`string`

Resource that would be spent.

##### options?

Additional options.

###### buttons?

`string` \| `any`[] = `'yesNo'`

Button set for the dialog.

###### userId?

`string` = `game.user.id`

User the dialog is shown to.

#### Returns

`Promise`\<`boolean` \| `undefined`\>

### confirmUseForRollTotal

> **confirmUseForRollTotal**: (`document`, `name`, `rollTotal`, `options?`) => `Promise`\<`boolean` \| `undefined`\>

Ask whether to use a document against a named roll, showing what that roll would become.

#### Parameters

##### document

`Document`

Document being used, which names and illustrates the prompt.

##### name

`string`

What the roll belongs to.

##### rollTotal

`number`

Total shown so the player can judge the choice.

##### options?

Additional options.

###### buttons?

`string` \| `any`[] = `'yesNo'`

Button set for the dialog.

###### userId?

`string` = `game.user.id`

User the dialog is shown to.

#### Returns

`Promise`\<`boolean` \| `undefined`\>

### confirmUseItem

> **confirmUseItem**: (`document`, `options?`) => `Promise`\<`boolean` \| `undefined`\>

Ask whether to use a document.

#### Parameters

##### document

`Document`

Document being used, which names and illustrates the prompt.

##### options?

Additional options.

###### buttons?

`string` \| `any`[] = `'yesNo'`

Button set for the dialog.

###### userId?

`string` = `game.user.id`

User the dialog is shown to.

#### Returns

`Promise`\<`boolean` \| `undefined`\>

### confirmUseRollTotal

> **confirmUseRollTotal**: (`document`, `rollTotal`, `options?`) => `Promise`\<`boolean` \| `undefined`\>

Ask whether to use a document, showing what the roll would become.

#### Parameters

##### document

`Document`

Document being used, which names and illustrates the prompt.

##### rollTotal

`number`

Total shown so the player can judge the choice.

##### options?

Additional options.

###### buttons?

`string` \| `any`[] = `'yesNo'`

Button set for the dialog.

###### userId?

`string` = `game.user.id`

User the dialog is shown to.

#### Returns

`Promise`\<`boolean` \| `undefined`\>

### distanceDialog

> **distanceDialog**: (`title`, `content`, `distances`, `options?`) => `Promise`\<`number`\>

Offer distance buttons in feet, labelled in the scene's units.

#### Parameters

##### title

`string`

Dialog title.

##### content

`string`

Dialog content.

##### distances

`number`[]

Distances in feet.

##### options?

Additional options.

###### none?

`string`

Label for the button that picks no distance.

###### scene?

`any` = `canvas.scene`

Scene whose units label the buttons.

###### userId?

`string`

User shown the dialog.

#### Returns

`Promise`\<`number`\>

The chosen distance in feet, 0 for none.

### getSpellSlotOptions

> **getSpellSlotOptions**: (`actor`) => `object`[]

Combobox options for this actor's spell slots that have a use left, lowest level first.

#### Parameters

##### actor

`Actor`

Actor the slots belong to.

#### Returns

`object`[]

### getTokenName

> **getTokenName**: (`token`, `options?`) => `any`

A token's name for display, replaced with a generic label when names are hidden.

#### Parameters

##### token

`TokenDocument`

Token to name.

##### options?

Additional options.

###### counter?

\{ `value?`: `number`; \}

Running count used to number hidden names.

###### counter.value?

`number`

Next number to use.

###### hide?

`boolean` = `...`

Replace the name with a generic label.

#### Returns

`any`

### numberDialog

> **numberDialog**: (`title`, `content`, `input?`, `options?`) => `Promise`\<`number` \| `undefined`\>

Prompt for a single number.

#### Parameters

##### title

`string`

Window title.

##### content

`string`

Text shown above the inputs.

##### input?

###### label

`string`

###### name

`string`

###### options

`object`

##### options?

Additional options.

###### buttons?

`string` \| `any`[] = `'okCancel'`

Button set for the dialog.

###### userId?

`string` = `game.user.id`

User the dialog is shown to.

#### Returns

`Promise`\<`number` \| `undefined`\>

### queuedConfirmDialog

> **queuedConfirmDialog**: (`title`, `content`, `options?`) => `Promise`\<`boolean` \| `undefined`\>

confirm, queued so this user is not shown two dialogs at once.

#### Parameters

##### title

`string`

Window title.

##### content

`string`

Text shown above the inputs.

##### options?

Additional options.

###### userId?

`string` = `game.user.id`

User the dialog is shown to.

#### Returns

`Promise`\<`boolean` \| `undefined`\>

### runDialog

> **runDialog**: (`userId`, `title`, `content`, `inputs`, `buttons?`, `config?`) => `Promise`\<`object` \| `undefined`\>

Show a dialog to a user, through a query when it is not the current user. DialogApp.dialog reroutes it by the Who Answers Dialogs setting.

#### Parameters

##### userId

`string`

User the dialog is meant for.

##### title

`string`

Window title.

##### content

`string`

Text shown above the inputs.

##### inputs

`any`[]

Input tree consumed by DialogApp.

##### buttons?

`string` \| `any`[]

Button set, or button definitions.

##### config?

`object`

Application options such as width and height.

#### Returns

`Promise`\<`object` \| `undefined`\>

Keyed by input name, plus `buttons` for the chosen button.

### runQueuedDialog

> **runQueuedDialog**: (`userId`, `title`, `content`, `inputs`, `buttons?`, `config?`) => `Promise`\<`object` \| `undefined`\>

runDialog, queued so this user is not shown two dialogs at once.

#### Parameters

##### userId

`string`

User the dialog is meant for.

##### title

`string`

Window title.

##### content

`string`

Text shown above the inputs.

##### inputs

`any`[]

Input tree consumed by DialogApp.

##### buttons?

`string` \| `any`[]

Button set, or button definitions.

##### config?

`object`

Application options such as width and height.

#### Returns

`Promise`\<`object` \| `undefined`\>

### selectDamageType

> **selectDamageType**: (`damageTypes`, `title`, `content`, `options?`) => `Promise`\<`string` \| `false`\>

Prompt for one damage type, with the system's icons.

#### Parameters

##### damageTypes

`string`[]

Damage types to choose between.

##### title

`string`

Window title.

##### content

`string`

Text shown above the inputs.

##### options?

Additional options.

###### addNo?

`boolean` = `false`

Append a decline button returning false.

###### remember?

`"combat"` \| `"cast"`

Offer to reuse the choice for the rest of this combat or cast.

###### rememberKey?

\{ `scopeId`: `string`; `uuid`: `string`; \}

Combat or workflow id, and the uuid of the document asking.

###### rememberKey.scopeId

`string`

###### rememberKey.uuid

`string`

###### sort?

`"alphabetical"` \| `null` = `null`

How the entries are ordered.

###### userId?

`string` = `game.user.id`

User the dialog is shown to.

#### Returns

`Promise`\<`string` \| `false`\>

### selectDialog

> **selectDialog**: (`title`, `content`, `input?`, `options?`) => `Promise`\<`any`\>

Prompt for one entry from a dropdown. Bare strings are accepted in place of `{value, label}` pairs.

#### Parameters

##### title

`string`

Window title.

##### content

`string`

Text shown above the inputs.

##### input?

###### label

`string`

###### name

`string`

###### options

`object`

##### options?

Additional options.

###### buttons?

`string` \| `any`[] = `'okCancel'`

Button set for the dialog.

###### sort?

`"alphabetical"` \| `null` = `null`

How the entries are ordered.

###### userId?

`string` = `game.user.id`

User the dialog is shown to.

#### Returns

`Promise`\<`any`\>

The chosen value.

### selectDie

> **selectDie**: (`rolls?`, `title`, `content`, `options?`) => `Promise`\<`false` \| `string`[]\>

Prompt for individual dice across evaluated rolls, skipping deterministic terms.
Fetch selected dice like so:

#### Parameters

##### rolls?

`Roll`[] = `[]`

Rolls whose dice may be chosen.

##### title

`string`

Window title.

##### content

`string`

Text shown above the inputs.

##### options?

Additional options.

###### buttons?

`string` \| `any`[] = `'okCancel'`

Button set for the dialog.

###### damageTypes?

`string`[]

Only offer dice from rolls of these damage types.

###### max?

`number` = `1`

Total dice selectable.

###### userId?

`string` = `game.user.id`

User the dialog is shown to.

#### Returns

`Promise`\<`false` \| `string`[]\>

Keys shaped `{index}.terms.{index}.results.{index}`. Function terms can contain other rolls, so the key may be recursive.

#### Example

```ts
const choices = await dialogUtils.selectDie(rolls, 'Title', 'Content');
if (!choices) return;
const diceResults = choices.map(c => genericUtils.getProperty(rolls, c)).filter(Boolean);
```

### selectDocumentDialog

> **selectDocumentDialog**: (`title`, `content`, `documents`, `options?`) => `Promise`\<`any`\>

Prompt for one or more documents. Accepts world documents and compendium index entries.

#### Parameters

##### title

`string`

Window title.

##### content

`string`

Text shown above the inputs.

##### documents

`any`[]

Documents to choose between.

##### options?

Additional options.

###### addNoneDocument?

`boolean` = `false`

Append a `None` entry.

###### checkbox?

`boolean` = `false`

Render as checkboxes rather than an amount per document.

###### checked?

`Set`\<`any`\> = `...`

Documents that start selected, for re-opening a saved choice.

###### combobox?

`boolean` = `false`

Render as a searchable combobox.

###### displayReference?

`boolean` = `false`

Add a link opening the document's sheet.

###### displayTooltips?

`boolean` = `false`

Show each document's description on hover.

###### keys?

`string`[] = `null`

Override the keys documents are identified by, in the same order.

###### labels?

`object` = `{}`

Override document labels, keyed by document.

###### locked?

`Set`\<`any`\> = `...`

Documents that cannot be deselected.

###### max?

`number` = `1`

Total selectable. Above one, the result is an array.

###### maxes?

`object` = `{}`

Per-document maximum, keyed by document.

###### selects?

`object` = `{}`

Per-document dropdown, keyed by document.

###### showCR?

`boolean` = `false`

Append each document's challenge rating to its label.

###### showSpellLevel?

`boolean` = `false`

Append each document's spell level to its label.

###### showUses?

`boolean` = `false`

Append each document's remaining uses to its label.

###### sort?

`"level"` \| `"alphabetical"` \| `"cr"` \| `null` = `null`

How the entries are ordered.

###### tags?

`object` = `{}`

Per-document label tags, keyed by document.

###### userId?

`string` = `game.user.id`

User the dialog is shown to.

###### validate?

`Function` = `null`

Receives the current selection; a falsy return blocks confirmation.

###### weights?

`object` = `{}`

Per-document cost against max, keyed by document.

#### Returns

`Promise`\<`any`\>

### selectHitDie

> **selectHitDie**: (`actor`, `title`, `content`, `options?`) => `Promise`\<`false` \| `any`[]\>

Prompt for hit dice across this actor's classes, and optionally other items with uses.

#### Parameters

##### actor

`Actor`

Actor the resources belong to.

##### title

`string`

Window title.

##### content

`string`

Text shown above the inputs.

##### options?

Additional options.

###### additionalItems?

`Item5e`[] = `[]`

Items with remaining uses, offered alongside the classes. Expected to have an automation config, `diceSize`.

###### max?

`number` = `1`

Total dice selectable.

###### recover?

`boolean` = `false`

Offer spent dice to recover rather than remaining dice to spend.

###### userId?

`string` = `game.user.id`

User the dialog is shown to.

#### Returns

`Promise`\<`false` \| `any`[]\>

False when nothing is available or the prompt is dismissed.

### selectLanguage

> **selectLanguage**: (`actor`, `title`, `content`) => `Promise`\<`string` \| `undefined`\>

Prompt for one of this actor's languages, skipping the prompt when it knows one or none.

#### Parameters

##### actor

`Actor`

Actor whose languages are offered.

##### title

`string`

Window title.

##### content

`string`

Text shown above the input.

#### Returns

`Promise`\<`string` \| `undefined`\>

### selectSpellSlots

> **selectSpellSlots**: (`actor`, `title`, `content`, `options?`) => `Promise`\<`object`[]\>

Prompt for spell slots to spend or recover.

#### Parameters

##### actor

`Actor`

Actor the resources belong to.

##### title

`string`

Window title.

##### content

`string`

Text shown above the inputs.

##### options?

Additional options.

###### maxAmount?

`number`

Most slots that may be chosen.

###### maxAmountMode?

`"level"` \| `"count"` = `'level'`

'count' mode selects a number of spell slots. 'level' mode selects a combined total of slot levels.

###### recover?

`boolean` = `false`

If true, select missing slots. If false, select available slots.

#### Returns

`Promise`\<`object`[]\>

### selectTargetDialog

> **selectTargetDialog**: (`title`, `content`, `targets`, `options?`) => `Promise`\<\{ `result`: `any`; `skip`: `boolean`; \} \| `null`\>

Prompt for one or more tokens, optionally assigning an amount to each.

#### Parameters

##### title

`string`

Window title.

##### content

`string`

Text shown above the inputs.

##### targets

`TokenDocument`[]

Tokens to choose between.

##### options?

Additional options.

###### buttons?

`string` = `'okCancel'`

Button set for the dialog.

###### coverToken?

`any` = `undefined`

Show each target's cover from this token.

###### displayDistance?

`boolean` = `true`

Append the distance from coverToken to each label.

###### maxAmount?

`number` = `1`

Total that may be assigned across all targets.

###### maxes?

`object` = `{}`

Per-target override of maxAmount, keyed by token id.

###### minAmount?

`number` = `0`

Minimum per target.

###### requireTotal?

`boolean` = `false`

Disable Confirm until maxAmount is fully assigned.

###### reverseCover?

`boolean` = `false`

Measure cover from the target to coverToken instead.

###### selectOptions?

`object`[] = `[]`

Per-target dropdown options.

###### skipDeadAndUnconscious?

`boolean` = `true`

Adds a checkbox, returned as `skip`.

###### tags?

`object` = `{}`

Per-target label tags, keyed by token id.

###### type?

`"number"` \| `"one"` \| `"multiple"` \| `"select"` \| `"selectAmount"` = `'one'`

Radio, checkboxes, a number, a dropdown, or a number per target.

###### userId?

`string` = `game.user.id`

The user who sees the dialog.

#### Returns

`Promise`\<\{ `result`: `any`; `skip`: `boolean`; \} \| `null`\>
