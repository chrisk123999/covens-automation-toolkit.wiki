[CAT API](../wiki/API) / animationUtils

# animationUtils

Animation lookups, Sequencer helpers and animation module checks.

## Functions

### aseCheck()

```ts
function aseCheck(): boolean;
```

Defined in: [utilities/animationUtils.mjs:141](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/animationUtils.mjs#L141)

Whether Animated Spell Effects: Cartoon is active.

#### Returns

`boolean`

***

### buildColorOptions()

```ts
function buildColorOptions(colorMap: Record<string, string>, options?: object): Record<string, object>;
```

Defined in: [utilities/animationUtils.mjs:89](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/animationUtils.mjs#L89)

Build animation config colour options, gating non-free colours behind requirements.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `colorMap` | `Record`\<`string`, `string`\> | Colour keys mapped to their labels. |
| `options?` | \{ `cycle?`: `boolean`; `freeColors?`: `string`[]; `labelPrefix?`: `string`; `random?`: `boolean`; `requirements?`: `string`[]; \} | Additional options. |
| `options.cycle?` | `boolean` | Offer a cycling colour option. |
| `options.freeColors?` | `string`[] | Colours offered without requirements. |
| `options.labelPrefix?` | `string` | Localization prefix the colour labels are appended to. |
| `options.random?` | `boolean` | Offer a random colour option. |
| `options.requirements?` | `string`[] | Modules required by the gated colours. |

#### Returns

`Record`\<`string`, `object`\>

***

### colorMatrix()

```ts
function colorMatrix(animation: string, color: string): object;
```

Defined in: [utilities/animationUtils.mjs:151](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/animationUtils.mjs#L151)

Colour matrix filter values recolouring an animation, or the default matrix if either key is unknown.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `animation` | `string` | A key of ColorMatrix.animations. |
| `color` | `string` | A key of ColorMatrix.colors. |

#### Returns

`object`

***

### deferredToAABLFX()

```ts
function deferredToAABLFX(item?: Item5e): boolean;
```

Defined in: [utilities/animationUtils.mjs:193](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/animationUtils.mjs#L193)

Whether CAT Animations defers to AA/BLFX for this item.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item?` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | The item to check. |

#### Returns

`boolean`

***

### getAnimation()

```ts
function getAnimation(reference: object, options?: object): object | undefined;
```

Defined in: [utilities/animationUtils.mjs:25](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/animationUtils.mjs#L25)

Look up a registered animation, treating 'none' as unset.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `reference` | \{ `identifier`: `string`; `source`: `string`; \} | Animation selection. |
| `reference.identifier` | `string` | Animation identifier. |
| `reference.source` | `string` | Module that registered the animation. |
| `options?` | \{ `item?`: [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs); \} | Additional options. |
| `options.item?` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item the animation belongs to, skipped when CAT Animations defers to AA/BLFX for it. |

#### Returns

`object` \| `undefined`

***

### getCredits()

```ts
function getCredits(author?: string): object;
```

Defined in: [utilities/animationUtils.mjs:104](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/animationUtils.mjs#L104)

Credit details for an animation's author.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `author?` | `string` | Author key, such as 'eskie'. |

#### Returns

`object`

The Coven when the author is missing or unknown.

##### discord?

```ts
discord?: string;
```

##### name

```ts
name: string;
```

##### patreon?

```ts
patreon?: string;
```

***

### getModuleAnimationNotices()

```ts
function getModuleAnimationNotices(item: Item5e): string[];
```

Defined in: [utilities/animationUtils.mjs:202](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/animationUtils.mjs#L202)

Notices for AA/BLFX animations that still play alongside the item's CAT animation.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | The item to check. |

#### Returns

`string`[]

***

### hasAutomatedAnimation()

```ts
function hasAutomatedAnimation(item: Item5e): boolean;
```

Defined in: [utilities/animationUtils.mjs:166](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/animationUtils.mjs#L166)

Whether Automated Animations would animate the item, from its own flags or its Automatic Recognition menus.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | The item to check. |

#### Returns

`boolean`

***

### hasBossLootAnimation()

```ts
function hasBossLootAnimation(item: Item5e): boolean;
```

Defined in: [utilities/animationUtils.mjs:185](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/animationUtils.mjs#L185)

Whether an active Boss Loot FX module has an animation macro assigned to the item.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | The item to check. |

#### Returns

`boolean`

***

### jb2aCheck()

```ts
function jb2aCheck(): false | "patreon" | "free";
```

Defined in: [utilities/animationUtils.mjs:130](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/animationUtils.mjs#L130)

Which JB2A module is active, preferring patreon.

#### Returns

`false` \| `"patreon"` \| `"free"`

***

### meetsRequirement()

```ts
function meetsRequirement(requirement: string): boolean;
```

Defined in: [utilities/animationUtils.mjs:41](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/animationUtils.mjs#L41)

Whether an animation requirement is met: a known asset tier or an active module.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `requirement` | `string` | Requirement key or module id. |

#### Returns

`boolean`

***

### preloadAnimations()

```ts
function preloadAnimations(animations: string[], options?: object): Promise<boolean>;
```

Defined in: [utilities/animationUtils.mjs:51](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/animationUtils.mjs#L51)

Preload animation files for all clients.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `animations` | `string`[] | Sequencer database paths to preload. |
| `options?` | \{ `showProgressBar?`: `boolean`; \} | Additional options. |
| `options.showProgressBar?` | `boolean` | Show Sequencer’s preload progress bar. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean`\>

***

### sequencerCheck()

```ts
function sequencerCheck(): boolean;
```

Defined in: [utilities/animationUtils.mjs:115](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/animationUtils.mjs#L115)

Whether animations can play, warning once per session when Sequencer is missing or outdated.

#### Returns

`boolean`

***

### simpleAttack()

```ts
function simpleAttack(
   sourceToken: TokenDocument, 
   targetToken: TokenDocument, 
   animation: string, 
   options?: object
): void;
```

Defined in: [utilities/animationUtils.mjs:63](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/animationUtils.mjs#L63)

Play a ranged attack effect stretched from one token to another.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `sourceToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token making the attack. |
| `targetToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token being attacked. |
| `animation` | `string` | Sequencer database path or file path. |
| `options?` | \{ `missed?`: `boolean`; `sound?`: `string`; \} | Additional options. |
| `options.missed?` | `boolean` | Play the miss variant. |
| `options.sound?` | `string` | Sound file played with the animation. |

#### Returns

`void`
