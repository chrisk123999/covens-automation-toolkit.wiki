[CAT API](../wiki/API) / crosshairUtils

# crosshairUtils

Crosshair aiming and path drawing.

## Functions

### aimCrosshair()

```ts
function aimCrosshair(options?: object): Promise<object>;
```

Defined in: [utilities/crosshairUtils.mjs:101](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/crosshairUtils.mjs#L101)

Show a crosshair, optionally bounded to a range from a token.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | \{ `centerpoint?`: `object`; `checkOverlap?`: `boolean`; `crosshairsConfig?`: `object`; `customCallbacks?`: `object`; `drawBoundries?`: `boolean`; `fudgeDistance?`: `number`; `getElevation?`: [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function); `ignoreWalls?`: `boolean`; `maxRange?`: `number`; `ringElevation?`: `number`; `token?`: [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html); `trackDistance?`: `boolean`; `validityFunctions?`: [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function)[]; \} | Additional options. |
| `options.centerpoint?` | `object` | Measure from here instead of the token's center, skipping width compensation. |
| `options.checkOverlap?` | `boolean` | Reject a placement overlapping another token. |
| `options.crosshairsConfig?` | `object` | Passed to `Crosshairs.showCrosshairs`, with `size` in feet. |
| `options.customCallbacks?` | `object` | Merged over the internal crosshair callbacks. |
| `options.drawBoundries?` | `boolean` | Draw the range boundary. |
| `options.fudgeDistance?` | `number` | Extra slack in feet, on top of the token's own width compensation. |
| `options.getElevation?` | [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) | Returns the destination elevation for the crosshair. |
| `options.ignoreWalls?` | `boolean` | Allow destinations that walls block from the token. |
| `options.maxRange?` | `number` | Feet. Without one, the crosshair is unbounded and placed freely. |
| `options.ringElevation?` | `number` | Elevation the range boundary is drawn at. |
| `options.token?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Origin of the range check, and the default icon. |
| `options.trackDistance?` | `boolean` | Show the live distance from the origin. |
| `options.validityFunctions?` | [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function)[] | Receive the crosshair and `{x, y, elevation}`; a falsy return blocks the click. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`object`\>

The crosshair result with `elevation`, from `getElevation` when given.

***

### drawPath()

```ts
function drawPath(config?: object): Promise<object | null>;
```

Defined in: [utilities/crosshairUtils.mjs:187](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/crosshairUtils.mjs#L187)

Draw a path, or place a ring, on the canvas and pick its active side. Open windows are minimized while drawing.
Left-click adds a point, Shift skips grid snapping, right-click removes the last point (or cancels), clicking the first point closes the shape, double-click or Enter finishes an open path, Esc cancels. Rings follow the cursor and the mouse wheel changes their diameter.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `config?` | \{ `maxRange?`: `number`; `token?`: [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html); \} | See `PathCrosshairs.show`. |
| `config.maxRange?` | `number` | Feet every point must stay within, measured from the token. A border shows the range. |
| `config.token?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Origin of the range check. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`object` \| `null`\>

Points, closed state, side and ring data, or null when cancelled.

***

### horizontalReach()

```ts
function horizontalReach(
   origin: object, 
   range: number, 
   elevation: number
): number;
```

Defined in: [utilities/crosshairUtils.mjs:46](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/crosshairUtils.mjs#L46)

Horizontal reach left at an elevation.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `origin` | \{ `elevation`: `number`; `x`: `number`; `y`: `number`; \} | Origin point. |
| `origin.elevation` | `number` | Elevation in feet. |
| `origin.x` | `number` | Canvas x in pixels. |
| `origin.y` | `number` | Canvas y in pixels. |
| `range` | `number` | Range in feet. |
| `elevation` | `number` | Elevation to measure at. |

#### Returns

`number`

Feet, or -1 if out of range.
