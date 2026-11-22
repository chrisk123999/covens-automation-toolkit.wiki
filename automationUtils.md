[CAT API](../wiki/API) / automationUtils

# automationUtils

```ts
automationUtils: object;
```

Defined in: [utilities/automationUtils.mjs:807](https://github.com/chrisk123999/covens-automation-toolkit/blob/b96e82c169680c47c571cf795576d64f3754b08e/scripts/utilities/automationUtils.mjs#L807)

## Type Declaration

### calledEvent

```ts
calledEvent: (pass: string, actor: Actor5e, options?: object) => Promise<any>;
```

Run a called event, letting macros respond to something that is not a workflow.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `pass` | `string` | Called event pass to run. |
| `actor` | `Actor5e` | Actor to act on. |
| `options?` | \{ `canOverlap?`: `boolean`; `data?`: `object`; `multiResult?`: `boolean`; \} | Additional options. |
| `options.canOverlap?` | `boolean` | Allow several macros with the same name to run. |
| `options.data?` | `object` | Passed to the macros. |
| `options.multiResult?` | `boolean` | Collect a result from every macro rather than the first. |

#### Returns

`Promise`\<`any`\>

### calledEventSync

```ts
calledEventSync: (pass: string, actor: Actor5e, options?: object) => any;
```

calledEvent for synchronous callers, such as data preparation.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `pass` | `string` | Called event pass to run. |
| `actor` | `Actor5e` | Actor to act on. |
| `options?` | \{ `canOverlap?`: `boolean`; `data?`: `object`; `multiResult?`: `boolean`; \} | Additional options. |
| `options.canOverlap?` | `boolean` | Allow several macros with the same name to run. |
| `options.data?` | `object` | Passed to the macros. |
| `options.multiResult?` | `boolean` | Collect a result from every macro rather than the first. |

#### Returns

`any`

### countDescendantGenerics

```ts
countDescendantGenerics: (document: ClientDocument) => number;
```

How many documents nested under this one have a generic automation applied.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `ClientDocument` | Document to act on. |

#### Returns

`number`

Count of descendants carrying a generic config.

### getActorAutomationStatus

```ts
getActorAutomationStatus: (actor: Actor5e) => number;
```

The lowest automation status across this actor's items, ignoring items with nothing to automate.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | `Actor5e` | Actor to act on. |

#### Returns

`number`

A constants.automationStatus value, or -2 when no item qualifies.

### getAllGenericConfigs

```ts
getAllGenericConfigs: (item: Item5e) => object;
```

Every generic macro config stored on this item, keyed by source and then identifier.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | Item to act on. |

#### Returns

`object`

### getAnimationConfig

```ts
getAnimationConfig: (document: Document, settingKey: string, key: string) => any;
```

One animation config value for an animation chosen through an automation's own config.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `Document` | Document to act on. |
| `settingKey` | `string` | Config key holding the animation selection. |
| `key` | `string` | Animation config key. |

#### Returns

`any`

Undefined when no animation is selected.

### getAnyAutomationStatus

```ts
getAnyAutomationStatus: (document: ClientDocument) => Promise<number>;
```

The medkit status of any document, including the spell a cast activity points at.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `ClientDocument` | Document to act on. |

#### Returns

`Promise`\<`number`\>

A constants.automationStatus value.

### getAppliedOrPreferredAutomation

```ts
getAppliedOrPreferredAutomation: (item: Item5e) => any;
```

The automation already applied to this item, or the best available one by source priority.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | Item to act on. |

#### Returns

`any`

### getAutomationSources

```ts
getAutomationSources: (options?: object) => string[];
```

Enabled automation source ids, in the priority order the user configured.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | \{ `packsOnly?`: `boolean`; \} | Additional options. |
| `options.packsOnly?` | `boolean` | Only sources that supply a compendium. |

#### Returns

`string`[]

### getAutomationStatus

```ts
getAutomationStatus: (document: ClientDocument) => number;
```

Automation status of an item, the lowest across an actor's items, or configurable for anything else carrying CAT config.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `ClientDocument` | Document to act on. |

#### Returns

`number`

A constants.automationStatus value.

### getAutomationTree

```ts
getAutomationTree: (document: ClientDocument) => Promise<any[]>;
```

Every medkit-editable document beneath this one, pruned to branches that hold an automation.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `ClientDocument` | Document to act on. |

#### Returns

`Promise`\<`any`[]\>

Nested {uuid, documentName, name, status, automated, children} nodes.

### getAvailableAutomations

```ts
getAvailableAutomations: (item: Item5e, options?: object) => Automation[];
```

Every registered automation that could be applied to this item, across all sources.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | Item to act on. |
| `options?` | \{ `excludeSources?`: `string`[]; `rules?`: `string`; \} | Additional options. |
| `options.excludeSources?` | `string`[] | Sources to leave out. |
| `options.rules?` | `string` | Rules version to look up instead of the item's own. |

#### Returns

`Automation`[]

### getCatConfigKinds

```ts
getCatConfigKinds: (document: ClientDocument) => string[];
```

Which kinds of CAT configuration a document carries.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `ClientDocument` | Document to act on. |

#### Returns

`string`[]

Flag keys holding content, in declaration order.

### getCompendiumDocumentByName

```ts
getCompendiumDocumentByName: (name: string, type: "monster" | "item" | "spell" | "macro", options?: object) => Promise<any>;
```

Find a document by name, searching the configured compendiums for that type in priority order.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `name` | `string` | Document name to match. |
| `type` | `"monster"` \| `"item"` \| `"spell"` \| `"macro"` | Kind of source document. |
| `options?` | \{ `rules?`: `string`; \} | Additional options. |
| `options.rules?` | `string` | Only match documents with these rules, '2014' or '2024'. |

#### Returns

`Promise`\<`any`\>

### getConfigValue

```ts
getConfigValue: (item: Document, key: string) => any;
```

One config value for the automation on this document, falling back to the registered default.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Document` | Item to act on. |
| `key` | `string` | Config key. |

#### Returns

`any`

### getConfigValues

```ts
getConfigValues: (item: Document, keys?: string[]) => object;
```

getConfigValue for several keys at once.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `item` | `Document` | `undefined` | Item to act on. |
| `keys?` | `string`[] | `[]` | Config keys to read. |

#### Returns

`object`

Values keyed by config key.

### getCurrentAutomation

```ts
getCurrentAutomation: (item: Item5e) => any;
```

The registered automation currently applied to this item, matched on its identifier, rules and source. With no source flagged, only an embedded macro automation belonging to this item matches.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | Item to act on. |

#### Returns

`any`

### getDataIssues

```ts
getDataIssues: (item: Item5e) => Promise<string[]>;
```

Automation-relevant data where this item no longer matches its applied automation's source.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | Item to act on. |

#### Returns

`Promise`\<`string`[]\>

Drifted areas: `uses`, `activities`, `consumption` and `effects`.

### getDocumentHash

```ts
getDocumentHash: (document: Document) => number;
```

Hash of this document's meaningful data, ignoring ids, sorting, ownership,
artwork and any path the medkit preserves across an update.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `Document` | Document to act on. |

#### Returns

`number`

### getGenericAnimationConfig

```ts
getGenericAnimationConfig: (document: Document, source: string, identifier: string, settingKey: string, key: string) => any;
```

One animation config value for an animation chosen through a generic macro's config.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `Document` | Document to act on. |
| `source` | `string` | Module that registered the generic macro. |
| `identifier` | `string` | Generic macro identifier. |
| `settingKey` | `string` | Config key holding the animation selection. |
| `key` | `string` | Animation config key. |

#### Returns

`any`

### getGenericConfigValue

```ts
getGenericConfigValue: (item: Document, source: string, identifier: string, key: string, options?: object) => any;
```

One config value for a generic macro applied to this document, falling back to its default.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Document` | Item to act on. |
| `source` | `string` | Module that registered the generic macro. |
| `identifier` | `string` | Generic macro identifier. |
| `key` | `string` | Config key. |
| `options?` | \{ `rules?`: `"all"` \| `"2014"` \| `"2024"`; \} | Additional options. |
| `options.rules?` | `"all"` \| `"2014"` \| `"2024"` | Defaults to the document's own rules. |

#### Returns

`any`

### getGenericConfigValues

```ts
getGenericConfigValues: (item: Document, source: string, identifier: string, keys?: string[]) => object;
```

getGenericConfigValue for several keys at once.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `item` | `Document` | `undefined` | Item to act on. |
| `source` | `string` | `undefined` | Module that registered the generic macro. |
| `identifier` | `string` | `undefined` | Generic macro identifier. |
| `keys?` | `string`[] | `[]` | Config keys to read. |

#### Returns

`object`

Values keyed by config key.

### getMassApplyAutomations

```ts
getMassApplyAutomations: (item: Item5e, options?: object) => Automation[];
```

Automations mass apply may put on this item.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | Item to act on. |
| `options?` | \{ `rules?`: `string`; \} | Additional options. |
| `options.rules?` | `string` | Rules version to look up instead of the item's own. |

#### Returns

`Automation`[]

### getMedkitChildren

```ts
getMedkitChildren: (document: ClientDocument) => any[];
```

Documents nested under this one that have their own medkit.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `ClientDocument` | Document to act on. |

#### Returns

`any`[]

Child documents, in display order.

### getOriginConfigValue

```ts
getOriginConfigValue: (document: Document, key: string) => any;
```

One config value for the automation on this document, reading an effect's origin item when the document is an effect.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `Document` | Document to act on. |
| `key` | `string` | Config key. |

#### Returns

`any`

### getResolvedAnimation

```ts
getResolvedAnimation: (document: Document, settingKey: string, options?: object) => object;
```

The animation selected in a config key, together with its own config values.
Pass a source and identifier when the selection lives in a generic macro's config rather than an automation's.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `Document` | Document to act on. |
| `settingKey` | `string` | Config key holding the animation selection. |
| `options?` | \{ `identifier?`: `string`; `rules?`: `"all"` \| `"2014"` \| `"2024"`; `source?`: `string`; \} | Additional options. |
| `options.identifier?` | `string` | Generic macro identifier. |
| `options.rules?` | `"all"` \| `"2014"` \| `"2024"` | Rules edition. Defaults to the document's own. |
| `options.source?` | `string` | Module that registered the generic macro. |

#### Returns

`object`

Animation is undefined when none is selected.

##### animation

```ts
animation: Animation | undefined;
```

##### options

```ts
options: object;
```

### getSourceDataSources

```ts
getSourceDataSources: (type: "Monster" | "Item" | "Spell" | "Macro", options?: object) => string[] | undefined;
```

Enabled compendium ids for one kind of source document, in the priority order the user configured.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `type` | `"Monster"` \| `"Item"` \| `"Spell"` \| `"Macro"` | Kind of source document. |
| `options?` | \{ `packsOnly?`: `boolean`; \} | Additional options. |
| `options.packsOnly?` | `boolean` | Only sources that supply a compendium. |

#### Returns

`string`[] \| `undefined`

Undefined for an unsupported type.

### getSourceDocumentByIdentifier

```ts
getSourceDocumentByIdentifier: (identifier: string, type: "Monster" | "Item" | "Spell" | "Macro") => Promise<any>;
```

Find a source document by identifier, searching the configured compendiums in priority order.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `identifier` | `string` | Identifier to match. |
| `type` | `"Monster"` \| `"Item"` \| `"Spell"` \| `"Macro"` | Kind of source document. |

#### Returns

`Promise`\<`any`\>

### getSourceName

```ts
getSourceName: (id: string) => string;
```

Display name for an automation source, resolving registered names, compendiums, modules and the system.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | Automation source id. |

#### Returns

`string`

The id itself when nothing else matches.

### getStoredHash

```ts
getStoredHash: (document: Document) => number | undefined;
```

The hash stored by setDocumentHash, if any.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `Document` | Document to act on. |

#### Returns

`number` \| `undefined`

### isContentSource

```ts
isContentSource: (source: string) => boolean;
```

Whether a source supplies plain content rather than automations: the system, official books, or DDBI
A single compendium is assumed to contain custom automations.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `source` | `string` | Source id. |

#### Returns

`boolean`

### isMassApplyBlocked

```ts
isMassApplyBlocked: (item: Item5e, source: string) => boolean;
```

Whether mass apply must never put this source's automation on this item: content sources reset class advancement.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | Item to act on. |
| `source` | `string` | Source id. |

#### Returns

`boolean`

### isMassApplySource

```ts
isMassApplySource: (source: string, entry?: object) => boolean;
```

Whether a source takes part in mass apply, defaulting to off for content sources.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `source` | `string` | Source id. |
| `entry?` | `object` | The source's automationSources setting entry. |

#### Returns

`boolean`

### isSelfAutomation

```ts
isSelfAutomation: (item: Item5e, options?: object) => boolean;
```

Whether this document is a registered automation rather than one an automation was applied to.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | Item to act on. |
| `options?` | \{ `automation?`: `any`; \} | Additional options. |
| `options.automation?` | `any` | Already-resolved automation, to save a registry scan. |

#### Returns

`boolean`

### isUpToDate

```ts
isUpToDate: (item: Item5e, __namedParameters: object) => boolean;
```

Whether the applied automation is current: a registered automation is compared by version, an embedded one by content hash. True when nothing is applied.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | Item to act on. |
| `__namedParameters?` | \{ \} | - |

#### Returns

`boolean`

### setAllGenericConfigs

```ts
setAllGenericConfigs: (item: Item5e, configData: object) => Promise<any>;
```

Replace every generic macro config on this item.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | Item to act on. |
| `configData` | `object` | Keyed by source and then identifier. |

#### Returns

`Promise`\<`any`\>

### setConfigValue

```ts
setConfigValue: (item: Document, key: string, value: any) => Promise<Document>;
```

Store one config value for the automation on this document.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Document` | Item to act on. |
| `key` | `string` | Config key. |
| `value` | `any` | Value to store. |

#### Returns

`Promise`\<`Document`\>

### setConfigValues

```ts
setConfigValues: (item: Document, values?: object) => Promise<any>;
```

Store several automation config values in one update.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Document` | Item to act on. |
| `values?` | `object` | Values keyed by config key. |

#### Returns

`Promise`\<`any`\>

### setDocumentHash

```ts
setDocumentHash: (document: Document, hash: number) => Promise<Document>;
```

Store a document hash so later edits can be detected.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | `Document` | Document to act on. |
| `hash` | `number` | Hash to store. |

#### Returns

`Promise`\<`Document`\>

### setGenericConfigValue

```ts
setGenericConfigValue: (item: Document, source: string, identifier: string, key: string, value: any) => Promise<Document>;
```

Store one config value for a generic macro applied to this document.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Document` | Item to act on. |
| `source` | `string` | Module that registered the generic macro. |
| `identifier` | `string` | Generic macro identifier. |
| `key` | `string` | Config key. |
| `value` | `any` | Value to store. |

#### Returns

`Promise`\<`Document`\>

### setGenericConfigValues

```ts
setGenericConfigValues: (item: Document, source: string, identifier: string, values?: object) => Promise<any>;
```

Store several generic macro config values in one update.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Document` | Item to act on. |
| `source` | `string` | Module that registered the generic macro. |
| `identifier` | `string` | Generic macro identifier. |
| `values?` | `object` | Values keyed by config key. |

#### Returns

`Promise`\<`any`\>

### sortByPriority

```ts
sortByPriority: (automations: Automation[]) => Automation[];
```

Order automations by the configured source priority. Registered sources the setting doesn't list, such as modules, follow in registration order.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `automations` | `Automation`[] | Automations to order. |

#### Returns

`Automation`[]

A new, sorted array.

### updateItem

```ts
updateItem: (item: Item5e, options?: object) => Promise<void>;
```

Apply an automation to an item, replacing it with the source document.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | Item to act on. |
| `options?` | \{ `massApply?`: `boolean`; `openSheet?`: `boolean`; `rules?`: `string`; `skipEvent?`: `boolean`; `source?`: `string`; \} | Additional options. |
| `options.massApply?` | `boolean` | Tell medkit macros to take defaults instead of prompting. |
| `options.openSheet?` | `boolean` | Render the item sheet afterwards. |
| `options.rules?` | `string` | Apply the automation for this rules version instead of the item's own. Needs `source`. |
| `options.skipEvent?` | `boolean` | Do not fire the medkit item event. |
| `options.source?` | `string` | Force a source rather than using the preferred one. |

#### Returns

`Promise`\<`void`\>

### updateScales

```ts
updateScales: (item: Item5e, options?: object) => Promise<void>;
```

Write the scales an automation registers onto the actor's class or subclass, as named by the automation's
classIdentifier and subclassIdentifier config. Scales already matching are left alone.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | `Item5e` | Item to act on. |
| `options?` | \{ `automation?`: `any`; \} | Additional options. |
| `options.automation?` | `any` | Defaults to the automation currently applied. |

#### Returns

`Promise`\<`void`\>
