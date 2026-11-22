[CAT API](../wiki/API) / genericUtils

# genericUtils

General helpers over foundry.utils.

## Functions

### dateStamp()

```ts
function dateStamp(): string;
```

Defined in: [utilities/genericUtils.mjs:119](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/genericUtils.mjs#L119)

Today's local date as YYYYMMDD, for export filenames.

#### Returns

`string`

***

### decimalToFraction()

```ts
function decimalToFraction(decimal: string | number): string | number;
```

Defined in: [utilities/genericUtils.mjs:86](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/genericUtils.mjs#L86)

Render a decimal below one as a unit fraction, for challenge ratings.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `decimal` | `string` \| `number` | Value to render, such as 0.25 for a challenge rating. |

#### Returns

`string` \| `number`

***

### deepClone()

```ts
function deepClone(object: object): object;
```

Defined in: [utilities/genericUtils.mjs:41](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/genericUtils.mjs#L41)

Foundry's deepClone, wrapped so macros need not reach into foundry.utils.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `object` | `object` | Object to clone, preserving types JSON would lose. |

#### Returns

`object`

#### See

foundry.utils.deepClone

***

### duplicate()

```ts
function duplicate(object: object): object;
```

Defined in: [utilities/genericUtils.mjs:32](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/genericUtils.mjs#L32)

Foundry's duplicate, wrapped so macros need not reach into foundry.utils.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `object` | `object` | Object to copy through JSON. |

#### Returns

`object`

#### See

foundry.utils.duplicate

***

### expandObject()

```ts
function expandObject(obj: object): object;
```

Defined in: [utilities/genericUtils.mjs:70](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/genericUtils.mjs#L70)

Foundry's expandObject, wrapped so macros need not reach into foundry.utils.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `obj` | `object` | Flattened object whose dot paths become nested objects. |

#### Returns

`object`

#### See

foundry.utils.expandObject

***

### getProperty()

```ts
function getProperty(object: object, key: string): any;
```

Defined in: [utilities/genericUtils.mjs:23](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/genericUtils.mjs#L23)

Foundry's getProperty, wrapped so macros need not reach into foundry.utils.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `object` | `object` | Object to read from. |
| `key` | `string` | Dot path to read. |

#### Returns

`any`

#### See

foundry.utils.getProperty

***

### isEmpty()

```ts
function isEmpty(value: any): boolean;
```

Defined in: [utilities/genericUtils.mjs:61](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/genericUtils.mjs#L61)

Foundry's isEmpty, wrapped so macros need not reach into foundry.utils.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `value` | `any` | Value to test for emptiness. |

#### Returns

`boolean`

#### See

foundry.utils.isEmpty

***

### isNewerVersion()

```ts
function isNewerVersion(v1: string, v0: string): boolean;
```

Defined in: [utilities/genericUtils.mjs:112](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/genericUtils.mjs#L112)

Foundry's isNewerVersion, wrapped so macros need not reach into foundry.utils.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `v1` | `string` | Version to test. |
| `v0` | `string` | Version to test against. |

#### Returns

`boolean`

Whether v1 is newer than v0.

#### See

foundry.utils.isNewerVersion

***

### mergeObject()

```ts
function mergeObject(
   original: object, 
   other: object, 
   options?: object
): object;
```

Defined in: [utilities/genericUtils.mjs:52](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/genericUtils.mjs#L52)

Foundry's mergeObject, wrapped so macros need not reach into foundry.utils.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `original` | `object` | Object merged into, and mutated unless told otherwise. |
| `other` | `object` | Object merged from. |
| `options?` | `object` | Foundry's merge options, such as inplace and applyOperators. |

#### Returns

`object`

#### See

foundry.utils.mergeObject

***

### notify()

```ts
function notify(message: string, options?: object): object | undefined;
```

Defined in: [utilities/genericUtils.mjs:102](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/genericUtils.mjs#L102)

Show a UI notification, localizing the message by default.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `message` | `string` | A localization key, unless localize is false. |
| `options?` | \{ `format?`: `object`; `localize?`: `boolean`; `permanent?`: `boolean`; `progress?`: `boolean`; `type?`: `"info"` \| `"warn"` \| `"error"`; \} | Additional options. |
| `options.format?` | `object` | Interpolation data for the localized string. |
| `options.localize?` | `boolean` | Treat the message as a localization key. |
| `options.permanent?` | `boolean` | Keep the notification until it is dismissed. |
| `options.progress?` | `boolean` | Track progress, updated through the returned handle. |
| `options.type?` | `"info"` \| `"warn"` \| `"error"` | Notification severity. |

#### Returns

`object` \| `undefined`

The notification, when tracking progress.

***

### setProperty()

```ts
function setProperty(
   object: object, 
   key: string, 
   value: any
): boolean;
```

Defined in: [utilities/genericUtils.mjs:13](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/genericUtils.mjs#L13)

Foundry's setProperty, wrapped so macros need not reach into foundry.utils.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `object` | `object` | Object to write into. |
| `key` | `string` | Dot path to write at. |
| `value` | `any` | Value to write. |

#### Returns

`boolean`

Whether the value changed.

#### See

foundry.utils.setProperty

***

### sleep()

```ts
function sleep(ms: number): Promise<void>;
```

Defined in: [utilities/genericUtils.mjs:78](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/genericUtils.mjs#L78)

Resolve after a delay.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `ms` | `number` | Milliseconds to wait. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>
