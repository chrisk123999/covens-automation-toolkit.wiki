[CAT API](../wiki/API) / regionUtils

# regionUtils

```ts
regionUtils: object;
```

Defined in: [utilities/regionUtils.mjs:533](https://github.com/chrisk123999/covens-automation-toolkit/blob/b96e82c169680c47c571cf795576d64f3754b08e/scripts/utilities/regionUtils.mjs#L533)

## Type Declaration

### addRegionTimer

```ts
addRegionTimer: (activity: Activity, region: RegionDocument, rounds?: number) => Promise<any>;
```

Remove a region after a number of rounds, by tying it to a timer effect on the activity's actor.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | `Activity` | Activity that placed the region; names the timer and owns it. |
| `region` | `RegionDocument` | Region to remove. |
| `rounds?` | `number` | Rounds before removal, ending at the end of the actor's turn. Defaults to the activity's duration. |

#### Returns

`Promise`\<`any`\>

The timer effect.

### addWallPanels

```ts
addWallPanels: (region: RegionDocument, options: object) => Promise<TokenDocument[]>;
```

Give each wall segment of a path region a panel token, so the panels can be attacked and destroyed one at a time.
Flat panels made by createPathRegions get one too. When a panel token drops to 0 hit points, its wall segment or flat region is removed, the region shrinks to the remaining panels and the region's `panelBroken` pass runs.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | `RegionDocument` | Path region made by createPathRegions with walls. |
| `options?` | \{ `owner`: `Actor5e`; `parent?`: `any`; `sourceActor`: `Actor5e`; `sourceDocument?`: `any`; `updates?`: `object`; \} | Additional options. |
| `options.owner` | `Actor5e` | Actor the panels belong to, usually the caster. |
| `options.parent?` | `any` | Document the panels depend on, such as a concentration effect. |
| `options.sourceActor` | `Actor5e` | Actor each panel token is copied from. |
| `options.sourceDocument?` | `any` | Item or activity that made the wall. |
| `options.updates?` | `object` | Merged over each panel actor's data, such as hit points, armor class and damage traits. |

#### Returns

`Promise`\<`TokenDocument`[]\>

### breakWallPanel

```ts
breakWallPanel: (actor: Actor5e) => Promise<void>;
```

Remove a destroyed wall panel: its wall segment or flat region and its token go, the region shrinks to the remaining panels and its `panelBroken` pass runs.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Panel actor at 0 hit points. |

#### Returns

`Promise`\<`void`\>

### containsPoint

```ts
containsPoint: (shapes: object[], point: object) => boolean = regionShapes.containsPoint;
```

Whether a point lies in polygon shapes, counting points on an edge as inside and honouring holes.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `shapes` | `object`[] | Shapes from pathBand or sideBand, or region polygon shape data. |
| `point` | \{ `x`: `number`; `y`: `number`; \} | Point in canvas pixels. |
| `point.x` | `number` | - |
| `point.y` | `number` | - |

#### Returns

`boolean`

### createPathRegions

```ts
createPathRegions: (scene: Scene, path: any, options: object) => Promise<{
  flats?: RegionDocument[];
  region?: any;
  side?: any;
}>;
```

Create a region along a path, with optional side region and walls. Everything else is deleted with the path region.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | `Scene` | Scene to create on. |
| `path` | `any` | Result of `crosshairUtils.drawPath`. |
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

`Promise`\<\{
  `flats?`: `RegionDocument`[];
  `region?`: `any`;
  `side?`: `any`;
\}\>

`flats` has one surface region per flat panel.

### createRegionLight

```ts
createRegionLight: (region: RegionDocument, config?: object) => Promise<any>;
```

Place a light at a region's center that is deleted with the region.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | `RegionDocument` | Region the light belongs to. |
| `config?` | \{ `bright?`: `number`; `dim?`: `number`; \} | Light config, with radii in feet. |
| `config.bright?` | `number` | Bright radius in feet. |
| `config.dim?` | `number` | Dim radius in feet. Defaults to the region's radius. |

#### Returns

`Promise`\<`any`\>

### deletePathWalls

```ts
deletePathWalls: (region: RegionDocument) => Promise<void>;
```

Delete the Wall documents createPathRegions made for a region.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | `RegionDocument` | Path region being deleted. |

#### Returns

`Promise`\<`void`\>

### getActivity

```ts
getActivity: (region: RegionDocument) => any;
```

The activity that placed this region.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | `RegionDocument` | Region to resolve the origin of. |

#### Returns

`any`

Undefined when the region was not placed by an activity.

### getArea

```ts
getArea: (region: RegionDocument) => object;
```

The circle this region covers.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | `RegionDocument` | Region to read. |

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

### getCastData

```ts
getCastData: (region: RegionDocument) => 
  | {
  baseLevel: number;
  castLevel: number;
  saveDC: number;
}
  | undefined;
```

Cast data stamped on this region when it was placed.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | `RegionDocument` | Region to read the flag from. |

#### Returns

  \| \{
  `baseLevel`: `number`;
  `castLevel`: `number`;
  `saveDC`: `number`;
\}
  \| `undefined`

Undefined when nothing was stamped.

### getIntersections

```ts
getIntersections: (region: RegionDocument, A: object, B: object, boolOnly?: boolean) => boolean | object[];
```

Every point where the segment AB crosses this region's boundary.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `region` | `RegionDocument` | `undefined` | Region to test against. |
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

### getPlacedRegions

```ts
getPlacedRegions: (scene: Scene, document: any) => RegionDocument[];
```

Regions on the scene placed by this item or activity, oldest first.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | `Scene` | Scene to search. |
| `document` | `any` | Item or activity that placed the regions. |

#### Returns

`RegionDocument`[]

### getRegionMovementTokens

```ts
getRegionMovementTokens: (region: RegionDocument, locationData: object) => object;
```

Sort every token on the scene by how this region's movement affected it, sampling along the path so a region swept over a token still counts.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | `RegionDocument` | Region in its new position. |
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

### getShapeAnchor

```ts
getShapeAnchor: (shape: object) => object;
```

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

### hasOverlap

```ts
hasOverlap: (region: RegionDocument, otherRegion: RegionDocument) => boolean;
```

True when the two regions overlap.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | `RegionDocument` | - |
| `otherRegion` | `RegionDocument` | - |

#### Returns

`boolean`

### intersection

```ts
intersection: (region: RegionDocument, otherRegion: RegionDocument) => object[] = regionShapes.intersection;
```

Returns a path for the overlapping area of both regions.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | `RegionDocument` | - |
| `otherRegion` | `RegionDocument` | - |

#### Returns

`object`[]

### isBetweenTokens

```ts
isBetweenTokens: (region: RegionDocument, sourceToken: TokenDocument, targetToken: TokenDocument) => boolean;
```

Whether the line between two tokens crosses this region.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | `RegionDocument` | Region to test against. |
| `sourceToken` | `TokenDocument` | Token the line starts from. |
| `targetToken` | `TokenDocument` | Token the line ends at. |

#### Returns

`boolean`

### isMagicalDarkness

```ts
isMagicalDarkness: (region: RegionDocument) => boolean | undefined;
```

Whether this region counts as magical darkness.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | `RegionDocument` | Region to read the flag from. |

#### Returns

`boolean` \| `undefined`

Undefined when the region carries no visibility flag.

### isObscured

```ts
isObscured: (region: RegionDocument) => boolean | undefined;
```

Whether this region blocks sight of the creatures inside it.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | `RegionDocument` | Region to read the flag from. |

#### Returns

`boolean` \| `undefined`

Undefined when the region carries no visibility flag.

### isSpellWard

```ts
isSpellWard: (region: RegionDocument) => boolean;
```

Whether this region is a spell ward.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | `RegionDocument` | Region to check. |

#### Returns

`boolean`

### isSpellWarded

```ts
isSpellWarded: (token: TokenDocument, item?: any, castLevel?: number, sourceToken?: any) => boolean;
```

Whether a ward region the token stands in blocks a spell cast from outside it.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | `TokenDocument` | Token the spell would affect. |
| `item?` | `any` | Item behind the effect. |
| `castLevel?` | `number` | Level the spell was cast at. |
| `sourceToken?` | `any` | The caster's token. |

#### Returns

`boolean`

### pathBand

```ts
pathBand: (path: WallPath, thickness: number) => object[] = regionShapes.pathBand;
```

Thicken a path into region polygon shapes.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `path` | `WallPath` | Path to thicken. |
| `thickness` | `number` | Total thickness in canvas pixels. |

#### Returns

`object`[]

### pathSegments

```ts
pathSegments: (path: WallPath) => [{
  x: number;
  y: number;
}, {
  x: number;
  y: number;
}][] = regionShapes.pathSegments;
```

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

### rayIntersectsRegion

```ts
rayIntersectsRegion: (region: RegionDocument, ray: object) => boolean;
```

Whether a ray crosses this region's boundary.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | `RegionDocument` | Region to test against. |
| `ray` | \{ `A`: \{ `x`: `number`; `y`: `number`; \}; `B`: \{ `x`: `number`; `y`: `number`; \}; \} | Ray with start and end points. |
| `ray.A` | \{ `x`: `number`; `y`: `number`; \} | - |
| `ray.A.x` | `number` | - |
| `ray.A.y` | `number` | - |
| `ray.B` | \{ `x`: `number`; `y`: `number`; \} | - |
| `ray.B.x` | `number` | - |
| `ray.B.y` | `number` | - |

#### Returns

`boolean`

### reshapePathRegion

```ts
reshapePathRegion: (region: RegionDocument, path: WallPath) => Promise<void>;
```

Give a path region made by createPathRegions a new path: its shapes follow the new path and its Wall documents are rebuilt along it.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | `RegionDocument` | Path region to reshape. |
| `path` | `WallPath` | New path. |

#### Returns

`Promise`\<`void`\>

### spreadAroundCorners

```ts
spreadAroundCorners: (region: RegionDocument, options?: object) => Promise<void>;
```

Reshape a circular region so it spreads around wall corners. Token-attached regions are skipped.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | `RegionDocument` | Region to reshape. |
| `options?` | \{ `area?`: \{ `radius`: `number`; `x`: `number`; `y`: `number`; \}; `depth?`: `number`; \} | Additional options. |
| `options.area?` | \{ `radius`: `number`; `x`: `number`; `y`: `number`; \} | Circle to spread from instead of the region's own shape, such as when the area moves. |
| `options.area.radius` | `number` | - |
| `options.area.x` | `number` | - |
| `options.area.y` | `number` | - |
| `options.depth?` | `number` | How many corners the area may turn. |

#### Returns

`Promise`\<`void`\>

### subtractShapes

```ts
subtractShapes: (shapes: object[], cut: object[]) => object[] = regionShapes.subtractShapes;
```

Cut one set of polygon shapes out of another.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `shapes` | `object`[] | Shapes to cut from. |
| `cut` | `object`[] | Shapes to remove. |

#### Returns

`object`[]

### tokensOnPath

```ts
tokensOnPath: (scene: Scene, path: WallPath, options?: object) => Token[];
```

Tokens on a scene whose footprint a path crosses or touches.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | `Scene` | Scene to search. |
| `path` | `WallPath` | Path to test. |
| `options?` | \{ `visibleOnly?`: `boolean`; \} | Additional options. |
| `options.visibleOnly?` | `boolean` | Only tokens the current user can see. |

#### Returns

`Token`[]

### trimPath

```ts
trimPath: (points: object[], length: number) => object[] = regionShapes.trimPath;
```

Shorten a connected path by a length, removing it from the end.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `points` | `object`[] | Path points in canvas pixels. |
| `length` | `number` | Length to remove in canvas pixels. |

#### Returns

`object`[]

Remaining points; fewer than two when nothing is left.
