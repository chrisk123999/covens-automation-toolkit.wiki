[CAT API](../wiki/API) / tokenUtils

# tokenUtils

Token measurement, vision, light, forced movement and grapples. Distances in and out of these functions are in feet.

## Type Aliases

### [MovementAction](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L10)

```ts
type MovementAction = 
  | "blink"
  | "burrow"
  | "catForce"
  | "climb"
  | "crawl"
  | "displace"
  | "fly"
  | "jump"
  | "swim"
  | "walk";
```

#### Type Parameters

| Type Parameter |
| ------ |

## Functions

### [aimDestination()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L373)

```ts
function aimDestination(token: TokenDocument, options?: object): Promise<object | undefined>;
```

Prompt the current user with a crosshair to pick a destination for a token. When floors on other levels are in range,
a dialog first asks which level to aim on and the canvas switches to it. The view returns to the starting level
afterward.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token being moved. |
| `options?` | \{ `allowedPoints?`: [`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html)[]; `centerpoint?`: [`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html); `crosshairsConfig?`: `object`; `ignoreWalls?`: `boolean`; `range?`: `number`; `requireSight?`: `boolean`; `sightToken?`: [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html); \} | Additional options. |
| `options.allowedPoints?` | [`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html)[] | Only allow these token centers, highlighted while aiming. |
| `options.centerpoint?` | [`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html) | Measure the crosshair range from here instead of the token's center. |
| `options.crosshairsConfig?` | `object` | Passed to [crosshairUtils.aimCrosshair](../wiki/crosshairUtils#aimcrosshair). |
| `options.ignoreWalls?` | `boolean` | Allow spaces that walls block from the token. Defaults to false. With `requireSight`, sight replaces the wall check: the token's vision when it has some and the scene uses token vision, otherwise sight-blocking walls. |
| `options.range?` | `number` | Maximum distance in feet. |
| `options.requireSight?` | `boolean` | Only allow spaces the token can see. Defaults to true. |
| `options.sightToken?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token whose sight decides which spaces are visible. Defaults to `token`. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`object` \| `undefined`\>. Crosshair result with rounded `x` and `y`, `elevation`
                                                               and `level`. Undefined if cancelled.

#### Example

```ts
const destination = await tokenUtils.aimDestination(token, {range: 30});
if (!destination) return;
```

***

### [aimDestinationAs()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L430)

```ts
function aimDestinationAs(
   userId?: string, 
   token: TokenDocument, 
   options?: object
): Promise<object | undefined>;
```

Run [aimDestination](../wiki/tokenUtils#aimdestination) on another user's client through a query, or locally when `userId` is empty or the current
user. The query waits up to five minutes.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `userId?` | `string` | Id of the user who aims the crosshair. |
| `token?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token being moved. |
| `options?` | `object` | Passed to [aimDestination](../wiki/tokenUtils#aimdestination). |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`object` \| `undefined`\>. Crosshair result, or undefined if cancelled.

#### Example

```ts
const userId = queryUtils.firstOwner(target, true);
const destination = await tokenUtils.aimDestinationAs(userId, target, {range: 10});
```

***

### [canSee()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L716)

```ts
function canSee(sourceToken: TokenDocument, targetToken: TokenDocument): boolean;
```

Whether a token can see the target, using midi-qol's `canSee`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `sourceToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token looking. |
| `targetToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token being looked at. |

**Returns:** `boolean`

#### Example

```ts
if (!tokenUtils.canSee(token, target)) return;
```

***

### [canSeePoint()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L220)

```ts
function canSeePoint(
   token: TokenDocument, 
   point: 
  | Point
  | ElevatedPoint, 
   options?: object
): boolean;
```

Whether a token can see a point through basic sight or light perception. Returns true when the scene has token vision
off or the token has no sight.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token looking. |
| `point` | \| [`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html) \| [`ElevatedPoint`](https://foundryvtt.com/api/v14/interfaces/foundry.types.ElevatedPoint.html) | Point being looked at, in canvas pixels. Elevation is optional. |
| `options?` | \{ `level?`: `string`; `source?`: [`PointVisionSource`](https://foundryvtt.com/api/v14/classes/foundry.canvas.sources.PointVisionSource.html); \} | Additional options. |
| `options.level?` | `string` | Level id of the point. |
| `options.source?` | [`PointVisionSource`](https://foundryvtt.com/api/v14/classes/foundry.canvas.sources.PointVisionSource.html) | Vision source to test with. Defaults to the token's own, built temporarily when core has none. |

**Returns:** `boolean`

#### Example

```ts
const center = target.getCenterPoint();
if (!tokenUtils.canSeePoint(token, center, {level: target.level})) return;
```

***

### [canSense()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L741)

```ts
function canSense(
   sourceToken: TokenDocument, 
   targetToken: TokenDocument, 
   senseModes?: string[]
): boolean;
```

Whether a token can perceive the target through any of the given detection modes, using midi-qol's `canSenseModes`.
An empty list returns false.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `sourceToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token perceiving. |
| `targetToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token being perceived. |
| `senseModes?` | `string`[] | Detection mode ids to test, or `['all']` for any mode. Defaults to `['all']`. |

**Returns:** `boolean`

#### Example

```ts
if (!tokenUtils.canSense(token, target, ['blindsight', 'seeInvisibility'])) return;
```

***

### [checkCover()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L76)

```ts
function checkCover(
   sourceToken: TokenDocument, 
   targetToken: TokenDocument, 
   options?: object
): string | number;
```

Get the target's cover against the source as an AC bonus. Takes the greater of the target's cover status and
midi-qol's calculated cover. Total cover is `999`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `sourceToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token acting. |
| `targetToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token being acted on. |
| `options?` | \{ `activity?`: [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs); `displayName?`: `boolean`; \} | Additional options. |
| `options.activity?` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Passed to midi-qol so cover the activity ignores is skipped. |
| `options.displayName?` | `boolean` | Return a localized label rather than the bonus. |

**Returns:** `string` \| `number`. The bonus, such as `2`, `5` or `999`, or the localized label.

#### Example

```ts
const cover = tokenUtils.checkCover(token, target, {activity});
if (cover >= 999) return;
```

***

### [displaceToken()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L572)

```ts
function displaceToken(token: TokenDocument, options?: object): Promise<undefined>;
```

Force a token to a new position, prompting a destination crosshair through [aimDestinationAs](../wiki/tokenUtils#aimdestinationas) when none is
given. Runs the `displace` movement pass, and a truthy result cancels the move. Walls still block the movement.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token to move. |
| `options?` | \{ `action?`: [`MovementAction`](../wiki/tokenUtils#movementaction); `animation?`: *typeof* `Animation`; `centerpoint?`: [`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html); `destination?`: `Crosshairs`; `elevation?`: `number`; `level?`: `string`; `range?`: `number`; `requireSight?`: `boolean`; `sourceToken?`: [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html); `userId?`: `string`; \} | Additional options. |
| `options.action?` | [`MovementAction`](../wiki/tokenUtils#movementaction) | Movement action. Defaults to `catForce`, which does not spend movement. |
| `options.animation?` | *typeof* `Animation` | Animation data (see `Animations.Animation`). |
| `options.centerpoint?` | [`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html) | Measure the crosshair range from here instead of from `token`. |
| `options.destination?` | `Crosshairs` | Crosshair result or top-left point to move to (see `Crosshairs.prototype.toObject`). Skips the crosshair prompt. |
| `options.elevation?` | `number` | Destination elevation. Defaults to the crosshair's. |
| `options.level?` | `string` | Destination Level id. Defaults to the crosshair's. |
| `options.range?` | `number` | Maximum crosshair distance in feet. Defaults to 5. |
| `options.requireSight?` | `boolean` | Only allow spaces the token can see. Defaults to false. |
| `options.sourceToken?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token causing the movement. |
| `options.userId?` | `string` | Id of the user who aims the crosshair. Defaults to the current user. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`undefined`\>

#### Example

```ts
await tokenUtils.displaceToken(target, {sourceToken: token, range: 5});
```

***

### [findNearby()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L141)

```ts
function findNearby(
   token: TokenDocument, 
   range: number, 
   options?: object
): TokenDocument[];
```

Find tokens with actors within range of a token through midi-qol. Searches the tokens on the viewed canvas, skips
tokens behind walls and drops hidden tokens. The range is rounded to whole grid spaces on gridded scenes.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token measured from. |
| `range` | `number` | Range in feet. |
| `options?` | \{ `disposition?`: `"all"` \| `"ally"` \| `"neutral"` \| `"enemy"`; `includeIncapacitated?`: `boolean`; `includeToken?`: `boolean`; \} | Additional options. |
| `options.disposition?` | `"all"` \| `"ally"` \| `"neutral"` \| `"enemy"` | Disposition relative to `token`, so `enemy` finds hostile tokens for a friendly `token`. Defaults to `all`. |
| `options.includeIncapacitated?` | `boolean` | Include incapacitated tokens. Defaults to true. |
| `options.includeToken?` | `boolean` | Include `token` itself. Defaults to false. |

**Returns:** [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[]

#### Example

```ts
const enemies = tokenUtils.findNearby(token, 30, {disposition: 'enemy', includeIncapacitated: false});
```

***

### [floorBelow()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L305)

```ts
function floorBelow(token: TokenDocument): object;
```

Find the floor a token would land on if it fell straight down from its center. Falls back to the bottom of the
scene's lowest level, or `0` on a scene with no levels.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token falling. |

**Returns:** `object`. Elevation in scene units and the id of the level the floor belongs
                                                to.

##### elevation

```ts
elevation: number;
```

##### level

```ts
level: string;
```

#### Example

```ts
const {elevation, level} = tokenUtils.floorBelow(token);
await token.move([{x: token.x, y: token.y, elevation, level, action: 'displace'}]);
```

***

### [getChargeMovementId()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L885)

```ts
function getChargeMovementId(
   token: TokenDocument, 
   target: TokenDocument, 
   distance: number, 
   usedMovementId?: string
): string | undefined;
```

Get the id of a token's last movement if it was a straight-line charge toward the target.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token that charged. |
| `target` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Charge target. |
| `distance` | `number` | Minimum distance in feet. |
| `usedMovementId?` | `string` | Id from the previous charge, so a movement only counts once. |

**Returns:** `string` \| `undefined`

#### Example

```ts
const movementId = tokenUtils.getChargeMovementId(token, target, 20, item.getFlag('my-module', 'movementId'));
if (movementId) await item.setFlag('my-module', 'movementId', movementId);
```

***

### [getCombatData()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L116)

```ts
function getCombatData(token: TokenDocument): object;
```

Snapshot the round and turn of the combat the token is in. Every field but `inCombat` is null when the token has no
combatant.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token to read from. |

**Returns:** `object`. `currentCombatantId` is the combatant whose turn it is, not
                                                necessarily the token's.

##### combatId

```ts
combatId: string | null;
```

##### currentCombatantId

```ts
currentCombatantId: string | null;
```

##### currentRound

```ts
currentRound: number | null;
```

##### currentTurn

```ts
currentTurn: number | null;
```

##### inCombat

```ts
inCombat: boolean;
```

#### Example

```ts
genericUtils.setProperty(effectData, 'flags.cat.combatData', tokenUtils.getCombatData(token));
```

***

### [getDistance()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L40)

```ts
function getDistance(
   token: TokenDocument, 
   target: TokenDocument, 
   options?: object
): number;
```

Measure the distance between two tokens in feet through midi-qol, accounting for their size. The result is rounded to
two decimals.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token measured from. |
| `target` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token measured to. |
| `options?` | \{ `checkCover?`: `boolean`; `wallsBlock?`: `boolean`; \} | Additional options. |
| `options.checkCover?` | `boolean` | Pass cover to midi-qol's measurement. |
| `options.wallsBlock?` | `boolean` | Return `-1` when a wall lies between them. |

**Returns:** `number`. Distance in feet, `-1` when walls block, or `Infinity` when the
                                                 tokens can't be measured, such as on different scenes or levels.

#### Example

```ts
const distance = tokenUtils.getDistance(token, target, {wallsBlock: true});
if (distance < 0 || distance > 30) return;
```

***

### [getGrappled()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L784)

```ts
function getGrappled(token: TokenDocument): TokenDocument[];
```

Get the tokens on the same scene that a token is grappling, read from its `grappleSource` effects.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Grappling token. |

**Returns:** [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[]. Empty when the token has no actor or grapples nothing.

#### Example

```ts
const grappled = tokenUtils.getGrappled(token);
if (!grappled.length) return;
```

***

### [getLightLevel()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L811)

```ts
function getLightLevel(token: TokenDocument): "bright" | "dim" | "dark";
```

Get the light level at a token's center on the viewed canvas. Darkness sources make it dark, global illumination
within its darkness range makes it bright, and otherwise active light sources decide.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token to read from. |

**Returns:** `"bright"` \| `"dim"` \| `"dark"`

#### Example

```ts
if (tokenUtils.getLightLevel(token) === 'bright') return;
```

***

### [getLinearDistanceMoved()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L849)

```ts
function getLinearDistanceMoved(token: TokenDocument, options?: object): number;
```

Get the straight-line distance at the end of a token's movement history this turn.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token to check. |
| `options?` | \{ `toward?`: [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html); \} | - |
| `options.toward?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token the line must point toward, within 45 degrees. |

**Returns:** `number`. Distance in feet, or `0` if the line doesn't point toward
                                                           `toward`.

#### Example

```ts
if (tokenUtils.getLinearDistanceMoved(token, {toward: targetToken}) < 20) return;
```

***

### [getNonSightModes()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L725)

```ts
function getNonSightModes(): string[];
```

List the ids of every configured detection mode whose type is not sight.

**Returns:** `string`[]

#### Example

```ts
const sensed = tokenUtils.canSense(token, target, tokenUtils.getNonSightModes());
```

***

### [getSavedCastData()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L23)

```ts
function getSavedCastData(token: TokenDocument): object | undefined;
```

Read the cast data CAT stored in the token's `flags.cat.castData`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token to read from. |

**Returns:** `object` \| `undefined`. Undefined when nothing is stored.

#### Example

```ts
const castData = tokenUtils.getSavedCastData(token);
const castLevel = castData?.castLevel ?? 1;
```

***

### [grapple()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L773)

```ts
function grapple(
   sourceToken: TokenDocument, 
   targetToken: TokenDocument, 
   options?: object
): Promise<void>;
```

Attempt to grapple the target. On success, both tokens get linked grappling and grappled effects that are removed
together, and the target gets an escape item. Fails with a warning when the target is immune to grappled or, with
`checkSize`, too large. Runs the `preGrapple` and `postGrapple` grapple passes.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `sourceToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token grappling. |
| `targetToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token being grappled. |
| `options?` | \{ `activity?`: [`BaseActivityData`](https://github.com/foundryvtt/dnd5e/blob/master/module/data/activity/base-activity.mjs); `bonus?`: `number`; `checkSize?`: `boolean`; `conditions?`: `string`[]; `contest?`: `boolean`; `escapeDisadvantage?`: `boolean`; `flatDC?`: `number`; `rules?`: `"2014"` \| `"2024"`; \} | Additional options. |
| `options.activity?` | [`BaseActivityData`](https://github.com/foundryvtt/dnd5e/blob/master/module/data/activity/base-activity.mjs) | Initiating activity. Provides the effect icon, rules, reach and default DC. |
| `options.bonus?` | `number` | Added to `sourceToken`'s Athletics total when it sets the DC. |
| `options.checkSize?` | `boolean` | Enforce the size limit with [grappleShoveSizeCheck](../wiki/tokenUtils#grappleshovesizecheck). Defaults to true. |
| `options.conditions?` | `string`[] | Extra conditions applied to the target with the grapple. |
| `options.contest?` | `boolean` | Roll the target's save or check before applying effects. False applies them directly. Defaults to true. |
| `options.escapeDisadvantage?` | `boolean` | The target's checks to escape this grapple have disadvantage. Defaults to false. |
| `options.flatDC?` | `number` | Escape DC. Defaults to the save DC on `activity`. Without either, `sourceToken` rolls Athletics to set it. |
| `options.rules?` | `"2014"` \| `"2024"` | Rules version for the effects and roll. Defaults to the rules of `activity`'s item, or `2014` without an activity. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

#### Example

```ts
await tokenUtils.grapple(workflow.token.document, target, {activity: workflow.activity});
```

***

### [grappleShoveSizeCheck()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L800)

```ts
function grappleShoveSizeCheck(
   sourceToken: TokenDocument, 
   targetToken: TokenDocument, 
   identifier?: "grapple" | "shove-push" | "shove-prone", 
   warning?: boolean
): Promise<boolean>;
```

Whether a token can grapple or shove the target. The target must be no more than one size larger, after size bonuses
from the `sizeCheck` grapple pass and the grappler's `flags.cat.grappleShove.sizeBonus`. A target immune to grappled or prone fails the matching check.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `sourceToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | `undefined` | Token grappling or shoving. |
| `targetToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | `undefined` | Token being grappled or shoved. |
| `identifier?` | `"grapple"` \| `"shove-push"` \| `"shove-prone"` | `'grapple'` | Picks the condition immunity to check and the warning message. Defaults to `grapple`. |
| `warning?` | `boolean` | `true` | False hides the warning on failure. Defaults to true. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean`\>

#### Example

```ts
if (!await tokenUtils.grappleShoveSizeCheck(token, target, 'shove-prone')) return;
```

***

### [heightAboveFloor()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L327)

```ts
function heightAboveFloor(token: TokenDocument): number;
```

Get a token's height above the floor below it, found with [floorBelow](../wiki/tokenUtils#floorbelow).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token to measure. |

**Returns:** `number`. Height in feet.

#### Example

```ts
const fallDistance = tokenUtils.heightAboveFloor(token);
```

***

### [isEnemy()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L101)

```ts
function isEnemy(
   source: TokenDocument, 
   target: TokenDocument, 
   options?: object
): boolean;
```

Whether two tokens are on opposite sides. Neutral tokens count as friendly, and secret tokens count as hostile.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `source` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | First token. |
| `target` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Second token. |
| `options?` | \{ `dispositionA?`: `number`; `dispositionB?`: `number`; \} | Additional options. |
| `options.dispositionA?` | `number` | Use this disposition for `source`. |
| `options.dispositionB?` | `number` | Use this disposition for `target`. |

**Returns:** `boolean`

#### Example

```ts
const enemies = tokenUtils.findNearby(token, 10).filter(nearby => tokenUtils.isEnemy(token, nearby));
```

***

### [isOccupied()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L639)

```ts
function isOccupied(token: TokenDocument, position: Point): boolean;
```

Whether another visible token overlaps the space a token would take at a position.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | The token that would move. |
| `position` | [`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html) | Top-left position to test. |

**Returns:** `boolean`

***

### [isWithinDistance()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L59)

```ts
function isWithinDistance(
   token: TokenDocument, 
   target: TokenDocument, 
   range: number, 
   options?: object
): boolean;
```

Whether a target is within a range of a token. Measures with [getDistance](../wiki/tokenUtils#getdistance) and compares with
[distanceUtils.isWithinRange](../wiki/distanceUtils#iswithinrange), so the range is rounded to whole grid spaces on gridded scenes. Tokens that
can't be measured are out of range.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token measured from. |
| `target` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token measured to. |
| `range` | `number` | Range in feet. |
| `options?` | \{ `checkCover?`: `boolean`; `wallsBlock?`: `boolean`; \} | Passed to [getDistance](../wiki/tokenUtils#getdistance). |
| `options.checkCover?` | `boolean` | Pass cover to midi-qol's measurement. |
| `options.wallsBlock?` | `boolean` | Out of range when a wall lies between them. |

**Returns:** `boolean`

#### Example

```ts
if (!tokenUtils.isWithinDistance(token, target, 5)) return;
```

***

### [measureMovement()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L899)

```ts
function measureMovement(token: TokenDocument, waypoints: Point[]): number;
```

Measure the movement cost of a path for a token with core's `measureMovementPath`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token that moves. |
| `waypoints` | [`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html)[] | Points along the path, in canvas pixels. |

**Returns:** `number`. Cost in feet, or `0` when the path can't be measured.

#### Example

```ts
const cost = tokenUtils.measureMovement(token, [{x: token.x, y: token.y}, destination]);
```

***

### [movementSpent()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L834)

```ts
function movementSpent(token: TokenDocument, getRemaining?: boolean): number;
```

Get the movement cost of a token's movement history. Core clears that history at the start of each combat turn.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | `undefined` | Token to check. |
| `getRemaining?` | `boolean` | `false` | Return the actor's highest speed minus the movement spent, never below `0`. Defaults to false. |

**Returns:** `number`. Distance in feet.

#### Example

```ts
const remaining = tokenUtils.movementSpent(token, true);
```

***

### [moveToken()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L157)

```ts
function moveToken(
   token: TokenDocument, 
   waypoints: object[], 
   options?: object
): Promise<void>;
```

Move a token along a path, delegating to a GM when the user lacks permission.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token to read from. |
| `waypoints` | `object`[] | Positions to move through, in order. |
| `options?` | `object` | Passed to [foundry.documents.TokenDocument#move](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.move.html). |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

***

### [reachableSurfaces()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L273)

```ts
function reachableSurfaces(
   token: TokenDocument, 
   range?: number, 
   options?: object
): Map<string, {
  ground?: number;
  level: Level;
  surfaces: object[];
}>;
```

Find the floors on other levels that a token could reach within a range of its center. The token's own level is
skipped. The lowest level also reports its ground elevation when that is in range. Without a range, every level and
floor counts as reachable.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token moving. |
| `range?` | `number` | Range in feet. |
| `options?` | \{ `origin?`: [`ElevatedPoint`](https://foundryvtt.com/api/v14/interfaces/foundry.types.ElevatedPoint.html); \} | Additional options. |
| `options.origin?` | [`ElevatedPoint`](https://foundryvtt.com/api/v14/interfaces/foundry.types.ElevatedPoint.html) | Measure from here instead of the token's center. |

#### Returns

[`Map`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)\<`string`, \{
  `ground?`: `number`;
  `level`: `Level`;
  `surfaces`: `object`[];
\}\>

Keyed by level id. Empty when no other level is in reach.

#### Example

```ts
const reachable = tokenUtils.reachableSurfaces(token, 30);
if (!reachable.size) return;
```

***

### [slideToken()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L663)

```ts
function slideToken(token: TokenDocument, options?: object): Promise<undefined>;
```

Push a token in a straight line, or pull it with a negative distance. Runs the `slide` movement pass first: a `0`
result cancels the push and other numeric results are added to the distance in feet. The token stops at the farthest
space along the line that no other visible token occupies, and walls still block the movement.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token to push. |
| `options?` | \{ `action?`: [`MovementAction`](../wiki/tokenUtils#movementaction); `distance?`: `number`; `ray?`: [`Ray`](https://foundryvtt.com/api/v14/classes/foundry.canvas.geometry.Ray.html); `sourceToken?`: [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html); \} | Additional options. |
| `options.action?` | [`MovementAction`](../wiki/tokenUtils#movementaction) | Movement action. Defaults to `catForce`, which does not spend movement. |
| `options.distance?` | `number` | Push distance in feet, rounded to whole grid spaces with at least one. Defaults to 5. |
| `options.ray?` | [`Ray`](https://foundryvtt.com/api/v14/classes/foundry.canvas.geometry.Ray.html) | Direction of the push. Takes priority over `sourceToken`. |
| `options.sourceToken?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token pushing, used to push directly away from its center. Nothing happens when neither `ray` nor `sourceToken` is given. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`undefined`\>

#### Example

```ts
await tokenUtils.slideToken(target, {sourceToken: token, distance: 10});
await tokenUtils.slideToken(target, {sourceToken: token, distance: -10}); // pull 10 ft toward token
```

***

### [swapTokens()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L612)

```ts
function swapTokens(
   tokenA: TokenDocument, 
   tokenB: TokenDocument, 
   options?: object
): Promise<void>;
```

Swap the positions of two tokens with the `displace` movement action, centering each where the other stood. Each
token also takes the other's elevation and level. With an `animation`, both tokens run the `preTeleport` and
`postTeleport` movement passes and the animation's pre and post macros, and a truthy `preTeleport` result cancels the
swap.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `tokenA` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token moved to `tokenB`'s position. |
| `tokenB` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token moved to `tokenA`'s position. |
| `options?` | \{ `animate?`: `boolean`; `animation?`: *typeof* `Animation`; `options?`: `object`; `teleport?`: `boolean`; \} | Additional options. |
| `options.animate?` | `boolean` | False moves both tokens without the core movement animation. Defaults to true. |
| `options.animation?` | *typeof* `Animation` | Teleport animation data (see `Animations.Animation`). |
| `options.options?` | `object` | Passed to the animation's pre and post macros. |
| `options.teleport?` | `boolean` | Magical teleport: refused when either token is in an area of antimagic. Defaults to false. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

#### Example

```ts
await tokenUtils.swapTokens(token, target);
```

***

### [teleportToken()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/tokenUtils.mjs#L472)

```ts
function teleportToken(token: TokenDocument, options?: object): Promise<undefined>;
```

Teleport a token with the `displace` movement action, prompting a destination crosshair through
[aimDestinationAs](../wiki/tokenUtils#aimdestinationas) when none is given. Runs the `aimTeleport`, `preTeleport` and `postTeleport` movement
passes, and a truthy result from the first two cancels the teleport. Walls that only block movement never stop a
teleport. Each follower keeps its offset from the token unless a sight-blocking wall or the token's sight blocks that
space, in which case it gets its own crosshair.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token to teleport. |
| `options?` | \{ `allowedPoints?`: [`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html)[]; `animation?`: *typeof* `Animation`; `antimagic?`: `false` \| `"fail"` \| `"reaim"`; `centerpoint?`: [`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html); `destination?`: `Crosshairs`; `elevation?`: `number`; `followerRange?`: `number`; `followers?`: [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[]; `ignoreWalls?`: `boolean`; `level?`: `string`; `options?`: `object`; `range?`: `number`; `requireSight?`: `boolean`; `sightToken?`: [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html); `userId?`: `string`; \} | Additional options. |
| `options.allowedPoints?` | [`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html)[] | Only allow these token centers when aiming. |
| `options.animation?` | *typeof* `Animation` | Animation data (see `Animations.Animation`). |
| `options.antimagic?` | `false` \| `"fail"` \| `"reaim"` | Blocks a token in an area of antimagic. A destination inside one fails, or reopens the crosshair with `reaim`. False ignores antimagic. Defaults to `fail`. |
| `options.centerpoint?` | [`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html) | Measure the crosshair range from here instead of from `token`. |
| `options.destination?` | `Crosshairs` | Crosshair result to teleport to (see `Crosshairs.prototype.toObject`). Skips the crosshair prompt. |
| `options.elevation?` | `number` | Destination elevation. Defaults to the crosshair's. |
| `options.followerRange?` | `number` | Crosshair range in feet for a follower that can't keep its offset. Defaults to 10. |
| `options.followers?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] | Tokens teleported along with this one. |
| `options.ignoreWalls?` | `boolean` | Let followers keep their offset through sight-blocking walls. Defaults to false. |
| `options.level?` | `string` | Destination Level id. Defaults to the crosshair's. |
| `options.options?` | `object` | Passed to the animation's pre and post macros. |
| `options.range?` | `number` | Maximum distance in feet. Defaults to 30. |
| `options.requireSight?` | `boolean` | Only allow spaces the token can see. Defaults to true. |
| `options.sightToken?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token whose sight decides which spaces are visible. Defaults to `token`. |
| `options.userId?` | `string` | Id of the user who aims the crosshair. Defaults to the current user. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`undefined`\>

#### Example

```ts
await tokenUtils.teleportToken(workflow.token.document, {range: 30, requireSight: false, ignoreWalls: true});
```
