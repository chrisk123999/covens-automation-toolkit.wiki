[CAT API](../wiki/API) / queryUtils

# queryUtils

> **queryUtils**: `object`

Defined in: [utilities/queryUtils.mjs:86](https://github.com/chrisk123999/covens-automation-toolkit/blob/fbc6e7f2e5c21b30bf216b1f7e4576964aa68d51/scripts/utilities/queryUtils.mjs#L86)

## Type Declaration

### dialogUserIds

> **dialogUserIds**: (`userId`) => `string`[]

Users who answer a dialog meant for this user.

#### Parameters

##### userId

`string`

User the dialog is meant for.

#### Returns

`string`[]

The player, the GM, or both for Both.

### firstOwner

> **firstOwner**: (`document`, `useId?`) => `any`

The player who should act for this document, preferring one whose assigned character it is, and falling back to the GM.

#### Parameters

##### document

`Document`

Document to find an owner for. Documents with an actor resolve to it.

##### useId?

`boolean`

Return the id rather than the user document.

#### Returns

`any`

Undefined when no document is given.

### gmID

> **gmID**: () => `string` \| `undefined`

The user id queries should be sent to: midi's preferred GM when active, otherwise the active GM.

#### Returns

`string` \| `undefined`

Undefined when no GM is connected.

### gmUser

> **gmUser**: () => `any`

The user document queries should be sent to.

#### Returns

`any`

Undefined when no GM is connected.

### hasPermission

> **hasPermission**: (`document`, `userId`) => `boolean`

Whether this user owns the document, or the actor it belongs to.

#### Parameters

##### document

`Document`

Document to test. An Activity is tested through its item.

##### userId

`string`

User to test ownership for.

#### Returns

`boolean`

### isTheGM

> **isTheGM**: () => `boolean`

Whether this client is the GM that queries are routed to.

#### Returns

`boolean`

### query

> **query**: (`name`, `user`, `queryData`, `timeout?`) => `Promise`\<`any`\>

Run one of CAT's registered queries on another client.

#### Parameters

##### name

`string`

Query name, without the `cat.` prefix.

##### user

`User`

User whose client runs the query.

##### queryData

`object`

Passed to the query handler.

##### timeout?

`number` = `750`

Milliseconds to wait before giving up.

#### Returns

`Promise`\<`any`\>

Whatever the query returns.
