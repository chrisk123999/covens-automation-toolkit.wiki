[CAT API](../wiki/API) / queryUtils

# queryUtils

```ts
queryUtils: object;
```

Defined in: [utilities/queryUtils.mjs:86](https://github.com/chrisk123999/covens-automation-toolkit/blob/b96e82c169680c47c571cf795576d64f3754b08e/scripts/utilities/queryUtils.mjs#L86)

## Type Declaration

### dialogUserIds

```ts
dialogUserIds: (userId: string) => string[];
```

Users who answer a dialog meant for this user.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `userId` | `string` | User the dialog is meant for. |

#### Returns

`string`[]

The player, the GM, or both for Both.

### firstOwner

```ts
firstOwner: (document: Document, useId?: boolean) => any;
```

The player who should act for this document, preferring one whose assigned character it is, and falling back to the GM.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `Document` | Document to find an owner for. Documents with an actor resolve to it. |
| `useId?` | `boolean` | Return the id rather than the user document. |

#### Returns

`any`

Undefined when no document is given.

### gmID

```ts
gmID: () => string | undefined;
```

The user id queries should be sent to: midi's preferred GM when active, otherwise the active GM.

#### Returns

`string` \| `undefined`

Undefined when no GM is connected.

### gmUser

```ts
gmUser: () => any;
```

The user document queries should be sent to.

#### Returns

`any`

Undefined when no GM is connected.

### hasPermission

```ts
hasPermission: (document: Document, userId: string) => boolean;
```

Whether this user owns the document, or the actor it belongs to.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `Document` | Document to test. An Activity is tested through its item. |
| `userId` | `string` | User to test ownership for. |

#### Returns

`boolean`

### isTheGM

```ts
isTheGM: () => boolean;
```

Whether this client is the GM that queries are routed to.

#### Returns

`boolean`

### query

```ts
query: (name: string, user: User, queryData: object, timeout?: number) => Promise<any>;
```

Run one of CAT's registered queries on another client.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `name` | `string` | `undefined` | Query name, without the `cat.` prefix. |
| `user` | `User` | `undefined` | User whose client runs the query. |
| `queryData` | `object` | `undefined` | Passed to the query handler. |
| `timeout?` | `number` | `750` | Milliseconds to wait before giving up. |

#### Returns

`Promise`\<`any`\>

Whatever the query returns.
