[CAT API](../wiki/API) / crosshairUtils

# crosshairUtils

Crosshair aiming and path drawing on the viewed canvas. Ranges are given in feet and checked against the scene's grid
and diagonal rule.

## Functions

### [aimCrosshair()](https://github.com/chrisk123999/covens-automation-toolkit/blob/68ce5cd65ad7907a978c6b338e0978e773f41c2d/scripts/utilities/crosshairUtils.mjs#L127)

```ts
function aimCrosshair(options?: object): Promise<object>;
```

Prompt the current user to pick a point with a crosshair, measured from a token. Open windows are minimized while
aiming, and a faded copy of the token is drawn when it is on a level other than the one being viewed. The click is
blocked while the crosshair is out of range, overlaps a token within one size category, is cut off from the token by
a wall that blocks movement, or fails a validity function.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | \{ `centerpoint?`: [`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html); `checkOverlap?`: `boolean`; `crosshairsConfig?`: `object`; `customCallbacks?`: `object`; `drawBoundries?`: `boolean`; `fudgeDistance?`: `number`; `getElevation?`: [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function); `ignoreWalls?`: `boolean`; `maxRange?`: `number`; `ringElevation?`: `number`; `token`: [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html); `trackDistance?`: `boolean`; `validityFunctions?`: [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function)[]; \} | Additional options. |
| `options.centerpoint?` | [`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html) | Measure from here instead of the token's center, skipping the token's width compensation. |
| `options.checkOverlap?` | `boolean` | Block a placement overlapping a token within one size category of this one. Defaults to true. |
| `options.crosshairsConfig?` | `object` | Passed to `Crosshairs.showCrosshairs`, with `size` in feet. Defaults to the token's image as the icon and its footprint as the size. |
| `options.customCallbacks?` | `object` | Merged over the internal crosshair callbacks. Replacing `show` drops the range check. |
| `options.drawBoundries?` | `boolean` | Draw the range boundary. Defaults to true. |
| `options.fudgeDistance?` | `number` | Extra slack in feet, on top of the token's own width compensation. |
| `options.getElevation?` | [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) | Receives the crosshair and returns the destination elevation in scene units. |
| `options.ignoreWalls?` | `boolean` | Allow destinations that walls block from the token. |
| `options.maxRange?` | `number` | Range in feet, rounded to whole grid spaces. Without one, the crosshair is unbounded. |
| `options.ringElevation?` | `number` | Elevation in scene units the range is measured at when `getElevation` is not given. Defaults to the token's elevation. |
| `options.token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Origin of the range check, and the default icon. |
| `options.trackDistance?` | `boolean` | Show the live distance from the origin. Defaults to true. |
| `options.validityFunctions?` | [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function)[] | Each receives the crosshair and `{x, y, elevation}`. A falsy return blocks the click. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`object`\>. The crosshair result, with `cancelled` set when the user
                                                        cancelled. Its `elevation` comes from `getElevation` when
                                                        given and is the token's elevation otherwise.

#### Example

```ts
const result = await crosshairUtils.aimCrosshair({token, maxRange: 30});
if (result.cancelled) return;
const {x, y} = result;
```

***

### [drawPath()](https://github.com/chrisk123999/covens-automation-toolkit/blob/68ce5cd65ad7907a978c6b338e0978e773f41c2d/scripts/utilities/crosshairUtils.mjs#L236)

```ts
function drawPath(config?: object): Promise<object | null>;
```

Prompt the current user to draw a path, or place a ring, on the canvas and pick its active side. Open windows are
minimized while drawing. Starting a new drawing cancels one already in progress. Left-click adds a point and Shift
skips grid snapping. Right-click removes the last point, or cancels when there is none. Clicking the first point
closes the shape, and double-click or Enter finishes an open path. Esc cancels. Rings follow the cursor and the mouse
wheel changes their diameter.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `config?` | \{ `maxRange?`: `number`; `token?`: [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html); \} | See `PathCrosshairs.show`. Lengths there are in feet. |
| `config.maxRange?` | `number` | Range in feet every point must stay within, measured from the token's center. Needs `token`. A border shows the range. Replaces any `isValid` and `onValidity` in `config`. |
| `config.token?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Origin of the range check. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`object` \| `null`\>. `{points, segments, closed, side, ring}` in canvas pixels,
                                                         or null when cancelled.

#### Example

```ts
const path = await crosshairUtils.drawPath({token, maxRange: 120, maxLength: 60});
if (!path) return;
await regionUtils.createPathRegions(canvas.scene, path, {thickness: 1, walls: 'solid'});
```

***

### [horizontalReach()](https://github.com/chrisk123999/covens-automation-toolkit/blob/68ce5cd65ad7907a978c6b338e0978e773f41c2d/scripts/utilities/crosshairUtils.mjs#L52)

```ts
function horizontalReach(
   origin: ElevatedPoint, 
   range: number, 
   elevation: number, 
   scene?: Scene
): number;
```

How far a range reaches horizontally from a point once part of it is spent climbing to another elevation. Measured
with the scene's diagonal rule, so a higher elevation leaves less horizontal reach.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `origin` | [`ElevatedPoint`](https://foundryvtt.com/api/v14/interfaces/foundry.types.ElevatedPoint.html) | `undefined` | Point measured from, in canvas pixels with elevation in scene units. |
| `range` | `number` | `undefined` | Range in feet. |
| `elevation` | `number` | `undefined` | Elevation to measure at, in scene units. |
| `scene?` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | `canvas.scene` | Scene to measure on. Defaults to the viewed scene. |

**Returns:** `number`. Horizontal reach in feet, or -1 when the height difference alone is out of
                                          range.

#### Example

```ts
const origin = {...token.object.center, elevation: token.elevation};
const reach = crosshairUtils.horizontalReach(origin, 30, token.elevation + 20);
```
