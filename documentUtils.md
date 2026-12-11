[CAT API](../wiki/API) / documentUtils

# documentUtils

Document reads and writes. Writes go through a GM when the user doesn't own the document, and the readers cover CAT
identifiers, rules, cast data and effect data.

## Functions

### [createEmbeddedDocuments()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/documentUtils.mjs#L181)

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

Create embedded documents. A user who doesn't own the document, or its actor, sends the creation to a GM.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Parent to create the documents on. |
| `type` | `string` | Embedded document name, such as `Item`. |
| `updates` | `object`[] | Data for each new document. |
| `options?` | `object` | Passed to the creation. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)[] \| `undefined`\>. The created documents. Undefined when the GM query fails.

#### Example

```ts
const [created] = await documentUtils.createEmbeddedDocuments(actor, 'Item', [itemData]);
```

***

### [deleteDocument()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/documentUtils.mjs#L152)

```ts
function deleteDocument(document: Document, options?: object): Promise<Document>;
```

Delete a document. A user who can't delete it sends the deletion to a GM. A document that is already gone, or already
being deleted, is skipped.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to delete. |
| `options?` | \{ `forceGM?`: `boolean`; `options?`: `object`; \} | Additional options. |
| `options.forceGM?` | `boolean` | Delete through a GM even when the user has permission. |
| `options.options?` | `object` | Passed to the deletion. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)\>. The document passed in, once the deletion has finished.

#### Example

```ts
await documentUtils.deleteDocument(effect);
```

***

### [deleteEmbeddedDocuments()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/documentUtils.mjs#L129)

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

Delete embedded documents. A user who doesn't own the document, or its actor, sends the deletion to a GM.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Parent of the documents to delete. |
| `type` | `string` | Embedded document name, such as `ActiveEffect`. |
| `ids` | `string`[] | Ids of the embedded documents to delete. |
| `options?` | \{ `forceGM?`: `boolean`; `options?`: `object`; \} | Additional options. |
| `options.forceGM?` | `boolean` | Delete through a GM even when the user has permission. |
| `options.options?` | `object` | Passed to the deletion. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)[] \| `undefined`\>. The deleted documents. Undefined when the GM query fails.

#### Example

```ts
await documentUtils.deleteEmbeddedDocuments(actor, 'ActiveEffect', effects.map(effect => effect.id));
```

***

### [exportDocument()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/documentUtils.mjs#L436)

```ts
function exportDocument(document: Document, options?: object): void;
```

Download a document's JSON with every description blanked by [stripDescriptions](../wiki/documentUtils#stripdescriptions). The data is stamped with the
world, uuid, core version and system version it came from.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to export. |
| `options?` | \{ `automation?`: `boolean`; \} | Additional options. |
| `options.automation?` | `boolean` | Add a `catAutomation` entry with the automation status and match to the document and each of its items. |

**Returns:** `void`

#### Example

```ts
documentUtils.exportDocument(actor, {automation: true});
```

***

### [getBaseEffectData()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/documentUtils.mjs#L378)

```ts
function getBaseEffectData(document: Document, options?: object): object;
```

Build effect creation data from scratch. A spell or magical item marks the effect magical, and an activity supplies
the duration when none is passed. Any other option is a [CatEffectData](../wiki/dataUtils#cateffectdata) property applied with
[dataUtils.buildEffectData](../wiki/dataUtils#buildeffectdata).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Item or activity the effect comes from. |
| `options?` | \{ `changes?`: `object`[]; `duration?`: `any`; `identifier?`: `string`; `img?`: `string`; `name?`: `string`; `origin?`: `string`; \} | Additional options. |
| `options.changes?` | `object`[] | Stored as `system.changes`. |
| `options.duration?` | `any` | Effect duration. |
| `options.identifier?` | `string` | CAT identifier other macros look this effect up by. |
| `options.img?` | `string` | Effect icon. |
| `options.name?` | `string` | Effect name. |
| `options.origin?` | `string` | Uuid the effect originates from. |

**Returns:** `object`. Effect data ready for creation.

#### Example

```ts
const effectData = documentUtils.getBaseEffectData(workflow.activity, {
    name: workflow.item.name, img: workflow.item.img, origin: workflow.activity.uuid, identifier: 'blessed',
    changes: [{key: 'system.rolls.attack.bonus', type: 'add', value: '1d4'}]
});
```

***

### [getEffectByIdentifier()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/documentUtils.mjs#L264)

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

Find an effect on an actor or item by its identifier, read with [getIdentifier](../wiki/documentUtils#getidentifier). Returns undefined for any
other document type.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Actor or item to search. |
| `identifier` | `string` | Identifier to match. |
| `options?` | \{ `includeItemEffects?`: `boolean`; `multiple?`: `boolean`; `sourceActor?`: [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs); \} | Additional options. |
| `options.includeItemEffects?` | `boolean` | On an actor, also search the effects on its items. |
| `options.multiple?` | `boolean` | Return an array of every match rather than the first. |
| `options.sourceActor?` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Only match effects whose origin activity belongs to this actor. |

**Returns:** [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html) \| [`ActiveEffect`](https://foundryvtt.com/api/v14/classes/foundry.documents.ActiveEffect.html)[] \| `undefined`

#### Example

```ts
const effect = documentUtils.getEffectByIdentifier(target.actor, 'hexed', {sourceActor: actor});
```

***

### [getEffectData()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/documentUtils.mjs#L330)

```ts
function getEffectData(
   document: 
  | Item
  | BaseActivityData, 
   id: string, 
   options?: object
): object | undefined;
```

Copy an effect from an item, or from an activity's item, as creation data without an `_id`. The origin is the source
effect, and an activity source applies its own duration and changes. Any other option is a [CatEffectData](../wiki/dataUtils#cateffectdata)
property applied with [dataUtils.buildEffectData](../wiki/dataUtils#buildeffectdata).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | \| [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html) \| [`BaseActivityData`](https://github.com/foundryvtt/dnd5e/blob/master/module/data/activity/base-activity.mjs) | Item or activity holding the effect. |
| `id` | `string` | Id of the effect on the item. |
| `options?` | \{ `concentrationItem?`: \| `boolean` \| [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html); `duration?`: `any`; \} | Additional options. |
| `options.concentrationItem?` | \| `boolean` \| [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html) | When set, the origin is the actor's concentration effect for this item, or for `document`'s item when `true`. |
| `options.duration?` | `any` | Replaces the effect's duration and skips the activity's applied changes. |

**Returns:** `object` \| `undefined`. Effect data. Undefined when the effect is missing.

#### Example

```ts
const effectData = documentUtils.getEffectData(workflow.activity, sourceEffect.id, {rules: '2024', specialDuration: ['turnEnd']});
await effectUtils.createEffects(target.actor, [effectData]);
```

***

### [getIdentifier()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/documentUtils.mjs#L50)

```ts
function getIdentifier(document: Document, options?: object): string | undefined;
```

The identifier macros use to look this document up. Activities use their `identifier`. Items use `system.identifier`,
falling back to the system's identifier formatted from the name like `Item5e#identifier`. Every other document uses
the CAT identifier flag, falling back to its slugified name.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to read from. |
| `options?` | \{ `documentType?`: `string`; \} | Additional options. |
| `options.documentType?` | `string` | Read the identifier as if the document were this type. Defaults to the document's own type. |

**Returns:** `string` \| `undefined`

#### Example

```ts
const effect = actor.effects.find(effect => documentUtils.getIdentifier(effect) === 'hex');
```

***

### [getMatchFeatType()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/documentUtils.mjs#L77)

```ts
function getMatchFeatType(document: Document): string | undefined;
```

The feature type used to match automations, read from `system.type.value`. Any item on an NPC with a class item
returns `class`, so it matches class automations like a PC's would.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to read from. |

**Returns:** `string` \| `undefined`

#### Example

```ts
documentUtils.getMatchFeatType(item); // 'class' for a Fighter's Second Wind
```

***

### [getMonsterIdentifier()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/documentUtils.mjs#L65)

```ts
function getMonsterIdentifier(document: Document): string | undefined;
```

The identifier of the NPC that owns this document, used to match monster automations. Returns an empty string on a
non-NPC actor, and undefined for spells and documents without an actor.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to read from. |

**Returns:** `string` \| `undefined`

#### Example

```ts
documentUtils.getMonsterIdentifier(item); // 'goblin' for a Goblin's Scimitar
```

***

### [getRules()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/documentUtils.mjs#L22)

```ts
function getRules(document: Document, options?: object): "2014" | "2024" | "all" | undefined;
```

The rules edition this document belongs to. Items read it from `system.source.rules`, except DDB Importer items on
an NPC that is not polymorphed, which follow the NPC's stat block. Every other document reads it from the CAT
automation flag.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to read from. |
| `options?` | \{ `documentType?`: `string`; \} | Additional options. |
| `options.documentType?` | `string` | Read the rules as if the document were this type. Defaults to the document's own type. |

**Returns:** `"2014"` \| `"2024"` \| `"all"` \| `undefined`

#### Example

```ts
if (documentUtils.getRules(item) === '2014') return;
```

***

### [getSavedCastData()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/documentUtils.mjs#L100)

```ts
function getSavedCastData(document: Document): object;
```

The cast data stashed on an activity, item, token, actor, active effect or region. Missing values are `-1`, and every
other document type returns all `-1`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to read from. |

**Returns:** `object`. Activities also carry `school`.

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

#### Example

```ts
const {castLevel, saveDC} = documentUtils.getSavedCastData(effect);
```

***

### [getSource()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/documentUtils.mjs#L35)

```ts
function getSource(document: Document): string | undefined;
```

The id of the module that registered this document's automation, read from the CAT automation flag.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to read from. |

**Returns:** `string` \| `undefined`

#### Example

```ts
documentUtils.getSource(item); // 'chris-premades'
```

***

### [getVersion()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/documentUtils.mjs#L88)

```ts
function getVersion(document: Document): string | undefined;
```

The version of the automation registered on this document, read from the CAT automation flag.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to read from. |

**Returns:** `string` \| `undefined`

#### Example

```ts
documentUtils.getVersion(item); // '1.2.0'
```

***

### [isMagical()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/documentUtils.mjs#L351)

```ts
function isMagical(document?: any): boolean;
```

Whether a document is magical in the system's terms. An activity is magical when it requires magic to be used, which
the system always sets for spells. An active effect is magical when it carries the system's magical flag. An item is
magical through [itemUtils.isMagical](../wiki/itemUtils#ismagical).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document?` | `any` | Document to check. |

**Returns:** `boolean`. False for other documents and when `document` is undefined.

#### Example

```ts
if (documentUtils.isMagical(workflow.activity) && actorUtils.hasAntimagic(target.actor)) return;
```

***

### [makeDependent()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/documentUtils.mjs#L283)

```ts
function makeDependent(parentDocument: Document, childDocuments?: Document[]): Promise<void>;
```

Make documents depend on a parent through midi-qol, so they are deleted when the parent is.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `parentDocument` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | `undefined` | Document the others depend on. |
| `childDocuments?` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)[] | `[]` | Documents deleted alongside the parent. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

#### Example

```ts
await documentUtils.makeDependent(concentrationEffect, [summonedToken]);
```

***

### [modifyBatch()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/documentUtils.mjs#L298)

```ts
function modifyBatch(operations: DatabaseWriteOperation[]): Promise<Document[][]>;
```

Run several write operations in one batch, applied all or nothing. Every user other than the active GM sends the
batch to that GM, and each operation's `parent` is replaced with its uuid in place.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `operations` | `DatabaseWriteOperation`[] | Write operations to run together. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)[][]\>. The documents from each operation. An empty array when the GM
                                                        query fails.

#### Example

```ts
await documentUtils.modifyBatch([
    {action: 'update', documentName: 'ActiveEffect', parent: actor, updates: [{_id: effect.id, disabled: true}]}
]);
```

***

### [setFlag()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/documentUtils.mjs#L241)

```ts
function setFlag(
   document: Document, 
   scope: string, 
   key: string, 
   value: any
): Promise<Document>;
```

Set a flag on a document. A user who doesn't own the document, or its actor, sends the write to a GM. Activities are
written with [update](../wiki/documentUtils#update).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to write to. |
| `scope` | `string` | Module id owning the flag. |
| `key` | `string` | Flag key, below the scope. Dots create nested keys. |
| `value` | `any` | Value to store. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)\>. The updated document.

#### Example

```ts
await documentUtils.setFlag(effect, 'cat', 'hex.targetUuid', target.document.uuid);
```

***

### [stripDescriptions()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/documentUtils.mjs#L403)

```ts
function stripDescriptions(data: any, inside?: boolean): any;
```

Blank every string under a `description`, `biography`, `hint` or `chatFlavor` key, at any depth. Effect changes whose
key targets one of those fields have their `value` blanked too.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `data` | `any` | `undefined` | Document source data, changed in place. |
| `inside?` | `boolean` | `false` | Whether `data` already sits under a description key. |

**Returns:** `any`. The same data.

#### Example

```ts
const itemData = documentUtils.stripDescriptions(item.toObject());
```

***

### [update()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/documentUtils.mjs#L200)

```ts
function update(
   document: Document, 
   updates: object, 
   options?: object
): Promise<
  | Document
| undefined>;
```

Update a document. A user who doesn't own the document, or its actor, sends the update to a GM.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to update. |
| `updates` | `object` | Changes to apply. |
| `options?` | `object` | Passed to the update. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) \| `undefined`\>. The updated document.

#### Example

```ts
await documentUtils.update(item, {'system.uses.spent': 0});
```

***

### [updateEmbeddedDocuments()](https://github.com/chrisk123999/covens-automation-toolkit/blob/378d4bf9c1b52bbe22919579290396d9d1168604/scripts/utilities/documentUtils.mjs#L220)

```ts
function updateEmbeddedDocuments(
   document: Document, 
   type: string, 
   updates: object[], 
   options?: object
): Promise<
  | Document[]
| undefined>;
```

Update embedded documents. A user who doesn't own the document, or its actor, sends the update to a GM.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Parent of the documents to update. |
| `type` | `string` | Embedded document name, such as `Token`. |
| `updates` | `object`[] | Changes for each document. Each entry needs an `_id`. |
| `options?` | `object` | Passed to the update. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)[] \| `undefined`\>. The updated documents. Undefined when the GM query fails.

#### Example

```ts
await documentUtils.updateEmbeddedDocuments(token.parent, 'Token', [{_id: token.id, hidden: true}]);
```
