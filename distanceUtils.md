[CAT API](../wiki/API) / distanceUtils

# distanceUtils

```ts
distanceUtils: object;
```

Defined in: [utilities/distanceUtils.mjs:100](https://github.com/chrisk123999/covens-automation-toolkit/blob/b96e82c169680c47c571cf795576d64f3754b08e/scripts/utilities/distanceUtils.mjs#L100)

## Type Declaration

### convertDistance

```ts
convertDistance: (scene: Scene, distanceFt: number) => number;
```

Convert feet to scene units without rounding to the grid. Unrecognized values are passed through as feet.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | `Scene` | Scene with the target units. |
| `distanceFt` | `number` | Distance in feet. |

#### Returns

`number`

### formatDistance

```ts
formatDistance: (scene: Scene, distanceFt: number) => string;
```

Label feet in scene units.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | `Scene` | Scene with the units. |
| `distanceFt` | `number` | Distance in feet. |

#### Returns

`string`

### fromGridSpaces

```ts
fromGridSpaces: (scene: Scene, spaces: number) => number;
```

Inverse of toGridSpaces.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | `Scene` | Scene with the grid. |
| `spaces` | `number` | Number of grid spaces. |

#### Returns

`number`

### isWithinRange

```ts
isWithinRange: (scene: Scene, distanceFt: number, rangeFt: string | number) => boolean;
```

Whether a distance is within a range snapped by toRangeUnits.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | `Scene` | Scene with the grid. |
| `distanceFt` | `number` | Measured distance in feet. |
| `rangeFt` | `string` \| `number` | Range in feet. |

#### Returns

`boolean`

### lengthToFeet

```ts
lengthToFeet: (value: string | number, units: string) => number | undefined;
```

Convert a document's distance to feet.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `value` | `string` \| `number` | Stored distance. |
| `units` | `string` | Stored units. |

#### Returns

`number` \| `undefined`

Undefined for zero, empty values and non-length units.

### measureDistance

```ts
measureDistance: (scene: Scene, waypoints: object[]) => number;
```

Measure a path in feet using the grid's diagonal rule.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | `Scene` | Scene with the grid. |
| `waypoints` | `object`[] | Canvas points in pixels. |

#### Returns

`number`

### toFeet

```ts
toFeet: (scene: Scene, distance: number) => number;
```

Inverse of convertDistance.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | `Scene` | Scene with the source units. |
| `distance` | `number` | Distance in scene units. |

#### Returns

`number`

### toGridSpaces

```ts
toGridSpaces: (scene: Scene, distanceFt: number) => number;
```

Convert feet to grid spaces, which can be fractional.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | `Scene` | Scene with the grid. |
| `distanceFt` | `number` | Distance in feet. |

#### Returns

`number`

### toPixels

```ts
toPixels: (scene: Scene, distanceFt: number) => number;
```

Convert feet to canvas pixels without snapping to the grid.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | `Scene` | Scene with the grid. |
| `distanceFt` | `number` | Distance in feet. |

#### Returns

`number`

### toRangeUnits

```ts
toRangeUnits: (scene: Scene, rangeFt: number) => number;
```

Convert a range to scene units, snapped to whole grid spaces with a minimum of one.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | `Scene` | Scene with the grid. |
| `rangeFt` | `number` | Range in feet. |

#### Returns

`number`

Range in scene units.
