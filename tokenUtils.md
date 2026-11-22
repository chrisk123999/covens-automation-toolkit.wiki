[CAT API](../wiki/API) / tokenUtils

# tokenUtils

```ts
tokenUtils: object;
```

Defined in: [utilities/tokenUtils.mjs:660](https://github.com/chrisk123999/covens-automation-toolkit/blob/b96e82c169680c47c571cf795576d64f3754b08e/scripts/utilities/tokenUtils.mjs#L660)

## Type Declaration

### aimDestination

```ts
aimDestination: (token: TokenDocument, options?: object) => Promise<object | undefined>;
```

Aim a destination, offering other levels with a floor in range.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | `TokenDocument` | Token the range is measured from. |
| `options?` | \{ `allowedPoints?`: `object`[]; `centerpoint?`: `object`; `crosshairsConfig?`: `object`; `ignoreWalls?`: `boolean`; `range?`: `number`; `requireSight?`: `boolean`; \} | Additional options. |
| `options.allowedPoints?` | `object`[] | Only allow these token centers, highlighted while aiming. |
| `options.centerpoint?` | `object` | Measure from here instead of the token's center. |
| `options.crosshairsConfig?` | `object` | Crosshair config. |
| `options.ignoreWalls?` | `boolean` | Allow spaces that walls block from the token. |
| `options.range?` | `number` | Maximum distance in feet. |
| `options.requireSight?` | `boolean` | Only allow spaces the token can see. |

#### Returns

`Promise`\<`object` \| `undefined`\>

Crosshair result with `level` and `elevation`; undefined if cancelled.

### aimDestinationAs

```ts
aimDestinationAs: (userId?: string, token: TokenDocument, options?: object) => Promise<object | undefined>;
```

Prompt a destination crosshair on another user's client, or locally when the user is the current one.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `userId?` | `string` | User who aims the crosshair. |
| `token?` | `TokenDocument` | The token being moved. |
| `options?` | `object` | Options passed to aimDestination. |

#### Returns

`Promise`\<`object` \| `undefined`\>

### canSee

```ts
canSee: (sourceToken: TokenDocument, targetToken: TokenDocument) => boolean;
```

Whether this token can see the target, by any means.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `sourceToken` | `TokenDocument` | Token acting. |
| `targetToken` | `TokenDocument` | Token being acted on. |

#### Returns

`boolean`

### canSeePoint

```ts
canSeePoint: (token: TokenDocument, point: object, options?: object) => boolean;
```

Whether a token can see a point.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | `TokenDocument` | Token looking. |
| `point` | \{ `elevation?`: `number`; `x`: `number`; `y`: `number`; \} | Point being looked at. |
| `point.elevation?` | `number` | - |
| `point.x` | `number` | - |
| `point.y` | `number` | - |
| `options?` | \{ `level?`: `string`; `source?`: `any`; \} | Additional options. |
| `options.level?` | `string` | Level id of the point. |
| `options.source?` | `any` | Vision source to test with. |

#### Returns

`boolean`

### canSense

```ts
canSense: (sourceToken: TokenDocument, targetToken: TokenDocument, senseModes?: string[]) => boolean;
```

Can this token perceive the target through the given detection modes?

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `sourceToken` | `TokenDocument` | Token acting. |
| `targetToken` | `TokenDocument` | Token being acted on. |
| `senseModes?` | `string`[] | Detection mode ids to test, or `['all']` for any. |

#### Returns

`boolean`

### checkCover

```ts
checkCover: (sourceToken: TokenDocument, targetToken: TokenDocument, options?: object) => string | number;
```

Get the target's cover from the source, taking the greater of its cover condition and its calculated cover.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `sourceToken` | `TokenDocument` | Token acting. |
| `targetToken` | `TokenDocument` | Token being acted on. |
| `options?` | \{ `activity?`: `any`; `displayName?`: `boolean`; \} | Additional options. |
| `options.activity?` | `any` | Used to ignore cover the activity is configured to bypass. |
| `options.displayName?` | `boolean` | Return a localized label rather than the numeric bonus. |

#### Returns

`string` \| `number`

### displaceToken

```ts
displaceToken: (token: TokenDocument, options?: object) => Promise<undefined>;
```

Move a token to a chosen position.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | `TokenDocument` | The token document to move. |
| `options?` | \{ `action?`: `MovementAction`; `animation?`: *typeof* `Animation`; `centerpoint?`: `object`; `destination?`: `Crosshairs`; `elevation?`: `number`; `level?`: `string`; `range?`: `number`; `requireSight?`: `boolean`; `sourceToken?`: `any`; `userId?`: `string`; \} | Additional options. |
| `options.action?` | `MovementAction` | See MovementAction. |
| `options.animation?` | *typeof* `Animation` | Animation data (see Animations.Animation). |
| `options.centerpoint?` | `object` | If destination is not provided, the crosshair range will be measured from this point rather than from token. |
| `options.destination?` | `Crosshairs` | Data for crosshair result (see Crosshairs.prototype.toObject). A new crosshair is prompted if destination is undefined. |
| `options.elevation?` | `number` | Destination elevation. |
| `options.level?` | `string` | Destination Level id. |
| `options.range?` | `number` | Maximum distance in feet. |
| `options.requireSight?` | `boolean` | Only allow spaces the token can see. |
| `options.sourceToken?` | `any` | Origin of the movement. |
| `options.userId?` | `string` | User who aims the destination crosshair. Defaults to the current user. |

#### Returns

`Promise`\<`undefined`\>

### findNearby

```ts
findNearby: (token: TokenDocument, range: number, options?: object) => TokenDocument[];
```

Find tokens within range of this one, excluding hidden tokens.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | `TokenDocument` | Token to read from. |
| `range` | `number` | Range in feet, counted in whole grid spaces on gridded scenes. |
| `options?` | \{ `disposition?`: `"all"` \| `"ally"` \| `"neutral"` \| `"enemy"`; `includeIncapacitated?`: `boolean`; `includeToken?`: `boolean`; \} | Additional options. |
| `options.disposition?` | `"all"` \| `"ally"` \| `"neutral"` \| `"enemy"` | Dispositions relative to the scene, not to token. |
| `options.includeIncapacitated?` | `boolean` | Include tokens that are incapacitated. |
| `options.includeToken?` | `boolean` | Include token itself. |

#### Returns

`TokenDocument`[]

### floorBelow

```ts
floorBelow: (token: TokenDocument) => object;
```

The floor a token would land on if it fell straight down from its center.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | `TokenDocument` | Token falling. |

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

### getCombatData

```ts
getCombatData: (token: TokenDocument) => object;
```

Snapshot this token's combat position, for stamping an effect to a particular turn.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | `TokenDocument` | Token to read from. |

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

### getDistance

```ts
getDistance: (token: TokenDocument, target: TokenDocument, options?: object) => number;
```

Measure between two tokens, accounting for their size.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | `TokenDocument` | Token to read from. |
| `target` | `TokenDocument` | Token measured to. |
| `options?` | \{ `checkCover?`: `boolean`; `wallsBlock?`: `boolean`; \} | Additional options. |
| `options.checkCover?` | `boolean` | Include cover in the measurement. |
| `options.wallsBlock?` | `boolean` | Return -1 when a wall lies between them. |

#### Returns

`number`

Feet, -1 when walls block, or Infinity when the tokens can't be measured, such as on different scenes or levels.

### getGrappled

```ts
getGrappled: (token: TokenDocument) => TokenDocument[];
```

Get the tokens this token is currently grappling.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | `TokenDocument` | Grappling token. |

#### Returns

`TokenDocument`[]

### getLightLevel

```ts
getLightLevel: (token: TokenDocument) => "bright" | "dim" | "dark";
```

Get the ambient light level at this token's position.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | `TokenDocument` | Token to read from. |

#### Returns

`"bright"` \| `"dim"` \| `"dark"`

### getNonSightModes

```ts
getNonSightModes: () => string[];
```

Ids of every detection mode that does not rely on sight.

#### Returns

`string`[]

### getSavedCastData

```ts
getSavedCastData: (token: TokenDocument) => object | undefined;
```

Get the cast data stashed on this token.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | `TokenDocument` | Token to read from. |

#### Returns

`object` \| `undefined`

### grapple

```ts
grapple: (sourceToken: TokenDocument, targetToken: TokenDocument, options?: object) => Promise<void>;
```

Run a grapple attempt between two tokens, applying the condition on success.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `sourceToken` | `TokenDocument` | Token acting. |
| `targetToken` | `TokenDocument` | Token being acted on. |
| `options?` | \{ `activity?`: `any`; `bonus?`: `number`; `checkSize?`: `boolean`; `conditions?`: `string`[]; `contest?`: `boolean`; `flatDC?`: `number`; `rules?`: `"2014"` \| `"2024"`; \} | Additional options. |
| `options.activity?` | `any` | The initiating activity. Provides effect icons, name, rules, and roll DC. |
| `options.bonus?` | `number` | Added to sourceToken's skill check total when no DC is given. |
| `options.checkSize?` | `boolean` | Enforce size limits. |
| `options.conditions?` | `string`[] | Extra conditions applied with the grapple. |
| `options.contest?` | `boolean` | Roll dice before applying effects. |
| `options.flatDC?` | `number` | Escape DC. If undefined, instead uses the DC from the save on activity, or prompts sourceToken for a skill check. |
| `options.rules?` | `"2014"` \| `"2024"` | 2014 for skill checks or 2024 for saving throws. If undefined, uses the rules from activity or defaults to 2014. |

#### Returns

`Promise`\<`void`\>

### grappleShoveSizeCheck

```ts
grappleShoveSizeCheck: (sourceToken: TokenDocument, targetToken: TokenDocument[], identifier?: "grapple" | "shove-push" | "shove-prone", warning?: boolean) => Promise<boolean>;
```

Whether the target is small enough to be grappled or shoved by this token.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `sourceToken` | `TokenDocument` | `undefined` | Token acting. |
| `targetToken` | `TokenDocument`[] | `undefined` | Token being acted on. |
| `identifier?` | `"grapple"` \| `"shove-push"` \| `"shove-prone"` | `'grapple'` | Used to check condition immunities and change the warning message. |
| `warning?` | `boolean` | `true` | False hides warnings from a failed size requirement. |

#### Returns

`Promise`\<`boolean`\>

### heightAboveFloor

```ts
heightAboveFloor: (token: TokenDocument) => number;
```

Get the token's height above the floor below it in feet.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | `TokenDocument` | Token to measure. |

#### Returns

`number`

### isEnemy

```ts
isEnemy: (source: TokenDocument, target: TokenDocument, options?: object) => boolean;
```

Whether two tokens are hostile to one another.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `source` | `TokenDocument` | Token whose disposition is compared. |
| `target` | `TokenDocument` | Token measured to. |
| `options?` | \{ `dispositionA?`: `number`; `dispositionB?`: `number`; \} | Additional options. |
| `options.dispositionA?` | `number` | Override the source's disposition. |
| `options.dispositionB?` | `number` | Override the target's disposition. |

#### Returns

`boolean`

### isWithinDistance

```ts
isWithinDistance: (token: TokenDocument, target: TokenDocument, range: number, options?: object) => boolean;
```

Whether a target is within a range of this token, counted in whole grid spaces on gridded scenes.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | `TokenDocument` | Token measured from. |
| `target` | `TokenDocument` | Token measured to. |
| `range` | `number` | Range in feet. |
| `options?` | \{ `checkCover?`: `boolean`; `wallsBlock?`: `boolean`; \} | Passed to getDistance. |
| `options.checkCover?` | `boolean` | Include cover in the measurement. |
| `options.wallsBlock?` | `boolean` | Out of range when a wall lies between them. |

#### Returns

`boolean`

### measureMovement

```ts
measureMovement: (token: TokenDocument, waypoints: object[]) => number;
```

Measure the movement cost of a path for a token in feet.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | `TokenDocument` | Token that moves. |
| `waypoints` | `object`[] | Points along the path. |

#### Returns

`number`

### movementSpent

```ts
movementSpent: (token: TokenDocument, getRemaining?: boolean) => number;
```

Get the movement spent by this token since the start of the current turn in combat.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `token` | `TokenDocument` | `undefined` | - |
| `getRemaining?` | `boolean` | `false` | Return spent movement subtracted from max speed. |

#### Returns

`number`

Feet.

### reachableSurfaces

```ts
reachableSurfaces: (token: TokenDocument, range: number) => Map<string, {
  ground?: number;
  level: Level;
  surfaces: object[];
}>;
```

Floors on other levels within a token's range.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | `TokenDocument` | Token moving. |
| `range` | `number` | Range in feet. |

#### Returns

`Map`\<`string`, \{
  `ground?`: `number`;
  `level`: `Level`;
  `surfaces`: `object`[];
\}\>

Keyed by level id.

### slideToken

```ts
slideToken: (token: TokenDocument, options: object) => Promise<undefined>;
```

Push a token in a given direction.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | `TokenDocument` | The token document to push. |
| `options?` | \{ `action?`: `MovementAction`; `distance?`: `number`; `ray?`: `any`; `sourceToken?`: `any`; \} | Additional options. |
| `options.action?` | `MovementAction` | See MovementAction. |
| `options.distance?` | `number` | Push distance in feet, rounded to whole grid spaces with at least one. |
| `options.ray?` | `any` | Direction for the push. If not provided, sourceToken is used to create a ray directly away from token. |
| `options.sourceToken?` | `any` | Origin of the push. Must be provided if ray is undefined. |

#### Returns

`Promise`\<`undefined`\>

### swapTokens

```ts
swapTokens: (tokenA: TokenDocument, tokenB: TokenDocument, options?: object) => Promise<void>;
```

Swap the positions of two tokens, centering each where the other stood. Always uses MovementAction displace.
With an animation, both tokens run the teleport events and the animation's pre and post macros.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `tokenA` | `TokenDocument` | Token moved to tokenB's position. |
| `tokenB` | `TokenDocument` | Token moved to tokenA's position. |
| `options?` | \{ `animate?`: `boolean`; `animation?`: *typeof* `Animation`; `options?`: `object`; \} | Additional options. |
| `options.animate?` | `boolean` | False moves both tokens without animating. |
| `options.animation?` | *typeof* `Animation` | Teleport animation data (see Animations.Animation). |
| `options.options?` | `object` | Options passed to the animation macros. |

#### Returns

`Promise`\<`void`\>

### teleportToken

```ts
teleportToken: (token: TokenDocument, options?: object) => Promise<undefined>;
```

Teleport a token to a chosen position. Always uses MovementAction displace.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | `TokenDocument` | The token document to teleport. |
| `options?` | \{ `allowedPoints?`: `object`[]; `animation?`: *typeof* `Animation`; `centerpoint?`: `object`; `destination?`: `Crosshairs`; `elevation?`: `number`; `followerRange?`: `number`; `followers?`: `TokenDocument`[]; `ignoreWalls?`: `boolean`; `level?`: `string`; `range?`: `number`; `requireSight?`: `boolean`; `userId?`: `string`; \} | Additional options. |
| `options.allowedPoints?` | `object`[] | Only allow these token centers when aiming. |
| `options.animation?` | *typeof* `Animation` | Animation data (see Animations.Animation). |
| `options.centerpoint?` | `object` | If destination is not provided, the crosshair range will be measured from this point rather than from token. |
| `options.destination?` | `Crosshairs` | Data for crosshair result (see Crosshairs.prototype.toObject). A new crosshair is prompted if destination is undefined. |
| `options.elevation?` | `number` | Destination elevation. |
| `options.followerRange?` | `number` | Crosshair range in feet for a follower that can't keep its position. |
| `options.followers?` | `TokenDocument`[] | Tokens teleported along with this one. |
| `options.ignoreWalls?` | `boolean` | Allow destinations that walls block from the token. |
| `options.level?` | `string` | Destination Level id. |
| `options.range?` | `number` | Maximum distance in feet. |
| `options.requireSight?` | `boolean` | Only allow spaces the token can see. |
| `options.userId?` | `string` | User who aims the destination crosshair. Defaults to the current user. |

#### Returns

`Promise`\<`undefined`\>
