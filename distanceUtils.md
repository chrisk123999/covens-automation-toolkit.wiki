[CAT API](../wiki/API) / distanceUtils

# distanceUtils

Distance conversion and measurement.

## Functions

### convertDistance()

```ts
function convertDistance(scene: Scene, distanceFt: number): number;
```

Defined in: [utilities/distanceUtils.mjs:11](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/distanceUtils.mjs#L11)

Convert feet to scene units without rounding to the grid. Unrecognized values are passed through as feet.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene with the target units. |
| `distanceFt` | `number` | Distance in feet. |

#### Returns

`number`

***

### formatDistance()

```ts
function formatDistance(scene: Scene, distanceFt: number): string;
```

Defined in: [utilities/distanceUtils.mjs:52](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/distanceUtils.mjs#L52)

Label feet in scene units.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene with the units. |
| `distanceFt` | `number` | Distance in feet. |

#### Returns

`string`

***

### fromGridSpaces()

```ts
function fromGridSpaces(scene: Scene, spaces: number): number;
```

Defined in: [utilities/distanceUtils.mjs:92](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/distanceUtils.mjs#L92)

Inverse of [toGridSpaces](../wiki/distanceUtils#togridspaces).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene with the grid. |
| `spaces` | `number` | Number of grid spaces. |

#### Returns

`number`

***

### isWithinRange()

```ts
function isWithinRange(
   scene: Scene, 
   distanceFt: number, 
   rangeFt: string | number
): boolean;
```

Defined in: [utilities/distanceUtils.mjs:43](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/distanceUtils.mjs#L43)

Whether a distance is within a range snapped by [toRangeUnits](../wiki/distanceUtils#torangeunits).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene with the grid. |
| `distanceFt` | `number` | Measured distance in feet. |
| `rangeFt` | `string` \| `number` | Range in feet. |

#### Returns

`boolean`

***

### lengthToFeet()

```ts
function lengthToFeet(value: string | number, units: string): number | undefined;
```

Defined in: [utilities/distanceUtils.mjs:64](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/distanceUtils.mjs#L64)

Convert a document's distance to feet.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `value` | `string` \| `number` | Stored distance. |
| `units` | `string` | Stored units. |

#### Returns

`number` \| `undefined`

Undefined for zero, empty values and non-length units.

***

### measureDistance()

```ts
function measureDistance(scene: Scene, waypoints: object[]): number;
```

Defined in: [utilities/distanceUtils.mjs:101](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/distanceUtils.mjs#L101)

Measure a path in feet using the grid's diagonal rule.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene with the grid. |
| `waypoints` | `object`[] | Canvas points in pixels. |

#### Returns

`number`

***

### toFeet()

```ts
function toFeet(scene: Scene, distance: number): number;
```

Defined in: [utilities/distanceUtils.mjs:21](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/distanceUtils.mjs#L21)

Inverse of [convertDistance](../wiki/distanceUtils#convertdistance).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene with the source units. |
| `distance` | `number` | Distance in scene units. |

#### Returns

`number`

***

### toGridSpaces()

```ts
function toGridSpaces(scene: Scene, distanceFt: number): number;
```

Defined in: [utilities/distanceUtils.mjs:83](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/distanceUtils.mjs#L83)

Convert feet to grid spaces, which can be fractional.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene with the grid. |
| `distanceFt` | `number` | Distance in feet. |

#### Returns

`number`

***

### toPixels()

```ts
function toPixels(scene: Scene, distanceFt: number): number;
```

Defined in: [utilities/distanceUtils.mjs:74](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/distanceUtils.mjs#L74)

Convert feet to canvas pixels without snapping to the grid.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene with the grid. |
| `distanceFt` | `number` | Distance in feet. |

#### Returns

`number`

***

### toRangeUnits()

```ts
function toRangeUnits(scene: Scene, rangeFt: number): number;
```

Defined in: [utilities/distanceUtils.mjs:31](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/distanceUtils.mjs#L31)

Convert a range to scene units, snapped to whole grid spaces with a minimum of one.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene with the grid. |
| `rangeFt` | `number` | Range in feet. |

#### Returns

`number`

Range in scene units.
