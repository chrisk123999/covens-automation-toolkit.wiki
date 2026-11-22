[CAT API](../wiki/API) / documentUtils

# documentUtils

Document writes routed through a GM, flags, identifiers and effect data.

## Functions

### createEmbeddedDocuments()

```ts
function createEmbeddedDocuments(
   document: Document, 
   type: string, 
   updates: object[], 
   options?: object
): Promise<
  | Document[]
| undefined>;
```

Defined in: [utilities/documentUtils.mjs:146](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/documentUtils.mjs#L146)

Create embedded documents, delegating to a GM when the user lacks permission.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to act on. |
| `type` | `string` | Embedded document name, such as `Item`. |
| `updates` | `object`[] | Document data to apply. |
| `options?` | `object` | Additional options. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)[]
  \| `undefined`\>

***

### deleteDocument()

```ts
function deleteDocument(document: Document, options?: object): Promise<Document>;
```

Defined in: [utilities/documentUtils.mjs:119](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/documentUtils.mjs#L119)

Delete a document, delegating to a GM when the user lacks permission.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to act on. |
| `options?` | \{ `forceGM?`: `boolean`; `options?`: `object`; \} | Additional options. |
| `options.forceGM?` | `boolean` | Delete through a GM even when the user has permission. |
| `options.options?` | `object` | Passed to the deletion. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)\>

The now deleted document. Already deleted or in-flight deletions are skipped.

***

### deleteEmbeddedDocuments()

```ts
function deleteEmbeddedDocuments(
   document: Document, 
   type: string, 
   ids: string[], 
   options?: object
): Promise<
  | Document[]
| undefined>;
```

Defined in: [utilities/documentUtils.mjs:99](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/documentUtils.mjs#L99)

Delete embedded documents, delegating to a GM when the user lacks permission.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to act on. |
| `type` | `string` | Embedded document name, such as `ActiveEffect`. |
| `ids` | `string`[] | Ids of the embedded documents to delete. |
| `options?` | \{ `forceGM?`: `boolean`; `options?`: `object`; \} | Additional options. |
| `options.forceGM?` | `boolean` | Delete through a GM even when the user has permission. |
| `options.options?` | `object` | Passed to the deletion. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)[]
  \| `undefined`\>

***

### exportDocument()

```ts
function exportDocument(document: Document, options?: object): void;
```

Defined in: [utilities/documentUtils.mjs:342](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/documentUtils.mjs#L342)

Save a document's JSON with every description blanked.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to act on. |
| `options?` | \{ `automation?`: `boolean`; \} | Additional options. |
| `options.automation?` | `boolean` | Include CAT automation info for the document and its items. |

#### Returns

`void`

***

### getBaseEffectData()

```ts
function getBaseEffectData(document: Document, options?: object): object;
```

Defined in: [utilities/documentUtils.mjs:291](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/documentUtils.mjs#L291)

Build effect data from scratch, rather than from an effect already on a document.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | An activity supplies the duration when one is not passed. A spell or magical item makes the effect magical. |
| `options?` | \{ `buildOptions?`: [`CatEffectData`](../wiki/dataUtils#cateffectdata); `changes?`: `object`[]; `duration?`: `any`; `identifier?`: `string`; `img?`: `string`; `name?`: `string`; `origin?`: `string`; \} | Additional options. |
| `options.buildOptions?` | [`CatEffectData`](../wiki/dataUtils#cateffectdata) | See `CatEffectData` |
| `options.changes?` | `object`[] | Stored as `system.changes`. |
| `options.duration?` | `any` | Effect duration data. |
| `options.identifier?` | `string` | The CAT identifier other macros will look this effect up by. |
| `options.img?` | `string` | Effect icon. |
| `options.name?` | `string` | Effect name. |
| `options.origin?` | `string` | Uuid the effect originates from. |

#### Returns

`object`

Effect data ready for creation.

***

### getEffectByIdentifier()

```ts
function getEffectByIdentifier(
   document: Document, 
   identifier: string, 
   options?: object
): 
  | ActiveEffect
  | ActiveEffect[]
  | undefined;
```

Defined in: [utilities/documentUtils.mjs:216](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/documentUtils.mjs#L216)

Get an effect on this document by its identifier.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to act on. |
| `identifier` | `string` | Identifier to match. |
| `options?` | \{ `includeItemEffects?`: `boolean`; `multiple?`: `boolean`; `sourceActor?`: [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs); \} | Additional options. |
| `options.includeItemEffects?` | `boolean` | Also search the effects on the actor's items. |
| `options.multiple?` | `boolean` | Return every match rather than the first. |
| `options.sourceActor?` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Only match effects whose origin activity belongs to this actor. |

#### Returns

  \| [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html)
  \| [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html)[]
  \| `undefined`

***

### getEffectData()

```ts
function getEffectData(
   document: 
  | Item
  | BaseActivityData, 
   id: string, 
   options?: object
): object | undefined;
```

Defined in: [utilities/documentUtils.mjs:266](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/documentUtils.mjs#L266)

Build an effect based on one attached to an item.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | \| [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html) \| [`BaseActivityData`](https://github.com/foundryvtt/dnd5e/blob/master/module/data/activity/base-activity.mjs) | An item or activity from which to fetch an effect by `id`. |
| `id` | `string` | Id of the effect on the source document. |
| `options?` | \{ `catData?`: [`CatEffectData`](../wiki/dataUtils#cateffectdata); `concentrationItem?`: [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html); `duration?`: `any`; \} | Additional options. |
| `options.catData?` | [`CatEffectData`](../wiki/dataUtils#cateffectdata) | CAT effect flags. |
| `options.concentrationItem?` | [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html) | An item used to fetch a concentration effect, which is assigned as the origin for this effect. |
| `options.duration?` | `any` | Effect duration, fetched from `document` if absent. |

#### Returns

`object` \| `undefined`

Undefined when the effect is missing.

***

### getIdentifier()

```ts
function getIdentifier(document: Document, options?: object): string | undefined;
```

Defined in: [utilities/documentUtils.mjs:34](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/documentUtils.mjs#L34)

Get the identifier macros use to look this document up.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to act on. |
| `options?` | \{ `documentType?`: `string`; \} | Additional options. |
| `options.documentType?` | `string` | Override the type used to pick where the identifier lives. |

#### Returns

`string` \| `undefined`

***

### getMatchFeatType()

```ts
function getMatchFeatType(document: Document): string | undefined;
```

Defined in: [utilities/documentUtils.mjs:55](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/documentUtils.mjs#L55)

The feature type used for automation matching. Features on an NPC with a class item match class automations like a PC's.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to act on. |

#### Returns

`string` \| `undefined`

***

### getMonsterIdentifier()

```ts
function getMonsterIdentifier(document: Document): string | undefined;
```

Defined in: [utilities/documentUtils.mjs:46](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/documentUtils.mjs#L46)

Get the monster identifier for a document's automations.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to act on. |

#### Returns

`string` \| `undefined`

***

### getRules()

```ts
function getRules(document: Document, options?: object): "2014" | "2024" | "all" | undefined;
```

Defined in: [utilities/documentUtils.mjs:16](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/documentUtils.mjs#L16)

The rules edition this document belongs to. Items carry it on their source data; everything else carries it on the automation flag.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to act on. |
| `options?` | \{ `documentType?`: `string`; \} | Additional options. |
| `options.documentType?` | `string` | Override the type used to pick where the rules live. |

#### Returns

`"2014"` \| `"2024"` \| `"all"` \| `undefined`

***

### getSavedCastData()

```ts
function getSavedCastData(document: Document): object;
```

Defined in: [utilities/documentUtils.mjs:72](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/documentUtils.mjs#L72)

Get the cast data stashed on any supported document type.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to act on. |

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

***

### getSource()

```ts
function getSource(document: Document): string | undefined;
```

Defined in: [utilities/documentUtils.mjs:24](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/documentUtils.mjs#L24)

Get the module that registered this document's automation.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to act on. |

#### Returns

`string` \| `undefined`

***

### getVersion()

```ts
function getVersion(document: Document): string | undefined;
```

Defined in: [utilities/documentUtils.mjs:64](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/documentUtils.mjs#L64)

Get the version of the automation registered on this document.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to act on. |

#### Returns

`string` \| `undefined`

***

### makeDependent()

```ts
function makeDependent(parentDocument: Document, childDocuments?: Document[]): Promise<void>;
```

Defined in: [utilities/documentUtils.mjs:233](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/documentUtils.mjs#L233)

Tie documents to a parent so they are deleted along with it.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `parentDocument` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | `undefined` | Document the others depend on. |
| `childDocuments?` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)[] | `[]` | Documents deleted alongside the parent. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

***

### modifyBatch()

```ts
function modifyBatch(operations: DatabaseWriteOperation[]): Promise<Document[][]>;
```

Defined in: [utilities/documentUtils.mjs:242](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/documentUtils.mjs#L242)

Run several document operations in one batch, applied all or nothing, delegating to a GM when the user lacks permission.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `operations` | `DatabaseWriteOperation`[] | Write operations to run together. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)[][]\>

***

### setFlag()

```ts
function setFlag(
   document: Document, 
   scope: string, 
   key: string, 
   value: any
): Promise<Document>;
```

Defined in: [utilities/documentUtils.mjs:196](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/documentUtils.mjs#L196)

Set a flag on a document, delegating to a GM when the user lacks permission.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to act on. |
| `scope` | `string` | Module id owning the flag. |
| `key` | `string` | Flag key, below the scope. |
| `value` | `any` | Value to store. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)\>

***

### stripDescriptions()

```ts
function stripDescriptions(data: any, inside?: boolean): any;
```

Defined in: [utilities/documentUtils.mjs:313](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/documentUtils.mjs#L313)

Blank every string nested under a description key, at any depth.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `data` | `any` | `undefined` | Document source data, modified in place. |
| `inside?` | `boolean` | `false` | Whether data already sits under a description key. |

#### Returns

`any`

***

### update()

```ts
function update(
   document: Document, 
   updates: object, 
   options?: object
): Promise<
  | Document
| undefined>;
```

Defined in: [utilities/documentUtils.mjs:162](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/documentUtils.mjs#L162)

Update a document, delegating to a GM when the user lacks permission.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to act on. |
| `updates` | `object` | Document data to apply. |
| `options?` | `object` | Additional options. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)
  \| `undefined`\>

Only returned when the update went through a GM.

***

### updateEmbeddedDocuments()

```ts
function updateEmbeddedDocuments(
   document: Document, 
   type: string, 
   updates: object[], 
   options?: object
): Promise<Document[]>;
```

Defined in: [utilities/documentUtils.mjs:179](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/documentUtils.mjs#L179)

Update embedded documents, delegating to a GM when the user lacks permission.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to act on. |
| `type` | `string` | Embedded document name, such as `Token`. |
| `updates` | `object`[] | Each entry needs an `_id`. |
| `options?` | `object` | Additional options. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)[]\>
