[CAT API](../wiki/API) / documentUtils

# documentUtils

```ts
documentUtils: object;
```

Defined in: [utilities/documentUtils.mjs:349](https://github.com/chrisk123999/covens-automation-toolkit/blob/b96e82c169680c47c571cf795576d64f3754b08e/scripts/utilities/documentUtils.mjs#L349)

## Type Declaration

### createEmbeddedDocuments

```ts
createEmbeddedDocuments: (document: Document, type: string, updates: object[], options?: object) => Promise<Document[] | undefined>;
```

Create embedded documents, delegating to a GM when the user lacks permission.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `Document` | Document to act on. |
| `type` | `string` | Embedded document name, such as `Item`. |
| `updates` | `object`[] | Document data to apply. |
| `options?` | `object` | Additional options. |

#### Returns

`Promise`\<`Document`[] \| `undefined`\>

### deleteDocument

```ts
deleteDocument: (document: Document, options?: object) => Promise<Document>;
```

Delete a document, delegating to a GM when the user lacks permission.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `Document` | Document to act on. |
| `options?` | \{ `forceGM?`: `boolean`; `options?`: `object`; \} | Additional options. |
| `options.forceGM?` | `boolean` | Delete through a GM even when the user has permission. |
| `options.options?` | `object` | Passed to the deletion. |

#### Returns

`Promise`\<`Document`\>

The now deleted document. Already deleted or in-flight deletions are skipped.

### deleteEmbeddedDocuments

```ts
deleteEmbeddedDocuments: (document: Document, type: string, ids: string[], options?: object) => Promise<Document[] | undefined>;
```

Delete embedded documents, delegating to a GM when the user lacks permission.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `Document` | Document to act on. |
| `type` | `string` | Embedded document name, such as `ActiveEffect`. |
| `ids` | `string`[] | Ids of the embedded documents to delete. |
| `options?` | \{ `forceGM?`: `boolean`; `options?`: `object`; \} | Additional options. |
| `options.forceGM?` | `boolean` | Delete through a GM even when the user has permission. |
| `options.options?` | `object` | Passed to the deletion. |

#### Returns

`Promise`\<`Document`[] \| `undefined`\>

### exportDocument

```ts
exportDocument: (document: Document, options?: object) => void;
```

Save a document's JSON with every description blanked.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `Document` | Document to act on. |
| `options?` | \{ `automation?`: `boolean`; \} | Additional options. |
| `options.automation?` | `boolean` | Include CAT automation info for the document and its items. |

#### Returns

`void`

### getBaseEffectData

```ts
getBaseEffectData: (document: Document, options?: object) => object;
```

Build effect data from scratch, rather than from an effect already on a document.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `Document` | An activity supplies the duration when one is not passed. A spell or magical item makes the effect magical. |
| `options?` | \{ `buildOptions?`: `CatEffectData`; `changes?`: `object`[]; `duration?`: `any`; `identifier?`: `string`; `img?`: `string`; `name?`: `string`; `origin?`: `string`; \} | Additional options. |
| `options.buildOptions?` | `CatEffectData` | See CatEffectData |
| `options.changes?` | `object`[] | Stored as `system.changes`. |
| `options.duration?` | `any` | Effect duration data. |
| `options.identifier?` | `string` | The CAT identifier other macros will look this effect up by. |
| `options.img?` | `string` | Effect icon. |
| `options.name?` | `string` | Effect name. |
| `options.origin?` | `string` | Uuid the effect originates from. |

#### Returns

`object`

Effect data ready for creation.

### getEffectByIdentifier

```ts
getEffectByIdentifier: (document: Document, identifier: string, options?: object) => any;
```

Get an effect on this document by its identifier.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `Document` | Document to act on. |
| `identifier` | `string` | Identifier to match. |
| `options?` | \{ `includeItemEffects?`: `boolean`; `multiple?`: `boolean`; `sourceActor?`: `any`; \} | Additional options. |
| `options.includeItemEffects?` | `boolean` | Also search the effects on the actor's items. |
| `options.multiple?` | `boolean` | Return every match rather than the first. |
| `options.sourceActor?` | `any` | Only match effects whose origin activity belongs to this actor. |

#### Returns

`any`

### getEffectData

```ts
getEffectData: (document: any, id: string, options?: object) => any;
```

Build an effect based on one attached to an item.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `any` | An item or activity from which to fetch an effect by id. |
| `id` | `string` | Id of the effect on the source document. |
| `options?` | \{ `catData?`: `CatEffectData`; `concentrationItem?`: `any`; `duration?`: `any`; \} | Additional options. |
| `options.catData?` | `CatEffectData` | See CatEffectData |
| `options.concentrationItem?` | `any` | An item used to fetch a concentration effect, which is assigned as the origin for this effect. |
| `options.duration?` | `any` | Effect duration, fetched from document if absent. |

#### Returns

`any`

### getIdentifier

```ts
getIdentifier: (document: Document, options?: object) => string | undefined;
```

Get the identifier macros use to look this document up.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `Document` | Document to act on. |
| `options?` | \{ `documentType?`: `string`; \} | Additional options. |
| `options.documentType?` | `string` | Override the type used to pick where the identifier lives. |

#### Returns

`string` \| `undefined`

### getMatchFeatType

```ts
getMatchFeatType: (document: Document) => string | undefined;
```

The feature type used for automation matching. Features on an NPC with a class item match class automations like a PC's.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `Document` | Document to act on. |

#### Returns

`string` \| `undefined`

### getMonsterIdentifier

```ts
getMonsterIdentifier: (document: Document) => string | undefined;
```

Get the monster identifier for a document's automations.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `Document` | Document to act on. |

#### Returns

`string` \| `undefined`

### getRules

```ts
getRules: (document: Document, options?: object) => "all" | "2014" | "2024" | undefined;
```

The rules edition this document belongs to. Items carry it on their source data; everything else carries it on the automation flag.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `Document` | Document to act on. |
| `options?` | \{ `documentType?`: `string`; \} | Additional options. |
| `options.documentType?` | `string` | Override the type used to pick where the rules live. |

#### Returns

`"all"` \| `"2014"` \| `"2024"` \| `undefined`

### getSavedCastData

```ts
getSavedCastData: (document: Document) => object;
```

Get the cast data stashed on any supported document type.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `Document` | Document to act on. |

#### Returns

`object`

Values are -1 when nothing is stashed.

##### baseLevel

```ts
baseLevel: number;
```

##### castLevel

```ts
castLevel: number;
```

##### saveDC

```ts
saveDC: number;
```

### getSource

```ts
getSource: (document: Document) => string | undefined;
```

Get the module that registered this document's automation.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `Document` | Document to act on. |

#### Returns

`string` \| `undefined`

### getVersion

```ts
getVersion: (document: Document) => string | undefined;
```

Get the version of the automation registered on this document.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `Document` | Document to act on. |

#### Returns

`string` \| `undefined`

### makeDependent

```ts
makeDependent: (parentDocument: Document, childDocuments?: Document[]) => Promise<void>;
```

Tie documents to a parent so they are deleted along with it.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `parentDocument` | `Document` | `undefined` | Document the others depend on. |
| `childDocuments?` | `Document`[] | `[]` | Documents deleted alongside the parent. |

#### Returns

`Promise`\<`void`\>

### modifyBatch

```ts
modifyBatch: (operations: DatabaseWriteOperation[]) => Promise<Document[][]>;
```

Run several document operations in one batch, applied all or nothing, delegating to a GM when the user lacks permission.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `operations` | `DatabaseWriteOperation`[] | Write operations to run together. |

#### Returns

`Promise`\<`Document`[][]\>

### setFlag

```ts
setFlag: (document: Document, scope: string, key: string, value: any) => Promise<Document>;
```

Set a flag on a document, delegating to a GM when the user lacks permission.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `Document` | Document to act on. |
| `scope` | `string` | Module id owning the flag. |
| `key` | `string` | Flag key, below the scope. |
| `value` | `any` | Value to store. |

#### Returns

`Promise`\<`Document`\>

### stripDescriptions

```ts
stripDescriptions: (data: any, inside?: boolean) => any;
```

Blank every string nested under a description key, at any depth.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `data` | `any` | `undefined` | Document source data, modified in place. |
| `inside?` | `boolean` | `false` | Whether data already sits under a description key. |

#### Returns

`any`

### update

```ts
update: (document: Document, updates: object, options?: object) => Promise<any>;
```

Update a document, delegating to a GM when the user lacks permission.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `Document` | Document to act on. |
| `updates` | `object` | Document data to apply. |
| `options?` | `object` | Additional options. |

#### Returns

`Promise`\<`any`\>

Only returned when the update went through a GM.

### updateEmbeddedDocuments

```ts
updateEmbeddedDocuments: (document: Document, type: string, updates: object[], options?: object) => Promise<Document[]>;
```

Update embedded documents, delegating to a GM when the user lacks permission.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `Document` | Document to act on. |
| `type` | `string` | Embedded document name, such as `Token`. |
| `updates` | `object`[] | Each entry needs an `_id`. |
| `options?` | `object` | Additional options. |

#### Returns

`Promise`\<`Document`[]\>
