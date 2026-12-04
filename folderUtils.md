[CAT API](../wiki/API) / folderUtils

# folderUtils

Folder creation and folder contents across the world and Actor compendiums.

## Functions

### [createFolder()](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b211df9c4d6fce524ba4fe057b00193c7a2d6bf/scripts/utilities/folderUtils.mjs#L14)

```ts
function createFolder(folderData: object): Promise<
  | Folder
| undefined>;
```

Create a folder through the GM client from [queryUtils.gmUser](../wiki/queryUtils#gmuser), even when the caller is the GM. Throws if the
query fails or times out.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `folderData` | `object` | Folder creation data. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Folder`](https://foundryvtt.com/api/v14/classes/foundry.documents.Folder.html) \| `undefined`\>. Undefined if the created folder is not found on this client.

#### Example

```ts
const folder = await folderUtils.createFolder({name: 'CAT Summons', type: 'Actor'});
```

***

### [getActorsInFolder()](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b211df9c4d6fce524ba4fe057b00193c7a2d6bf/scripts/utilities/folderUtils.mjs#L26)

```ts
function getActorsInFolder(folderName: string): Promise<Actor[]>;
```

Get the world actors in any folder with this name, followed by the actors in same-named folders of every Actor
compendium. Compendium actors are loaded in full. Only the folder's own contents count, not subfolders.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `folderName` | `string` | Folder name to match. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html)[]\>

#### Example

```ts
const summons = await folderUtils.getActorsInFolder('Find Familiar');
```
