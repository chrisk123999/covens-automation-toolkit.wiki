[CAT API](../wiki/API) / genericUtils

# genericUtils

> **genericUtils**: `object`

Defined in: [utilities/genericUtils.mjs:118](https://github.com/chrisk123999/covens-automation-toolkit/blob/fbc6e7f2e5c21b30bf216b1f7e4576964aa68d51/scripts/utilities/genericUtils.mjs#L118)

## Type Declaration

### dateStamp

> **dateStamp**: () => `string`

Today's local date as YYYYMMDD, for export filenames.

#### Returns

`string`

### decimalToFraction

> **decimalToFraction**: (`decimal`) => `string` \| `number`

Render a decimal below one as a unit fraction, for challenge ratings.

#### Parameters

##### decimal

`string` \| `number`

Value to render, such as 0.25 for a challenge rating.

#### Returns

`string` \| `number`

### deepClone

> **deepClone**: (`object`) => `object`

Foundry's deepClone, wrapped so macros need not reach into foundry.utils.

#### Parameters

##### object

`object`

Object to clone, preserving types JSON would lose.

#### Returns

`object`

#### See

foundry.utils.deepClone

### duplicate

> **duplicate**: (`object`) => `object`

Foundry's duplicate, wrapped so macros need not reach into foundry.utils.

#### Parameters

##### object

`object`

Object to copy through JSON.

#### Returns

`object`

#### See

foundry.utils.duplicate

### expandObject

> **expandObject**: (`obj`) => `object`

Foundry's expandObject, wrapped so macros need not reach into foundry.utils.

#### Parameters

##### obj

`object`

Flattened object whose dot paths become nested objects.

#### Returns

`object`

#### See

foundry.utils.expandObject

### getProperty

> **getProperty**: (`object`, `key`) => `any`

Foundry's getProperty, wrapped so macros need not reach into foundry.utils.

#### Parameters

##### object

`object`

Object to read from.

##### key

`string`

Dot path to read.

#### Returns

`any`

#### See

foundry.utils.getProperty

### isEmpty

> **isEmpty**: (`value`) => `boolean`

Foundry's isEmpty, wrapped so macros need not reach into foundry.utils.

#### Parameters

##### value

`any`

Value to test for emptiness.

#### Returns

`boolean`

#### See

foundry.utils.isEmpty

### isNewerVersion

> **isNewerVersion**: (`v1`, `v0`) => `boolean`

Foundry's isNewerVersion, wrapped so macros need not reach into foundry.utils.

#### Parameters

##### v1

`string`

Version to test.

##### v0

`string`

Version to test against.

#### Returns

`boolean`

Whether v1 is newer than v0.

#### See

foundry.utils.isNewerVersion

### mergeObject

> **mergeObject**: (`original`, `other`, `options?`) => `object`

Foundry's mergeObject, wrapped so macros need not reach into foundry.utils.

#### Parameters

##### original

`object`

Object merged into, and mutated unless told otherwise.

##### other

`object`

Object merged from.

##### options?

`object` = `{}`

Foundry's merge options, such as inplace and applyOperators.

#### Returns

`object`

#### See

foundry.utils.mergeObject

### notify

> **notify**: (`message`, `options?`) => `object` \| `undefined`

Show a UI notification, localizing the message by default.

#### Parameters

##### message

`string`

A localization key, unless localize is false.

##### options?

Additional options.

###### format?

`object`

Interpolation data for the localized string.

###### localize?

`boolean` = `true`

Treat the message as a localization key.

###### permanent?

`boolean` = `false`

Keep the notification until it is dismissed.

###### progress?

`boolean` = `false`

Track progress, updated through the returned handle.

###### type?

`"info"` \| `"warn"` \| `"error"` = `'info'`

Notification severity.

#### Returns

`object` \| `undefined`

The notification, when tracking progress.

### setProperty

> **setProperty**: (`object`, `key`, `value`) => `boolean`

Foundry's setProperty, wrapped so macros need not reach into foundry.utils.

#### Parameters

##### object

`object`

Object to write into.

##### key

`string`

Dot path to write at.

##### value

`any`

Value to write.

#### Returns

`boolean`

Whether the value changed.

#### See

foundry.utils.setProperty

### sleep

> **sleep**: (`ms`) => `Promise`\<`void`\>

Resolve after a delay.

#### Parameters

##### ms

`number`

Milliseconds to wait.

#### Returns

`Promise`\<`void`\>
