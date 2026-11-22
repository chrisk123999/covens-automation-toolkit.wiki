[CAT API](../wiki/API) / folderUtils

# folderUtils

```ts
folderUtils: object;
```

Defined in: [utilities/folderUtils.mjs:26](https://github.com/chrisk123999/covens-automation-toolkit/blob/b96e82c169680c47c571cf795576d64f3754b08e/scripts/utilities/folderUtils.mjs#L26)

## Type Declaration

### createFolder

```ts
createFolder: (folderData: object) => Promise<any>;
```

Create a folder through a GM, since players cannot create them.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `folderData` | `object` | Folder creation data. |

#### Returns

`Promise`\<`any`\>

Undefined if the GM did not create it.

### getActorsInFolder

```ts
getActorsInFolder: (folderName: string) => Promise<Actor[]>;
```

World actors in a folder with this name, followed by actors in same-named folders of every Actor compendium.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `folderName` | `string` | Folder name to match. |

#### Returns

`Promise`\<`Actor`[]\>
