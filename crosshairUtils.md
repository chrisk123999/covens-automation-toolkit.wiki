[CAT API](../wiki/API) / crosshairUtils

# crosshairUtils

```ts
crosshairUtils: object;
```

Defined in: [utilities/crosshairUtils.mjs:198](https://github.com/chrisk123999/covens-automation-toolkit/blob/b96e82c169680c47c571cf795576d64f3754b08e/scripts/utilities/crosshairUtils.mjs#L198)

## Type Declaration

### aimCrosshair

```ts
aimCrosshair: (options?: object) => Promise<object>;
```

Show a crosshair, optionally bounded to a range from a token.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | \{ `centerpoint?`: `object`; `checkOverlap?`: `boolean`; `crosshairsConfig?`: `object`; `customCallbacks?`: `object`; `drawBoundries?`: `boolean`; `fudgeDistance?`: `number`; `getElevation?`: `Function`; `ignoreWalls?`: `boolean`; `maxRange?`: `number`; `ringElevation?`: `number`; `token?`: `any`; `trackDistance?`: `boolean`; `validityFunctions?`: `Function`[]; \} | Additional options. |
| `options.centerpoint?` | `object` | Measure from here instead of the token's center, skipping width compensation. |
| `options.checkOverlap?` | `boolean` | Reject a placement overlapping another token. |
| `options.crosshairsConfig?` | `object` | Passed to Crosshairs.showCrosshairs, with `size` in feet. |
| `options.customCallbacks?` | `object` | Merged over the internal crosshair callbacks. |
| `options.drawBoundries?` | `boolean` | Draw the range boundary. |
| `options.fudgeDistance?` | `number` | Extra slack in feet, on top of the token's own width compensation. |
| `options.getElevation?` | `Function` | Returns the destination elevation for the crosshair. |
| `options.ignoreWalls?` | `boolean` | Allow destinations that walls block from the token. |
| `options.maxRange?` | `number` | Feet. Without one, the crosshair is unbounded and placed freely. |
| `options.ringElevation?` | `number` | Elevation the range boundary is drawn at. |
| `options.token?` | `any` | Origin of the range check, and the default icon. |
| `options.trackDistance?` | `boolean` | Show the live distance from the origin. |
| `options.validityFunctions?` | `Function`[] | Receive the crosshair and `{x, y, elevation}`; a falsy return blocks the click. |

#### Returns

`Promise`\<`object`\>

The crosshair result with `elevation`, from `getElevation` when given.

### drawPath

```ts
drawPath: (config: object) => Promise<object | null>;
```

Draw a path, or place a ring, on the canvas and pick its active side. Open windows are minimized while drawing.
Left-click adds a point, Shift skips grid snapping, right-click removes the last point (or cancels), clicking the first point closes the shape, double-click or Enter finishes an open path, Esc cancels. Rings follow the cursor and the mouse wheel changes their diameter.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `config?` | \{ `maxRange?`: `number`; `token?`: `any`; \} | See PathCrosshairs.show. |
| `config.maxRange?` | `number` | Feet every point must stay within, measured from the token. A border shows the range. |
| `config.token?` | `any` | Origin of the range check. |

#### Returns

`Promise`\<`object` \| `null`\>

Points, closed state, side and ring data, or null when cancelled.

### horizontalReach

```ts
horizontalReach: (origin: object, range: number, elevation: number) => number;
```

Horizontal reach left at an elevation.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `origin` | \{ `elevation`: `number`; `x`: `number`; `y`: `number`; \} | Origin point. |
| `origin.elevation` | `number` | - |
| `origin.x` | `number` | - |
| `origin.y` | `number` | - |
| `range` | `number` | Range in feet. |
| `elevation` | `number` | Elevation to measure at. |

#### Returns

`number`

Feet, or -1 if out of range.
