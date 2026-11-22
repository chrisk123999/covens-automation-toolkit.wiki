[CAT API](../wiki/API) / distanceUtils

# distanceUtils

> **distanceUtils**: `object`

Defined in: [utilities/distanceUtils.mjs:100](https://github.com/chrisk123999/covens-automation-toolkit/blob/fbc6e7f2e5c21b30bf216b1f7e4576964aa68d51/scripts/utilities/distanceUtils.mjs#L100)

## Type Declaration

### convertDistance

> **convertDistance**: (`scene`, `distanceFt`) => `number`

Convert feet to scene units without rounding to the grid. Unrecognized values are passed through as feet.

#### Parameters

##### scene

`Scene`

Scene with the target units.

##### distanceFt

`number`

Distance in feet.

#### Returns

`number`

### formatDistance

> **formatDistance**: (`scene`, `distanceFt`) => `string`

Label feet in scene units.

#### Parameters

##### scene

`Scene`

Scene with the units.

##### distanceFt

`number`

Distance in feet.

#### Returns

`string`

### fromGridSpaces

> **fromGridSpaces**: (`scene`, `spaces`) => `number`

Inverse of toGridSpaces.

#### Parameters

##### scene

`Scene`

Scene with the grid.

##### spaces

`number`

Number of grid spaces.

#### Returns

`number`

### isWithinRange

> **isWithinRange**: (`scene`, `distanceFt`, `rangeFt`) => `boolean`

Whether a distance is within a range snapped by toRangeUnits.

#### Parameters

##### scene

`Scene`

Scene with the grid.

##### distanceFt

`number`

Measured distance in feet.

##### rangeFt

`string` \| `number`

Range in feet.

#### Returns

`boolean`

### lengthToFeet

> **lengthToFeet**: (`value`, `units`) => `number` \| `undefined`

Convert a document's distance to feet.

#### Parameters

##### value

`string` \| `number`

Stored distance.

##### units

`string`

Stored units.

#### Returns

`number` \| `undefined`

Undefined for zero, empty values and non-length units.

### measureDistance

> **measureDistance**: (`scene`, `waypoints`) => `number`

Measure a path in feet using the grid's diagonal rule.

#### Parameters

##### scene

`Scene`

Scene with the grid.

##### waypoints

`object`[]

Canvas points in pixels.

#### Returns

`number`

### toFeet

> **toFeet**: (`scene`, `distance`) => `number`

Inverse of convertDistance.

#### Parameters

##### scene

`Scene`

Scene with the source units.

##### distance

`number`

Distance in scene units.

#### Returns

`number`

### toGridSpaces

> **toGridSpaces**: (`scene`, `distanceFt`) => `number`

Convert feet to grid spaces, which can be fractional.

#### Parameters

##### scene

`Scene`

Scene with the grid.

##### distanceFt

`number`

Distance in feet.

#### Returns

`number`

### toPixels

> **toPixels**: (`scene`, `distanceFt`) => `number`

Convert feet to canvas pixels without snapping to the grid.

#### Parameters

##### scene

`Scene`

Scene with the grid.

##### distanceFt

`number`

Distance in feet.

#### Returns

`number`

### toRangeUnits

> **toRangeUnits**: (`scene`, `rangeFt`) => `number`

Convert a range to scene units, snapped to whole grid spaces with a minimum of one.

#### Parameters

##### scene

`Scene`

Scene with the grid.

##### rangeFt

`number`

Range in feet.

#### Returns

`number`

Range in scene units.
