[CAT API](../wiki/API) / genericUtils

# genericUtils

```ts
genericUtils: object;
```

Defined in: [utilities/genericUtils.mjs:118](https://github.com/chrisk123999/covens-automation-toolkit/blob/b96e82c169680c47c571cf795576d64f3754b08e/scripts/utilities/genericUtils.mjs#L118)

## Type Declaration

### dateStamp

```ts
dateStamp: () => string;
```

Today's local date as YYYYMMDD, for export filenames.

#### Returns

`string`

### decimalToFraction

```ts
decimalToFraction: (decimal: string | number) => string | number;
```

Render a decimal below one as a unit fraction, for challenge ratings.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `decimal` | `string` \| `number` | Value to render, such as 0.25 for a challenge rating. |

#### Returns

`string` \| `number`

### deepClone

```ts
deepClone: (object: object) => object;
```

Foundry's deepClone, wrapped so macros need not reach into foundry.utils.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `object` | `object` | Object to clone, preserving types JSON would lose. |

#### Returns

`object`

#### See

foundry.utils.deepClone

### duplicate

```ts
duplicate: (object: object) => object;
```

Foundry's duplicate, wrapped so macros need not reach into foundry.utils.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `object` | `object` | Object to copy through JSON. |

#### Returns

`object`

#### See

foundry.utils.duplicate

### expandObject

```ts
expandObject: (obj: object) => object;
```

Foundry's expandObject, wrapped so macros need not reach into foundry.utils.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `obj` | `object` | Flattened object whose dot paths become nested objects. |

#### Returns

`object`

#### See

foundry.utils.expandObject

### getProperty

```ts
getProperty: (object: object, key: string) => any;
```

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

### isEmpty

```ts
isEmpty: (value: any) => boolean;
```

Foundry's isEmpty, wrapped so macros need not reach into foundry.utils.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `value` | `any` | Value to test for emptiness. |

#### Returns

`boolean`

#### See

foundry.utils.isEmpty

### isNewerVersion

```ts
isNewerVersion: (v1: string, v0: string) => boolean;
```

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

### mergeObject

```ts
mergeObject: (original: object, other: object, options?: object) => object;
```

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

### notify

```ts
notify: (message: string, options?: object) => object | undefined;
```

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

### setProperty

```ts
setProperty: (object: object, key: string, value: any) => boolean;
```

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

### sleep

```ts
sleep: (ms: number) => Promise<void>;
```

Resolve after a delay.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `ms` | `number` | Milliseconds to wait. |

#### Returns

`Promise`\<`void`\>
