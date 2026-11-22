[CAT API](../wiki/API) / queryUtils

# queryUtils

GM and owner lookups and cross-client queries.

## Functions

### dialogUserIds()

```ts
function dialogUserIds(userId: string): string[];
```

Defined in: [utilities/queryUtils.mjs:69](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/queryUtils.mjs#L69)

Users who answer a dialog meant for this user.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `userId` | `string` | User the dialog is meant for. |

#### Returns

`string`[]

The player, the GM, or both for Both.

***

### firstOwner()

```ts
function firstOwner(document: Document, useId?: boolean): 
  | string
  | User
  | undefined;
```

Defined in: [utilities/queryUtils.mjs:53](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/queryUtils.mjs#L53)

The player who should act for this document, preferring one whose assigned character it is, and falling back to the GM.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to find an owner for. Documents with an actor resolve to it. |
| `useId?` | `boolean` | Return the id rather than the user document. |

#### Returns

  \| `string`
  \| [`User`](https://foundryvtt.com/api/v14/classes/foundry.documents.User.html)
  \| `undefined`

Undefined when no document is given.

***

### gmID()

```ts
function gmID(): string | undefined;
```

Defined in: [utilities/queryUtils.mjs:11](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/queryUtils.mjs#L11)

The user id queries should be sent to: midi's preferred GM when active, otherwise the active GM.

#### Returns

`string` \| `undefined`

Undefined when no GM is connected.

***

### gmUser()

```ts
function gmUser(): 
  | User
  | undefined;
```

Defined in: [utilities/queryUtils.mjs:32](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/queryUtils.mjs#L32)

The user document queries should be sent to.

#### Returns

  \| [`User`](https://foundryvtt.com/api/v14/classes/foundry.documents.User.html)
  \| `undefined`

Undefined when no GM is connected.

***

### hasPermission()

```ts
function hasPermission(document: Document, userId: string): boolean;
```

Defined in: [utilities/queryUtils.mjs:41](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/queryUtils.mjs#L41)

Whether this user owns the document, or the actor it belongs to.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to test. An Activity is tested through its item. |
| `userId` | `string` | User to test ownership for. |

#### Returns

`boolean`

***

### isTheGM()

```ts
function isTheGM(): boolean;
```

Defined in: [utilities/queryUtils.mjs:25](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/queryUtils.mjs#L25)

Whether this client is the GM that queries are routed to.

#### Returns

`boolean`

***

### query()

```ts
function query(
   name: string, 
   user: User, 
   queryData: object, 
   timeout?: number
): Promise<any>;
```

Defined in: [utilities/queryUtils.mjs:87](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/queryUtils.mjs#L87)

Run one of CAT's registered queries on another client.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `name` | `string` | `undefined` | Query name, without the `cat.` prefix. |
| `user` | [`User`](https://foundryvtt.com/api/v14/classes/foundry.documents.User.html) | `undefined` | User whose client runs the query. |
| `queryData` | `object` | `undefined` | Passed to the query handler. |
| `timeout?` | `number` | `750` | Milliseconds to wait before giving up. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`any`\>

Whatever the query returns.
