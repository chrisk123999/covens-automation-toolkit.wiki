[CAT API](../wiki/API) / dialogUtils

# dialogUtils

Prompts and confirmation dialogs built on CAT's dialog window. Every prompt can be shown to another user, and the Who
Answers Dialogs setting can hand a player's prompt to the GM.

## Functions

### [abilityDialog()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/dialogUtils.mjs#L110)

```ts
function abilityDialog(
   title: string, 
   content: string, 
   actor: Actor5e, 
   abilities: string[], 
   options?: object
): Promise<string | false>;
```

Prompt for one of an actor's abilities, with each button showing the actor's modifier. The best ability, from
[actorUtils.getBestAbility](../wiki/actorUtils#getbestability), is starred and listed first, and is chosen when the prompt timer runs out.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `title` | `string` | Window title. |
| `content` | `string` | Text shown above the buttons. |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor whose modifiers are shown. |
| `abilities` | `string`[] | Ability keys to offer. |
| `options?` | \{ `userId?`: `string`; \} | Additional options. |
| `options.userId?` | `string` | User the dialog is shown to. Defaults to the current user. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string` \| `false`\>. The chosen ability key, or false if the dialog is closed.

#### Example

```ts
const ability = await dialogUtils.abilityDialog(item.name, 'Choose an ability', actor, ['int', 'wis', 'cha']);
```

***

### [buildBonusInputs()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/dialogUtils.mjs#L397)

```ts
function buildBonusInputs(bonuses: DamageBonus[] | D20Bonus[], options?: object): Promise<
  | {
  hasOptional: boolean;
  inputs: any[];
  readInputs: Function;
}
| undefined>;
```

Build the input tree for one phase of the optional bonus dialog, with a running formula header per roll type and the
bonuses grouped into third-party, optional, contextual and applied sections. Sorts `bonuses` by name in place.
Toggling, scaling or retargeting a bonus in the dialog updates the bonus objects directly.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `bonuses` | `DamageBonus`[] \| `D20Bonus`[] | Bonuses offered in this phase. |
| `options?` | \{ `committed?`: `DamageBonus`[] \| `D20Bonus`[]; `damageRolls?`: [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)[]; `outcome?`: \{ `noDC?`: `boolean`; `success?`: `boolean`; \}; `rolls?`: [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)[]; `spent?`: `any`; `workflow?`: `Workflow`; \} | Additional options. |
| `options.committed?` | `DamageBonus`[] \| `D20Bonus`[] | Bonuses already applied in earlier phases, listed as locked. |
| `options.damageRolls?` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)[] | Damage rolls already built for this workflow. |
| `options.outcome?` | \{ `noDC?`: `boolean`; `success?`: `boolean`; \} | Known result of the roll, once there is one. |
| `options.outcome.noDC?` | `boolean` | The roll has no DC to compare against. |
| `options.outcome.success?` | `boolean` | Whether the roll hit or succeeded. |
| `options.rolls?` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)[] | The d20 rolls that selected bonuses are added to. |
| `options.spent?` | `any` | Resources committed in earlier phases. |
| `options.workflow?` | `Workflow` | Workflow the bonuses belong to. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<\{
  `hasOptional`: `boolean`;
  `inputs`: `any`[];
  `readInputs`: [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function);
\} \| `undefined`\>

Undefined when there are no bonuses, committed bonuses or
                                                       rolls. `hasOptional` is false when nothing in the phase can be
                                                       changed. `readInputs` copies the dialog result back onto the
                                                       bonuses.

***

### [buttonDialog()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/dialogUtils.mjs#L86)

```ts
function buttonDialog(
   title: string, 
   content: string, 
   buttons: [string, any, object][], 
   options?: object
): Promise<any>;
```

Prompt with one button per choice. Clicking a button confirms it immediately.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `title` | `string` | Window title. |
| `content` | `string` | Text shown above the buttons. |
| `buttons` | \[`string`, `any`, `object`\][] | Label, value, then options such as `image`. |
| `options?` | \{ `displayAsRows?`: `boolean`; `sort?`: `"alphabetical"` \| `null`; `timeoutValue?`: `any`; `userId?`: `string`; \} | Additional options. |
| `options.displayAsRows?` | `boolean` | Stack the buttons one per row. Defaults to true. |
| `options.sort?` | `"alphabetical"` \| `null` | Sort the buttons by label. Unsorted by default. |
| `options.timeoutValue?` | `any` | Value chosen when the prompt timer runs out. Without one, the timer closes the dialog. |
| `options.userId?` | `string` | User the dialog is shown to. Defaults to the current user. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`any`\>. The chosen value, or false if the dialog is closed.

#### Example

```ts
const choice = await dialogUtils.buttonDialog(item.name, 'Choose an effect', [['Blinded', 'blinded'], ['Deafened', 'deafened']]);
if (!choice) return;
```

***

### [clearRemembered()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/dialogUtils.mjs#L814)

```ts
function clearRemembered(scopeId?: string): void;
```

Forget choices remembered by [selectDamageType](../wiki/dialogUtils#selectdamagetype) on this client.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scopeId?` | `string` | Combat or workflow id. Clears every choice when omitted. |

**Returns:** `void`

#### Example

```ts
dialogUtils.clearRemembered(combat.id);
```

***

### [confirm()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/dialogUtils.mjs#L902)

```ts
function confirm(
   title: string, 
   content: string, 
   options?: object
): Promise<boolean | null>;
```

Ask a yes or no question. Content longer than 100 characters widens the window.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `title` | `string` | Window title. |
| `content` | `string` | Question text. |
| `options?` | \{ `buttons?`: `string` \| `any`[]; `signal?`: `AbortSignal`; `timer?`: `boolean`; `userId?`: `string`; \} | Additional options. |
| `options.buttons?` | `string` \| `any`[] | Button set. Defaults to `'yesNo'`. |
| `options.signal?` | `AbortSignal` | Closes the dialog when aborted. A `deadline` timestamp on it also limits the prompt timer. |
| `options.timer?` | `boolean` | Run the prompt timer. Defaults to true. |
| `options.userId?` | `string` | User the dialog is shown to. Defaults to the current user. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean` \| `null`\>. True for Yes, false for No. Null if the dialog is closed or the timer runs
                                         out.

#### Example

```ts
const useSmite = await dialogUtils.confirm(item.name, 'Use Divine Smite?');
if (!useSmite) return;
```

***

### [confirmRecoverUses()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/dialogUtils.mjs#L987)

```ts
function confirmRecoverUses(
   document: Document, 
   documentWithUses: Document, 
   options?: object
): Promise<boolean | null>;
```

[confirm](../wiki/dialogUtils#confirm) asking whether to use a document to recover another document's uses, titled Confirm. The question
shows the spent and maximum uses of `documentWithUses`. Does not recover the uses.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document being used, named in the question. |
| `documentWithUses` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Item or activity whose uses would be recovered. |
| `options?` | \{ `buttons?`: `string` \| `any`[]; `spent?`: `number`; `userId?`: `string`; \} | Additional options. |
| `options.buttons?` | `string` \| `any`[] | Button set. Defaults to `'yesNo'`. |
| `options.spent?` | `number` | Override the spent count shown. |
| `options.userId?` | `string` | User the dialog is shown to. Defaults to the current user. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean` \| `null`\>. True for Yes, false for No. Null if the dialog is closed or the
                                                     timer runs out.

#### Example

```ts
if (!await dialogUtils.confirmRecoverUses(item, channelDivinity)) return;
```

***

### [confirmUseExtraCost()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/dialogUtils.mjs#L935)

```ts
function confirmUseExtraCost(
   document: Document, 
   quantity: number, 
   resource: string, 
   options?: object
): Promise<boolean | null>;
```

[confirm](../wiki/dialogUtils#confirm) asking whether to use a document by spending an amount of a resource, titled Confirm.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document being used, named in the question. |
| `quantity` | `number` | How much of the resource would be spent. |
| `resource` | `string` | Resource name shown in the question. |
| `options?` | \{ `buttons?`: `string` \| `any`[]; `userId?`: `string`; \} | Additional options. |
| `options.buttons?` | `string` \| `any`[] | Button set. Defaults to `'yesNo'`. |
| `options.userId?` | `string` | User the dialog is shown to. Defaults to the current user. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean` \| `null`\>. True for Yes, false for No. Null if the dialog is closed or the timer
                                             runs out.

#### Example

```ts
if (!await dialogUtils.confirmUseExtraCost(item, 2, 'Sorcery Points')) return;
```

***

### [confirmUseForRollTotal()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/dialogUtils.mjs#L969)

```ts
function confirmUseForRollTotal(
   document: Document, 
   name: string, 
   rollTotal: number, 
   options?: object
): Promise<boolean | null>;
```

[confirm](../wiki/dialogUtils#confirm) asking whether to use a document on a named roll, with that roll's total shown in the question,
titled Confirm.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document being used, named in the question. |
| `name` | `string` | What the roll belongs to, such as a token or actor name. |
| `rollTotal` | `number` | Roll total shown in the question. |
| `options?` | \{ `buttons?`: `string` \| `any`[]; `userId?`: `string`; \} | Additional options. |
| `options.buttons?` | `string` \| `any`[] | Button set. Defaults to `'yesNo'`. |
| `options.userId?` | `string` | User the dialog is shown to. Defaults to the current user. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean` \| `null`\>. True for Yes, false for No. Null if the dialog is closed or the timer
                                             runs out.

#### Example

```ts
if (!await dialogUtils.confirmUseForRollTotal(item, token.name, roll.total)) return;
```

***

### [confirmUseItem()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/dialogUtils.mjs#L918)

```ts
function confirmUseItem(document: Document, options?: object): Promise<boolean | null>;
```

[confirm](../wiki/dialogUtils#confirm) asking whether to use a document, titled Confirm.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document being used, named in the question. |
| `options?` | \{ `buttons?`: `string` \| `any`[]; `userId?`: `string`; \} | Additional options. |
| `options.buttons?` | `string` \| `any`[] | Button set. Defaults to `'yesNo'`. |
| `options.userId?` | `string` | User the dialog is shown to. Defaults to the current user. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean` \| `null`\>. True for Yes, false for No. Null if the dialog is closed or the timer
                                             runs out.

#### Example

```ts
if (!await dialogUtils.confirmUseItem(item, {userId: queryUtils.firstOwner(actor, true)})) return;
```

***

### [confirmUseRollTotal()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/dialogUtils.mjs#L951)

```ts
function confirmUseRollTotal(
   document: Document, 
   rollTotal: number, 
   options?: object
): Promise<boolean | null>;
```

[confirm](../wiki/dialogUtils#confirm) asking whether to use a document, with a roll total shown in the question, titled Confirm.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document being used, named in the question. |
| `rollTotal` | `number` | Roll total shown in the question. |
| `options?` | \{ `buttons?`: `string` \| `any`[]; `userId?`: `string`; \} | Additional options. |
| `options.buttons?` | `string` \| `any`[] | Button set. Defaults to `'yesNo'`. |
| `options.userId?` | `string` | User the dialog is shown to. Defaults to the current user. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean` \| `null`\>. True for Yes, false for No. Null if the dialog is closed or the timer
                                             runs out.

#### Example

```ts
if (!await dialogUtils.confirmUseRollTotal(item, workflow.attackTotal)) return;
```

***

### [distanceDialog()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/dialogUtils.mjs#L134)

```ts
function distanceDialog(
   title: string, 
   content: string, 
   distances: number[], 
   options?: object
): Promise<number>;
```

Prompt for a distance with one button per value, labeled in the scene's units with
[distanceUtils.formatDistance](../wiki/distanceUtils#formatdistance). With `none`, a button worth `0` is listed first.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `title` | `string` | Window title. |
| `content` | `string` | Text shown above the buttons. |
| `distances` | `number`[] | Distances in feet. |
| `options?` | \{ `none?`: `string`; `scene?`: [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html); `userId?`: `string`; \} | Additional options. |
| `options.none?` | `string` | Label for a first button that picks no distance. |
| `options.scene?` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene whose units label the buttons. Defaults to the viewed scene. |
| `options.userId?` | `string` | User the dialog is shown to. Defaults to the current user. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`number`\>. The chosen distance in feet. `0` for the none button or when the
                                                  dialog is closed.

#### Example

```ts
const distance = await dialogUtils.distanceDialog(item.name, 'How far to push?', [5, 10], {none: 'Don\'t push', scene: token.parent});
if (!distance) return;
```

***

### [getSpellSlotOptions()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/dialogUtils.mjs#L692)

```ts
function getSpellSlotOptions(actor: Actor): object[];
```

Combobox options for an actor's spell slots that have a use left, lowest level first. Pact slots show their level in
the label.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor the slots belong to. |

**Returns:** `object`[]. `value` is the slot key, such as `spell3` or `pact`.

#### Example

```ts
const options = dialogUtils.getSpellSlotOptions(actor);
const slot = await dialogUtils.selectDialog(item.name, 'Spend which slot?', {label: 'DND5E.SpellSlots', name: 'slot', options: {options}});
```

***

### [getTokenName()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/dialogUtils.mjs#L25)

```ts
function getTokenName(token: TokenDocument, options?: object): string;
```

A token's name for display. When names are hidden, tokens with a neutral, hostile or secret disposition get a generic
Unknown Target label instead, while friendly tokens keep their name.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token to name. |
| `options?` | \{ `counter?`: \{ `value?`: `number`; \}; `hide?`: `boolean`; \} | Additional options. |
| `options.counter?` | \{ `value?`: `number`; \} | Running count that numbers hidden names. Incremented on each hidden name. |
| `options.counter.value?` | `number` | Next number to use. |
| `options.hide?` | `boolean` | Hide the name. Defaults to CAT's Hide Names setting. |

**Returns:** `string`

#### Example

```ts
const counter = {value: 1};
const labels = targets.map(target => dialogUtils.getTokenName(target, {counter}));
```

***

### [numberDialog()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/dialogUtils.mjs#L153)

```ts
function numberDialog(
   title: string, 
   content: string, 
   input?: object, 
   options?: object
): Promise<number | undefined>;
```

Prompt for a single number.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `title` | `string` | Window title. |
| `content` | `string` | Text shown above the input. |
| `input?` | \{ `label`: `string`; `name`: `string`; `options`: `object`; \} | Input label, name and options. |
| `input.label` | `string` | Label, localized. |
| `input.name` | `string` | Input name. |
| `input.options` | `object` | Number input options, such as `min` and `max`. |
| `options?` | \{ `buttons?`: `string` \| `any`[]; `userId?`: `string`; \} | Additional options. |
| `options.buttons?` | `string` \| `any`[] | Button set. Defaults to `'okCancel'`. |
| `options.userId?` | `string` | User the dialog is shown to. Defaults to the current user. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`number` \| `undefined`\>. The entered number, or undefined if cancelled or closed.

#### Example

```ts
const amount = await dialogUtils.numberDialog(item.name, 'How many hit points?', {label: 'DND5E.HitPoints', name: 'amount', options: {min: 1, max: 10}});
```

***

### [queuedConfirmDialog()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/dialogUtils.mjs#L1002)

```ts
function queuedConfirmDialog(
   title: string, 
   content: string, 
   options?: object
): Promise<boolean | null>;
```

[confirm](../wiki/dialogUtils#confirm) with Yes and No buttons, queued with [runQueuedDialog](../wiki/dialogUtils#runqueueddialog). The dialog waits until that user's
earlier queued dialogs are answered.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `title` | `string` | Window title. |
| `content` | `string` | Question text. |
| `options?` | \{ `userId?`: `string`; \} | Additional options. |
| `options.userId?` | `string` | User the dialog is shown to. Defaults to the current user. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean` \| `null`\>. True for Yes, false for No. Null if the dialog is closed or the timer runs out.

#### Example

```ts
const accept = await dialogUtils.queuedConfirmDialog(item.name, 'Accept the Bless?', {userId: queryUtils.firstOwner(target.actor, true)});
```

***

### [runDialog()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/dialogUtils.mjs#L48)

```ts
function runDialog(
   userId: string, 
   title: string, 
   content: string, 
   inputs: any[], 
   buttons?: string | any[], 
   config?: object
): Promise<object | null>;
```

Show a raw CAT dialog to a user, sending it through a query when that user is not the current one. The Who Answers
Dialogs setting can redirect a player's dialog to the GM or show it to both, and the first answer wins. The other
prompts in this module are built on it.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `userId` | `string` | User the dialog is meant for. |
| `title` | `string` | Window title, localized. |
| `content` | `string` | Text shown above the inputs, localized. |
| `inputs` | `any`[] | Input tree, as `[type, fields, options]` groups. |
| `buttons?` | `string` \| `any`[] | Button set such as `'yesNo'` or `'okCancel'`, or button definitions. |
| `config?` | `object` | Application options such as `width` and `height`. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`object` \| `null`\>. Values keyed by input name, plus `buttons` holding the chosen button. Null if the
                                 dialog is closed.

#### Example

```ts
const result = await dialogUtils.runDialog(game.user.id, item.name, 'Choose a mode', inputs, 'okCancel');
if (!result?.buttons) return;
```

***

### [runQueuedDialog()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/dialogUtils.mjs#L65)

```ts
function runQueuedDialog(
   userId: string, 
   title: string, 
   content: string, 
   inputs: any[], 
   buttons?: string | any[], 
   config?: object
): Promise<object | null>;
```

[runDialog](../wiki/dialogUtils#rundialog), but queued on the answering client. The dialog waits until that user's earlier queued dialogs are
answered.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `userId` | `string` | User the dialog is meant for. |
| `title` | `string` | Window title, localized. |
| `content` | `string` | Text shown above the inputs, localized. |
| `inputs` | `any`[] | Input tree, as `[type, fields, options]` groups. |
| `buttons?` | `string` \| `any`[] | Button set such as `'yesNo'` or `'okCancel'`, or button definitions. |
| `config?` | `object` | Application options such as `width` and `height`. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`object` \| `null`\>. Values keyed by input name, plus `buttons` holding the chosen button. Null if the
                                 dialog is closed.

***

### [selectDamageType()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/dialogUtils.mjs#L789)

```ts
function selectDamageType(
   damageTypes: string[], 
   title: string, 
   content: string, 
   options?: object
): Promise<string | false>;
```

Prompt for one damage type with a button per type and the system's icons. More than four types are grouped under
headings. With `remember` and `rememberKey`, a Remember checkbox stores the choice on this client, and later calls
with the same key and types return it without a prompt until [clearRemembered](../wiki/dialogUtils#clearremembered) runs.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `damageTypes` | `string`[] | Damage type keys to choose between. |
| `title` | `string` | Window title. |
| `content` | `string` | Text shown above the buttons. |
| `options?` | \{ `addNo?`: `boolean`; `remember?`: `"combat"` \| `"cast"`; `rememberKey?`: \{ `scopeId`: `string`; `uuid`: `string`; \}; `sort?`: `"alphabetical"` \| `null`; `userId?`: `string`; \} | Additional options. |
| `options.addNo?` | `boolean` | Append a No button that returns false. |
| `options.remember?` | `"combat"` \| `"cast"` | Offer to reuse the choice for the rest of this combat or cast. |
| `options.rememberKey?` | \{ `scopeId`: `string`; `uuid`: `string`; \} | Key the remembered choice is stored under. |
| `options.rememberKey.scopeId` | `string` | Combat or workflow id. |
| `options.rememberKey.uuid` | `string` | Uuid of the document asking. |
| `options.sort?` | `"alphabetical"` \| `null` | Sort the buttons by label. Unsorted by default. |
| `options.userId?` | `string` | User the dialog is shown to. Defaults to the current user. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string` \| `false`\>. The chosen damage type. False if `damageTypes` is empty, No is chosen,
                                             or the dialog is closed.

#### Example

```ts
const damageType = await dialogUtils.selectDamageType(['acid', 'cold', 'fire', 'lightning', 'thunder'], item.name, 'Choose a damage type');
if (!damageType) return;
```

***

### [selectDialog()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/dialogUtils.mjs#L184)

```ts
function selectDialog(
   title: string, 
   content: string, 
   input?: object, 
   options?: object
): Promise<any>;
```

Prompt for one entry from a dropdown. Bare strings are accepted in place of `{value, label}` pairs, and an empty list
shows a single None entry. The entries are written back onto `input.options.options`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `title` | `string` | Window title. |
| `content` | `string` | Text shown above the input. |
| `input?` | \{ `label`: `string`; `name`: `string`; `options`: `object`; \} | Input label, name and options. |
| `input.label` | `string` | Label, localized. |
| `input.name` | `string` | Input name. |
| `input.options` | `object` | Input options, with the entries under `options`. |
| `options?` | \{ `buttons?`: `string` \| `any`[]; `sort?`: `"alphabetical"` \| `null`; `userId?`: `string`; \} | Additional options. |
| `options.buttons?` | `string` \| `any`[] | Button set. Defaults to `'okCancel'`. |
| `options.sort?` | `"alphabetical"` \| `null` | Sort the entries by label. Unsorted by default. |
| `options.userId?` | `string` | User the dialog is shown to. Defaults to the current user. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`any`\>. The chosen value, or undefined if cancelled or closed.

#### Example

```ts
const options = [{value: 'fire', label: 'Fire'}, {value: 'cold', label: 'Cold'}];
const choice = await dialogUtils.selectDialog(item.name, 'Choose an element', {label: 'DND5E.DamageType', name: 'element', options: {options}});
```

***

### [selectDie()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/dialogUtils.mjs#L1114)

```ts
function selectDie(
   rolls?: Roll[], 
   title: string, 
   content: string, 
   options?: object
): Promise<false | string[]>;
```

Prompt for individual dice results across evaluated rolls, skipping deterministic terms and discarded dice. Dice
inside function and parenthetical terms are offered too.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `rolls?` | [`Roll`](https://foundryvtt.com/api/v14/classes/foundry.dice.Roll.html)[] | `[]` | Rolls whose dice may be chosen. |
| `title?` | `string` | `undefined` | Window title. |
| `content?` | `string` | `undefined` | Text shown above the dice. |
| `options?` | \{ `buttons?`: `string` \| `any`[]; `damageTypes?`: `string`[]; `max?`: `number`; `userId?`: `string`; \} | `{}` | Additional options. |
| `options.buttons?` | `string` \| `any`[] | `'okCancel'` | Button set. Defaults to `'okCancel'`. |
| `options.damageTypes?` | `string`[] | `undefined` | Only offer dice from rolls of these damage types. |
| `options.max?` | `number` | `1` | Total dice selectable. Defaults to 1. |
| `options.userId?` | `string` | `game.user.id` | User the dialog is shown to. Defaults to the current user. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`false` \| `string`[]\>. Property paths into `rolls`, shaped `{index}.terms.{index}.results.{index}`,
                                         nesting deeper for dice inside other terms. False if no dice can be offered,
                                         or the dialog is cancelled or closed.

#### Example

```ts
const choices = await dialogUtils.selectDie(workflow.damageRolls, item.name, 'Reroll which die?');
if (!choices) return;
const results = choices.map(path => genericUtils.getProperty(workflow.damageRolls, path));
```

***

### [selectDocumentDialog()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/dialogUtils.mjs#L246)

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

Prompt for one or more documents. Accepts world documents and compendium index entries, and a chosen index entry is
loaded with `fromUuid`. With `max` of one the dialog shows one button per document. Above one it shows an amount per
document, or checkboxes with `checkbox`.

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
| `options.max?` | `number` | Total selectable. Defaults to 1. Above one, the result is an array. |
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

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`false` \| [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) \| `object`[]\>. The chosen document when `max` is one. Otherwise one
                                                            entry per offered document with its amount, or only
                                                            `document` and `amount` for a combobox. False if
                                                            cancelled, closed or None is chosen.

#### Example

```ts
const weapon = await dialogUtils.selectDocumentDialog(item.name, 'Choose a weapon', actor.itemTypes.weapon, {sort: 'alphabetical'});
if (!weapon) return;
```

***

### [selectHitDie()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/dialogUtils.mjs#L837)

```ts
function selectHitDie(
   actor: Actor, 
   title: string, 
   content: string, 
   options?: object
): Promise<false | object[]>;
```

Prompt for hit dice across an actor's classes, and optionally other items with uses, sorted by class name. Checkboxes
are shown when `max` is one, and an amount per class otherwise. Does not spend or recover the dice.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor the hit dice belong to. |
| `title` | `string` | Window title. |
| `content` | `string` | Text shown above the inputs. |
| `options?` | \{ `additionalItems?`: [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs)[]; `max?`: `number`; `recover?`: `boolean`; `userId?`: `string`; \} | Additional options. |
| `options.additionalItems?` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs)[] | Items with remaining uses, offered after the classes. Each needs a `diceSize` automation config value for its label. |
| `options.max?` | `number` | Total dice selectable. Defaults to 1. |
| `options.recover?` | `boolean` | Offer spent dice to recover instead of remaining dice to spend. |
| `options.userId?` | `string` | User the dialog is shown to. Defaults to the current user. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`false` \| `object`[]\>. One entry per offered class or item. False when nothing is
                                                  available or the dialog is cancelled or closed.

#### Example

```ts
const choices = await dialogUtils.selectHitDie(actor, item.name, 'Spend hit dice', {max: 2});
if (!choices) return;
```

***

### [selectLanguage()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/dialogUtils.mjs#L714)

```ts
function selectLanguage(
   actor: Actor, 
   title: string, 
   content: string
): Promise<string | undefined>;
```

Prompt the current user for one of an actor's languages in a dropdown. An actor with one language returns it without
a prompt.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor whose languages are offered. |
| `title` | `string` | Window title. |
| `content` | `string` | Text shown above the input. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string` \| `undefined`\>. The chosen language key. Undefined if the actor knows none, or the dialog is
                                        cancelled or closed.

#### Example

```ts
const language = await dialogUtils.selectLanguage(actor, item.name, 'Choose a language');
```

***

### [selectSpellSlots()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/dialogUtils.mjs#L744)

```ts
function selectSpellSlots(
   actor: Actor, 
   title: string, 
   content: string, 
   options?: object
): Promise<false | object[]>;
```

Prompt for spell slots to spend or recover, with an amount per slot level. Only shows the prompt when a slot
qualifies. Does not change the actor's slots.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor the slots belong to. |
| `title` | `string` | Window title. |
| `content` | `string` | Text shown above the inputs. |
| `options?` | \{ `maxAmount?`: `number`; `maxAmountMode?`: `"level"` \| `"count"`; `maxLevel?`: `number`; `minLevel?`: `number`; `recover?`: `boolean`; `userId?`: `string`; \} | Additional options. |
| `options.maxAmount?` | `number` | Most that may be chosen, counted as set by `maxAmountMode`. |
| `options.maxAmountMode?` | `"level"` \| `"count"` | `'count'` limits the number of slots. `'level'`, the default, limits the combined slot levels and hides slots above `maxAmount`. |
| `options.maxLevel?` | `number` | Highest slot level offered. Defaults to 9. |
| `options.minLevel?` | `number` | Lowest slot level offered. Defaults to 0. |
| `options.recover?` | `boolean` | Offer spent slots to recover instead of available slots to spend. |
| `options.userId?` | `string` | User the dialog is shown to. Defaults to the current user. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`false` \| `object`[]\>. Slot keys, such as `spell2` or `pact`, with the amount
                                                           chosen. False if no slot qualifies, nothing is chosen, or
                                                           the dialog is cancelled or closed.

#### Example

```ts
// Arcane Recovery at wizard level 6
const slots = await dialogUtils.selectSpellSlots(actor, item.name, 'Recover which slots?', {recover: true, maxAmount: 3, maxLevel: 5});
```

***

### [selectTargetDialog()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/dialogUtils.mjs#L1051)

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

Prompt for one or more tokens, optionally assigning a value to each. Labels follow [getTokenName](../wiki/dialogUtils#gettokenname), so names can
be hidden. With `type` `'one'` the first token starts selected.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `title` | `string` | Window title. |
| `content` | `string` | Text shown above the inputs. |
| `targets` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] | Tokens to choose between. |
| `options?` | \{ `buttons?`: `string`; `coverToken?`: [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html); `displayDistance?`: `boolean`; `maxAmount?`: `number`; `maxes?`: `object`; `minAmount?`: `number`; `preselected?`: `object`; `requireTotal?`: `boolean`; `reverseCover?`: `boolean`; `selectOptions?`: `object`[]; `skipDeadAndUnconscious?`: `boolean`; `tags?`: `object`; `type?`: `"number"` \| `"one"` \| `"multiple"` \| `"select"` \| `"selectAmount"`; `userId?`: `string`; \} | Additional options. |
| `options.buttons?` | `string` | Button set. Defaults to `'okCancel'`. |
| `options.coverToken?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Show each target's cover from this token. |
| `options.displayDistance?` | `boolean` | Append the distance from `coverToken` to each label. Defaults to true, and needs `coverToken`. |
| `options.maxAmount?` | `number` | Most that may be assigned to one target and across all targets. Defaults to 1. |
| `options.maxes?` | `object` | Per-target override of `maxAmount`, keyed by token id. |
| `options.minAmount?` | `number` | Least that may be assigned to one target. Defaults to 0. |
| `options.preselected?` | `object` | Per-target starting checked state, keyed by token id. |
| `options.requireTotal?` | `boolean` | Disable Confirm until `maxAmount` is fully assigned. |
| `options.reverseCover?` | `boolean` | Measure cover from each target to `coverToken` instead. |
| `options.selectOptions?` | `object`[] | Dropdown entries for `type` `'select'`. |
| `options.skipDeadAndUnconscious?` | `boolean` | Add a Skip Dead and Unconscious checkbox, checked by default and returned as `skip`. Defaults to true. |
| `options.tags?` | `object` | Per-target label tags, keyed by token id. |
| `options.type?` | `"number"` \| `"one"` \| `"multiple"` \| `"select"` \| `"selectAmount"` | Radio buttons, checkboxes, a number per target, a dropdown per target, or an amount per target sharing `maxAmount`. Defaults to `'one'`. |
| `options.userId?` | `string` | User the dialog is shown to. Defaults to the current user. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<\{
  `result`:   \| [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)
     \| [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[]
     \| `object`[];
  `skip`: `boolean`;
\} \| `null`\>

`result` is a token for `'one'`, an array of tokens for
                                                    `'multiple'`, and `{document, value}` entries for the other
                                                    types, leaving out targets with no value. Null if cancelled or
                                                    closed.

#### Example

```ts
const selection = await dialogUtils.selectTargetDialog(item.name, 'Choose a target', targets, {coverToken: token});
const target = selection?.result;
if (!target) return;
```
