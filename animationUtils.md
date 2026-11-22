[CAT API](../wiki/API) / animationUtils

# animationUtils

```ts
animationUtils: object;
```

Defined in: [utilities/animationUtils.mjs:206](https://github.com/chrisk123999/covens-automation-toolkit/blob/b96e82c169680c47c571cf795576d64f3754b08e/scripts/utilities/animationUtils.mjs#L206)

## Type Declaration

### aseCheck

```ts
aseCheck: () => boolean;
```

Whether Animated Spell Effects: Cartoon is active.

#### Returns

`boolean`

### buildColorOptions

```ts
buildColorOptions: (colorMap: Record<string, string>, options?: object) => Record<string, object>;
```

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

### colorMatrix

```ts
colorMatrix: (animation: string, color: string) => object;
```

Colour matrix filter values recolouring an animation, or the default matrix if either key is unknown.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `animation` | `string` | A key of ColorMatrix.animations. |
| `color` | `string` | A key of ColorMatrix.colors. |

#### Returns

`object`

### deferredToAABLFX

```ts
deferredToAABLFX: (item?: any) => boolean;
```

Whether CAT Animations defers to AA/BLFX for this item.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item?` | `any` | The item to check. |

#### Returns

`boolean`

### getAnimation

```ts
getAnimation: (reference: object, options?: object) => object | undefined;
```

Look up a registered animation, treating 'none' as unset.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `reference` | \{ `identifier`: `string`; `source`: `string`; \} | Animation selection. |
| `reference.identifier` | `string` | Animation identifier. |
| `reference.source` | `string` | Module that registered the animation. |
| `options?` | \{ `item?`: `any`; \} | - |
| `options.item?` | `any` | Item the animation belongs to, skipped when CAT Animations defers to AA/BLFX for it. |

#### Returns

`object` \| `undefined`

### getCredits

```ts
getCredits: (author?: string) => object;
```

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

### getModuleAnimationNotices

```ts
getModuleAnimationNotices: (item: Item5e) => string[];
```

Notices for AA/BLFX animations that still play alongside the item's CAT animation.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | The item to check. |

#### Returns

`string`[]

### hasAutomatedAnimation

```ts
hasAutomatedAnimation: (item: Item5e) => boolean;
```

Whether Automated Animations would animate the item, from its own flags or its Automatic Recognition menus.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | The item to check. |

#### Returns

`boolean`

### hasBossLootAnimation

```ts
hasBossLootAnimation: (item: Item5e) => boolean;
```

Whether an active Boss Loot FX module has an animation macro assigned to the item.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | The item to check. |

#### Returns

`boolean`

### jb2aCheck

```ts
jb2aCheck: () => false | "patreon" | "free";
```

Which JB2A module is active, preferring patreon.

#### Returns

`false` \| `"patreon"` \| `"free"`

### meetsRequirement

```ts
meetsRequirement: (requirement: string) => boolean;
```

Whether an animation requirement is met: a known asset tier or an active module.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `requirement` | `string` | Requirement key or module id. |

#### Returns

`boolean`

### preloadAnimations

```ts
preloadAnimations: (animations: string[], options?: object) => Promise<boolean>;
```

Preload animation files for all clients.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `animations` | `string`[] | Sequencer database paths to preload. |
| `options?` | \{ `showProgressBar?`: `boolean`; \} | Additional options. |
| `options.showProgressBar?` | `boolean` | Show Sequencer’s preload progress bar. |

#### Returns

`Promise`\<`boolean`\>

### sequencerCheck

```ts
sequencerCheck: () => boolean;
```

Whether animations can play, warning once per session when Sequencer is missing or outdated.

#### Returns

`boolean`

### simpleAttack

```ts
simpleAttack: (sourceToken: TokenDocument, targetToken: TokenDocument, animation: string, options?: object) => void;
```

Play a ranged attack effect stretched from one token to another.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `sourceToken` | `TokenDocument` | Token making the attack. |
| `targetToken` | `TokenDocument` | Token being attacked. |
| `animation` | `string` | Sequencer database path or file path. |
| `options?` | \{ `missed?`: `boolean`; `sound?`: `string`; \} | Additional options. |
| `options.missed?` | `boolean` | Play the miss variant. |
| `options.sound?` | `string` | Sound file played with the animation. |

#### Returns

`void`
