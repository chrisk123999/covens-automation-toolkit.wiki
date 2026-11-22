[CAT API](../wiki/API) / dialogUtils

# dialogUtils

Prompts and confirmation dialogs.

## Functions

### abilityDialog()

```ts
function abilityDialog(
   title: string, 
   content: string, 
   actor: Actor5e, 
   abilities: string[], 
   options?: object
): Promise<string | false>;
```

Defined in: [utilities/dialogUtils.mjs:89](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dialogUtils.mjs#L89)

Prompt the actor's owner to pick one of their abilities.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `title` | `string` | Window title. |
| `content` | `string` | Text shown above the buttons. |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor whose abilities are offered. |
| `abilities` | `string`[] | Ability keys to offer. |
| `options?` | \{ `userId?`: `string`; \} | Additional options. |
| `options.userId?` | `string` | User shown the dialog. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string` \| `false`\>

The chosen ability key, or false if dismissed.

***

### buildBonusInputs()

```ts
function buildBonusInputs(bonuses: DamageBonus[] | D20Bonus[], options?: object): Promise<
  | {
  hasOptional: boolean;
  inputs: any[];
}
| undefined>;
```

Defined in: [utilities/dialogUtils.mjs:343](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dialogUtils.mjs#L343)

Builds the input tree for one optional bonus dialog phase.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `bonuses` | `DamageBonus`[] \| `D20Bonus`[] | Bonuses offered in this phase. |
| `options?` | \{ `committed?`: `DamageBonus`[] \| `D20Bonus`[]; `damageRolls?`: [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)[]; `missed?`: `boolean`; `outcome?`: `string`; `rolls?`: [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)[]; `spent?`: `any`; `workflow?`: `Workflow`; \} | Additional options. |
| `options.committed?` | `DamageBonus`[] \| `D20Bonus`[] | Bonuses already applied in earlier phases. |
| `options.damageRolls?` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)[] | Damage roll(s) already built for this workflow. |
| `options.missed?` | `boolean` | True once the roll is known to have failed. |
| `options.outcome?` | `string` | Localized hit/miss or success/failure label, once it is known. |
| `options.rolls?` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)[] | The d20 roll(s) to which selected bonuses will be added. |
| `options.spent?` | `any` | Resources committed in earlier phases. |
| `options.workflow?` | `Workflow` | Workflow the bonuses belong to. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| \{
  `hasOptional`: `boolean`;
  `inputs`: `any`[];
\}
  \| `undefined`\>

***

### buttonDialog()

```ts
function buttonDialog(
   title: string, 
   content: string, 
   buttons: [string, any, object][], 
   options?: object
): Promise<any>;
```

Defined in: [utilities/dialogUtils.mjs:68](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dialogUtils.mjs#L68)

Prompt with a row of buttons.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `title` | `string` | Window title. |
| `content` | `string` | Text shown above the inputs. |
| `buttons` | \[`string`, `any`, `object`\][] | Label, value, then options such as `image`. |
| `options?` | \{ `displayAsRows?`: `boolean`; `sort?`: `"alphabetical"` \| `null`; `timeoutValue?`: `any`; `userId?`: `string`; \} | Additional options. |
| `options.displayAsRows?` | `boolean` | Lay the buttons out in rows. |
| `options.sort?` | `"alphabetical"` \| `null` | How the entries are ordered. |
| `options.timeoutValue?` | `any` | Value chosen when the prompt timer runs out, instead of dismissing. |
| `options.userId?` | `string` | User the dialog is shown to. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`any`\>

The chosen value, or false if dismissed.

***

### clearRemembered()

```ts
function clearRemembered(scopeId?: string): void;
```

Defined in: [utilities/dialogUtils.mjs:727](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dialogUtils.mjs#L727)

Forget remembered dialog choices.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scopeId?` | `string` | Combat or workflow id. Clears every choice when omitted. |

#### Returns

`void`

***

### confirm()

```ts
function confirm(
   title: string, 
   content: string, 
   options?: object
): Promise<boolean | undefined>;
```

Defined in: [utilities/dialogUtils.mjs:802](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dialogUtils.mjs#L802)

Ask a yes or no question.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `title` | `string` | Window title. |
| `content` | `string` | Text shown above the inputs. |
| `options?` | \{ `buttons?`: `string` \| `any`[]; `timer?`: `boolean`; `userId?`: `string`; \} | Additional options. |
| `options.buttons?` | `string` \| `any`[] | Button set for the dialog. |
| `options.timer?` | `boolean` | Run the prompt timer. |
| `options.userId?` | `string` | User the dialog is shown to. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean` \| `undefined`\>

***

### confirmRecoverUses()

```ts
function confirmRecoverUses(
   document: Document, 
   documentWithUses: Document, 
   options?: object
): Promise<boolean | undefined>;
```

Defined in: [utilities/dialogUtils.mjs:870](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dialogUtils.mjs#L870)

Ask whether to use a document to recover another document's uses.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document being used, which names and illustrates the prompt. |
| `documentWithUses` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document whose uses are recovered. |
| `options?` | \{ `buttons?`: `string` \| `any`[]; `spent?`: `number`; `userId?`: `string`; \} | Additional options. |
| `options.buttons?` | `string` \| `any`[] | Button set for the dialog. |
| `options.spent?` | `number` | Override the spent count shown. |
| `options.userId?` | `string` | User the dialog is shown to. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean` \| `undefined`\>

***

### confirmUseExtraCost()

```ts
function confirmUseExtraCost(
   document: Document, 
   quantity: number, 
   resource: string, 
   options?: object
): Promise<boolean | undefined>;
```

Defined in: [utilities/dialogUtils.mjs:829](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dialogUtils.mjs#L829)

Ask whether to use a document at an additional resource cost.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document being used, which names and illustrates the prompt. |
| `quantity` | `number` | How much of the resource would be spent. |
| `resource` | `string` | Resource that would be spent. |
| `options?` | \{ `buttons?`: `string` \| `any`[]; `userId?`: `string`; \} | Additional options. |
| `options.buttons?` | `string` \| `any`[] | Button set for the dialog. |
| `options.userId?` | `string` | User the dialog is shown to. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean` \| `undefined`\>

***

### confirmUseForRollTotal()

```ts
function confirmUseForRollTotal(
   document: Document, 
   name: string, 
   rollTotal: number, 
   options?: object
): Promise<boolean | undefined>;
```

Defined in: [utilities/dialogUtils.mjs:856](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dialogUtils.mjs#L856)

Ask whether to use a document against a named roll, showing what that roll would become.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document being used, which names and illustrates the prompt. |
| `name` | `string` | What the roll belongs to. |
| `rollTotal` | `number` | Total shown so the player can judge the choice. |
| `options?` | \{ `buttons?`: `string` \| `any`[]; `userId?`: `string`; \} | Additional options. |
| `options.buttons?` | `string` \| `any`[] | Button set for the dialog. |
| `options.userId?` | `string` | User the dialog is shown to. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean` \| `undefined`\>

***

### confirmUseItem()

```ts
function confirmUseItem(document: Document, options?: object): Promise<boolean | undefined>;
```

Defined in: [utilities/dialogUtils.mjs:815](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dialogUtils.mjs#L815)

Ask whether to use a document.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document being used, which names and illustrates the prompt. |
| `options?` | \{ `buttons?`: `string` \| `any`[]; `userId?`: `string`; \} | Additional options. |
| `options.buttons?` | `string` \| `any`[] | Button set for the dialog. |
| `options.userId?` | `string` | User the dialog is shown to. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean` \| `undefined`\>

***

### confirmUseRollTotal()

```ts
function confirmUseRollTotal(
   document: Document, 
   rollTotal: number, 
   options?: object
): Promise<boolean | undefined>;
```

Defined in: [utilities/dialogUtils.mjs:842](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dialogUtils.mjs#L842)

Ask whether to use a document, showing what the roll would become.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document being used, which names and illustrates the prompt. |
| `rollTotal` | `number` | Total shown so the player can judge the choice. |
| `options?` | \{ `buttons?`: `string` \| `any`[]; `userId?`: `string`; \} | Additional options. |
| `options.buttons?` | `string` \| `any`[] | Button set for the dialog. |
| `options.userId?` | `string` | User the dialog is shown to. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean` \| `undefined`\>

***

### distanceDialog()

```ts
function distanceDialog(
   title: string, 
   content: string, 
   distances: number[], 
   options?: object
): Promise<number>;
```

Defined in: [utilities/dialogUtils.mjs:108](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dialogUtils.mjs#L108)

Offer distance buttons in feet, labelled in the scene's units.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `title` | `string` | Dialog title. |
| `content` | `string` | Dialog content. |
| `distances` | `number`[] | Distances in feet. |
| `options?` | \{ `none?`: `string`; `scene?`: [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html); `userId?`: `string`; \} | Additional options. |
| `options.none?` | `string` | Label for the button that picks no distance. |
| `options.scene?` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene whose units label the buttons. |
| `options.userId?` | `string` | User shown the dialog. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`number`\>

The chosen distance in feet, 0 for none.

***

### getSpellSlotOptions()

```ts
function getSpellSlotOptions(actor: Actor): object[];
```

Defined in: [utilities/dialogUtils.mjs:630](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dialogUtils.mjs#L630)

Combobox options for this actor's spell slots that have a use left, lowest level first.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor the slots belong to. |

#### Returns

`object`[]

***

### getTokenName()

```ts
function getTokenName(token: TokenDocument, options?: object): string;
```

Defined in: [utilities/dialogUtils.mjs:19](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dialogUtils.mjs#L19)

A token's name for display, replaced with a generic label when names are hidden.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token to name. |
| `options?` | \{ `counter?`: \{ `value?`: `number`; \}; `hide?`: `boolean`; \} | Additional options. |
| `options.counter?` | \{ `value?`: `number`; \} | Running count used to number hidden names. |
| `options.counter.value?` | `number` | Next number to use. |
| `options.hide?` | `boolean` | Replace the name with a generic label. |

#### Returns

`string`

***

### numberDialog()

```ts
function numberDialog(
   title: string, 
   content: string, 
   input?: object, 
   options?: object
): Promise<number | undefined>;
```

Defined in: [utilities/dialogUtils.mjs:125](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dialogUtils.mjs#L125)

Prompt for a single number.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `title` | `string` | Window title. |
| `content` | `string` | Text shown above the inputs. |
| `input?` | \{ `label`: `string`; `name`: `string`; `options`: `object`; \} | Input label, name and options. |
| `input.label` | `string` | Label, localized. |
| `input.name` | `string` | Input name. |
| `input.options` | `object` | Number input options, such as `min` and `max`. |
| `options?` | \{ `buttons?`: `string` \| `any`[]; `userId?`: `string`; \} | Additional options. |
| `options.buttons?` | `string` \| `any`[] | Button set for the dialog. |
| `options.userId?` | `string` | User the dialog is shown to. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`number` \| `undefined`\>

***

### queuedConfirmDialog()

```ts
function queuedConfirmDialog(
   title: string, 
   content: string, 
   options?: object
): Promise<boolean | undefined>;
```

Defined in: [utilities/dialogUtils.mjs:882](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dialogUtils.mjs#L882)

[confirm](../wiki/dialogUtils#confirm), queued so this user is not shown two dialogs at once.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `title` | `string` | Window title. |
| `content` | `string` | Text shown above the inputs. |
| `options?` | \{ `userId?`: `string`; \} | Additional options. |
| `options.userId?` | `string` | User the dialog is shown to. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean` \| `undefined`\>

***

### runDialog()

```ts
function runDialog(
   userId: string, 
   title: string, 
   content: string, 
   inputs: any[], 
   buttons?: string | any[], 
   config?: object
): Promise<object | undefined>;
```

Defined in: [utilities/dialogUtils.mjs:36](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dialogUtils.mjs#L36)

Show a dialog to a user, through a query when it is not the current user. `DialogApp.dialog` reroutes it by the Who Answers Dialogs setting.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `userId` | `string` | User the dialog is meant for. |
| `title` | `string` | Window title. |
| `content` | `string` | Text shown above the inputs. |
| `inputs` | `any`[] | Input tree consumed by `DialogApp`. |
| `buttons?` | `string` \| `any`[] | Button set, or button definitions. |
| `config?` | `object` | Application options such as width and height. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`object` \| `undefined`\>

Keyed by input name, plus `buttons` for the chosen button.

***

### runQueuedDialog()

```ts
function runQueuedDialog(
   userId: string, 
   title: string, 
   content: string, 
   inputs: any[], 
   buttons?: string | any[], 
   config?: object
): Promise<object | undefined>;
```

Defined in: [utilities/dialogUtils.mjs:50](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dialogUtils.mjs#L50)

[runDialog](../wiki/dialogUtils#rundialog), queued so this user is not shown two dialogs at once.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `userId` | `string` | User the dialog is meant for. |
| `title` | `string` | Window title. |
| `content` | `string` | Text shown above the inputs. |
| `inputs` | `any`[] | Input tree consumed by `DialogApp`. |
| `buttons?` | `string` \| `any`[] | Button set, or button definitions. |
| `config?` | `object` | Application options such as width and height. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`object` \| `undefined`\>

***

### selectDamageType()

```ts
function selectDamageType(
   damageTypes: string[], 
   title: string, 
   content: string, 
   options?: object
): Promise<string | false>;
```

Defined in: [utilities/dialogUtils.mjs:704](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dialogUtils.mjs#L704)

Prompt for one damage type, with the system's icons.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `damageTypes` | `string`[] | Damage types to choose between. |
| `title` | `string` | Window title. |
| `content` | `string` | Text shown above the inputs. |
| `options?` | \{ `addNo?`: `boolean`; `remember?`: `"combat"` \| `"cast"`; `rememberKey?`: \{ `scopeId`: `string`; `uuid`: `string`; \}; `sort?`: `"alphabetical"` \| `null`; `userId?`: `string`; \} | Additional options. |
| `options.addNo?` | `boolean` | Append a decline button returning false. |
| `options.remember?` | `"combat"` \| `"cast"` | Offer to reuse the choice for the rest of this combat or cast. |
| `options.rememberKey?` | \{ `scopeId`: `string`; `uuid`: `string`; \} | Key the remembered choice is stored under. |
| `options.rememberKey.scopeId` | `string` | Combat or workflow id. |
| `options.rememberKey.uuid` | `string` | Uuid of the document asking. |
| `options.sort?` | `"alphabetical"` \| `null` | How the entries are ordered. |
| `options.userId?` | `string` | User the dialog is shown to. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string` \| `false`\>

***

### selectDialog()

```ts
function selectDialog(
   title: string, 
   content: string, 
   input?: object, 
   options?: object
): Promise<any>;
```

Defined in: [utilities/dialogUtils.mjs:152](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dialogUtils.mjs#L152)

Prompt for one entry from a dropdown. Bare strings are accepted in place of `{value, label}` pairs.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `title` | `string` | Window title. |
| `content` | `string` | Text shown above the inputs. |
| `input?` | \{ `label`: `string`; `name`: `string`; `options`: `object`; \} | Input label, name and options. |
| `input.label` | `string` | Label, localized. |
| `input.name` | `string` | Input name. |
| `input.options` | `object` | Input options, with the entries under `options`. |
| `options?` | \{ `buttons?`: `string` \| `any`[]; `sort?`: `"alphabetical"` \| `null`; `userId?`: `string`; \} | Additional options. |
| `options.buttons?` | `string` \| `any`[] | Button set for the dialog. |
| `options.sort?` | `"alphabetical"` \| `null` | How the entries are ordered. |
| `options.userId?` | `string` | User the dialog is shown to. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`any`\>

The chosen value.

***

### selectDie()

```ts
function selectDie(
   rolls?: Roll[], 
   title: string, 
   content: string, 
   options?: object
): Promise<false | string[]>;
```

Defined in: [utilities/dialogUtils.mjs:975](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dialogUtils.mjs#L975)

Prompt for individual dice across evaluated rolls, skipping deterministic terms.
Fetch selected dice like so:

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `rolls?` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)[] | `[]` | Rolls whose dice may be chosen. |
| `title?` | `string` | `undefined` | Window title. |
| `content?` | `string` | `undefined` | Text shown above the inputs. |
| `options?` | \{ `buttons?`: `string` \| `any`[]; `damageTypes?`: `string`[]; `max?`: `number`; `userId?`: `string`; \} | `{}` | Additional options. |
| `options.buttons?` | `string` \| `any`[] | `'okCancel'` | Button set for the dialog. |
| `options.damageTypes?` | `string`[] | `undefined` | Only offer dice from rolls of these damage types. |
| `options.max?` | `number` | `1` | Total dice selectable. |
| `options.userId?` | `string` | `game.user.id` | User the dialog is shown to. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`false` \| `string`[]\>

Keys shaped `{index}.terms.{index}.results.{index}`. Function terms can contain other rolls, so the key may be recursive.

#### Example

```ts
const choices = await dialogUtils.selectDie(rolls, 'Title', 'Content');
if (!choices) return;
const diceResults = choices.map(c => genericUtils.getProperty(rolls, c)).filter(Boolean);
```

***

### selectDocumentDialog()

```ts
function selectDocumentDialog(
   title: string, 
   content: string, 
   documents: (
  | object
  | Document)[], 
   options?: object
): Promise<
  | false
  | Document
| object[]>;
```

Defined in: [utilities/dialogUtils.mjs:201](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dialogUtils.mjs#L201)

Prompt for one or more documents. Accepts world documents and compendium index entries.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `title` | `string` | Window title. |
| `content` | `string` | Text shown above the inputs. |
| `documents` | ( \| `object` \| [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html))[] | Documents to choose between. |
| `options?` | \{ `addNoneDocument?`: `boolean`; `checkbox?`: `boolean`; `checked?`: [`Set`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)\<`any`\>; `combobox?`: `boolean`; `displayReference?`: `boolean`; `displayTooltips?`: `boolean`; `keys?`: `string`[]; `labels?`: `object`; `locked?`: [`Set`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)\<`any`\>; `max?`: `number`; `maxes?`: `object`; `selects?`: `object`; `showCR?`: `boolean`; `showSpellLevel?`: `boolean`; `showUses?`: `boolean`; `sort?`: `"alphabetical"` \| `"cr"` \| `"level"` \| `null`; `tags?`: `object`; `userId?`: `string`; `validate?`: [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function); `weights?`: `object`; \} | Additional options. |
| `options.addNoneDocument?` | `boolean` | Append a `None` entry. |
| `options.checkbox?` | `boolean` | Render as checkboxes rather than an amount per document. |
| `options.checked?` | [`Set`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)\<`any`\> | Documents that start selected, for re-opening a saved choice. |
| `options.combobox?` | `boolean` | Render as a searchable combobox. |
| `options.displayReference?` | `boolean` | Add a link opening the document's sheet. |
| `options.displayTooltips?` | `boolean` | Show each document's description on hover. |
| `options.keys?` | `string`[] | Override the keys documents are identified by, in the same order. |
| `options.labels?` | `object` | Override document labels, keyed by document. |
| `options.locked?` | [`Set`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)\<`any`\> | Documents that cannot be deselected. |
| `options.max?` | `number` | Total selectable. Above one, the result is an array. |
| `options.maxes?` | `object` | Per-document maximum, keyed by document. |
| `options.selects?` | `object` | Per-document dropdown, keyed by document. |
| `options.showCR?` | `boolean` | Append each document's challenge rating to its label. |
| `options.showSpellLevel?` | `boolean` | Append each document's spell level to its label. |
| `options.showUses?` | `boolean` | Append each document's remaining uses to its label. |
| `options.sort?` | `"alphabetical"` \| `"cr"` \| `"level"` \| `null` | How the entries are ordered. |
| `options.tags?` | `object` | Per-document label tags, keyed by document. |
| `options.userId?` | `string` | User the dialog is shown to. |
| `options.validate?` | [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) | Receives the current selection; a falsy return blocks confirmation. |
| `options.weights?` | `object` | Per-document cost against `max`, keyed by document. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| `false`
  \| [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)
  \| `object`[]\>

***

### selectHitDie()

```ts
function selectHitDie(
   actor: Actor, 
   title: string, 
   content: string, 
   options?: object
): Promise<false | any[]>;
```

Defined in: [utilities/dialogUtils.mjs:743](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dialogUtils.mjs#L743)

Prompt for hit dice across this actor's classes, and optionally other items with uses.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor the resources belong to. |
| `title` | `string` | Window title. |
| `content` | `string` | Text shown above the inputs. |
| `options?` | \{ `additionalItems?`: [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs)[]; `max?`: `number`; `recover?`: `boolean`; `userId?`: `string`; \} | Additional options. |
| `options.additionalItems?` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs)[] | Items with remaining uses, offered alongside the classes. Expected to have an automation config, `diceSize`. |
| `options.max?` | `number` | Total dice selectable. |
| `options.recover?` | `boolean` | Offer spent dice to recover rather than remaining dice to spend. |
| `options.userId?` | `string` | User the dialog is shown to. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`false` \| `any`[]\>

False when nothing is available or the prompt is dismissed.

***

### selectLanguage()

```ts
function selectLanguage(
   actor: Actor, 
   title: string, 
   content: string
): Promise<string | undefined>;
```

Defined in: [utilities/dialogUtils.mjs:648](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dialogUtils.mjs#L648)

Prompt for one of this actor's languages, skipping the prompt when it knows one or none.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor whose languages are offered. |
| `title` | `string` | Window title. |
| `content` | `string` | Text shown above the input. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string` \| `undefined`\>

***

### selectSpellSlots()

```ts
function selectSpellSlots(
   actor: Actor, 
   title: string, 
   content: string, 
   options?: object
): Promise<object[]>;
```

Defined in: [utilities/dialogUtils.mjs:665](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dialogUtils.mjs#L665)

Prompt for spell slots to spend or recover.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor the resources belong to. |
| `title` | `string` | Window title. |
| `content` | `string` | Text shown above the inputs. |
| `options?` | \{ `maxAmount?`: `number`; `maxAmountMode?`: `"level"` \| `"count"`; `recover?`: `boolean`; \} | Additional options. |
| `options.maxAmount?` | `number` | Most slots that may be chosen. |
| `options.maxAmountMode?` | `"level"` \| `"count"` | 'count' mode selects a number of spell slots. 'level' mode selects a combined total of slot levels. |
| `options.recover?` | `boolean` | If true, select missing slots. If false, select available slots. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`object`[]\>

***

### selectTargetDialog()

```ts
function selectTargetDialog(
   title: string, 
   content: string, 
   targets: TokenDocument[], 
   options?: object
): Promise<
  | {
  result:   | TokenDocument
     | TokenDocument[]
     | object[];
  skip: boolean;
}
| null>;
```

Defined in: [utilities/dialogUtils.mjs:914](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dialogUtils.mjs#L914)

Prompt for one or more tokens, optionally assigning an amount to each.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `title` | `string` | Window title. |
| `content` | `string` | Text shown above the inputs. |
| `targets` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] | Tokens to choose between. |
| `options?` | \{ `buttons?`: `string`; `coverToken?`: [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html); `displayDistance?`: `boolean`; `maxAmount?`: `number`; `maxes?`: `object`; `minAmount?`: `number`; `requireTotal?`: `boolean`; `reverseCover?`: `boolean`; `selectOptions?`: `object`[]; `skipDeadAndUnconscious?`: `boolean`; `tags?`: `object`; `type?`: `"number"` \| `"one"` \| `"multiple"` \| `"select"` \| `"selectAmount"`; `userId?`: `string`; \} | Additional options. |
| `options.buttons?` | `string` | Button set for the dialog. |
| `options.coverToken?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Show each target's cover from this token. |
| `options.displayDistance?` | `boolean` | Append the distance from `coverToken` to each label. |
| `options.maxAmount?` | `number` | Total that may be assigned across all targets. |
| `options.maxes?` | `object` | Per-target override of `maxAmount`, keyed by token id. |
| `options.minAmount?` | `number` | Minimum per target. |
| `options.requireTotal?` | `boolean` | Disable Confirm until `maxAmount` is fully assigned. |
| `options.reverseCover?` | `boolean` | Measure cover from the target to `coverToken` instead. |
| `options.selectOptions?` | `object`[] | Per-target dropdown options. |
| `options.skipDeadAndUnconscious?` | `boolean` | Adds a checkbox, returned as `skip`. |
| `options.tags?` | `object` | Per-target label tags, keyed by token id. |
| `options.type?` | `"number"` \| `"one"` \| `"multiple"` \| `"select"` \| `"selectAmount"` | Radio, checkboxes, a number, a dropdown, or a number per target. |
| `options.userId?` | `string` | The user who sees the dialog. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| \{
  `result`:   \| [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)
     \| [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[]
     \| `object`[];
  `skip`: `boolean`;
\}
  \| `null`\>
