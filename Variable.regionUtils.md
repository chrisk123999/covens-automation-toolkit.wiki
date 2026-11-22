[CAT API](../wiki/API) / regionUtils

# regionUtils

> **regionUtils**: `object`

Defined in: [utilities/regionUtils.mjs:533](https://github.com/chrisk123999/covens-automation-toolkit/blob/fbc6e7f2e5c21b30bf216b1f7e4576964aa68d51/scripts/utilities/regionUtils.mjs#L533)

## Type Declaration

### addRegionTimer

> **addRegionTimer**: (`activity`, `region`, `rounds?`) => `Promise`\<`any`\>

Remove a region after a number of rounds, by tying it to a timer effect on the activity's actor.

#### Parameters

##### activity

`Activity`

Activity that placed the region; names the timer and owns it.

##### region

`RegionDocument`

Region to remove.

##### rounds?

`number` = `...`

Rounds before removal, ending at the end of the actor's turn. Defaults to the activity's duration.

#### Returns

`Promise`\<`any`\>

The timer effect.

### addWallPanels

> **addWallPanels**: (`region`, `options`) => `Promise`\<`TokenDocument`[]\>

Give each wall segment of a path region a panel token, so the panels can be attacked and destroyed one at a time.
Flat panels made by createPathRegions get one too. When a panel token drops to 0 hit points, its wall segment or flat region is removed, the region shrinks to the remaining panels and the region's `panelBroken` pass runs.

#### Parameters

##### region

`RegionDocument`

Path region made by createPathRegions with walls.

##### options?

Additional options.

###### owner

`Actor5e`

Actor the panels belong to, usually the caster.

###### parent?

`any`

Document the panels depend on, such as a concentration effect.

###### sourceActor

`Actor5e`

Actor each panel token is copied from.

###### sourceDocument?

`any`

Item or activity that made the wall.

###### updates?

`object` = `{}`

Merged over each panel actor's data, such as hit points, armor class and damage traits.

#### Returns

`Promise`\<`TokenDocument`[]\>

### breakWallPanel

> **breakWallPanel**: (`actor`) => `Promise`\<`void`\>

Remove a destroyed wall panel: its wall segment or flat region and its token go, the region shrinks to the remaining panels and its `panelBroken` pass runs.

#### Parameters

##### actor

`Actor5e`

Panel actor at 0 hit points.

#### Returns

`Promise`\<`void`\>

### containsPoint

> **containsPoint**: (`shapes`, `point`) => `boolean` = `regionShapes.containsPoint`

Whether a point lies in polygon shapes, counting points on an edge as inside and honouring holes.

#### Parameters

##### shapes

`object`[]

Shapes from pathBand or sideBand, or region polygon shape data.

##### point

Point in canvas pixels.

###### x

`number`

###### y

`number`

#### Returns

`boolean`

### createPathRegions

> **createPathRegions**: (`scene`, `path`, `options`) => `Promise`\<\{ `flats?`: `RegionDocument`[]; `region?`: `any`; `side?`: `any`; \}\>

Create a region along a path, with optional side region and walls. Everything else is deleted with the path region.

#### Parameters

##### scene

`Scene`

Scene to create on.

##### path

`any`

Result of `crosshairUtils.drawPath`.

##### options?

Additional options.

###### height?

`number`

Path and side region height in feet.

###### push?

`boolean`

Push creatures out of the path.

###### regionData?

`object` = `{}`

Path region data, without shapes.

###### sectionLength?

`number`

Maximum wall section length in feet.

###### sideData?

`object`

Side region data, without shapes. Omit for no side region.

###### sideDepth?

`number`

Side region depth in feet.

###### thickness

`number`

Path thickness in feet.

###### walls?

`object` \| `"opaque"` \| `"solid"` \| `"clear"`

Wall data without coordinates, or a preset. `opaque` blocks sight, `clear` blocks movement, `solid` blocks both.

#### Returns

`Promise`\<\{ `flats?`: `RegionDocument`[]; `region?`: `any`; `side?`: `any`; \}\>

`flats` has one surface region per flat panel.

### createRegionLight

> **createRegionLight**: (`region`, `config?`) => `Promise`\<`any`\>

Place a light at a region's center that is deleted with the region.

#### Parameters

##### region

`RegionDocument`

Region the light belongs to.

##### config?

Light config, with radii in feet.

###### bright?

`number`

Bright radius in feet.

###### dim?

`number`

Dim radius in feet. Defaults to the region's radius.

#### Returns

`Promise`\<`any`\>

### deletePathWalls

> **deletePathWalls**: (`region`) => `Promise`\<`void`\>

Delete the Wall documents createPathRegions made for a region.

#### Parameters

##### region

`RegionDocument`

Path region being deleted.

#### Returns

`Promise`\<`void`\>

### getActivity

> **getActivity**: (`region`) => `any`

The activity that placed this region.

#### Parameters

##### region

`RegionDocument`

Region to resolve the origin of.

#### Returns

`any`

Undefined when the region was not placed by an activity.

### getArea

> **getArea**: (`region`) => `object`

The circle this region covers.

#### Parameters

##### region

`RegionDocument`

Region to read.

#### Returns

`object`

Pixel values.

##### radius

> **radius**: `number`

##### x

> **x**: `number`

##### y

> **y**: `number`

### getCastData

> **getCastData**: (`region`) => \{ `baseLevel`: `number`; `castLevel`: `number`; `saveDC`: `number`; \} \| `undefined`

Cast data stamped on this region when it was placed.

#### Parameters

##### region

`RegionDocument`

Region to read the flag from.

#### Returns

\{ `baseLevel`: `number`; `castLevel`: `number`; `saveDC`: `number`; \} \| `undefined`

Undefined when nothing was stamped.

### getIntersections

> **getIntersections**: (`region`, `A`, `B`, `boolOnly?`) => `boolean` \| `object`[]

Every point where the segment AB crosses this region's boundary.

#### Parameters

##### region

`RegionDocument`

Region to test against.

##### A

Start of the segment, in canvas pixels.

###### x

`number`

###### y

`number`

##### B

End of the segment, in canvas pixels.

###### x

`number`

###### y

`number`

##### boolOnly?

`boolean` = `false`

Stop at the first crossing and return a boolean instead.

#### Returns

`boolean` \| `object`[]

Intersection points, or whether any exists.

### getPlacedRegions

> **getPlacedRegions**: (`scene`, `document`) => `RegionDocument`[]

Regions on the scene placed by this item or activity, oldest first.

#### Parameters

##### scene

`Scene`

Scene to search.

##### document

`any`

Item or activity that placed the regions.

#### Returns

`RegionDocument`[]

### getRegionMovementTokens

> **getRegionMovementTokens**: (`region`, `locationData`) => `object`

Sort every token on the scene by how this region's movement affected it, sampling along the path so a region swept over a token still counts.

#### Parameters

##### region

`RegionDocument`

Region in its new position.

##### locationData

Where the region was before it moved.

###### oldBottom

`number`

###### oldTop

`number`

###### oldX

`number`

###### oldY

`number`

#### Returns

`object`

Token documents grouped by what happened to them.

##### entered

> **entered**: `Set`

##### exited

> **exited**: `Set`

##### stayed

> **stayed**: `Set`

##### through

> **through**: `Set`

### getShapeAnchor

> **getShapeAnchor**: (`shape`) => `object`

The point a region shape is positioned from, used to measure how far it has moved.

#### Parameters

##### shape

`object`

Region shape data. An emanation resolves to its base shape.

#### Returns

`object`

Canvas pixels, defaulting to the origin.

##### x

> **x**: `number`

##### y

> **y**: `number`

### hasOverlap

> **hasOverlap**: (`region`, `otherRegion`) => `boolean`

True when the two regions overlap.

#### Parameters

##### region

`RegionDocument`

##### otherRegion

`RegionDocument`

#### Returns

`boolean`

### intersection

> **intersection**: (`region`, `otherRegion`) => `object`[] = `regionShapes.intersection`

Returns a path for the overlapping area of both regions.

#### Parameters

##### region

`RegionDocument`

##### otherRegion

`RegionDocument`

#### Returns

`object`[]

### isBetweenTokens

> **isBetweenTokens**: (`region`, `sourceToken`, `targetToken`) => `boolean`

Whether the line between two tokens crosses this region.

#### Parameters

##### region

`RegionDocument`

Region to test against.

##### sourceToken

`TokenDocument`

Token the line starts from.

##### targetToken

`TokenDocument`

Token the line ends at.

#### Returns

`boolean`

### isMagicalDarkness

> **isMagicalDarkness**: (`region`) => `boolean` \| `undefined`

Whether this region counts as magical darkness.

#### Parameters

##### region

`RegionDocument`

Region to read the flag from.

#### Returns

`boolean` \| `undefined`

Undefined when the region carries no visibility flag.

### isObscured

> **isObscured**: (`region`) => `boolean` \| `undefined`

Whether this region blocks sight of the creatures inside it.

#### Parameters

##### region

`RegionDocument`

Region to read the flag from.

#### Returns

`boolean` \| `undefined`

Undefined when the region carries no visibility flag.

### isSpellWard

> **isSpellWard**: (`region`) => `boolean`

Whether this region is a spell ward.

#### Parameters

##### region

`RegionDocument`

Region to check.

#### Returns

`boolean`

### isSpellWarded

> **isSpellWarded**: (`token`, `item?`, `castLevel?`, `sourceToken?`) => `boolean`

Whether a ward region the token stands in blocks a spell cast from outside it.

#### Parameters

##### token

`TokenDocument`

Token the spell would affect.

##### item?

`any`

Item behind the effect.

##### castLevel?

`number`

Level the spell was cast at.

##### sourceToken?

`any`

The caster's token.

#### Returns

`boolean`

### pathBand

> **pathBand**: (`path`, `thickness`) => `object`[] = `regionShapes.pathBand`

Thicken a path into region polygon shapes.

#### Parameters

##### path

`WallPath`

Path to thicken.

##### thickness

`number`

Total thickness in canvas pixels.

#### Returns

`object`[]

### pathSegments

> **pathSegments**: (`path`) => \[\{ `x`: `number`; `y`: `number`; \}, \{ `x`: `number`; `y`: `number`; \}\][] = `regionShapes.pathSegments`

The segments of a path as point pairs, including the closing segment of a closed path.

#### Parameters

##### path

`WallPath`

Path to split.

#### Returns

\[\{ `x`: `number`; `y`: `number`; \}, \{ `x`: `number`; `y`: `number`; \}\][]

### rayIntersectsRegion

> **rayIntersectsRegion**: (`region`, `ray`) => `boolean`

Whether a ray crosses this region's boundary.

#### Parameters

##### region

`RegionDocument`

Region to test against.

##### ray

Ray with start and end points.

###### A

\{ `x`: `number`; `y`: `number`; \}

###### A.x

`number`

###### A.y

`number`

###### B

\{ `x`: `number`; `y`: `number`; \}

###### B.x

`number`

###### B.y

`number`

#### Returns

`boolean`

### reshapePathRegion

> **reshapePathRegion**: (`region`, `path`) => `Promise`\<`void`\>

Give a path region made by createPathRegions a new path: its shapes follow the new path and its Wall documents are rebuilt along it.

#### Parameters

##### region

`RegionDocument`

Path region to reshape.

##### path

`WallPath`

New path.

#### Returns

`Promise`\<`void`\>

### spreadAroundCorners

> **spreadAroundCorners**: (`region`, `options?`) => `Promise`\<`void`\>

Reshape a circular region so it spreads around wall corners. Token-attached regions are skipped.

#### Parameters

##### region

`RegionDocument`

Region to reshape.

##### options?

Additional options.

###### area?

\{ `radius`: `number`; `x`: `number`; `y`: `number`; \}

Circle to spread from instead of the region's own shape, such as when the area moves.

###### area.radius

`number`

###### area.x

`number`

###### area.y

`number`

###### depth?

`number` = `2`

How many corners the area may turn.

#### Returns

`Promise`\<`void`\>

### subtractShapes

> **subtractShapes**: (`shapes`, `cut`) => `object`[] = `regionShapes.subtractShapes`

Cut one set of polygon shapes out of another.

#### Parameters

##### shapes

`object`[]

Shapes to cut from.

##### cut

`object`[]

Shapes to remove.

#### Returns

`object`[]

### tokensOnPath

> **tokensOnPath**: (`scene`, `path`, `options?`) => `Token`[]

Tokens on a scene whose footprint a path crosses or touches.

#### Parameters

##### scene

`Scene`

Scene to search.

##### path

`WallPath`

Path to test.

##### options?

Additional options.

###### visibleOnly?

`boolean` = `false`

Only tokens the current user can see.

#### Returns

`Token`[]

### trimPath

> **trimPath**: (`points`, `length`) => `object`[] = `regionShapes.trimPath`

Shorten a connected path by a length, removing it from the end.

#### Parameters

##### points

`object`[]

Path points in canvas pixels.

##### length

`number`

Length to remove in canvas pixels.

#### Returns

`object`[]

Remaining points; fewer than two when nothing is left.
