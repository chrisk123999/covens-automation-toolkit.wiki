[CAT API](../wiki/API) / documentUtils

# documentUtils

> **documentUtils**: `object`

Defined in: [utilities/documentUtils.mjs:349](https://github.com/chrisk123999/covens-automation-toolkit/blob/fbc6e7f2e5c21b30bf216b1f7e4576964aa68d51/scripts/utilities/documentUtils.mjs#L349)

## Type Declaration

### createEmbeddedDocuments

> **createEmbeddedDocuments**: (`document`, `type`, `updates`, `options?`) => `Promise`\<`Document`[] \| `undefined`\>

Create embedded documents, delegating to a GM when the user lacks permission.

#### Parameters

##### document

`Document`

Document to act on.

##### type

`string`

Embedded document name, such as `Item`.

##### updates

`object`[]

Document data to apply.

##### options?

`object`

Additional options.

#### Returns

`Promise`\<`Document`[] \| `undefined`\>

### deleteDocument

> **deleteDocument**: (`document`, `options?`) => `Promise`\<`Document`\>

Delete a document, delegating to a GM when the user lacks permission.

#### Parameters

##### document

`Document`

Document to act on.

##### options?

Additional options.

###### forceGM?

`boolean` = `false`

Delete through a GM even when the user has permission.

###### options?

`object`

Passed to the deletion.

#### Returns

`Promise`\<`Document`\>

The now deleted document. Already deleted or in-flight deletions are skipped.

### deleteEmbeddedDocuments

> **deleteEmbeddedDocuments**: (`document`, `type`, `ids`, `options?`) => `Promise`\<`Document`[] \| `undefined`\>

Delete embedded documents, delegating to a GM when the user lacks permission.

#### Parameters

##### document

`Document`

Document to act on.

##### type

`string`

Embedded document name, such as `ActiveEffect`.

##### ids

`string`[]

Ids of the embedded documents to delete.

##### options?

Additional options.

###### forceGM?

`boolean` = `false`

Delete through a GM even when the user has permission.

###### options?

`object`

Passed to the deletion.

#### Returns

`Promise`\<`Document`[] \| `undefined`\>

### exportDocument

> **exportDocument**: (`document`, `options?`) => `void`

Save a document's JSON with every description blanked.

#### Parameters

##### document

`Document`

Document to act on.

##### options?

Additional options.

###### automation?

`boolean` = `false`

Include CAT automation info for the document and its items.

#### Returns

`void`

### getBaseEffectData

> **getBaseEffectData**: (`document`, `options?`) => `object`

Build effect data from scratch, rather than from an effect already on a document.

#### Parameters

##### document

`Document`

An activity supplies the duration when one is not passed. A spell or magical item makes the effect magical.

##### options?

Additional options.

###### buildOptions?

`CatEffectData`

See CatEffectData

###### changes?

`object`[] = `[]`

Stored as `system.changes`.

###### duration?

`any`

Effect duration data.

###### identifier?

`string`

The CAT identifier other macros will look this effect up by.

###### img?

`string`

Effect icon.

###### name?

`string`

Effect name.

###### origin?

`string`

Uuid the effect originates from.

#### Returns

`object`

Effect data ready for creation.

### getEffectByIdentifier

> **getEffectByIdentifier**: (`document`, `identifier`, `options?`) => `any`

Get an effect on this document by its identifier.

#### Parameters

##### document

`Document`

Document to act on.

##### identifier

`string`

Identifier to match.

##### options?

Additional options.

###### includeItemEffects?

`boolean`

Also search the effects on the actor's items.

###### multiple?

`boolean`

Return every match rather than the first.

###### sourceActor?

`any`

Only match effects whose origin activity belongs to this actor.

#### Returns

`any`

### getEffectData

> **getEffectData**: (`document`, `id`, `options?`) => `any`

Build an effect based on one attached to an item.

#### Parameters

##### document

`any`

An item or activity from which to fetch an effect by id.

##### id

`string`

Id of the effect on the source document.

##### options?

Additional options.

###### catData?

`CatEffectData`

See CatEffectData

###### concentrationItem?

`any`

An item used to fetch a concentration effect, which is assigned as the origin for this effect.

###### duration?

`any`

Effect duration, fetched from document if absent.

#### Returns

`any`

### getIdentifier

> **getIdentifier**: (`document`, `options?`) => `string` \| `undefined`

Get the identifier macros use to look this document up.

#### Parameters

##### document

`Document`

Document to act on.

##### options?

Additional options.

###### documentType?

`string` = `document.documentName`

Override the type used to pick where the identifier lives.

#### Returns

`string` \| `undefined`

### getMatchFeatType

> **getMatchFeatType**: (`document`) => `string` \| `undefined`

The feature type used for automation matching. Features on an NPC with a class item match class automations like a PC's.

#### Parameters

##### document

`Document`

Document to act on.

#### Returns

`string` \| `undefined`

### getMonsterIdentifier

> **getMonsterIdentifier**: (`document`) => `string` \| `undefined`

Get the monster identifier for a document's automations.

#### Parameters

##### document

`Document`

Document to act on.

#### Returns

`string` \| `undefined`

### getRules

> **getRules**: (`document`, `options?`) => `"all"` \| `"2014"` \| `"2024"` \| `undefined`

The rules edition this document belongs to. Items carry it on their source data; everything else carries it on the automation flag.

#### Parameters

##### document

`Document`

Document to act on.

##### options?

Additional options.

###### documentType?

`string` = `document.documentName`

Override the type used to pick where the rules live.

#### Returns

`"all"` \| `"2014"` \| `"2024"` \| `undefined`

### getSavedCastData

> **getSavedCastData**: (`document`) => `object`

Get the cast data stashed on any supported document type.

#### Parameters

##### document

`Document`

Document to act on.

#### Returns

`object`

Values are -1 when nothing is stashed.

##### baseLevel

> **baseLevel**: `number`

##### castLevel

> **castLevel**: `number`

##### saveDC

> **saveDC**: `number`

### getSource

> **getSource**: (`document`) => `string` \| `undefined`

Get the module that registered this document's automation.

#### Parameters

##### document

`Document`

Document to act on.

#### Returns

`string` \| `undefined`

### getVersion

> **getVersion**: (`document`) => `string` \| `undefined`

Get the version of the automation registered on this document.

#### Parameters

##### document

`Document`

Document to act on.

#### Returns

`string` \| `undefined`

### makeDependent

> **makeDependent**: (`parentDocument`, `childDocuments?`) => `Promise`\<`void`\>

Tie documents to a parent so they are deleted along with it.

#### Parameters

##### parentDocument

`Document`

Document the others depend on.

##### childDocuments?

`Document`[] = `[]`

Documents deleted alongside the parent.

#### Returns

`Promise`\<`void`\>

### modifyBatch

> **modifyBatch**: (`operations`) => `Promise`\<`Document`[][]\>

Run several document operations in one batch, applied all or nothing, delegating to a GM when the user lacks permission.

#### Parameters

##### operations

`DatabaseWriteOperation`[]

Write operations to run together.

#### Returns

`Promise`\<`Document`[][]\>

### setFlag

> **setFlag**: (`document`, `scope`, `key`, `value`) => `Promise`\<`Document`\>

Set a flag on a document, delegating to a GM when the user lacks permission.

#### Parameters

##### document

`Document`

Document to act on.

##### scope

`string`

Module id owning the flag.

##### key

`string`

Flag key, below the scope.

##### value

`any`

Value to store.

#### Returns

`Promise`\<`Document`\>

### stripDescriptions

> **stripDescriptions**: (`data`, `inside?`) => `any`

Blank every string nested under a description key, at any depth.

#### Parameters

##### data

`any`

Document source data, modified in place.

##### inside?

`boolean` = `false`

Whether data already sits under a description key.

#### Returns

`any`

### update

> **update**: (`document`, `updates`, `options?`) => `Promise`\<`any`\>

Update a document, delegating to a GM when the user lacks permission.

#### Parameters

##### document

`Document`

Document to act on.

##### updates

`object`

Document data to apply.

##### options?

`object`

Additional options.

#### Returns

`Promise`\<`any`\>

Only returned when the update went through a GM.

### updateEmbeddedDocuments

> **updateEmbeddedDocuments**: (`document`, `type`, `updates`, `options?`) => `Promise`\<`Document`[]\>

Update embedded documents, delegating to a GM when the user lacks permission.

#### Parameters

##### document

`Document`

Document to act on.

##### type

`string`

Embedded document name, such as `Token`.

##### updates

`object`[]

Each entry needs an `_id`.

##### options?

`object`

Additional options.

#### Returns

`Promise`\<`Document`[]\>
