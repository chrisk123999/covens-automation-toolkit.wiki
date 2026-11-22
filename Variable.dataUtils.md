[CAT API](../wiki/API) / dataUtils

# dataUtils

> **dataUtils**: `object`

Defined in: [utilities/dataUtils.mjs:311](https://github.com/chrisk123999/covens-automation-toolkit/blob/fbc6e7f2e5c21b30bf216b1f7e4576964aa68d51/scripts/utilities/dataUtils.mjs#L311)

## Type Declaration

### buildEffectData

> **buildEffectData**: (`effectData`, `options?`) => `object`

Attach CAT data to an effect before creation.

#### Parameters

##### effectData

`object`

Effect data to build on, which is mutated and returned.

##### options?

`CatEffectData` = `{}`

CAT effect settings to apply.

#### Returns

`object`

Modified effectData.

### convertItemToMetric

> **convertItemToMetric**: (`itemData`) => `object`

Convert an item's ranges, reach, areas and effect lengths to meters when the metric setting is on.

#### Parameters

##### itemData

`object`

Item data, changed in place.

#### Returns

`object`

### convertToItemUnits

> **convertToItemUnits**: (`effectData`, `item`) => `object`

Convert an enchantment's range changes from feet to the enchanted item's range units.

#### Parameters

##### effectData

`object`

Effect data, changed in place.

##### item

`Item5e`

Item being enchanted.

#### Returns

`object`

### formulaField

> **formulaField**: (`options?`) => `FormulaField`

Create the system's formula field.

#### Parameters

##### options?

`object`

Field options.

#### Returns

`FormulaField`

### getFormulaData

> **getFormulaData**: (`options`) => `object`

Fetch information for evaluating roll formulas.
Type `cat.logFormulaData = true` in the console to view the collected data whenever this helper is called.

#### Parameters

##### options?

###### document?

`any`

###### target?

`any`

###### workflow?

`any`

#### Returns

`object`

### setIdentifier

> **setIdentifier**: (`documentData`, `identifier`) => `void`

Set document identifier in the correct location. Does not perform updates.

#### Parameters

##### documentData

`any`

Document or document data to write the identifier onto.

##### identifier

`string`

Identifier macros will look this document up by.

#### Returns

`void`

### setOrigin

> **setOrigin**: (`effectData`, `origin`) => `object`

Point effect data at its origin, writing dnd5e's `system.origin` to match and replacing any copied from another effect.

#### Parameters

##### effectData

`object`

Effect data to write into, which is mutated.

##### origin

`string` \| `object`

The activity, item, effect or actor the effect comes from, or its uuid.

#### Returns

`object`

The same effect data.

### setRules

> **setRules**: (`documentData`, `rules`) => `void`

Set document rules in the correct location. Does not perform updates.

#### Parameters

##### documentData

`any`

Document or document data to write the rules onto.

##### rules

`"2014"` \| `"2024"`

Rules edition to set.

#### Returns

`void`

### toArray

> **toArray**: (`data`) => `any`[]

Coerce a value into an array. Splits comma-separated strings and unwraps any iterable.

#### Parameters

##### data

`any`

Value to wrap. Arrays are returned as they are.

#### Returns

`any`[]

### validateFormula

> **validateFormula**: (`field`, `value`) => `boolean`

Validate a value against a formula field, notifying when it does not parse.

#### Parameters

##### field

`DataField`

Field to validate against. Non-formula fields always pass.

##### value

`string`

Formula to check.

#### Returns

`boolean`

Whether the value is valid.
