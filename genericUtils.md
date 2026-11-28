[CAT API](../wiki/API) / genericUtils

# genericUtils

Wrappers over `foundry.utils` for macros, plus notifications, delays and small formatters.

## Functions

### [dateStamp()](https://github.com/chrisk123999/covens-automation-toolkit/blob/77958c0bb8310a2cd94de887c691055f37aa3769/scripts/utilities/genericUtils.mjs#L147)

```ts
function dateStamp(): string;
```

Today's local date as `YYYYMMDD`, for export filenames.

**Returns:** `string`

#### Example

```ts
const filename = 'cat-export-' + genericUtils.dateStamp() + '.json';
```

***

### [decimalToFraction()](https://github.com/chrisk123999/covens-automation-toolkit/blob/77958c0bb8310a2cd94de887c691055f37aa3769/scripts/utilities/genericUtils.mjs#L107)

```ts
function decimalToFraction(decimal: string | number): string | number;
```

Format a challenge rating below 1 as a fraction. Values of 1 or more come back as numbers, and `0` or an empty value
returns `0`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `decimal` | `string` \| `number` | Challenge rating. |

**Returns:** `string` \| `number`. A string such as `'1/4'` below 1, otherwise a number.

#### Example

```ts
genericUtils.decimalToFraction(0.25); // '1/4'
genericUtils.decimalToFraction(3); // 3
```

***

### [deepClone()](https://github.com/chrisk123999/covens-automation-toolkit/blob/77958c0bb8310a2cd94de887c691055f37aa3769/scripts/utilities/genericUtils.mjs#L48)

```ts
function deepClone(object: object): object;
```

Deep copy an object, keeping Dates, Sets and Maps intact. Wraps `foundry.utils.deepClone`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `object` | `object` | Object to clone. |

**Returns:** `object`. The clone.

#### See

foundry.utils.deepClone

#### Example

```ts
const effectData = genericUtils.deepClone(effect.toObject());
```

***

### [duplicate()](https://github.com/chrisk123999/covens-automation-toolkit/blob/77958c0bb8310a2cd94de887c691055f37aa3769/scripts/utilities/genericUtils.mjs#L37)

```ts
function duplicate(object: object): object;
```

Copy an object through JSON. Functions, Sets, Maps and class instances do not survive. Wraps
`foundry.utils.duplicate`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `object` | `object` | Object to copy. |

**Returns:** `object`. Plain JSON copy.

#### See

foundry.utils.duplicate

***

### [expandObject()](https://github.com/chrisk123999/covens-automation-toolkit/blob/77958c0bb8310a2cd94de887c691055f37aa3769/scripts/utilities/genericUtils.mjs#L85)

```ts
function expandObject(obj: object): object;
```

Turn an object with dot path keys into nested objects. Wraps `foundry.utils.expandObject`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `obj` | `object` | Flattened object. |

**Returns:** `object`. Nested object.

#### See

foundry.utils.expandObject

#### Example

```ts
genericUtils.expandObject({'system.uses.spent': 1}); // {system: {uses: {spent: 1}}}
```

***

### [getProperty()](https://github.com/chrisk123999/covens-automation-toolkit/blob/77958c0bb8310a2cd94de887c691055f37aa3769/scripts/utilities/genericUtils.mjs#L27)

```ts
function getProperty(object: object, key: string): any;
```

Read the value at a dot path. Wraps `foundry.utils.getProperty`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `object` | `object` | Object to read from. |
| `key` | `string` | Dot path to read. |

**Returns:** `any`. Undefined when any part of the path is missing.

#### See

foundry.utils.getProperty

#### Example

```ts
genericUtils.getProperty(actor, 'system.attributes.hp.value');
```

***

### [isEmpty()](https://github.com/chrisk123999/covens-automation-toolkit/blob/77958c0bb8310a2cd94de887c691055f37aa3769/scripts/utilities/genericUtils.mjs#L74)

```ts
function isEmpty(value: any): boolean;
```

Whether a value is empty: undefined, null, or an array, Set, Map or object with no entries. Strings and numbers are
never empty, so `''` and `0` return false. Wraps `foundry.utils.isEmpty`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `value` | `any` | Value to test. |

**Returns:** `boolean`

#### See

foundry.utils.isEmpty

#### Example

```ts
if (genericUtils.isEmpty(updates)) return;
```

***

### [isNewerVersion()](https://github.com/chrisk123999/covens-automation-toolkit/blob/77958c0bb8310a2cd94de887c691055f37aa3769/scripts/utilities/genericUtils.mjs#L138)

```ts
function isNewerVersion(v1: string, v0: string): boolean;
```

Whether one version string is newer than another. Wraps `foundry.utils.isNewerVersion`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `v1` | `string` | Version to test. |
| `v0` | `string` | Version to test against. |

**Returns:** `boolean`. Whether `v1` is newer than `v0`.

#### See

foundry.utils.isNewerVersion

#### Example

```ts
genericUtils.isNewerVersion(game.system.version, '5.0.0');
```

***

### [mergeObject()](https://github.com/chrisk123999/covens-automation-toolkit/blob/77958c0bb8310a2cd94de887c691055f37aa3769/scripts/utilities/genericUtils.mjs#L62)

```ts
function mergeObject(
   original: object, 
   other: object, 
   options?: object
): object;
```

Merge one object into another. The original is mutated unless `options.inplace` is false. Wraps
`foundry.utils.mergeObject`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `original` | `object` | Object merged into. |
| `other` | `object` | Object merged from. Its values win. |
| `options?` | `object` | Foundry's merge options, such as `inplace` and `applyOperators`. |

**Returns:** `object`. The merged object.

#### See

foundry.utils.mergeObject

#### Example

```ts
const itemData = genericUtils.mergeObject(item.toObject(), {name: 'Flame Blade'}, {inplace: false});
```

***

### [notify()](https://github.com/chrisk123999/covens-automation-toolkit/blob/77958c0bb8310a2cd94de887c691055f37aa3769/scripts/utilities/genericUtils.mjs#L126)

```ts
function notify(message: string, options?: object): object;
```

Show a UI notification. The message is a localization key unless `localize` is false.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `message` | `string` | Localization key or plain text. |
| `options?` | \{ `format?`: `object`; `localize?`: `boolean`; `permanent?`: `boolean`; `progress?`: `boolean`; `type?`: `"info"` \| `"warn"` \| `"error"`; \} | Additional options. |
| `options.format?` | `object` | Interpolation data for the localized string. |
| `options.localize?` | `boolean` | Treat the message as a localization key. Defaults to true. |
| `options.permanent?` | `boolean` | Keep the notification until it is dismissed. |
| `options.progress?` | `boolean` | Show a progress bar, updated through the returned notification. |
| `options.type?` | `"info"` \| `"warn"` \| `"error"` | Notification severity. Defaults to `info`. |

**Returns:** `object`. The notification from `ui.notifications`.

#### Example

```ts
genericUtils.notify('CAT.Error.MissingCostActivity', {type: 'warn'});
genericUtils.notify(item.name + ' has no uses left.', {localize: false});
```

***

### [setProperty()](https://github.com/chrisk123999/covens-automation-toolkit/blob/77958c0bb8310a2cd94de887c691055f37aa3769/scripts/utilities/genericUtils.mjs#L15)

```ts
function setProperty(
   object: object, 
   key: string, 
   value: any
): boolean;
```

Write a value at a dot path, creating missing objects along the way. Wraps `foundry.utils.setProperty`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `object` | `object` | Object to write into, mutated in place. |
| `key` | `string` | Dot path to write at. |
| `value` | `any` | Value to write. |

**Returns:** `boolean`. Whether the value changed.

#### See

foundry.utils.setProperty

#### Example

```ts
genericUtils.setProperty(effectData, 'flags.dae.stackable', 'noneName');
```

***

### [sleep()](https://github.com/chrisk123999/covens-automation-toolkit/blob/77958c0bb8310a2cd94de887c691055f37aa3769/scripts/utilities/genericUtils.mjs#L95)

```ts
function sleep(ms: number): Promise<void>;
```

Wait for a number of milliseconds.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `ms` | `number` | Milliseconds to wait. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

#### Example

```ts
await genericUtils.sleep(500);
```
