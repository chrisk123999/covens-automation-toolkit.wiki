[CAT API](../wiki/API) / crosshairUtils

# crosshairUtils

> **crosshairUtils**: `object`

Defined in: [utilities/crosshairUtils.mjs:198](https://github.com/chrisk123999/covens-automation-toolkit/blob/fbc6e7f2e5c21b30bf216b1f7e4576964aa68d51/scripts/utilities/crosshairUtils.mjs#L198)

## Type Declaration

### aimCrosshair

> **aimCrosshair**: (`options?`) => `Promise`\<`object`\>

Show a crosshair, optionally bounded to a range from a token.

#### Parameters

##### options?

Additional options.

###### centerpoint?

`object`

Measure from here instead of the token's center, skipping width compensation.

###### checkOverlap?

`boolean` = `true`

Reject a placement overlapping another token.

###### crosshairsConfig?

`object`

Passed to Crosshairs.showCrosshairs, with `size` in feet.

###### customCallbacks?

`object`

Merged over the internal crosshair callbacks.

###### drawBoundries?

`boolean` = `true`

Draw the range boundary.

###### fudgeDistance?

`number` = `0`

Extra slack in feet, on top of the token's own width compensation.

###### getElevation?

`Function`

Returns the destination elevation for the crosshair.

###### ignoreWalls?

`boolean` = `false`

Allow destinations that walls block from the token.

###### maxRange?

`number`

Feet. Without one, the crosshair is unbounded and placed freely.

###### ringElevation?

`number`

Elevation the range boundary is drawn at.

###### token?

`any`

Origin of the range check, and the default icon.

###### trackDistance?

`boolean` = `true`

Show the live distance from the origin.

###### validityFunctions?

`Function`[] = `[]`

Receive the crosshair and `{x, y, elevation}`; a falsy return blocks the click.

#### Returns

`Promise`\<`object`\>

The crosshair result with `elevation`, from `getElevation` when given.

### drawPath

> **drawPath**: (`config`) => `Promise`\<`object` \| `null`\>

Draw a path, or place a ring, on the canvas and pick its active side. Open windows are minimized while drawing.
Left-click adds a point, Shift skips grid snapping, right-click removes the last point (or cancels), clicking the first point closes the shape, double-click or Enter finishes an open path, Esc cancels. Rings follow the cursor and the mouse wheel changes their diameter.

#### Parameters

##### config?

See PathCrosshairs.show.

###### maxRange?

`number`

Feet every point must stay within, measured from the token. A border shows the range.

###### token?

`any`

Origin of the range check.

#### Returns

`Promise`\<`object` \| `null`\>

Points, closed state, side and ring data, or null when cancelled.

### horizontalReach

> **horizontalReach**: (`origin`, `range`, `elevation`) => `number`

Horizontal reach left at an elevation.

#### Parameters

##### origin

Origin point.

###### elevation

`number`

###### x

`number`

###### y

`number`

##### range

`number`

Range in feet.

##### elevation

`number`

Elevation to measure at.

#### Returns

`number`

Feet, or -1 if out of range.
