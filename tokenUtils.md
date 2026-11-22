[CAT API](../wiki/API) / tokenUtils

# tokenUtils

Token distance, vision, movement and grapples.

## Type Aliases

### MovementAction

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

Defined in: [utilities/tokenUtils.mjs:10](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/tokenUtils.mjs#L10)

#### Type Parameters

| Type Parameter |
| ------ |

## Functions

### aimDestination()

```ts
function aimDestination(token: TokenDocument, options?: object): Promise<object | undefined>;
```

Defined in: [utilities/tokenUtils.mjs:312](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/tokenUtils.mjs#L312)

Aim a destination, offering other levels with a floor in range.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token the range is measured from. |
| `options?` | \{ `allowedPoints?`: `object`[]; `centerpoint?`: `object`; `crosshairsConfig?`: `object`; `ignoreWalls?`: `boolean`; `range?`: `number`; `requireSight?`: `boolean`; \} | Additional options. |
| `options.allowedPoints?` | `object`[] | Only allow these token centers, highlighted while aiming. |
| `options.centerpoint?` | `object` | Measure from here instead of the token's center. |
| `options.crosshairsConfig?` | `object` | Crosshair config. |
| `options.ignoreWalls?` | `boolean` | Allow spaces that walls block from the token. |
| `options.range?` | `number` | Maximum distance in feet. |
| `options.requireSight?` | `boolean` | Only allow spaces the token can see. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`object` \| `undefined`\>

Crosshair result with `level` and `elevation`; undefined if cancelled.

***

### aimDestinationAs()

```ts
function aimDestinationAs(
   userId?: string, 
   token: TokenDocument, 
   options?: object
): Promise<object | undefined>;
```

Defined in: [utilities/tokenUtils.mjs:361](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/tokenUtils.mjs#L361)

Prompt a destination crosshair on another user's client, or locally when the user is the current one.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `userId?` | `string` | User who aims the crosshair. |
| `token?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | The token being moved. |
| `options?` | `object` | Options passed to [aimDestination](../wiki/tokenUtils#aimdestination). |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`object` \| `undefined`\>

***

### canSee()

```ts
function canSee(sourceToken: TokenDocument, targetToken: TokenDocument): boolean;
```

Defined in: [utilities/tokenUtils.mjs:567](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/tokenUtils.mjs#L567)

Whether this token can see the target, by any means.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `sourceToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token acting. |
| `targetToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token being acted on. |

#### Returns

`boolean`

***

### canSeePoint()

```ts
function canSeePoint(
   token: TokenDocument, 
   point: object, 
   options?: object
): boolean;
```

Defined in: [utilities/tokenUtils.mjs:190](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/tokenUtils.mjs#L190)

Whether a token can see a point.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token looking. |
| `point` | \{ `elevation?`: `number`; `x`: `number`; `y`: `number`; \} | Point being looked at. |
| `point.elevation?` | `number` | Elevation in feet. |
| `point.x` | `number` | Canvas x in pixels. |
| `point.y` | `number` | Canvas y in pixels. |
| `options?` | \{ `level?`: `string`; `source?`: [`PointVisionSource`](https://foundryvtt.com/api/v14/classes/foundry.canvas.sources.PointVisionSource.html); \} | Additional options. |
| `options.level?` | `string` | Level id of the point. |
| `options.source?` | [`PointVisionSource`](https://foundryvtt.com/api/v14/classes/foundry.canvas.sources.PointVisionSource.html) | Vision source to test with. |

#### Returns

`boolean`

***

### canSense()

```ts
function canSense(
   sourceToken: TokenDocument, 
   targetToken: TokenDocument, 
   senseModes?: string[]
): boolean;
```

Defined in: [utilities/tokenUtils.mjs:586](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/tokenUtils.mjs#L586)

Can this token perceive the target through the given detection modes?

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `sourceToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token acting. |
| `targetToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token being acted on. |
| `senseModes?` | `string`[] | Detection mode ids to test, or `['all']` for any. |

#### Returns

`boolean`

***

### checkCover()

```ts
function checkCover(
   sourceToken: TokenDocument, 
   targetToken: TokenDocument, 
   options?: object
): string | number;
```

Defined in: [utilities/tokenUtils.mjs:60](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/tokenUtils.mjs#L60)

Get the target's cover from the source, taking the greater of its cover condition and its calculated cover.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `sourceToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token acting. |
| `targetToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token being acted on. |
| `options?` | \{ `activity?`: [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs); `displayName?`: `boolean`; \} | Additional options. |
| `options.activity?` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Used to ignore cover the activity is configured to bypass. |
| `options.displayName?` | `boolean` | Return a localized label rather than the numeric bonus. |

#### Returns

`string` \| `number`

***

### displaceToken()

```ts
function displaceToken(token: TokenDocument, options?: object): Promise<undefined>;
```

Defined in: [utilities/tokenUtils.mjs:444](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/tokenUtils.mjs#L444)

Move a token to a chosen position.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | The token document to move. |
| `options?` | \{ `action?`: [`MovementAction`](../wiki/tokenUtils#movementaction); `animation?`: *typeof* `Animation`; `centerpoint?`: `object`; `destination?`: `Crosshairs`; `elevation?`: `number`; `level?`: `string`; `range?`: `number`; `requireSight?`: `boolean`; `sourceToken?`: [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html); `userId?`: `string`; \} | Additional options. |
| `options.action?` | [`MovementAction`](../wiki/tokenUtils#movementaction) | See `MovementAction`. |
| `options.animation?` | *typeof* `Animation` | Animation data (see `Animations.Animation`). |
| `options.centerpoint?` | `object` | If `destination` is not provided, the crosshair range will be measured from this point rather than from `token`. |
| `options.destination?` | `Crosshairs` | Data for crosshair result (see `Crosshairs.prototype.toObject`). A new crosshair is prompted if `destination` is undefined. |
| `options.elevation?` | `number` | Destination elevation. |
| `options.level?` | `string` | Destination Level id. |
| `options.range?` | `number` | Maximum distance in feet. |
| `options.requireSight?` | `boolean` | Only allow spaces the token can see. |
| `options.sourceToken?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Origin of the movement. |
| `options.userId?` | `string` | User who aims the destination crosshair. Defaults to the current user. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`undefined`\>

***

### findNearby()

```ts
function findNearby(
   token: TokenDocument, 
   range: number, 
   options?: object
): TokenDocument[];
```

Defined in: [utilities/tokenUtils.mjs:113](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/tokenUtils.mjs#L113)

Find tokens within range of this one, excluding hidden tokens.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token to read from. |
| `range` | `number` | Range in feet, counted in whole grid spaces on gridded scenes. |
| `options?` | \{ `disposition?`: `"all"` \| `"ally"` \| `"neutral"` \| `"enemy"`; `includeIncapacitated?`: `boolean`; `includeToken?`: `boolean`; \} | Additional options. |
| `options.disposition?` | `"all"` \| `"ally"` \| `"neutral"` \| `"enemy"` | Dispositions relative to the scene, not to `token`. |
| `options.includeIncapacitated?` | `boolean` | Include tokens that are incapacitated. |
| `options.includeToken?` | `boolean` | Include `token` itself. |

#### Returns

[`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[]

***

### floorBelow()

```ts
function floorBelow(token: TokenDocument): object;
```

Defined in: [utilities/tokenUtils.mjs:259](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/tokenUtils.mjs#L259)

The floor a token would land on if it fell straight down from its center.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token falling. |

#### Returns

`object`

##### elevation

```ts
elevation: number;
```

##### level

```ts
level: string;
```

***

### getCombatData()

```ts
function getCombatData(token: TokenDocument): object;
```

Defined in: [utilities/tokenUtils.mjs:93](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/tokenUtils.mjs#L93)

Snapshot this token's combat position, for stamping an effect to a particular turn.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token to read from. |

#### Returns

`object`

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

***

### getDistance()

```ts
function getDistance(
   token: TokenDocument, 
   target: TokenDocument, 
   options?: object
): number;
```

Defined in: [utilities/tokenUtils.mjs:32](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/tokenUtils.mjs#L32)

Measure between two tokens, accounting for their size.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token to read from. |
| `target` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token measured to. |
| `options?` | \{ `checkCover?`: `boolean`; `wallsBlock?`: `boolean`; \} | Additional options. |
| `options.checkCover?` | `boolean` | Include cover in the measurement. |
| `options.wallsBlock?` | `boolean` | Return -1 when a wall lies between them. |

#### Returns

`number`

Feet, -1 when walls block, or Infinity when the tokens can't be measured, such as on different scenes or levels.

***

### getGrappled()

```ts
function getGrappled(token: TokenDocument): TokenDocument[];
```

Defined in: [utilities/tokenUtils.mjs:614](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/tokenUtils.mjs#L614)

Get the tokens this token is currently grappling.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Grappling token. |

#### Returns

[`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[]

***

### getLightLevel()

```ts
function getLightLevel(token: TokenDocument): "bright" | "dim" | "dark";
```

Defined in: [utilities/tokenUtils.mjs:634](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/tokenUtils.mjs#L634)

Get the ambient light level at this token's position.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token to read from. |

#### Returns

`"bright"` \| `"dim"` \| `"dark"`

***

### getNonSightModes()

```ts
function getNonSightModes(): string[];
```

Defined in: [utilities/tokenUtils.mjs:574](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/tokenUtils.mjs#L574)

Ids of every detection mode that does not rely on sight.

#### Returns

`string`[]

***

### getSavedCastData()

```ts
function getSavedCastData(token: TokenDocument): object | undefined;
```

Defined in: [utilities/tokenUtils.mjs:20](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/tokenUtils.mjs#L20)

Get the cast data stashed on this token.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token to read from. |

#### Returns

`object` \| `undefined`

***

### grapple()

```ts
function grapple(
   sourceToken: TokenDocument, 
   targetToken: TokenDocument, 
   options?: object
): Promise<void>;
```

Defined in: [utilities/tokenUtils.mjs:606](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/tokenUtils.mjs#L606)

Run a grapple attempt between two tokens, applying the condition on success.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `sourceToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token acting. |
| `targetToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token being acted on. |
| `options?` | \{ `activity?`: [`BaseActivityData`](https://github.com/foundryvtt/dnd5e/blob/master/module/data/activity/base-activity.mjs); `bonus?`: `number`; `checkSize?`: `boolean`; `conditions?`: `string`[]; `contest?`: `boolean`; `flatDC?`: `number`; `rules?`: `"2014"` \| `"2024"`; \} | Additional options. |
| `options.activity?` | [`BaseActivityData`](https://github.com/foundryvtt/dnd5e/blob/master/module/data/activity/base-activity.mjs) | The initiating activity. Provides effect icons, name, rules, and roll DC. |
| `options.bonus?` | `number` | Added to `sourceToken`'s skill check total when no DC is given. |
| `options.checkSize?` | `boolean` | Enforce size limits. |
| `options.conditions?` | `string`[] | Extra conditions applied with the grapple. |
| `options.contest?` | `boolean` | Roll dice before applying effects. |
| `options.flatDC?` | `number` | Escape DC. If undefined, instead uses the DC from the save on `activity`, or prompts `sourceToken` for a skill check. |
| `options.rules?` | `"2014"` \| `"2024"` | 2014 for skill checks or 2024 for saving throws. If undefined, uses the rules from `activity` or defaults to 2014. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

***

### grappleShoveSizeCheck()

```ts
function grappleShoveSizeCheck(
   sourceToken: TokenDocument, 
   targetToken: TokenDocument[], 
   identifier?: "grapple" | "shove-push" | "shove-prone", 
   warning?: boolean
): Promise<boolean>;
```

Defined in: [utilities/tokenUtils.mjs:626](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/tokenUtils.mjs#L626)

Whether the target is small enough to be grappled or shoved by this token.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `sourceToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | `undefined` | Token acting. |
| `targetToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] | `undefined` | Token being acted on. |
| `identifier?` | `"grapple"` \| `"shove-push"` \| `"shove-prone"` | `'grapple'` | Used to check condition immunities and change the warning message. |
| `warning?` | `boolean` | `true` | False hides warnings from a failed size requirement. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean`\>

***

### heightAboveFloor()

```ts
function heightAboveFloor(token: TokenDocument): number;
```

Defined in: [utilities/tokenUtils.mjs:279](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/tokenUtils.mjs#L279)

Get the token's height above the floor below it in feet.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token to measure. |

#### Returns

`number`

***

### isEnemy()

```ts
function isEnemy(
   source: TokenDocument, 
   target: TokenDocument, 
   options?: object
): boolean;
```

Defined in: [utilities/tokenUtils.mjs:83](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/tokenUtils.mjs#L83)

Whether two tokens are hostile to one another.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `source` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token whose disposition is compared. |
| `target` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token measured to. |
| `options?` | \{ `dispositionA?`: `number`; `dispositionB?`: `number`; \} | Additional options. |
| `options.dispositionA?` | `number` | Override the source's disposition. |
| `options.dispositionB?` | `number` | Override the target's disposition. |

#### Returns

`boolean`

***

### isWithinDistance()

```ts
function isWithinDistance(
   token: TokenDocument, 
   target: TokenDocument, 
   range: number, 
   options?: object
): boolean;
```

Defined in: [utilities/tokenUtils.mjs:47](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/tokenUtils.mjs#L47)

Whether a target is within a range of this token, counted in whole grid spaces on gridded scenes.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token measured from. |
| `target` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token measured to. |
| `range` | `number` | Range in feet. |
| `options?` | \{ `checkCover?`: `boolean`; `wallsBlock?`: `boolean`; \} | Passed to [getDistance](../wiki/tokenUtils#getdistance). |
| `options.checkCover?` | `boolean` | Include cover in the measurement. |
| `options.wallsBlock?` | `boolean` | Out of range when a wall lies between them. |

#### Returns

`boolean`

***

### measureMovement()

```ts
function measureMovement(token: TokenDocument, waypoints: object[]): number;
```

Defined in: [utilities/tokenUtils.mjs:665](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/tokenUtils.mjs#L665)

Measure the movement cost of a path for a token in feet.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token that moves. |
| `waypoints` | `object`[] | Points along the path. |

#### Returns

`number`

***

### movementSpent()

```ts
function movementSpent(token: TokenDocument, getRemaining?: boolean): number;
```

Defined in: [utilities/tokenUtils.mjs:654](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/tokenUtils.mjs#L654)

Get the movement spent by this token since the start of the current turn in combat.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | `undefined` | Token to check. |
| `getRemaining?` | `boolean` | `false` | Return spent movement subtracted from max speed. |

#### Returns

`number`

Feet.

***

### reachableSurfaces()

```ts
function reachableSurfaces(token: TokenDocument, range: number): Map<string, {
  ground?: number;
  level: Level;
  surfaces: object[];
}>;
```

Defined in: [utilities/tokenUtils.mjs:235](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/tokenUtils.mjs#L235)

Floors on other levels within a token's range.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token moving. |
| `range` | `number` | Range in feet. |

#### Returns

[`Map`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)\<`string`, \{
  `ground?`: `number`;
  `level`: `Level`;
  `surfaces`: `object`[];
\}\>

Keyed by level id.

***

### slideToken()

```ts
function slideToken(token: TokenDocument, options?: object): Promise<undefined>;
```

Defined in: [utilities/tokenUtils.mjs:517](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/tokenUtils.mjs#L517)

Push a token in a given direction.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | The token document to push. |
| `options?` | \{ `action?`: [`MovementAction`](../wiki/tokenUtils#movementaction); `distance?`: `number`; `ray?`: [`Ray`](https://foundryvtt.com/api/v14/classes/foundry.canvas.geometry.Ray.html); `sourceToken?`: [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html); \} | Additional options. |
| `options.action?` | [`MovementAction`](../wiki/tokenUtils#movementaction) | See `MovementAction`. |
| `options.distance?` | `number` | Push distance in feet, rounded to whole grid spaces with at least one. |
| `options.ray?` | [`Ray`](https://foundryvtt.com/api/v14/classes/foundry.canvas.geometry.Ray.html) | Direction for the push. If not provided, `sourceToken` is used to create a ray directly away from `token`. |
| `options.sourceToken?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Origin of the push. Must be provided if `ray` is undefined. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`undefined`\>

***

### swapTokens()

```ts
function swapTokens(
   tokenA: TokenDocument, 
   tokenB: TokenDocument, 
   options?: object
): Promise<void>;
```

Defined in: [utilities/tokenUtils.mjs:477](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/tokenUtils.mjs#L477)

Swap the positions of two tokens, centering each where the other stood. Always uses `MovementAction` displace.
With an animation, both tokens run the teleport events and the animation's pre and post macros.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `tokenA` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token moved to `tokenB`'s position. |
| `tokenB` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token moved to `tokenA`'s position. |
| `options?` | \{ `animate?`: `boolean`; `animation?`: *typeof* `Animation`; `options?`: `object`; \} | Additional options. |
| `options.animate?` | `boolean` | False moves both tokens without animating. |
| `options.animation?` | *typeof* `Animation` | Teleport animation data (see `Animations.Animation`). |
| `options.options?` | `object` | Options passed to the animation macros. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

***

### teleportToken()

```ts
function teleportToken(token: TokenDocument, options?: object): Promise<undefined>;
```

Defined in: [utilities/tokenUtils.mjs:383](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/tokenUtils.mjs#L383)

Teleport a token to a chosen position. Always uses `MovementAction` displace.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | The token document to teleport. |
| `options?` | \{ `allowedPoints?`: `object`[]; `animation?`: *typeof* `Animation`; `centerpoint?`: `object`; `destination?`: `Crosshairs`; `elevation?`: `number`; `followerRange?`: `number`; `followers?`: [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[]; `ignoreWalls?`: `boolean`; `level?`: `string`; `range?`: `number`; `requireSight?`: `boolean`; `userId?`: `string`; \} | Additional options. |
| `options.allowedPoints?` | `object`[] | Only allow these token centers when aiming. |
| `options.animation?` | *typeof* `Animation` | Animation data (see `Animations.Animation`). |
| `options.centerpoint?` | `object` | If `destination` is not provided, the crosshair range will be measured from this point rather than from `token`. |
| `options.destination?` | `Crosshairs` | Data for crosshair result (see `Crosshairs.prototype.toObject`). A new crosshair is prompted if `destination` is undefined. |
| `options.elevation?` | `number` | Destination elevation. |
| `options.followerRange?` | `number` | Crosshair range in feet for a follower that can't keep its position. |
| `options.followers?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[] | Tokens teleported along with this one. |
| `options.ignoreWalls?` | `boolean` | Allow destinations that walls block from the token. |
| `options.level?` | `string` | Destination Level id. |
| `options.range?` | `number` | Maximum distance in feet. |
| `options.requireSight?` | `boolean` | Only allow spaces the token can see. |
| `options.userId?` | `string` | User who aims the destination crosshair. Defaults to the current user. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`undefined`\>
