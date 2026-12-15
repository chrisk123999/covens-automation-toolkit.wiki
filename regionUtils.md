[CAT API](../wiki/API) / regionUtils

# regionUtils

Region lookups, geometry and path regions. Covers regions placed by activities, path regions with walls and wall
panels, and the region flags CAT reads for visibility and spell wards.

## Functions

### [addRegionTimer()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/regionUtils.mjs#L586)

```ts
function addRegionTimer(
   activity: Activity, 
   region: RegionDocument, 
   rounds?: number
): Promise<
  | ActiveEffect
| undefined>;
```

Remove a region after a number of rounds. A timer effect named after the activity's item is created on the activity's
actor, and the region depends on it.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `activity` | [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) | Activity that placed the region. |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to remove. |
| `rounds?` | `number` | Rounds before removal, with `targetEnd` expiry. Defaults to the activity's duration value, or 1 when that isn't a number. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html) \| `undefined`\>. The timer effect. Undefined when it could not be created.

#### Example

```ts
const [region] = regionUtils.getPlacedRegions(canvas.scene, activity);
await regionUtils.addRegionTimer(activity, region, 1);
```

***

### [addWallPanels()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/regionUtils.mjs#L493)

```ts
function addWallPanels(region: RegionDocument, options?: object): Promise<TokenDocument[]>;
```

Give each wall segment of a path region a panel token, so the panels can be attacked and destroyed one at a time.
Flat panels made by [createPathRegions](../wiki/regionUtils#createpathregions) get one too. Each panel is a summon created with
[summonUtils.createSummon](../wiki/summonUtils#createsummon) and placed at the middle of its segment or flat panel. When a panel actor drops to 0
hit points, CAT calls [breakWallPanel](../wiki/regionUtils#breakwallpanel).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Path region made by [createPathRegions](../wiki/regionUtils#createpathregions) with walls. |
| `options?` | \{ `owner`: [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs); `parent?`: [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html); `sourceActor`: [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs); `sourceDocument?`: [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html); `updates?`: `object`; \} | Additional options. |
| `options.owner` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor the panels belong to, usually the caster. |
| `options.parent?` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document the panels depend on, such as a concentration effect. |
| `options.sourceActor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor each panel token is copied from. |
| `options.sourceDocument?` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Item or activity that made the wall. |
| `options.updates?` | `object` | Merged over each panel actor's data, such as hit points, armor class and damage traits. A `name` here also renames the panel tokens. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html)[]\>. The panel tokens that were placed.

#### Example

```ts
const panels = await regionUtils.addWallPanels(region, {owner: actor, sourceActor: panelActor, updates: {system: {attributes: {hp: {value: 30, max: 30}}}}, sourceDocument: item});
```

***

### [breakWallPanel()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/regionUtils.mjs#L522)

```ts
function breakWallPanel(actor: Actor5e): Promise<void>;
```

Remove a destroyed wall panel made by [addWallPanels](../wiki/regionUtils#addwallpanels). The panel summon is deleted along with its wall segment
or flat region, and the path region's `panelBroken` pass runs. A broken wall segment also shrinks the path region to
the remaining walls. The path region is deleted once no walls or flat panels are left.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Panel actor at 0 hit points. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

#### Example

```ts
await regionUtils.breakWallPanel(target.actor);
```

***

### [containsPoint()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/lib/regionShapes.mjs#L88)

```ts
function containsPoint(shapes: object[], point: Point): boolean;
```

Whether a point lies in polygon shapes. A point on an outer edge counts as inside, and a point strictly inside a hole
counts as outside.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `shapes` | `object`[] | Shapes from [regionUtils.pathBand](../wiki/regionUtils#pathband) or `sideBand`, or region shape data. |
| `point` | [`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html) | Point in canvas pixels. |

**Returns:** `boolean`

#### Example

```ts
const inside = regionUtils.containsPoint(region.shapes, token.object.center);
```

***

### [createPathRegions()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/regionUtils.mjs#L363)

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

Create a region along a path, with an optional side region, walls and one surface region per flat panel in
`path.flats`. The side region and flat panels depend on the path region, and CAT deletes the walls when the path
region is deleted. With `height`, both regions span from the path region's bottom elevation up by that height. The
path and its settings are stored on the region for [reshapePathRegion](../wiki/regionUtils#reshapepathregion) and [addWallPanels](../wiki/regionUtils#addwallpanels).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene to create on. |
| `path` | `WallPath` & `object` | Result of [crosshairUtils.drawPath](../wiki/crosshairUtils#drawpath). |
| `options?` | \{ `height?`: `number`; `push?`: `boolean`; `regionData?`: `object`; `sectionLength?`: `number`; `sideData?`: `object`; `sideDepth?`: `number`; `thickness`: `number`; `walls?`: `object` \| `"opaque"` \| `"solid"` \| `"clear"`; \} | Additional options. |
| `options.height?` | `number` | Path and side region height in feet. |
| `options.push?` | `boolean` | Push creatures out of the path before it is created, with [tokenUtils.slideToken](../wiki/tokenUtils#slidetoken). |
| `options.regionData?` | `object` | Path region data, without shapes. |
| `options.sectionLength?` | `number` | Maximum wall section length in feet. |
| `options.sideData?` | `object` | Side region data, without shapes. Omit for no side region. Also skipped when the path has no `side` or no `points`. |
| `options.sideDepth?` | `number` | Side region depth in feet. |
| `options.thickness` | `number` | Path thickness in feet. |
| `options.walls?` | `object` \| `"opaque"` \| `"solid"` \| `"clear"` | Wall data without coordinates, or a preset. `opaque` blocks sight, `clear` blocks movement, `solid` blocks both. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<\{
  `flats?`: [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html)[];
  `region?`: [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html);
  `side?`: [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html);
\}\>

An empty object when the path region could not be created.

#### Example

```ts
const path = await crosshairUtils.drawPath({token, maxRange: 120, maxLength: 60});
if (!path) return;
const {region} = await regionUtils.createPathRegions(canvas.scene, path, {thickness: 1, height: 20, regionData: {name: item.name}, walls: 'solid'});
```

***

### [createRegionLight()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/regionUtils.mjs#L668)

```ts
function createRegionLight(region: RegionDocument, config?: object): Promise<
  | AmbientLightDocument
| undefined>;
```

Place a light at the center of the region's area from [getArea](../wiki/regionUtils#getarea). The light depends on the region, so it is
deleted with it, and is flagged with the region's uuid in `flags.cat.region`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region the light belongs to. |
| `config?` | \{ `bright?`: `number`; `dim?`: `number`; \} | Light config, with radii in feet. Other keys are passed to the light's `config` as they are. |
| `config.bright?` | `number` | Bright radius in feet. Defaults to 0. |
| `config.dim?` | `number` | Dim radius in feet. Defaults to the region's radius. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`AmbientLightDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.AmbientLightDocument.html) \| `undefined`\>. Undefined when the light could not be created.

#### Example

```ts
await regionUtils.createRegionLight(region, {bright: 20, dim: 40, color: '#ffaa00'});
```

***

### [deletePathWalls()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/regionUtils.mjs#L570)

```ts
function deletePathWalls(region: RegionDocument): Promise<void>;
```

Delete the walls [createPathRegions](../wiki/regionUtils#createpathregions) made for a region. CAT already calls this when a path region is deleted.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Path region. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

#### Example

```ts
await regionUtils.deletePathWalls(region);
```

***

### [getActivity()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/regionUtils.mjs#L24)

```ts
function getActivity(region: RegionDocument): 
  | Activity
  | undefined;
```

The activity that placed this region, read from the system's `activity` flag. The lookup is synchronous, so an
activity in an unloaded compendium is not found.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to resolve the origin of. |

**Returns:** [`Activity`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/activity/mixin.mjs) \| `undefined`. Undefined when the region was not placed by an activity or
                                                        the activity no longer exists.

#### Example

```ts
const activity = regionUtils.getActivity(region);
const item = activity?.item;
```

***

### [getArea()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/regionUtils.mjs#L249)

```ts
function getArea(region: RegionDocument): object;
```

The circle this region covers. A region reshaped by [spreadAroundCorners](../wiki/regionUtils#spreadaroundcorners) returns its original circle. Any
other region returns the center of its bounds with half the longer side as the radius.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to read. |

**Returns:** `object`. Center and radius in canvas pixels.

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

#### Example

```ts
const {x, y, radius} = regionUtils.getArea(region);
const radiusFt = distanceUtils.toFeet(canvas.scene, radius / canvas.scene.dimensions.distancePixels);
```

***

### [getCastData()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/regionUtils.mjs#L49)

```ts
function getCastData(region: RegionDocument): 
  | {
  baseLevel: number;
  castLevel: number;
  saveDC: number;
}
  | undefined;
```

Cast data stamped on this region when it was placed, read from the `cat.castData` flag.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to read the flag from. |

#### Returns

\{
  `baseLevel`: `number`;
  `castLevel`: `number`;
  `saveDC`: `number`;
\} \| `undefined`

Undefined when nothing was stamped.

#### Example

```ts
const {castLevel, saveDC} = regionUtils.getCastData(region) ?? {};
```

***

### [getIntersections()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/regionUtils.mjs#L95)

```ts
function getIntersections(
   region: RegionDocument, 
   A: Point, 
   B: Point, 
   boolOnly?: boolean
): 
  | boolean
  | Point[];
```

Every point where the segment AB crosses this region's boundary, tested against each of the region's polygons.
Elevation and levels are ignored.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | `undefined` | Region to test against. |
| `A` | [`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html) | `undefined` | Start of the segment, in canvas pixels. |
| `B` | [`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html) | `undefined` | End of the segment, in canvas pixels. |
| `boolOnly?` | `boolean` | `false` | Stop at the first crossing and return a boolean instead. |

**Returns:** `boolean` \| [`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html)[]. Intersection points in canvas pixels, or whether any exists. Empty
                                                  when the segment never crosses an edge.

#### Example

```ts
const points = regionUtils.getIntersections(region, token.object.center, target.object.center);
```

***

### [getPlacedRegions()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/regionUtils.mjs#L38)

```ts
function getPlacedRegions(scene: Scene, document: 
  | Item5e
  | BaseActivityData): RegionDocument[];
```

Regions on a scene placed by this item or activity. Passing an item matches regions placed by any of its activities.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene to search. |
| `document` | \| [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) \| [`BaseActivityData`](https://github.com/foundryvtt/dnd5e/blob/master/module/data/activity/base-activity.mjs) | Item or activity that placed the regions. |

**Returns:** [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html)[]. Empty when none are found.

#### Example

```ts
const regions = regionUtils.getPlacedRegions(canvas.scene, item);
await documentUtils.deleteEmbeddedDocuments(canvas.scene, 'Region', regions.map(region => region.id));
```

***

### [getRegionMovementTokens()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/regionUtils.mjs#L187)

```ts
function getRegionMovementTokens(region: RegionDocument, locationData: object): object;
```

Sort the tokens on the region's scene by how this region's movement affected them. Tokens outside both before and
after are sampled every quarter grid space along the move, so a region swept over a token lands it in `through`.
Tokens without a placeable on the canvas are skipped.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region in its new position. |
| `locationData` | \{ `oldBottom`: `number`; `oldTop?`: `number`; `oldX`: `number`; `oldY`: `number`; \} | Where the region was before it moved. |
| `locationData.oldBottom` | `number` | Previous bottom elevation in scene units. |
| `locationData.oldTop?` | `number` | Previous top elevation in scene units. Unused: the vertical offset comes from `oldBottom`. |
| `locationData.oldX` | `number` | Previous anchor x in canvas pixels, from [getShapeAnchor](../wiki/regionUtils#getshapeanchor). |
| `locationData.oldY` | `number` | Previous anchor y in canvas pixels, from [getShapeAnchor](../wiki/regionUtils#getshapeanchor). |

**Returns:** `object`. Token documents grouped by what happened to them. A token the
                                                  region never touched is in no set.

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

#### Example

```ts
const {entered, exited} = regionUtils.getRegionMovementTokens(region, locationData);
```

***

### [getShapeAnchor()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/regionUtils.mjs#L162)

```ts
function getShapeAnchor(shape: object): Point;
```

The point a region shape is positioned from, used to measure how far it has moved. Polygons use their first point,
emanations use their base shape and other shapes use their `x` and `y`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `shape` | `object` | Region shape data. |

**Returns:** [`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html). Canvas pixels. `{x: 0, y: 0}` when no shape is given.

#### Example

```ts
const before = regionUtils.getShapeAnchor(region.shapes[0]);
```

***

### [hasOverlap()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/regionUtils.mjs#L131)

```ts
function hasOverlap(region: RegionDocument, otherRegion: RegionDocument): boolean;
```

Whether the two regions' shapes overlap on the canvas, using [intersection](../wiki/regionUtils#intersection). Elevation and levels are ignored.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to check. |
| `otherRegion` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to compare against. |

**Returns:** `boolean`

#### Example

```ts
const overlapping = canvas.scene.regions.filter(other => other !== region && regionUtils.hasOverlap(region, other));
```

***

### [intersection()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/lib/regionShapes.mjs#L204)

```ts
function intersection(region: RegionDocument, otherRegion: RegionDocument): object[][];
```

The area where two regions' shapes overlap on the canvas. Elevation and levels are ignored.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to check. |
| `otherRegion` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to compare against. |

**Returns:** `object`[][]. ClipperLib paths, with coordinates in canvas pixels multiplied
                                                       by 100. Empty when the regions don't overlap or either has no
                                                       shapes.

#### Example

```ts
const overlap = regionUtils.intersection(region, otherRegion);
if (!overlap.length) return;
```

***

### [isAntimagic()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/regionUtils.mjs#L604)

```ts
function isAntimagic(region: RegionDocument): boolean;
```

Whether this region is an area of antimagic, meaning it has an enabled `dnd5e.antimagic` behavior.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to check. |

**Returns:** `boolean`

#### Example

```ts
const fields = canvas.scene.regions.filter(region => regionUtils.isAntimagic(region));
```

***

### [isBetweenTokens()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/regionUtils.mjs#L77)

```ts
function isBetweenTokens(
   region: RegionDocument, 
   sourceToken: TokenDocument, 
   targetToken: TokenDocument
): boolean;
```

Whether the line between two tokens passes through this region, including a line that lies wholly inside it. The line
runs between the tokens' movement origins and accounts for their elevations. Returns false when the region is on
neither token's level.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to test against. |
| `sourceToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token the line starts from. |
| `targetToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token the line ends at. |

**Returns:** `boolean`

#### Example

```ts
const blocked = canvas.scene.regions.some(region => regionUtils.isObscured(region) && regionUtils.isBetweenTokens(region, token, target));
```

***

### [isMagical()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/regionUtils.mjs#L614)

```ts
function isMagical(region?: RegionDocument): boolean;
```

Whether this region comes from magic.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region?` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to check. |

**Returns:** `boolean`. False for regions without an activity.

#### Example

```ts
const magicalRegions = canvas.scene.regions.filter(region => regionUtils.isMagical(region));
```

***

### [isMagicalDarkness()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/regionUtils.mjs#L151)

```ts
function isMagicalDarkness(region: RegionDocument): boolean | undefined;
```

Whether this region counts as magical darkness, read from `cat.visibility.magicalDarkness`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to read the flag from. |

**Returns:** `boolean` \| `undefined`. Undefined when the region carries no visibility flag.

#### Example

```ts
if (regionUtils.isMagicalDarkness(region)) return;
```

***

### [isObscured()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/regionUtils.mjs#L141)

```ts
function isObscured(region: RegionDocument): boolean | undefined;
```

Whether this region is flagged as heavily obscured, read from `cat.visibility.obscured`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to read the flag from. |

**Returns:** `boolean` \| `undefined`. Undefined when the region carries no visibility flag.

#### Example

```ts
const obscured = canvas.scene.regions.filter(region => regionUtils.isObscured(region));
```

***

### [isSpellWard()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/regionUtils.mjs#L636)

```ts
function isSpellWard(region: RegionDocument): boolean;
```

Whether this region is a spell ward, meaning it carries a `cat.spellWard` flag.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to check. |

**Returns:** `boolean`

#### Example

```ts
const wards = canvas.scene.regions.filter(region => regionUtils.isSpellWard(region));
```

***

### [isSpellWarded()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/regionUtils.mjs#L650)

```ts
function isSpellWarded(
   token: TokenDocument, 
   item?: Item5e, 
   castLevel?: number, 
   sourceToken?: TokenDocument
): boolean;
```

Whether a spell ward region the token stands in blocks a spell. A ward blocks spells of its stored level or lower,
and only when the caster's token is outside it. Items that aren't spells return false.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token the spell would affect. |
| `item?` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item behind the effect. |
| `castLevel?` | `number` | Level the spell was cast at. Defaults to the spell's own level. |
| `sourceToken?` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | The caster's token. Without one the caster counts as outside every ward. |

**Returns:** `boolean`

#### Example

```ts
if (regionUtils.isSpellWarded(target, item, castLevel, token)) return;
```

***

### [isSuppressed()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/regionUtils.mjs#L626)

```ts
function isSuppressed(region: RegionDocument, token: TokenDocument): boolean;
```

Whether this region's magic is suppressed for a token.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to check. |
| `token` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token standing in the region. |

**Returns:** `boolean`

#### Example

```ts
if (regionUtils.isSuppressed(region, workflow.token.document)) return;
```

***

### [pathBand()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/lib/regionShapes.mjs#L59)

```ts
function pathBand(path: WallPath, thickness: number): object[];
```

Thicken a path into region polygon shapes, with `thickness / 2` on each side of the line. Paths given as `points` get
flat ends, and paths given as `segments` get square ends that extend past each endpoint.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `path` | `WallPath` | Path to thicken, in canvas pixels. |
| `thickness` | `number` | Total thickness in canvas pixels. |

**Returns:** `object`[]. Region shape data.

#### Example

```ts
const shapes = regionUtils.pathBand(path, distanceUtils.toPixels(canvas.scene, 5));
await documentUtils.update(region, {shapes});
```

***

### [pathSegments()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/lib/regionShapes.mjs#L71)

```ts
function pathSegments(path: WallPath): [Point, Point][];
```

The segments of a path as point pairs, including the closing segment of a closed path with more than two points. A
path given as `segments` returns them as they are.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `path` | `WallPath` | Path to split. |

**Returns:** \[[`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html), [`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html)\][]. Segments in canvas pixels.

#### Example

```ts
const segments = regionUtils.pathSegments({points: [{x: 0, y: 0}, {x: 100, y: 0}, {x: 100, y: 100}], closed: true});
segments.length; // 3
```

***

### [rayIntersectsRegion()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/regionUtils.mjs#L63)

```ts
function rayIntersectsRegion(region: RegionDocument, ray: object): boolean;
```

Whether a ray crosses this region's boundary. A ray that starts and ends inside the region without touching an edge
returns false. Elevation and levels are ignored.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to test against. |
| `ray` | \{ `A`: [`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html); `B`: [`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html); \} | Ray with start and end points. |
| `ray.A` | [`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html) | Start point in canvas pixels. |
| `ray.B` | [`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html) | End point in canvas pixels. |

**Returns:** `boolean`

#### Example

```ts
if (regionUtils.rayIntersectsRegion(region, {A: token.object.center, B: target.object.center})) return;
```

***

### [reshapePathRegion()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/regionUtils.mjs#L556)

```ts
function reshapePathRegion(region: RegionDocument, path: WallPath): Promise<void>;
```

Give a path region made by [createPathRegions](../wiki/regionUtils#createpathregions) a new path. Its shapes follow the new path at the stored
thickness, and its walls are deleted and rebuilt along it when it has any. A side region is not reshaped.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Path region to reshape. |
| `path` | `WallPath` | New path, in canvas pixels. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

#### Example

```ts
const path = await crosshairUtils.drawPath({token, maxRange: 120});
if (path) await regionUtils.reshapePathRegion(region, path);
```

***

### [spreadAroundCorners()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/regionUtils.mjs#L272)

```ts
function spreadAroundCorners(region: RegionDocument, options?: object): Promise<void>;
```

Reshape a circular region into polygons that spread around the corners of walls that block movement. Each corner the
area reaches starts a new circle with the radius left over. The region's restriction is turned off and the original
circle is stored for [getArea](../wiki/regionUtils#getarea). Regions attached to a token, regions that aren't circles and regions off the
viewed scene are left alone. When `area` is given for one of those, the region is reset to that circle instead.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `region` | [`RegionDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.RegionDocument.html) | Region to reshape. |
| `options?` | \{ `area?`: \{ `radius`: `number`; `x`: `number`; `y`: `number`; \}; `depth?`: `number`; \} | Additional options. |
| `options.area?` | \{ `radius`: `number`; `x`: `number`; `y`: `number`; \} | Circle to spread from instead of the region's own shape, such as when the area moves. |
| `options.area.radius` | `number` | Radius in canvas pixels. |
| `options.area.x` | `number` | Center x in canvas pixels. |
| `options.area.y` | `number` | Center y in canvas pixels. |
| `options.depth?` | `number` | How many corners the area may turn. Defaults to 2. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

#### Example

```ts
await regionUtils.spreadAroundCorners(region);
```

***

### [subtractShapes()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/lib/regionShapes.mjs#L166)

```ts
function subtractShapes(shapes: object[], cut: object[]): object[];
```

Cut one set of polygon shapes out of another. The result can include hole polygons.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `shapes` | `object`[] | Shapes to cut from, in canvas pixels. |
| `cut` | `object`[] | Shapes to remove, in canvas pixels. |

**Returns:** `object`[]. Region shape data. Empty when nothing is left.

#### Example

```ts
const shapes = regionUtils.subtractShapes(region.shapes, regionUtils.pathBand(path, 50));
await documentUtils.update(region, {shapes});
```

***

### [tokensOnPath()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/regionUtils.mjs#L328)

```ts
function tokensOnPath(
   scene: Scene, 
   path: WallPath, 
   options?: object
): Token[];
```

Tokens on a scene whose footprint a path's line crosses or lies inside. The footprint is shrunk by 1 px on each side,
so a path along a token's edge does not count. Only tokens with an actor and a placeable on the canvas are checked.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scene` | [`Scene`](https://foundryvtt.com/api/v14/classes/foundry.documents.Scene.html) | Scene to search. |
| `path` | `WallPath` | Path to test, in canvas pixels. |
| `options?` | \{ `visibleOnly?`: `boolean`; \} | Additional options. |
| `options.visibleOnly?` | `boolean` | Only tokens the current user can see. |

**Returns:** [`Token`](https://foundryvtt.com/api/v14/classes/foundry.canvas.placeables.Token.html)[]. Token placeables, not documents.

#### Example

```ts
const path = await crosshairUtils.drawPath({token, maxRange: 120});
const crossed = regionUtils.tokensOnPath(canvas.scene, path, {visibleOnly: true});
```

***

### [trimPath()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/lib/regionShapes.mjs#L177)

```ts
function trimPath(points: Point[], length: number): Point[];
```

Shorten a connected path by a length, removing it from the end. The input array is not changed.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `points` | [`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html)[] | Path points in canvas pixels. |
| `length` | `number` | Length to remove in canvas pixels. |

**Returns:** [`Point`](https://foundryvtt.com/api/v14/interfaces/foundry.types.Point.html)[]. Remaining points. Empty when less than one segment is left.

#### Example

```ts
regionUtils.trimPath([{x: 0, y: 0}, {x: 100, y: 0}], 40); // [{x: 0, y: 0}, {x: 60, y: 0}]
```
