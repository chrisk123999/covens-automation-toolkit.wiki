[CAT API](../wiki/API) / dataUtils

# dataUtils

Document data builders and formula helpers.

## Interfaces

### AnimationEntry

Defined in: [utilities/dataUtils.mjs:35](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L35)

#### Properties

##### identifier

```ts
identifier: string;
```

Defined in: [utilities/dataUtils.mjs:36](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L36)

##### source

```ts
source: string;
```

Defined in: [utilities/dataUtils.mjs:37](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L37)

***

### CatEffectData

Defined in: [utilities/dataUtils.mjs:47](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L47)

#### Properties

##### activityUuid

```ts
activityUuid: string;
```

Defined in: [utilities/dataUtils.mjs:62](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L62)

The activity this effect came from, so later macros can trace it back.

##### copyConfigs

```ts
copyConfigs: object;
```

Defined in: [utilities/dataUtils.mjs:60](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L60)

Duplicate macro configurations from another document onto this effect.

##### createAnimation

```ts
createAnimation: AnimationEntry;
```

Defined in: [utilities/dataUtils.mjs:50](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L50)

##### createAnimationOptions

```ts
createAnimationOptions: object;
```

Defined in: [utilities/dataUtils.mjs:52](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L52)

Options specific to a particular animation, such as color. If absent, defaults are fetched from the registered animation.

##### deleteAnimation

```ts
deleteAnimation: AnimationEntry;
```

Defined in: [utilities/dataUtils.mjs:51](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L51)

##### deleteAnimationOptions

```ts
deleteAnimationOptions: object;
```

Defined in: [utilities/dataUtils.mjs:53](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L53)

Options specific to a particular animation, such as color. If absent, defaults are fetched from the registered animation.

##### disableCondition

```ts
disableCondition: string[];
```

Defined in: [utilities/dataUtils.mjs:55](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L55)

Disables effect.

##### favoriteActivities

```ts
favoriteActivities: boolean;
```

Defined in: [utilities/dataUtils.mjs:57](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L57)

Also favorite the activities named by [itemUtils.unhideActivities](../wiki/itemUtils#unhideactivities).

##### macros

```ts
macros: MacroGroup[];
```

Defined in: [utilities/dataUtils.mjs:48](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L48)

Merge the list into existing macros.

##### parentEntity

```ts
parentEntity: Document;
```

Defined in: [utilities/dataUtils.mjs:61](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L61)

A dependent parent for this effect.

##### removeMacros

```ts
removeMacros: MacroGroup[];
```

Defined in: [utilities/dataUtils.mjs:49](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L49)

Remove macros that match all provided `MacroEntry` properties.

##### rules

```ts
rules: "2014" | "2024" | "all";
```

Defined in: [utilities/dataUtils.mjs:59](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L59)

##### specialDuration

```ts
specialDuration: string[];
```

Defined in: [utilities/dataUtils.mjs:54](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L54)

Deletes effect. Keys registered with DAE, such as midi-qol's `1Attack`, are written to DAE's flag.

##### unhideActivities

```ts
unhideActivities: string[];
```

Defined in: [utilities/dataUtils.mjs:56](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L56)

##### vae

```ts
vae: VaeEntry[];
```

Defined in: [utilities/dataUtils.mjs:58](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L58)

***

### MacroEntry

Defined in: [utilities/dataUtils.mjs:24](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L24)

#### Properties

##### identifier

```ts
identifier: string;
```

Defined in: [utilities/dataUtils.mjs:25](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L25)

##### rules

```ts
rules: string;
```

Defined in: [utilities/dataUtils.mjs:26](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L26)

##### source

```ts
source: string;
```

Defined in: [utilities/dataUtils.mjs:27](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L27)

***

### MacroGroup

Defined in: [utilities/dataUtils.mjs:30](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L30)

#### Properties

##### macros

```ts
macros: MacroEntry[];
```

Defined in: [utilities/dataUtils.mjs:32](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L32)

##### type

```ts
type: string;
```

Defined in: [utilities/dataUtils.mjs:31](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L31)

***

### VaeEntry

Defined in: [utilities/dataUtils.mjs:40](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L40)

#### Properties

##### activityIdentifier?

```ts
activityIdentifier?: string;
```

Defined in: [utilities/dataUtils.mjs:44](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L44)

##### itemIdentifier

```ts
itemIdentifier: string;
```

Defined in: [utilities/dataUtils.mjs:43](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L43)

##### name

```ts
name: string;
```

Defined in: [utilities/dataUtils.mjs:42](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L42)

##### type

```ts
type: "use";
```

Defined in: [utilities/dataUtils.mjs:41](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L41)

## Functions

### buildEffectData()

```ts
function buildEffectData(effectData: object, options?: CatEffectData): object;
```

Defined in: [utilities/dataUtils.mjs:70](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L70)

Attach CAT data to an effect before creation.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effectData` | `object` | Effect data to build on, which is mutated and returned. |
| `options?` | [`CatEffectData`](../wiki/dataUtils#cateffectdata) | CAT effect settings to apply. |

#### Returns

`object`

Modified effectData.

***

### convertItemToMetric()

```ts
function convertItemToMetric(itemData: object): object;
```

Defined in: [utilities/dataUtils.mjs:176](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L176)

Convert an item's ranges, reach, areas and effect lengths to meters when the metric setting is on.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `itemData` | `object` | Item data, changed in place. |

#### Returns

`object`

***

### convertToItemUnits()

```ts
function convertToItemUnits(effectData: object, item: Item5e): object;
```

Defined in: [utilities/dataUtils.mjs:195](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L195)

Convert an enchantment's range changes from feet to the enchanted item's range units.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effectData` | `object` | Effect data, changed in place. |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item being enchanted. |

#### Returns

`object`

***

### formulaField()

```ts
function formulaField(options?: object): FormulaField;
```

Defined in: [utilities/dataUtils.mjs:301](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L301)

Create the system's formula field.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | `object` | Field options. |

#### Returns

[`FormulaField`](https://github.com/foundryvtt/dnd5e/blob/master/module/data/fields/formula-field.mjs)

***

### getFormulaData()

```ts
function getFormulaData(options?: object): object;
```

Defined in: [utilities/dataUtils.mjs:246](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L246)

Fetch information for evaluating roll formulas.
Type `cat.logFormulaData = true` in the console to view the collected data whenever this helper is called.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | \{ `document?`: [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html); `target?`: [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html); `workflow?`: `Workflow`; \} | Data sources. |
| `options.document?` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document supplying roll data. |
| `options.target?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Adds target data. |
| `options.workflow?` | `Workflow` | Adds workflow data. |

#### Returns

`object`

***

### setIdentifier()

```ts
function setIdentifier(documentData: 
  | object
  | Document, identifier: string): void;
```

Defined in: [utilities/dataUtils.mjs:20](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L20)

Set document identifier in the correct location. Does not perform updates.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `documentData` | \| `object` \| [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document or document data to write the identifier onto. |
| `identifier` | `string` | Identifier macros will look this document up by. |

#### Returns

`void`

***

### setOrigin()

```ts
function setOrigin(effectData: object, origin: string | object): object;
```

Defined in: [utilities/dataUtils.mjs:207](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L207)

Point effect data at its origin, writing dnd5e's `system.origin` to match and replacing any copied from another effect.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effectData` | `object` | Effect data to write into, which is mutated. |
| `origin` | `string` \| `object` | The activity, item, effect or actor the effect comes from, or its uuid. |

#### Returns

`object`

The same effect data.

***

### setRules()

```ts
function setRules(documentData: 
  | object
  | Document, rules: "2014" | "2024"): void;
```

Defined in: [utilities/dataUtils.mjs:12](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L12)

Set document rules in the correct location. Does not perform updates.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `documentData` | \| `object` \| [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document or document data to write the rules onto. |
| `rules` | `"2014"` \| `"2024"` | Rules edition to set. |

#### Returns

`void`

***

### toArray()

```ts
function toArray(data: any): any[];
```

Defined in: [utilities/dataUtils.mjs:227](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L227)

Coerce a value into an array. Splits comma-separated strings and unwraps any iterable.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `data` | `any` | Value to wrap. Arrays are returned as they are. |

#### Returns

`any`[]

***

### validateFormula()

```ts
function validateFormula(field: DataField, value: string): boolean;
```

Defined in: [utilities/dataUtils.mjs:310](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/dataUtils.mjs#L310)

Validate a value against a formula field, notifying when it does not parse.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `field` | [`DataField`](https://foundryvtt.com/api/v14/classes/foundry.data.fields.DataField.html) | Field to validate against. Non-formula fields always pass. |
| `value` | `string` | Formula to check. |

#### Returns

`boolean`

Whether the value is valid.
