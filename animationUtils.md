[CAT API](../wiki/API) / animationUtils

# animationUtils

Registered animation lookups, simple Sequencer effects and checks for animation modules. Covers Sequencer, JB2A,
Animated Spell Effects: Cartoon, AA and BLFX.

## Functions

### [aseCheck()](https://github.com/chrisk123999/covens-automation-toolkit/blob/3a180b91859e9cf47f5b42d0184d738a47097850/scripts/utilities/animationUtils.mjs#L172)

```ts
function aseCheck(): boolean;
```

Whether Animated Spell Effects: Cartoon is active.

**Returns:** `boolean`

#### Example

```ts
if (!animationUtils.aseCheck()) return;
```

***

### [buildColorOptions()](https://github.com/chrisk123999/covens-automation-toolkit/blob/3a180b91859e9cf47f5b42d0184d738a47097850/scripts/utilities/animationUtils.mjs#L110)

```ts
function buildColorOptions(colorMap: Record<string, string>, options?: object): Record<string, object>;
```

Build the choices for an animation's color config. Colors not in `freeColors` carry `requirements`, as do the
optional random and cycle choices.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `colorMap` | `Record`\<`string`, `string`\> | Color keys mapped to their labels. |
| `options?` | \{ `cycle?`: `boolean`; `freeColors?`: `string`[]; `labelPrefix?`: `string`; `random?`: `boolean`; `requirements?`: `string`[]; \} | Additional options. |
| `options.cycle?` | `boolean` | Add a `cycle` choice. |
| `options.freeColors?` | `string`[] | Colors offered without requirements. |
| `options.labelPrefix?` | `string` | Prefix added to every label, such as a localization key path. |
| `options.random?` | `boolean` | Add a `random` choice. |
| `options.requirements?` | `string`[] | Requirements attached to the gated choices. |

**Returns:** `Record`\<`string`, `object`\>. Choices keyed by color, each with a `label` and, when gated,
                                          `requirements`.

#### Example

```ts
const options = animationUtils.buildColorOptions({orange: 'Orange', blue: 'Blue'}, {freeColors: ['orange'], random: true, requirements: ['jb2a_patreon']});
// {orange: {label: 'Orange'}, blue: {label: 'Blue', requirements: ['jb2a_patreon']}, random: {label: 'Random', requirements: ['jb2a_patreon']}}
```

***

### [colorMatrix()](https://github.com/chrisk123999/covens-automation-toolkit/blob/3a180b91859e9cf47f5b42d0184d738a47097850/scripts/utilities/animationUtils.mjs#L186)

```ts
function colorMatrix(animation: string, color: string): object;
```

Color matrix filter values that recolor a known animation to a known color. Returns the default matrix when either
key is unknown.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `animation` | `string` | A key of `ColorMatrix.animations`. |
| `color` | `string` | A key of `ColorMatrix.colors`: a spell school abbreviation such as `evo`, or a damage type. |

**Returns:** `object`

##### brightness

```ts
brightness: number;
```

##### hue

```ts
hue: number;
```

##### saturate

```ts
saturate: number;
```

#### Example

```ts
const matrix = animationUtils.colorMatrix('jb2a.impact.010.orange', 'cold');
new Sequence().effect().file('jb2a.impact.010.orange').atLocation(token).filter('ColorMatrix', matrix).play();
```

***

### [deferredToAABLFX()](https://github.com/chrisk123999/covens-automation-toolkit/blob/3a180b91859e9cf47f5b42d0184d738a47097850/scripts/utilities/animationUtils.mjs#L235)

```ts
function deferredToAABLFX(item?: Item5e): boolean;
```

Whether CAT Animations skips the item so AA or BLFX can animate it instead. Only true when the Animation Priority
setting is `module` and AA or BLFX has an animation for the item.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item?` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to check. False when missing or not an item. |

**Returns:** `boolean`

#### Example

```ts
if (animationUtils.deferredToAABLFX(workflow.item)) return;
```

***

### [getAnimation()](https://github.com/chrisk123999/covens-automation-toolkit/blob/3a180b91859e9cf47f5b42d0184d738a47097850/scripts/utilities/animationUtils.mjs#L31)

```ts
function getAnimation(reference: object, options?: object): object | undefined;
```

Look up a registered animation from a config selection. Returns undefined when the selection is empty or `none`,
[sequencerCheck](../wiki/animationUtils#sequencercheck) fails, or CAT Animations defers to AA/BLFX for the item. Also returns undefined, with a
warning, when a requirement of the animation is not met.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `reference` | \{ `identifier`: `string`; `source`: `string`; \} | Animation selection, as stored in config. |
| `reference.identifier` | `string` | Animation identifier. |
| `reference.source` | `string` | Module that registered the animation. |
| `options?` | \{ `item?`: [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs); \} | Additional options. |
| `options.item?` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item the animation plays for, checked with [deferredToAABLFX](../wiki/animationUtils#deferredtoaablfx). |

**Returns:** `object` \| `undefined`. The registered animation.

#### Example

```ts
const animation = animationUtils.getAnimation(automationUtils.getConfigValue(item, 'animation'), {item});
if (animation?.macros?.play) await animation.macros.play(token.document, target);
```

***

### [getCredits()](https://github.com/chrisk123999/covens-automation-toolkit/blob/3a180b91859e9cf47f5b42d0184d738a47097850/scripts/utilities/animationUtils.mjs#L128)

```ts
function getCredits(author?: string): object;
```

Credit details for an animation author. Known authors are `eskie` and `tyler`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `author?` | `string` | Author key. |

**Returns:** `object`. `{name: 'The Coven'}` when the author is missing or unknown.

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

#### Example

```ts
animationUtils.getCredits('eskie').name; // 'Eskie'
```

***

### [getModuleAnimationNotices()](https://github.com/chrisk123999/covens-automation-toolkit/blob/3a180b91859e9cf47f5b42d0184d738a47097850/scripts/utilities/animationUtils.mjs#L247)

```ts
function getModuleAnimationNotices(item: Item5e): string[];
```

Localized notices for AA or BLFX animations that still play alongside the item's CAT animation. AA is only reported
when the Animation Priority setting is `both`. Returns an empty array when the setting is `module` or `off`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to check. |

**Returns:** `string`[]

#### Example

```ts
const notices = animationUtils.getModuleAnimationNotices(item);
```

***

### [hasAutomatedAnimation()](https://github.com/chrisk123999/covens-automation-toolkit/blob/3a180b91859e9cf47f5b42d0184d738a47097850/scripts/utilities/animationUtils.mjs#L203)

```ts
function hasAutomatedAnimation(item: Item5e): boolean;
```

Whether AA would animate the item. Checks the item's own AA flags first, then the Automatic Recognition menus matched
against the item name. False when AA is inactive.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to check. |

**Returns:** `boolean`

#### Example

```ts
if (animationUtils.hasAutomatedAnimation(item)) return;
```

***

### [hasBossLootAnimation()](https://github.com/chrisk123999/covens-automation-toolkit/blob/3a180b91859e9cf47f5b42d0184d738a47097850/scripts/utilities/animationUtils.mjs#L224)

```ts
function hasBossLootAnimation(item: Item5e): boolean;
```

Whether an active BLFX module has an animation macro assigned to the item.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to check. |

**Returns:** `boolean`

#### Example

```ts
if (animationUtils.hasBossLootAnimation(item)) return;
```

***

### [jb2aCheck()](https://github.com/chrisk123999/covens-automation-toolkit/blob/3a180b91859e9cf47f5b42d0184d738a47097850/scripts/utilities/animationUtils.mjs#L159)

```ts
function jb2aCheck(): false | "patreon" | "free";
```

Which JB2A module is active, preferring Patreon when both are.

**Returns:** `false` \| `"patreon"` \| `"free"`. False when neither is active.

#### Example

```ts
const path = animationUtils.jb2aCheck() === 'patreon' ? 'jb2a.fireball.explosion.purple' : 'jb2a.fireball.explosion.orange';
```

***

### [meetsRequirement()](https://github.com/chrisk123999/covens-automation-toolkit/blob/3a180b91859e9cf47f5b42d0184d738a47097850/scripts/utilities/animationUtils.mjs#L50)

```ts
function meetsRequirement(requirement: string): boolean;
```

Whether an animation requirement is met. `jb2a_patreon` needs the JB2A Patreon module, `JB2A_DnD5e` accepts either
JB2A module, and any other value must be an active module id.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `requirement` | `string` | Requirement key or module id. |

**Returns:** `boolean`

#### Example

```ts
animationUtils.meetsRequirement('JB2A_DnD5e'); // true with free or Patreon JB2A active
```

***

### [preloadAnimations()](https://github.com/chrisk123999/covens-automation-toolkit/blob/3a180b91859e9cf47f5b42d0184d738a47097850/scripts/utilities/animationUtils.mjs#L63)

```ts
function preloadAnimations(animations: string[], options?: object): Promise<boolean | undefined>;
```

Preload animation files on every connected client through Sequencer's preloader. Does nothing when
[sequencerCheck](../wiki/animationUtils#sequencercheck) fails.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `animations` | `string`[] | Sequencer database paths or file paths to preload. |
| `options?` | \{ `showProgressBar?`: `boolean`; \} | Additional options. |
| `options.showProgressBar?` | `boolean` | Show Sequencer's preload progress bar. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean` \| `undefined`\>. Sequencer's preload result, or undefined when Sequencer is unavailable.

#### Example

```ts
await animationUtils.preloadAnimations(['jb2a.fireball.explosion.orange']);
```

***

### [sequencerCheck()](https://github.com/chrisk123999/covens-automation-toolkit/blob/3a180b91859e9cf47f5b42d0184d738a47097850/scripts/utilities/animationUtils.mjs#L142)

```ts
function sequencerCheck(): boolean;
```

Whether CAT animations can play. False when the Animation Priority setting is `off`, or when Sequencer is missing or
older than 3.6.0. The missing or outdated Sequencer warning shows once per session.

**Returns:** `boolean`

#### Example

```ts
if (!animationUtils.sequencerCheck()) return;
```

***

### [simpleAttack()](https://github.com/chrisk123999/covens-automation-toolkit/blob/3a180b91859e9cf47f5b42d0184d738a47097850/scripts/utilities/animationUtils.mjs#L79)

```ts
function simpleAttack(
   sourceToken: TokenDocument, 
   targetToken: TokenDocument, 
   animation: string, 
   options?: object
): void;
```

Play an effect stretched from one token to another, with an optional sound. Does nothing when [sequencerCheck](../wiki/animationUtils#sequencercheck)
fails. The sequence is not awaited.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `sourceToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token making the attack. |
| `targetToken` | [`TokenDocument`](https://foundryvtt.com/api/v14/classes/foundry.documents.TokenDocument.html) | Token being attacked. |
| `animation` | `string` | Sequencer database path or file path. |
| `options?` | \{ `missed?`: `boolean`; `sound?`: `string`; \} | Additional options. |
| `options.missed?` | `boolean` | Offset the effect so it misses the target. |
| `options.sound?` | `string` | Sound file played with the animation. |

**Returns:** `void`

#### Example

```ts
animationUtils.simpleAttack(workflow.token.document, target.document, 'jb2a.arrow.physical.white', {missed: !workflow.hitTargets.has(target)});
```
