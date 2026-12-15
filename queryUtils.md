[CAT API](../wiki/API) / queryUtils

# queryUtils

GM and owner lookups, and queries that run CAT code on another user's client.

## Functions

### [dialogUserIds()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/queryUtils.mjs#L85)

```ts
function dialogUserIds(userId: string): string[];
```

Get the users who answer a dialog meant for a user, following CAT's Dialog Answerer setting. A GM, an unknown user,
or a world with no active GM always answers alone.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `userId` | `string` | User the dialog is meant for. |

**Returns:** `string`[]. The player, the active GM, or both.

#### Example

```ts
const userIds = queryUtils.dialogUserIds(queryUtils.firstOwner(actor, true));
```

***

### [firstOwner()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/queryUtils.mjs#L67)

```ts
function firstOwner(document: Document, useId?: boolean): 
  | string
  | User
  | undefined;
```

Get the user who should act for a document. Picks an active player who owns it, including through the default
ownership level, preferring one whose assigned character it is, and otherwise the GM from [gmID](../wiki/queryUtils#gmid). Documents
with an actor are resolved to it.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to find an owner for. |
| `useId?` | `boolean` | Return the user id instead of the user document. |

**Returns:** `string` \| [`User`](https://foundryvtt.com/api/v14/classes/foundry.documents.User.html) \| `undefined`. Undefined when no document is given or no owner or GM is
                                                    connected.

#### Example

```ts
const userId = queryUtils.firstOwner(target.actor, true);
const confirmed = await dialogUtils.confirm(item.name, 'Use your reaction?', {userId});
```

***

### [gmID()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/queryUtils.mjs#L13)

```ts
function gmID(): string | undefined;
```

Get the id of the GM that queries go to: midi's preferred GM when that user is active, otherwise Foundry's active GM.
Logs a warning and notifies the user when no GM is connected.

**Returns:** `string` \| `undefined`. Undefined when no GM is connected.

#### Example

```ts
const gmId = queryUtils.gmID();
```

***

### [gmUser()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/queryUtils.mjs#L37)

```ts
function gmUser(): 
  | User
  | undefined;
```

Get the user document of the GM that queries go to, as chosen by [gmID](../wiki/queryUtils#gmid).

**Returns:** [`User`](https://foundryvtt.com/api/v14/classes/foundry.documents.User.html) \| `undefined`. Undefined when no GM is connected.

#### Example

```ts
await queryUtils.query('createFolder', queryUtils.gmUser(), {folderData});
```

***

### [hasPermission()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/queryUtils.mjs#L49)

```ts
function hasPermission(document: Document, userId: string): boolean;
```

Whether a user has Owner permission on a document. Embedded documents are tested through their actor, and an Activity
through its item's actor.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to test. |
| `userId` | `string` | User to test. |

**Returns:** `boolean`. False when the user does not exist.

#### Example

```ts
if (!queryUtils.hasPermission(item, game.user.id)) return;
```

***

### [isTheGM()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/queryUtils.mjs#L28)

```ts
function isTheGM(): boolean;
```

Whether this client is the GM that queries go to, as chosen by [gmID](../wiki/queryUtils#gmid). *

**Returns:** `boolean`

#### Example

```ts
if (!queryUtils.isTheGM()) return;
```

***

### [query()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/queryUtils.mjs#L107)

```ts
function query(
   name: string, 
   user: User, 
   queryData: object, 
   timeout?: number
): Promise<any>;
```

Run one of CAT's registered queries on another user's client and wait for its result. Resolves undefined without a
user, such as [gmUser](../wiki/queryUtils#gmuser) with no GM connected. Throws when the user is inactive, the query fails, or no answer
arrives before the timeout.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `name` | `string` | `undefined` | Query name, without the `cat.` prefix. |
| `user` | [`User`](https://foundryvtt.com/api/v14/classes/foundry.documents.User.html) | `undefined` | User whose client runs the query. |
| `queryData` | `object` | `undefined` | JSON-serializable data passed to the query handler. |
| `timeout?` | `number` | `10000` | Milliseconds to wait for an answer. Defaults to `10000`. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`any`\>. Whatever the query handler returns.

#### Example

```ts
const uuid = await queryUtils.query('createActor', queryUtils.gmUser(), {actorData});
```
