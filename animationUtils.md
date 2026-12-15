[CAT API](../wiki/API) / animationUtils

# animationUtils

Registered animation lookups, simple Sequencer effects and checks for animation modules. Covers Sequencer, JB2A,
Animated Spell Effects: Cartoon, AA and BLFX.

## Functions

### [aseCheck()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/animationUtils.mjs#L172)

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

### [buildColorOptions()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/animationUtils.mjs#L110)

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

### [clearUnavailableSounds()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/animationUtils.mjs#L321)

```ts
function clearUnavailableSounds(config: object): object;
```

Empty the `sound` and `impactSound` values of a resolved animation config that fail [soundAvailable](../wiki/animationUtils#soundavailable). An
animation that plays these sounds itself then skips them instead of making Sequencer log a missing file.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `config` | `object` | Resolved animation config values. |

**Returns:** `object`. The same config object.

#### Example

```ts
animationUtils.clearUnavailableSounds({sound: 'psfx.not.installed', impactSound: 'psfx.impacts.slashing.v1', color: 'red'});
// {sound: '', impactSound: 'psfx.impacts.slashing.v1', color: 'red'}
```

***

### [colorMatrix()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/animationUtils.mjs#L186)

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

### [deferredToAABLFX()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/animationUtils.mjs#L235)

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

### [getAnimation()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/animationUtils.mjs#L31)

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

### [getCredits()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/animationUtils.mjs#L128)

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

### [getModuleAnimationNotices()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/animationUtils.mjs#L247)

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

### [hasAutomatedAnimation()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/animationUtils.mjs#L203)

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

### [hasBossLootAnimation()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/animationUtils.mjs#L224)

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

### [jb2aCheck()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/animationUtils.mjs#L159)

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

### [meetsRequirement()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/animationUtils.mjs#L50)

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

### [pickFile()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/animationUtils.mjs#L277)

```ts
function pickFile(...files: string[]): string | undefined;
```

Pick the first Sequencer database path that exists. The path is returned as is, so Sequencer
still picks a random variant when it has several.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| ...`files` | `string`[] | Sequencer database paths, most preferred first. |

**Returns:** `string` \| `undefined`. The first path in the database, or undefined if none are.

#### Example

```ts
const file = animationUtils.pickFile('jb2a.wall_of_force.horizontal.blue', 'jb2a.wall_of_force.horizontal.grey');
```

***

### [playSound()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/animationUtils.mjs#L308)

```ts
function playSound(file: string, options?: object): 
  | Promise<any>
  | undefined;
```

Play an audio file or Sequencer database path for every connected client. Players with Enable Sound FX turned off
hear nothing.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `file` | `string` | Audio file path or Sequencer database path. |
| `options?` | \{ `delay?`: `number`; `volume?`: `number`; \} | Additional options. |
| `options.delay?` | `number` | Milliseconds before the sound starts. Defaults to 0. |
| `options.volume?` | `number` | Volume from 0 to 1. Defaults to 0.8. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`any`\> \| `undefined`. The `Sequence#play` promise, or undefined when nothing plays.

#### Example

```ts
// A swing, then the hit 400ms later
animationUtils.playSound('psfx.weapon-attacks.sword.v1');
animationUtils.playSound('psfx.impacts.slashing.v1', {delay: 400});
```

***

### [preloadAnimations()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/animationUtils.mjs#L63)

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

### [resolveFile()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/animationUtils.mjs#L288)

```ts
function resolveFile(file: string): string | undefined;
```

Resolve a file path or Sequencer database path to a file path. Comma-separated database paths use the first one
that exists.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `file` | `string` | File path, or comma-separated Sequencer database paths. |

**Returns:** `string` \| `undefined`. The resolved file path, or undefined if none resolve.

#### Example

```ts
animationUtils.resolveFile('jb2a.arcane_hand.rock, jb2a.arcane_hand.green');
```

***

### [sequencerCheck()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/animationUtils.mjs#L142)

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

### [simpleAttack()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/animationUtils.mjs#L79)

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

***

### [soundAvailable()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/animationUtils.mjs#L265)

```ts
function soundAvailable(file: string): boolean;
```

Check whether a sound can play on this client. Returns false for an empty value, when [sequencerCheck](../wiki/animationUtils#sequencercheck) fails,
and for a Sequencer database path that no active module registers, such as a PSFX path without PSFX or a PSFX
Patreon path with only free PSFX.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `file` | `string` | Audio file path or Sequencer database path. |

**Returns:** `boolean`. True when the sound can play.

#### Example

```ts
animationUtils.soundAvailable('psfx.impacts.slashing.v1'); // true while PSFX is active
animationUtils.soundAvailable('sounds/dice.wav'); // true
```
