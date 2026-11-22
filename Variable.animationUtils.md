[CAT API](../wiki/API) / animationUtils

# animationUtils

> **animationUtils**: `object`

Defined in: [utilities/animationUtils.mjs:206](https://github.com/chrisk123999/covens-automation-toolkit/blob/fbc6e7f2e5c21b30bf216b1f7e4576964aa68d51/scripts/utilities/animationUtils.mjs#L206)

## Type Declaration

### aseCheck

> **aseCheck**: () => `boolean`

Whether Animated Spell Effects: Cartoon is active.

#### Returns

`boolean`

### buildColorOptions

> **buildColorOptions**: (`colorMap`, `options?`) => `Record`\<`string`, `object`\>

Build animation config colour options, gating non-free colours behind requirements.

#### Parameters

##### colorMap

`Record`\<`string`, `string`\>

Colour keys mapped to their labels.

##### options?

Additional options.

###### cycle?

`boolean`

Offer a cycling colour option.

###### freeColors?

`string`[] = `[]`

Colours offered without requirements.

###### labelPrefix?

`string` = `''`

Localization prefix the colour labels are appended to.

###### random?

`boolean`

Offer a random colour option.

###### requirements?

`string`[] = `[]`

Modules required by the gated colours.

#### Returns

`Record`\<`string`, `object`\>

### colorMatrix

> **colorMatrix**: (`animation`, `color`) => `object`

Colour matrix filter values recolouring an animation, or the default matrix if either key is unknown.

#### Parameters

##### animation

`string`

A key of ColorMatrix.animations.

##### color

`string`

A key of ColorMatrix.colors.

#### Returns

`object`

### deferredToAABLFX

> **deferredToAABLFX**: (`item?`) => `boolean`

Whether CAT Animations defers to AA/BLFX for this item.

#### Parameters

##### item?

`any`

The item to check.

#### Returns

`boolean`

### getAnimation

> **getAnimation**: (`reference`, `options?`) => `object` \| `undefined`

Look up a registered animation, treating 'none' as unset.

#### Parameters

##### reference

Animation selection.

###### identifier

`string`

Animation identifier.

###### source

`string`

Module that registered the animation.

##### options?

###### item?

`any`

Item the animation belongs to, skipped when CAT Animations defers to AA/BLFX for it.

#### Returns

`object` \| `undefined`

### getCredits

> **getCredits**: (`author?`) => `object`

Credit details for an animation's author.

#### Parameters

##### author?

`string`

Author key, such as 'eskie'.

#### Returns

`object`

The Coven when the author is missing or unknown.

##### discord?

> `optional` **discord?**: `string`

##### name

> **name**: `string`

##### patreon?

> `optional` **patreon?**: `string`

### getModuleAnimationNotices

> **getModuleAnimationNotices**: (`item`) => `string`[]

Notices for AA/BLFX animations that still play alongside the item's CAT animation.

#### Parameters

##### item

`Item5e`

The item to check.

#### Returns

`string`[]

### hasAutomatedAnimation

> **hasAutomatedAnimation**: (`item`) => `boolean`

Whether Automated Animations would animate the item, from its own flags or its Automatic Recognition menus.

#### Parameters

##### item

`Item5e`

The item to check.

#### Returns

`boolean`

### hasBossLootAnimation

> **hasBossLootAnimation**: (`item`) => `boolean`

Whether an active Boss Loot FX module has an animation macro assigned to the item.

#### Parameters

##### item

`Item5e`

The item to check.

#### Returns

`boolean`

### jb2aCheck

> **jb2aCheck**: () => `false` \| `"patreon"` \| `"free"`

Which JB2A module is active, preferring patreon.

#### Returns

`false` \| `"patreon"` \| `"free"`

### meetsRequirement

> **meetsRequirement**: (`requirement`) => `boolean`

Whether an animation requirement is met: a known asset tier or an active module.

#### Parameters

##### requirement

`string`

Requirement key or module id.

#### Returns

`boolean`

### preloadAnimations

> **preloadAnimations**: (`animations`, `options?`) => `Promise`\<`boolean`\>

Preload animation files for all clients.

#### Parameters

##### animations

`string`[]

Sequencer database paths to preload.

##### options?

Additional options.

###### showProgressBar?

`boolean`

Show Sequencer’s preload progress bar.

#### Returns

`Promise`\<`boolean`\>

### sequencerCheck

> **sequencerCheck**: () => `boolean`

Whether animations can play, warning once per session when Sequencer is missing or outdated.

#### Returns

`boolean`

### simpleAttack

> **simpleAttack**: (`sourceToken`, `targetToken`, `animation`, `options?`) => `void`

Play a ranged attack effect stretched from one token to another.

#### Parameters

##### sourceToken

`TokenDocument`

Token making the attack.

##### targetToken

`TokenDocument`

Token being attacked.

##### animation

`string`

Sequencer database path or file path.

##### options?

Additional options.

###### missed?

`boolean` = `false`

Play the miss variant.

###### sound?

`string`

Sound file played with the animation.

#### Returns

`void`
