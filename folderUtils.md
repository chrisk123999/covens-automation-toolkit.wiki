[CAT API](../wiki/API) / folderUtils

# folderUtils

Folder creation and contents.

## Functions

### createFolder()

```ts
function createFolder(folderData: object): Promise<
  | Folder
| undefined>;
```

Defined in: [utilities/folderUtils.mjs:11](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/folderUtils.mjs#L11)

Create a folder through a GM, since players cannot create them.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `folderData` | `object` | Folder creation data. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| [`Folder`](https://foundryvtt.com/api/v14/classes/foundry.documents.Folder.html)
  \| `undefined`\>

Undefined if the GM did not create it.

***

### getActorsInFolder()

```ts
function getActorsInFolder(folderName: string): Promise<Actor[]>;
```

Defined in: [utilities/folderUtils.mjs:20](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/folderUtils.mjs#L20)

World actors in a folder with this name, followed by actors in same-named folders of every Actor compendium.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `folderName` | `string` | Folder name to match. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html)[]\>
