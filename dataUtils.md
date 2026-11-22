[CAT API](../wiki/API) / dataUtils

# dataUtils

```ts
dataUtils: object;
```

Defined in: [utilities/dataUtils.mjs:311](https://github.com/chrisk123999/covens-automation-toolkit/blob/b96e82c169680c47c571cf795576d64f3754b08e/scripts/utilities/dataUtils.mjs#L311)

## Type Declaration

### buildEffectData

```ts
buildEffectData: (effectData: object, options?: CatEffectData) => object;
```

Attach CAT data to an effect before creation.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effectData` | `object` | Effect data to build on, which is mutated and returned. |
| `options?` | `CatEffectData` | CAT effect settings to apply. |

#### Returns

`object`

Modified effectData.

### convertItemToMetric

```ts
convertItemToMetric: (itemData: object) => object;
```

Convert an item's ranges, reach, areas and effect lengths to meters when the metric setting is on.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `itemData` | `object` | Item data, changed in place. |

#### Returns

`object`

### convertToItemUnits

```ts
convertToItemUnits: (effectData: object, item: Item5e) => object;
```

Convert an enchantment's range changes from feet to the enchanted item's range units.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effectData` | `object` | Effect data, changed in place. |
| `item` | `Item5e` | Item being enchanted. |

#### Returns

`object`

### formulaField

```ts
formulaField: (options?: object) => FormulaField;
```

Create the system's formula field.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | `object` | Field options. |

#### Returns

`FormulaField`

### getFormulaData

```ts
getFormulaData: (options: object) => object;
```

Fetch information for evaluating roll formulas.
Type `cat.logFormulaData = true` in the console to view the collected data whenever this helper is called.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | \{ `document?`: `any`; `target?`: `any`; `workflow?`: `any`; \} | - |
| `options.document?` | `any` | - |
| `options.target?` | `any` | - |
| `options.workflow?` | `any` | - |

#### Returns

`object`

### setIdentifier

```ts
setIdentifier: (documentData: any, identifier: string) => void;
```

Set document identifier in the correct location. Does not perform updates.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `documentData` | `any` | Document or document data to write the identifier onto. |
| `identifier` | `string` | Identifier macros will look this document up by. |

#### Returns

`void`

### setOrigin

```ts
setOrigin: (effectData: object, origin: string | object) => object;
```

Point effect data at its origin, writing dnd5e's `system.origin` to match and replacing any copied from another effect.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `effectData` | `object` | Effect data to write into, which is mutated. |
| `origin` | `string` \| `object` | The activity, item, effect or actor the effect comes from, or its uuid. |

#### Returns

`object`

The same effect data.

### setRules

```ts
setRules: (documentData: any, rules: "2014" | "2024") => void;
```

Set document rules in the correct location. Does not perform updates.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `documentData` | `any` | Document or document data to write the rules onto. |
| `rules` | `"2014"` \| `"2024"` | Rules edition to set. |

#### Returns

`void`

### toArray

```ts
toArray: (data: any) => any[];
```

Coerce a value into an array. Splits comma-separated strings and unwraps any iterable.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `data` | `any` | Value to wrap. Arrays are returned as they are. |

#### Returns

`any`[]

### validateFormula

```ts
validateFormula: (field: DataField, value: string) => boolean;
```

Validate a value against a formula field, notifying when it does not parse.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `field` | `DataField` | Field to validate against. Non-formula fields always pass. |
| `value` | `string` | Formula to check. |

#### Returns

`boolean`

Whether the value is valid.
