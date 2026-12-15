[CAT API](../wiki/API) / dataUtils

# dataUtils

Builders for document and effect data before creation, metric conversion, and roll data for formulas.

## Interfaces

### [AnimationEntry](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L46)

#### Properties

##### [identifier](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L47)

```ts
identifier: string;
```

Identifier of the registered animation.

##### [source](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L48)

```ts
source: string;
```

Module id that registered the animation.

***

### [CatEffectData](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L58)

#### Properties

##### [activityUuid](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L81)

```ts
activityUuid: string;
```

The activity this effect came from, so later macros can trace it
                                                    back.

##### [copyConfigs](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L78)

```ts
copyConfigs: object;
```

Duplicate macro configurations from another document onto this
                                                    effect.

##### [createAnimation](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L61)

```ts
createAnimation: AnimationEntry;
```

Animation played when the effect is created.

##### [createAnimationOptions](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L63)

```ts
createAnimationOptions: object;
```

Options specific to a particular animation, such as color. If
                                                    absent, defaults are fetched from the registered animation.

##### [deleteAnimation](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L62)

```ts
deleteAnimation: AnimationEntry;
```

Animation played when the effect is deleted.

##### [deleteAnimationOptions](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L65)

```ts
deleteAnimationOptions: object;
```

Options specific to a particular animation, such as color. If
                                                    absent, defaults are fetched from the registered animation.

##### [disableCondition](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L69)

```ts
disableCondition: string[];
```

Disables effect while the actor has one of these statuses or
                                                    equipment types equipped. `combatTurn` disables it outside the
                                                    actor's turn. A `!` prefix negates a status, such as
                                                    `!bloodied`. Hit point changes re-check them.

##### [favoriteActivities](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L75)

```ts
favoriteActivities: boolean;
```

Also favorite the activities named by `unhideActivities`.

##### [macros](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L59)

```ts
macros: MacroGroup[];
```

Merge the list into existing macros.

##### [parentEntity](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L80)

```ts
parentEntity: Document;
```

A dependent parent for this effect.

##### [removeMacros](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L60)

```ts
removeMacros: MacroGroup[];
```

Remove macros that match all provided `MacroEntry` properties.

##### [rules](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L77)

```ts
rules: "2014" | "2024" | "all";
```

Rules edition, written with [setRules](../wiki/dataUtils#setrules).

##### [specialDuration](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L67)

```ts
specialDuration: string[];
```

Deletes effect. Keys registered with DAE, such as midi-qol's
                                                    `1Attack`, are written to DAE's flag.

##### [unhideActivities](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L73)

```ts
unhideActivities: string[];
```

Identifiers of activities on the origin activity's item, shown
                                                    while the effect exists.

##### [vae](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L76)

```ts
vae: VaeEntry[];
```

Buttons shown on the effect in Visual Active Effects.

***

### [MacroEntry](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L35)

#### Properties

##### [identifier](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L36)

```ts
identifier: string;
```

Identifier of the registered macro.

##### [rules](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L37)

```ts
rules: string;
```

Rules edition of the registered macro.

##### [source](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L38)

```ts
source: string;
```

Module id that registered the macro.

***

### [MacroGroup](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L41)

#### Properties

##### [macros](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L43)

```ts
macros: MacroEntry[];
```

Macros of this type.

##### [type](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L42)

```ts
type: string;
```

Macro pass type the entries are stored under, such as `effect`.

***

### [VaeEntry](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L51)

#### Properties

##### [activityIdentifier?](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L55)

```ts
activityIdentifier?: string;
```

Identifier of the activity to use. The item is used when absent.

##### [itemIdentifier](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L54)

```ts
itemIdentifier: string;
```

Identifier of the item on the effect's actor to use.

##### [name](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L53)

```ts
name: string;
```

Button label.

##### [type](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L52)

```ts
type: "use";
```

Button action. `use` uses an item or activity.

## Functions

### [buildEffectData()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L94)

```ts
function buildEffectData(effectData: object, options?: CatEffectData): object;
```

Add CAT flags to effect data before creation, in place. An `origin` already on the data is also written to
`system.origin` with [setOrigin](../wiki/dataUtils#setorigin). With the system's metric setting on, movement and sense changes in feet are
converted to meters.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effectData` | `object` | Effect data to build on, which is mutated and returned. |
| `options?` | [`CatEffectData`](../wiki/dataUtils#cateffectdata) | CAT effect settings to apply. |

**Returns:** `object`. The same effect data.

#### Example

```ts
dataUtils.buildEffectData(effectData, {rules: '2024', specialDuration: ['turnStart'], parentEntity: concentrationEffect});
```

***

### [convertItemToMetric()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L204)

```ts
function convertItemToMetric(itemData: object): object;
```

Convert item data from feet to meters when the system's metric setting is on. Covers the item's range, reach and
area, each activity's range and area, and movement and sense changes on its effects. Only fields in feet with plain
numbers are converted, and data already flagged as converted is skipped.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `itemData` | `object` | Item data, changed in place. |

**Returns:** `object`. The same item data.

#### Example

```ts
const itemData = dataUtils.convertItemToMetric(item.toObject());
```

***

### [convertToItemUnits()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L226)

```ts
function convertToItemUnits(effectData: object, item: Item5e): object;
```

Convert an enchantment's range and reach changes from feet to the enchanted item's range units. Other effect types,
and items using feet or units that aren't lengths, are left alone.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effectData` | `object` | Effect data, changed in place. |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item being enchanted. |

**Returns:** `object`. The same effect data.

#### Example

```ts
dataUtils.convertToItemUnits(enchantmentData, weapon);
```

***

### [formulaField()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L345)

```ts
function formulaField(options?: object): FormulaField;
```

Create the system's formula field.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | `object` | Field options. |

**Returns:** [`FormulaField`](https://github.com/foundryvtt/dnd5e/blob/master/module/data/fields/formula-field.mjs)

#### Example

```ts
const field = dataUtils.formulaField({deterministic: true});
```

***

### [getFormulaData()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L288)

```ts
function getFormulaData(options?: object): object;
```

Build roll data for evaluating formulas, from midi-qol's condition data. An active effect adds itself under
`@effect`, with its origin's roll data under `@effect.source` and its cast data under `@effect.castData`. Set
`cat.logFormulaData = true` in the console to log the data on every call.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | \{ `document?`: [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html); `target?`: [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html); `workflow?`: `Workflow`; \} | Data sources. |
| `options.document?` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Active effect, activity, item, actor or token supplying roll data. |
| `options.target?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Adds target data. |
| `options.workflow?` | `Workflow` | Adds workflow data. |

**Returns:** `object`

#### Example

```ts
const total = new Roll('1d6 + @mod', dataUtils.getFormulaData({document: activity, workflow})).evaluateSync().total;
```

***

### [setIdentifier()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L30)

```ts
function setIdentifier(
   documentData: 
  | object
  | Document, 
   identifier: string, 
   options?: object
): void;
```

Write an identifier onto document data, in place, where [documentUtils.getIdentifier](../wiki/documentUtils#getidentifier) reads it:
`system.identifier` for an item, `identifier` for an activity, `flags.cat.identifier` otherwise. Nothing is saved.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `documentData` | \| `object` \| [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document or document data to write the identifier onto. |
| `identifier` | `string` | Identifier macros will look this document up by. |
| `options?` | \{ `documentType?`: `string`; \} | Additional options. |
| `options.documentType?` | `string` | Document type of the data, such as `Item` or `Activity`. |

**Returns:** `void`

#### Example

```ts
dataUtils.setIdentifier(effectData, 'hexed');
```

***

### [setOrigin()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L241)

```ts
function setOrigin(effectData: object, origin: string | object): object;
```

Point effect data at its origin. Writes the system's `system.origin` to match, replacing any copied from another
effect. Conditions only get `origin`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effectData` | `object` | Effect data to write into, which is mutated. |
| `origin` | `string` \| `object` | The activity, item, effect or actor the effect comes from, or its uuid. |

**Returns:** `object`. The same effect data.

#### Example

```ts
dataUtils.setOrigin(effectData, workflow.activity);
```

***

### [setRules()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L17)

```ts
function setRules(
   documentData: 
  | object
  | Document, 
   rules: "2014" | "2024", 
   options?: object
): void;
```

Write a rules edition onto document data, in place, where [documentUtils.getRules](../wiki/documentUtils#getrules) reads it:
`system.source.rules` for an item, `flags.cat.automation.rules` otherwise. Nothing is saved.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `documentData` | \| `object` \| [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document or document data to write the rules onto. |
| `rules` | `"2014"` \| `"2024"` | Rules edition to set. |
| `options?` | \{ `documentType?`: `string`; \} | Additional options. |
| `options.documentType?` | `string` | Document type of the data, such as `Item`. |

**Returns:** `void`

#### Example

```ts
dataUtils.setRules(effectData, '2024');
```

***

### [toArray()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L265)

```ts
function toArray(data: any): any[];
```

Coerce a value into an array. Comma-separated strings are split and trimmed, and any other iterable is spread. Arrays
are returned as they are, and `null` or undefined become an empty array.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `data` | `any` | Value to wrap. |

**Returns:** `any`[]

#### Example

```ts
dataUtils.toArray('fire, cold'); // ['fire', 'cold']
dataUtils.toArray(undefined); // []
```

***

### [validateFormula()](https://github.com/chrisk123999/covens-automation-toolkit/blob/d35582176f1d90256059a288af929683c69e246a/scripts/utilities/dataUtils.mjs#L356)

```ts
function validateFormula(field: DataField, value: string): boolean;
```

Validate a value against a formula field. An invalid formula shows an error notification.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `field` | [`DataField`](https://foundryvtt.com/api/v14/classes/foundry.data.fields.DataField.html) | Field to validate against. Non-formula fields always pass. |
| `value` | `string` | Formula to check. |

**Returns:** `boolean`. Whether the value is valid.

#### Example

```ts
if (!dataUtils.validateFormula(field, formula)) return;
```
