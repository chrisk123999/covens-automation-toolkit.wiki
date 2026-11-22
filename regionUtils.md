[CAT API](../wiki/API) / regionUtils

# regionUtils

Region lookups, geometry and path regions.

## Functions

### addRegionTimer()

```ts
function addRegionTimer(
   activity: Activity, 
   region: RegionDocument, 
   rounds?: number
): Promise<
  | ActiveEffect
| undefined>;
```

Defined in: [utilities/regionUtils.mjs:485](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/regionUtils.mjs#L485)

Remove a region after a number of rounds, by tying it to a timer effect on the activity's actor.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Activity that placed the region; names the timer and owns it. |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to remove. |
| `rounds?` | `number` | Rounds before removal, ending at the end of the actor's turn. Defaults to the activity's duration. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html)
  \| `undefined`\>

The timer effect.

***

### addWallPanels()

```ts
function addWallPanels(region: RegionDocument, options?: object): Promise<TokenDocument[]>;
```

Defined in: [utilities/regionUtils.mjs:409](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/regionUtils.mjs#L409)

Give each wall segment of a path region a panel token, so the panels can be attacked and destroyed one at a time.
Flat panels made by [createPathRegions](../wiki/regionUtils#createpathregions) get one too. When a panel token drops to 0 hit points, its wall segment or flat region is removed, the region shrinks to the remaining panels and the region's `panelBroken` pass runs.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Path region made by [createPathRegions](../wiki/regionUtils#createpathregions) with walls. |
| `options?` | \{ `owner`: [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs); `parent?`: [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html); `sourceActor`: [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs); `sourceDocument?`: [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html); `updates?`: `object`; \} | Additional options. |
| `options.owner` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor the panels belong to, usually the caster. |
| `options.parent?` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document the panels depend on, such as a concentration effect. |
| `options.sourceActor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor each panel token is copied from. |
| `options.sourceDocument?` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Item or activity that made the wall. |
| `options.updates?` | `object` | Merged over each panel actor's data, such as hit points, armor class and damage traits. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[]\>

***

### breakWallPanel()

```ts
function breakWallPanel(actor: Actor5e): Promise<void>;
```

Defined in: [utilities/regionUtils.mjs:434](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/regionUtils.mjs#L434)

Remove a destroyed wall panel: its wall segment or flat region and its token go, the region shrinks to the remaining panels and its `panelBroken` pass runs.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Panel actor at 0 hit points. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

***

### containsPoint()

```ts
function containsPoint(shapes: object[], point: object): boolean;
```

Defined in: [lib/regionShapes.mjs:75](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/lib/regionShapes.mjs#L75)

Whether a point lies in polygon shapes, counting points on an edge as inside and honouring holes.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `shapes` | `object`[] | Shapes from [regionUtils.pathBand](../wiki/regionUtils#pathband) or `sideBand`, or region polygon shape data. |
| `point` | \{ `x`: `number`; `y`: `number`; \} | Point in canvas pixels. |
| `point.x` | `number` | - |
| `point.y` | `number` | - |

#### Returns

`boolean`

***

### createPathRegions()

```ts
function createPathRegions(
   scene: Scene, 
   path: WallPath & object, 
   options?: object
): Promise<{
  flats?: RegionDocument[];
  region?: RegionDocument;
  side?: RegionDocument;
}>;
```

Defined in: [utilities/regionUtils.mjs:288](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/regionUtils.mjs#L288)

Create a region along a path, with optional side region and walls. Everything else is deleted with the path region.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene to create on. |
| `path` | `WallPath` & `object` | Result of [crosshairUtils.drawPath](../wiki/crosshairUtils#drawpath). |
| `options?` | \{ `height?`: `number`; `push?`: `boolean`; `regionData?`: `object`; `sectionLength?`: `number`; `sideData?`: `object`; `sideDepth?`: `number`; `thickness`: `number`; `walls?`: `object` \| `"opaque"` \| `"solid"` \| `"clear"`; \} | Additional options. |
| `options.height?` | `number` | Path and side region height in feet. |
| `options.push?` | `boolean` | Push creatures out of the path. |
| `options.regionData?` | `object` | Path region data, without shapes. |
| `options.sectionLength?` | `number` | Maximum wall section length in feet. |
| `options.sideData?` | `object` | Side region data, without shapes. Omit for no side region. |
| `options.sideDepth?` | `number` | Side region depth in feet. |
| `options.thickness` | `number` | Path thickness in feet. |
| `options.walls?` | `object` \| `"opaque"` \| `"solid"` \| `"clear"` | Wall data without coordinates, or a preset. `opaque` blocks sight, `clear` blocks movement, `solid` blocks both. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<\{
  `flats?`: [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html)[];
  `region?`: [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html);
  `side?`: [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html);
\}\>

`flats` has one surface region per flat panel.

***

### createRegionLight()

```ts
function createRegionLight(region: RegionDocument, config?: object): Promise<
  | AmbientLightDocument
| undefined>;
```

Defined in: [utilities/regionUtils.mjs:525](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/regionUtils.mjs#L525)

Place a light at a region's center that is deleted with the region.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region the light belongs to. |
| `config?` | \{ `bright?`: `number`; `dim?`: `number`; \} | Light config, with radii in feet. |
| `config.bright?` | `number` | Bright radius in feet. |
| `config.dim?` | `number` | Dim radius in feet. Defaults to the region's radius. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| [`AmbientLightDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.AmbientLightDocument.html)
  \| `undefined`\>

***

### deletePathWalls()

```ts
function deletePathWalls(region: RegionDocument): Promise<void>;
```

Defined in: [utilities/regionUtils.mjs:474](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/regionUtils.mjs#L474)

Delete the Wall documents [createPathRegions](../wiki/regionUtils#createpathregions) made for a region.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Path region being deleted. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

***

### getActivity()

```ts
function getActivity(region: RegionDocument): 
  | Activity
  | undefined;
```

Defined in: [utilities/regionUtils.mjs:18](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/regionUtils.mjs#L18)

The activity that placed this region.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to resolve the origin of. |

#### Returns

  \| [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs)
  \| `undefined`

Undefined when the region was not placed by an activity.

***

### getArea()

```ts
function getArea(region: RegionDocument): object;
```

Defined in: [utilities/regionUtils.mjs:199](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/regionUtils.mjs#L199)

The circle this region covers.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to read. |

#### Returns

`object`

Pixel values.

##### radius

```ts
radius: number;
```

##### x

```ts
x: number;
```

##### y

```ts
y: number;
```

***

### getCastData()

```ts
function getCastData(region: RegionDocument): 
  | {
  baseLevel: number;
  castLevel: number;
  saveDC: number;
}
  | undefined;
```

Defined in: [utilities/regionUtils.mjs:36](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/regionUtils.mjs#L36)

Cast data stamped on this region when it was placed.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to read the flag from. |

#### Returns

  \| \{
  `baseLevel`: `number`;
  `castLevel`: `number`;
  `saveDC`: `number`;
\}
  \| `undefined`

Undefined when nothing was stamped.

***

### getIntersections()

```ts
function getIntersections(
   region: RegionDocument, 
   A: object, 
   B: object, 
   boolOnly?: boolean
): boolean | object[];
```

Defined in: [utilities/regionUtils.mjs:69](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/regionUtils.mjs#L69)

Every point where the segment AB crosses this region's boundary.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | `undefined` | Region to test against. |
| `A` | \{ `x`: `number`; `y`: `number`; \} | `undefined` | Start of the segment, in canvas pixels. |
| `A.x` | `number` | `undefined` | - |
| `A.y` | `number` | `undefined` | - |
| `B` | \{ `x`: `number`; `y`: `number`; \} | `undefined` | End of the segment, in canvas pixels. |
| `B.x` | `number` | `undefined` | - |
| `B.y` | `number` | `undefined` | - |
| `boolOnly?` | `boolean` | `false` | Stop at the first crossing and return a boolean instead. |

#### Returns

`boolean` \| `object`[]

Intersection points, or whether any exists.

***

### getPlacedRegions()

```ts
function getPlacedRegions(scene: Scene, document: 
  | Item5e
  | BaseActivityData): RegionDocument[];
```

Defined in: [utilities/regionUtils.mjs:28](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/regionUtils.mjs#L28)

Regions on the scene placed by this item or activity, oldest first.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene to search. |
| `document` | \| [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) \| [`BaseActivityData`](https://github.com/foundryvtt/dnd5e/blob/master/module/data/activity/base-activity.mjs) | Item or activity that placed the regions. |

#### Returns

[`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html)[]

***

### getRegionMovementTokens()

```ts
function getRegionMovementTokens(region: RegionDocument, locationData: object): object;
```

Defined in: [utilities/regionUtils.mjs:141](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/regionUtils.mjs#L141)

Sort every token on the scene by how this region's movement affected it, sampling along the path so a region swept over a token still counts.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region in its new position. |
| `locationData` | \{ `oldBottom`: `number`; `oldTop`: `number`; `oldX`: `number`; `oldY`: `number`; \} | Where the region was before it moved. |
| `locationData.oldBottom` | `number` | - |
| `locationData.oldTop` | `number` | - |
| `locationData.oldX` | `number` | - |
| `locationData.oldY` | `number` | - |

#### Returns

`object`

Token documents grouped by what happened to them.

##### entered

```ts
entered: Set;
```

##### exited

```ts
exited: Set;
```

##### stayed

```ts
stayed: Set;
```

##### through

```ts
through: Set;
```

***

### getShapeAnchor()

```ts
function getShapeAnchor(shape: object): object;
```

Defined in: [utilities/regionUtils.mjs:127](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/regionUtils.mjs#L127)

The point a region shape is positioned from, used to measure how far it has moved.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `shape` | `object` | Region shape data. An emanation resolves to its base shape. |

#### Returns

`object`

Canvas pixels, defaulting to the origin.

##### x

```ts
x: number;
```

##### y

```ts
y: number;
```

***

### hasOverlap()

```ts
function hasOverlap(region: RegionDocument, otherRegion: RegionDocument): boolean;
```

Defined in: [utilities/regionUtils.mjs:103](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/regionUtils.mjs#L103)

True when the two regions overlap.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to check. |
| `otherRegion` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to compare against. |

#### Returns

`boolean`

***

### intersection()

```ts
function intersection(region: RegionDocument, otherRegion: RegionDocument): object[];
```

Defined in: [lib/regionShapes.mjs:180](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/lib/regionShapes.mjs#L180)

Returns a path for the overlapping area of both regions.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to check. |
| `otherRegion` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to compare against. |

#### Returns

`object`[]

***

### isBetweenTokens()

```ts
function isBetweenTokens(
   region: RegionDocument, 
   sourceToken: TokenDocument, 
   targetToken: TokenDocument
): boolean;
```

Defined in: [utilities/regionUtils.mjs:55](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/regionUtils.mjs#L55)

Whether the line between two tokens crosses this region.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to test against. |
| `sourceToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token the line starts from. |
| `targetToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token the line ends at. |

#### Returns

`boolean`

***

### isMagicalDarkness()

```ts
function isMagicalDarkness(region: RegionDocument): boolean | undefined;
```

Defined in: [utilities/regionUtils.mjs:119](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/regionUtils.mjs#L119)

Whether this region counts as magical darkness.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to read the flag from. |

#### Returns

`boolean` \| `undefined`

Undefined when the region carries no visibility flag.

***

### isObscured()

```ts
function isObscured(region: RegionDocument): boolean | undefined;
```

Defined in: [utilities/regionUtils.mjs:111](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/regionUtils.mjs#L111)

Whether this region blocks sight of the creatures inside it.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to read the flag from. |

#### Returns

`boolean` \| `undefined`

Undefined when the region carries no visibility flag.

***

### isSpellWard()

```ts
function isSpellWard(region: RegionDocument): boolean;
```

Defined in: [utilities/regionUtils.mjs:501](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/regionUtils.mjs#L501)

Whether this region is a spell ward.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to check. |

#### Returns

`boolean`

***

### isSpellWarded()

```ts
function isSpellWarded(
   token: TokenDocument, 
   item?: Item5e, 
   castLevel?: number, 
   sourceToken?: TokenDocument
): boolean;
```

Defined in: [utilities/regionUtils.mjs:512](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/regionUtils.mjs#L512)

Whether a ward region the token stands in blocks a spell cast from outside it.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token the spell would affect. |
| `item?` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item behind the effect. |
| `castLevel?` | `number` | Level the spell was cast at. |
| `sourceToken?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | The caster's token. |

#### Returns

`boolean`

***

### pathBand()

```ts
function pathBand(path: WallPath, thickness: number): object[];
```

Defined in: [lib/regionShapes.mjs:54](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/lib/regionShapes.mjs#L54)

Thicken a path into region polygon shapes.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `path` | `WallPath` | Path to thicken. |
| `thickness` | `number` | Total thickness in canvas pixels. |

#### Returns

`object`[]

***

### pathSegments()

```ts
function pathSegments(path: WallPath): [{
  x: number;
  y: number;
}, {
  x: number;
  y: number;
}][];
```

Defined in: [lib/regionShapes.mjs:62](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/lib/regionShapes.mjs#L62)

The segments of a path as point pairs, including the closing segment of a closed path.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `path` | `WallPath` | Path to split. |

#### Returns

\[\{
  `x`: `number`;
  `y`: `number`;
\}, \{
  `x`: `number`;
  `y`: `number`;
\}\][]

***

### rayIntersectsRegion()

```ts
function rayIntersectsRegion(region: RegionDocument, ray: object): boolean;
```

Defined in: [utilities/regionUtils.mjs:45](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/regionUtils.mjs#L45)

Whether a ray crosses this region's boundary.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to test against. |
| `ray` | \{ `A`: \{ `x`: `number`; `y`: `number`; \}; `B`: \{ `x`: `number`; `y`: `number`; \}; \} | Ray with start and end points. |
| `ray.A` | \{ `x`: `number`; `y`: `number`; \} | - |
| `ray.A.x` | `number` | - |
| `ray.A.y` | `number` | - |
| `ray.B` | \{ `x`: `number`; `y`: `number`; \} | - |
| `ray.B.x` | `number` | - |
| `ray.B.y` | `number` | - |

#### Returns

`boolean`

***

### reshapePathRegion()

```ts
function reshapePathRegion(region: RegionDocument, path: WallPath): Promise<void>;
```

Defined in: [utilities/regionUtils.mjs:462](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/regionUtils.mjs#L462)

Give a path region made by [createPathRegions](../wiki/regionUtils#createpathregions) a new path: its shapes follow the new path and its Wall documents are rebuilt along it.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Path region to reshape. |
| `path` | `WallPath` | New path. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

***

### spreadAroundCorners()

```ts
function spreadAroundCorners(region: RegionDocument, options?: object): Promise<void>;
```

Defined in: [utilities/regionUtils.mjs:213](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/regionUtils.mjs#L213)

Reshape a circular region so it spreads around wall corners. Token-attached regions are skipped.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to reshape. |
| `options?` | \{ `area?`: \{ `radius`: `number`; `x`: `number`; `y`: `number`; \}; `depth?`: `number`; \} | Additional options. |
| `options.area?` | \{ `radius`: `number`; `x`: `number`; `y`: `number`; \} | Circle to spread from instead of the region's own shape, such as when the area moves. |
| `options.area.radius` | `number` | - |
| `options.area.x` | `number` | - |
| `options.area.y` | `number` | - |
| `options.depth?` | `number` | How many corners the area may turn. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

***

### subtractShapes()

```ts
function subtractShapes(shapes: object[], cut: object[]): object[];
```

Defined in: [lib/regionShapes.mjs:149](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/lib/regionShapes.mjs#L149)

Cut one set of polygon shapes out of another.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `shapes` | `object`[] | Shapes to cut from. |
| `cut` | `object`[] | Shapes to remove. |

#### Returns

`object`[]

***

### tokensOnPath()

```ts
function tokensOnPath(
   scene: Scene, 
   path: WallPath, 
   options?: object
): Token[];
```

Defined in: [utilities/regionUtils.mjs:265](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/regionUtils.mjs#L265)

Tokens on a scene whose footprint a path crosses or touches.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene to search. |
| `path` | `WallPath` | Path to test. |
| `options?` | \{ `visibleOnly?`: `boolean`; \} | Additional options. |
| `options.visibleOnly?` | `boolean` | Only tokens the current user can see. |

#### Returns

[`Token`](https://foundryvtt.com/api/v14/classes/foundry.canvas.placeables.Token.html)[]

***

### trimPath()

```ts
function trimPath(points: object[], length: number): object[];
```

Defined in: [lib/regionShapes.mjs:158](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/lib/regionShapes.mjs#L158)

Shorten a connected path by a length, removing it from the end.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `points` | `object`[] | Path points in canvas pixels. |
| `length` | `number` | Length to remove in canvas pixels. |

#### Returns

`object`[]

Remaining points; fewer than two when nothing is left.
