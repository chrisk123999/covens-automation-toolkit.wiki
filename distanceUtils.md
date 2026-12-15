[CAT API](../wiki/API) / distanceUtils

# distanceUtils

Distance conversion and measurement. CAT stores and compares every distance in feet; these helpers move between feet,
the scene's grid units, grid spaces and canvas pixels.

## Functions

### [convertDistance()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/distanceUtils.mjs#L15)

```ts
function convertDistance(scene: Scene, distanceFt: number): number;
```

Convert feet to the scene's grid units. The result is not snapped to grid spaces. Units the system does not
recognize, such as `squares`, are treated as feet, and `0` or a missing value comes back unchanged.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene with the target units. |
| `distanceFt` | `number` | Distance in feet. |

**Returns:** `number`. Distance in scene units.

#### Example

```ts
distanceUtils.convertDistance(canvas.scene, 30); // 30 on a feet scene, 9 on a meters scene
```

***

### [formatDistance()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/distanceUtils.mjs#L72)

```ts
function formatDistance(scene: Scene, distanceFt: number): string;
```

Label a distance in feet with the scene's units, for display. Units the system does not recognize are printed as they
are.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene with the units. |
| `distanceFt` | `number` | Distance in feet. |

**Returns:** `string`

#### Example

```ts
distanceUtils.formatDistance(canvas.scene, 30); // '30 ft' on a feet scene, '9 m' on a meters scene
```

***

### [fromGridSpaces()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/distanceUtils.mjs#L127)

```ts
function fromGridSpaces(scene: Scene, spaces: number): number;
```

Convert grid spaces to feet. Inverse of [toGridSpaces](../wiki/distanceUtils#togridspaces).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene with the grid. |
| `spaces` | `number` | Number of grid spaces. |

**Returns:** `number`. Distance in feet.

#### Example

```ts
// On a 5 ft grid
distanceUtils.fromGridSpaces(canvas.scene, 6); // 30
```

***

### [isWithinRange()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/distanceUtils.mjs#L60)

```ts
function isWithinRange(
   scene: Scene, 
   distanceFt: number, 
   rangeFt: string | number
): boolean;
```

Whether a measured distance falls within a range. The range is rounded to whole grid spaces first with
[toRangeUnits](../wiki/distanceUtils#torangeunits), so a 7 ft range on a 5 ft grid reaches 5 ft. Accepts the range as a string, as stored on items.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene with the grid. |
| `distanceFt` | `number` | Measured distance in feet. |
| `rangeFt` | `string` \| `number` | Range in feet. |

**Returns:** `boolean`

#### Example

```ts
const distance = tokenUtils.getDistance(token, target);
if (!distanceUtils.isWithinRange(token.parent, distance, 30)) return;
```

***

### [lengthToFeet()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/distanceUtils.mjs#L88)

```ts
function lengthToFeet(value: string | number, units: string): number | undefined;
```

Convert a distance stored on a document, such as an item's range or an activity's template size, to feet. Returns
undefined for `0`, empty values and units that aren't lengths, such as `touch` or `self`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `value` | `string` \| `number` | Stored distance. |
| `units` | `string` | Stored units. |

**Returns:** `number` \| `undefined`. Distance in feet.

#### Example

```ts
const {value, units} = item.system.range;
distanceUtils.lengthToFeet(value, units); // 30 for '9' and 'm', undefined for 'touch'
```

***

### [measureDistance()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/distanceUtils.mjs#L141)

```ts
function measureDistance(scene: Scene, waypoints: Point[]): number;
```

Measure a path through canvas points in feet, following the scene's diagonal rule from the core Grid Diagonals
setting.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene with the grid. |
| `waypoints` | [`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html)[] | Points along the path, in canvas pixels. |

**Returns:** `number`. Path length in feet.

#### Example

```ts
// Three spaces diagonally on a 5 ft grid with equidistant diagonals
const size = canvas.scene.dimensions.size;
distanceUtils.measureDistance(canvas.scene, [{x: 0, y: 0}, {x: size * 3, y: size * 3}]); // 15
```

***

### [toFeet()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/distanceUtils.mjs#L28)

```ts
function toFeet(scene: Scene, distance: number): number;
```

Convert a distance in the scene's grid units back to feet. Inverse of [convertDistance](../wiki/distanceUtils#convertdistance).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene with the source units. |
| `distance` | `number` | Distance in scene units. |

**Returns:** `number`. Distance in feet.

#### Example

```ts
// A ruler measurement of 9 on a meters scene
distanceUtils.toFeet(canvas.scene, 9); // 30
```

***

### [toGridSpaces()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/distanceUtils.mjs#L115)

```ts
function toGridSpaces(scene: Scene, distanceFt: number): number;
```

Convert feet to grid spaces. The result is not rounded, so it can be fractional.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene with the grid. |
| `distanceFt` | `number` | Distance in feet. |

**Returns:** `number`. Number of grid spaces.

#### Example

```ts
// On a 5 ft grid
distanceUtils.toGridSpaces(canvas.scene, 30); // 6
distanceUtils.toGridSpaces(canvas.scene, 7); // 1.4
```

***

### [toPixels()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/distanceUtils.mjs#L102)

```ts
function toPixels(scene: Scene, distanceFt: number): number;
```

Convert feet to canvas pixels, without snapping to the grid. Useful for drawing shapes or measuring against token
centers.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene with the grid. |
| `distanceFt` | `number` | Distance in feet. |

**Returns:** `number`. Distance in pixels.

#### Example

```ts
// 5 ft grid at 115 px per space
distanceUtils.toPixels(canvas.scene, 30); // 690
```

***

### [toRangeUnits()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/distanceUtils.mjs#L44)

```ts
function toRangeUnits(scene: Scene, rangeFt: number): number;
```

Convert a range in feet to scene units, rounded to the nearest whole grid space and never less than one space.
Gridless scenes skip the rounding.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene with the grid. |
| `rangeFt` | `number` | Range in feet. |

**Returns:** `number`. Range in scene units.

#### Example

```ts
// On a 5 ft grid
distanceUtils.toRangeUnits(canvas.scene, 7); // 5
distanceUtils.toRangeUnits(canvas.scene, 2); // 5
distanceUtils.toRangeUnits(canvas.scene, 12); // 10
```
