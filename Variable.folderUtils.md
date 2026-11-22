[CAT API](../wiki/API) / folderUtils

# folderUtils

> **folderUtils**: `object`

Defined in: [utilities/folderUtils.mjs:26](https://github.com/chrisk123999/covens-automation-toolkit/blob/fbc6e7f2e5c21b30bf216b1f7e4576964aa68d51/scripts/utilities/folderUtils.mjs#L26)

## Type Declaration

### createFolder

> **createFolder**: (`folderData`) => `Promise`\<`any`\>

Create a folder through a GM, since players cannot create them.

#### Parameters

##### folderData

`object`

Folder creation data.

#### Returns

`Promise`\<`any`\>

Undefined if the GM did not create it.

### getActorsInFolder

> **getActorsInFolder**: (`folderName`) => `Promise`\<`Actor`[]\>

World actors in a folder with this name, followed by actors in same-named folders of every Actor compendium.

#### Parameters

##### folderName

`string`

Folder name to match.

#### Returns

`Promise`\<`Actor`[]\>
