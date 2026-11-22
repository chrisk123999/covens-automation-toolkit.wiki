[CAT API](../wiki/API) / tokenUtils

# tokenUtils

> **tokenUtils**: `object`

Defined in: [utilities/tokenUtils.mjs:660](https://github.com/chrisk123999/covens-automation-toolkit/blob/fbc6e7f2e5c21b30bf216b1f7e4576964aa68d51/scripts/utilities/tokenUtils.mjs#L660)

## Type Declaration

### aimDestination

> **aimDestination**: (`token`, `options?`) => `Promise`\<`object` \| `undefined`\>

Aim a destination, offering other levels with a floor in range.

#### Parameters

##### token

`TokenDocument`

Token the range is measured from.

##### options?

Additional options.

###### allowedPoints?

`object`[]

Only allow these token centers, highlighted while aiming.

###### centerpoint?

`object`

Measure from here instead of the token's center.

###### crosshairsConfig?

`object`

Crosshair config.

###### ignoreWalls?

`boolean` = `false`

Allow spaces that walls block from the token.

###### range?

`number`

Maximum distance in feet.

###### requireSight?

`boolean` = `true`

Only allow spaces the token can see.

#### Returns

`Promise`\<`object` \| `undefined`\>

Crosshair result with `level` and `elevation`; undefined if cancelled.

### aimDestinationAs

> **aimDestinationAs**: (`userId?`, `token`, `options?`) => `Promise`\<`object` \| `undefined`\>

Prompt a destination crosshair on another user's client, or locally when the user is the current one.

#### Parameters

##### userId?

`string`

User who aims the crosshair.

##### token

`TokenDocument`

The token being moved.

##### options?

`object`

Options passed to aimDestination.

#### Returns

`Promise`\<`object` \| `undefined`\>

### canSee

> **canSee**: (`sourceToken`, `targetToken`) => `boolean`

Whether this token can see the target, by any means.

#### Parameters

##### sourceToken

`TokenDocument`

Token acting.

##### targetToken

`TokenDocument`

Token being acted on.

#### Returns

`boolean`

### canSeePoint

> **canSeePoint**: (`token`, `point`, `options?`) => `boolean`

Whether a token can see a point.

#### Parameters

##### token

`TokenDocument`

Token looking.

##### point

Point being looked at.

###### elevation?

`number`

###### x

`number`

###### y

`number`

##### options?

Additional options.

###### level?

`string`

Level id of the point.

###### source?

`any`

Vision source to test with.

#### Returns

`boolean`

### canSense

> **canSense**: (`sourceToken`, `targetToken`, `senseModes?`) => `boolean`

Can this token perceive the target through the given detection modes?

#### Parameters

##### sourceToken

`TokenDocument`

Token acting.

##### targetToken

`TokenDocument`

Token being acted on.

##### senseModes?

`string`[] = `...`

Detection mode ids to test, or `['all']` for any.

#### Returns

`boolean`

### checkCover

> **checkCover**: (`sourceToken`, `targetToken`, `options?`) => `string` \| `number`

Get the target's cover from the source, taking the greater of its cover condition and its calculated cover.

#### Parameters

##### sourceToken

`TokenDocument`

Token acting.

##### targetToken

`TokenDocument`

Token being acted on.

##### options?

Additional options.

###### activity?

`any`

Used to ignore cover the activity is configured to bypass.

###### displayName?

`boolean`

Return a localized label rather than the numeric bonus.

#### Returns

`string` \| `number`

### displaceToken

> **displaceToken**: (`token`, `options?`) => `Promise`\<`undefined`\>

Move a token to a chosen position.

#### Parameters

##### token

`TokenDocument`

The token document to move.

##### options?

Additional options.

###### action?

`MovementAction` = `'catForce'`

See MovementAction.

###### animation?

*typeof* `Animation`

Animation data (see Animations.Animation).

###### centerpoint?

`object`

If destination is not provided, the crosshair range will be measured from this point rather than from token.

###### destination?

`Crosshairs`

Data for crosshair result (see Crosshairs.prototype.toObject). A new crosshair is prompted if destination is undefined.

###### elevation?

`number`

Destination elevation.

###### level?

`string`

Destination Level id.

###### range?

`number` = `5`

Maximum distance in feet.

###### requireSight?

`boolean` = `false`

Only allow spaces the token can see.

###### sourceToken?

`any`

Origin of the movement.

###### userId?

`string`

User who aims the destination crosshair. Defaults to the current user.

#### Returns

`Promise`\<`undefined`\>

### findNearby

> **findNearby**: (`token`, `range`, `options?`) => `TokenDocument`[]

Find tokens within range of this one, excluding hidden tokens.

#### Parameters

##### token

`TokenDocument`

Token to read from.

##### range

`number`

Range in feet, counted in whole grid spaces on gridded scenes.

##### options?

Additional options.

###### disposition?

`"all"` \| `"ally"` \| `"neutral"` \| `"enemy"` = `'all'`

Dispositions relative to the scene, not to token.

###### includeIncapacitated?

`boolean` = `true`

Include tokens that are incapacitated.

###### includeToken?

`boolean` = `false`

Include token itself.

#### Returns

`TokenDocument`[]

### floorBelow

> **floorBelow**: (`token`) => `object`

The floor a token would land on if it fell straight down from its center.

#### Parameters

##### token

`TokenDocument`

Token falling.

#### Returns

`object`

##### elevation

> **elevation**: `number`

##### level

> **level**: `string`

### getCombatData

> **getCombatData**: (`token`) => `object`

Snapshot this token's combat position, for stamping an effect to a particular turn.

#### Parameters

##### token

`TokenDocument`

Token to read from.

#### Returns

`object`

##### combatId

> **combatId**: `string` \| `null`

##### currentCombatantId

> **currentCombatantId**: `string` \| `null`

##### currentRound

> **currentRound**: `number` \| `null`

##### currentTurn

> **currentTurn**: `number` \| `null`

##### inCombat

> **inCombat**: `boolean`

### getDistance

> **getDistance**: (`token`, `target`, `options?`) => `number`

Measure between two tokens, accounting for their size.

#### Parameters

##### token

`TokenDocument`

Token to read from.

##### target

`TokenDocument`

Token measured to.

##### options?

Additional options.

###### checkCover?

`boolean`

Include cover in the measurement.

###### wallsBlock?

`boolean`

Return -1 when a wall lies between them.

#### Returns

`number`

Feet, -1 when walls block, or Infinity when the tokens can't be measured, such as on different scenes or levels.

### getGrappled

> **getGrappled**: (`token`) => `TokenDocument`[]

Get the tokens this token is currently grappling.

#### Parameters

##### token

`TokenDocument`

Grappling token.

#### Returns

`TokenDocument`[]

### getLightLevel

> **getLightLevel**: (`token`) => `"bright"` \| `"dim"` \| `"dark"`

Get the ambient light level at this token's position.

#### Parameters

##### token

`TokenDocument`

Token to read from.

#### Returns

`"bright"` \| `"dim"` \| `"dark"`

### getNonSightModes

> **getNonSightModes**: () => `string`[]

Ids of every detection mode that does not rely on sight.

#### Returns

`string`[]

### getSavedCastData

> **getSavedCastData**: (`token`) => `object` \| `undefined`

Get the cast data stashed on this token.

#### Parameters

##### token

`TokenDocument`

Token to read from.

#### Returns

`object` \| `undefined`

### grapple

> **grapple**: (`sourceToken`, `targetToken`, `options?`) => `Promise`\<`void`\>

Run a grapple attempt between two tokens, applying the condition on success.

#### Parameters

##### sourceToken

`TokenDocument`

Token acting.

##### targetToken

`TokenDocument`

Token being acted on.

##### options?

Additional options.

###### activity?

`any`

The initiating activity. Provides effect icons, name, rules, and roll DC.

###### bonus?

`number` = `0`

Added to sourceToken's skill check total when no DC is given.

###### checkSize?

`boolean` = `true`

Enforce size limits.

###### conditions?

`string`[] = `[]`

Extra conditions applied with the grapple.

###### contest?

`boolean` = `true`

Roll dice before applying effects.

###### flatDC?

`number`

Escape DC. If undefined, instead uses the DC from the save on activity, or prompts sourceToken for a skill check.

###### rules?

`"2014"` \| `"2024"`

2014 for skill checks or 2024 for saving throws. If undefined, uses the rules from activity or defaults to 2014.

#### Returns

`Promise`\<`void`\>

### grappleShoveSizeCheck

> **grappleShoveSizeCheck**: (`sourceToken`, `targetToken`, `identifier?`, `warning?`) => `Promise`\<`boolean`\>

Whether the target is small enough to be grappled or shoved by this token.

#### Parameters

##### sourceToken

`TokenDocument`

Token acting.

##### targetToken

`TokenDocument`[]

Token being acted on.

##### identifier?

`"grapple"` \| `"shove-push"` \| `"shove-prone"` = `'grapple'`

Used to check condition immunities and change the warning message.

##### warning?

`boolean` = `true`

False hides warnings from a failed size requirement.

#### Returns

`Promise`\<`boolean`\>

### heightAboveFloor

> **heightAboveFloor**: (`token`) => `number`

Get the token's height above the floor below it in feet.

#### Parameters

##### token

`TokenDocument`

Token to measure.

#### Returns

`number`

### isEnemy

> **isEnemy**: (`source`, `target`, `options?`) => `boolean`

Whether two tokens are hostile to one another.

#### Parameters

##### source

`TokenDocument`

Token whose disposition is compared.

##### target

`TokenDocument`

Token measured to.

##### options?

Additional options.

###### dispositionA?

`number`

Override the source's disposition.

###### dispositionB?

`number`

Override the target's disposition.

#### Returns

`boolean`

### isWithinDistance

> **isWithinDistance**: (`token`, `target`, `range`, `options?`) => `boolean`

Whether a target is within a range of this token, counted in whole grid spaces on gridded scenes.

#### Parameters

##### token

`TokenDocument`

Token measured from.

##### target

`TokenDocument`

Token measured to.

##### range

`number`

Range in feet.

##### options?

Passed to getDistance.

###### checkCover?

`boolean`

Include cover in the measurement.

###### wallsBlock?

`boolean`

Out of range when a wall lies between them.

#### Returns

`boolean`

### measureMovement

> **measureMovement**: (`token`, `waypoints`) => `number`

Measure the movement cost of a path for a token in feet.

#### Parameters

##### token

`TokenDocument`

Token that moves.

##### waypoints

`object`[]

Points along the path.

#### Returns

`number`

### movementSpent

> **movementSpent**: (`token`, `getRemaining?`) => `number`

Get the movement spent by this token since the start of the current turn in combat.

#### Parameters

##### token

`TokenDocument`

##### getRemaining?

`boolean` = `false`

Return spent movement subtracted from max speed.

#### Returns

`number`

Feet.

### reachableSurfaces

> **reachableSurfaces**: (`token`, `range`) => `Map`\<`string`, \{ `ground?`: `number`; `level`: `Level`; `surfaces`: `object`[]; \}\>

Floors on other levels within a token's range.

#### Parameters

##### token

`TokenDocument`

Token moving.

##### range

`number`

Range in feet.

#### Returns

`Map`\<`string`, \{ `ground?`: `number`; `level`: `Level`; `surfaces`: `object`[]; \}\>

Keyed by level id.

### slideToken

> **slideToken**: (`token`, `options`) => `Promise`\<`undefined`\>

Push a token in a given direction.

#### Parameters

##### token

`TokenDocument`

The token document to push.

##### options?

Additional options.

###### action?

`MovementAction` = `'catForce'`

See MovementAction.

###### distance?

`number` = `5`

Push distance in feet, rounded to whole grid spaces with at least one.

###### ray?

`any`

Direction for the push. If not provided, sourceToken is used to create a ray directly away from token.

###### sourceToken?

`any`

Origin of the push. Must be provided if ray is undefined.

#### Returns

`Promise`\<`undefined`\>

### swapTokens

> **swapTokens**: (`tokenA`, `tokenB`, `options?`) => `Promise`\<`void`\>

Swap the positions of two tokens, centering each where the other stood. Always uses MovementAction displace.
With an animation, both tokens run the teleport events and the animation's pre and post macros.

#### Parameters

##### tokenA

`TokenDocument`

Token moved to tokenB's position.

##### tokenB

`TokenDocument`

Token moved to tokenA's position.

##### options?

Additional options.

###### animate?

`boolean` = `true`

False moves both tokens without animating.

###### animation?

*typeof* `Animation`

Teleport animation data (see Animations.Animation).

###### options?

`object` = `{}`

Options passed to the animation macros.

#### Returns

`Promise`\<`void`\>

### teleportToken

> **teleportToken**: (`token`, `options?`) => `Promise`\<`undefined`\>

Teleport a token to a chosen position. Always uses MovementAction displace.

#### Parameters

##### token

`TokenDocument`

The token document to teleport.

##### options?

Additional options.

###### allowedPoints?

`object`[]

Only allow these token centers when aiming.

###### animation?

*typeof* `Animation`

Animation data (see Animations.Animation).

###### centerpoint?

`object`

If destination is not provided, the crosshair range will be measured from this point rather than from token.

###### destination?

`Crosshairs`

Data for crosshair result (see Crosshairs.prototype.toObject). A new crosshair is prompted if destination is undefined.

###### elevation?

`number`

Destination elevation.

###### followerRange?

`number` = `10`

Crosshair range in feet for a follower that can't keep its position.

###### followers?

`TokenDocument`[] = `[]`

Tokens teleported along with this one.

###### ignoreWalls?

`boolean` = `false`

Allow destinations that walls block from the token.

###### level?

`string`

Destination Level id.

###### range?

`number` = `30`

Maximum distance in feet.

###### requireSight?

`boolean` = `true`

Only allow spaces the token can see.

###### userId?

`string`

User who aims the destination crosshair. Defaults to the current user.

#### Returns

`Promise`\<`undefined`\>
