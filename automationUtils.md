[CAT API](../wiki/API) / automationUtils

# automationUtils

Automation status, config values and source lookups.

## Functions

### calledEvent()

```ts
function calledEvent(
   pass: string, 
   actor: Actor5e, 
   options?: object
): Promise<any>;
```

Defined in: [utilities/automationUtils.mjs:764](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L764)

Run a called event, letting macros respond to something that is not a workflow.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `pass` | `string` | Called event pass to run. |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |
| `options?` | \{ `canOverlap?`: `boolean`; `data?`: `object`; `multiResult?`: `boolean`; \} | Additional options. |
| `options.canOverlap?` | `boolean` | Allow several macros with the same name to run. |
| `options.data?` | `object` | Passed to the macros. |
| `options.multiResult?` | `boolean` | Collect a result from every macro rather than the first. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`any`\>

***

### calledEventSync()

```ts
function calledEventSync(
   pass: string, 
   actor: Actor5e, 
   options?: object
): any;
```

Defined in: [utilities/automationUtils.mjs:777](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L777)

[calledEvent](../wiki/automationUtils#calledevent) for synchronous callers, such as data preparation.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `pass` | `string` | Called event pass to run. |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |
| `options?` | \{ `canOverlap?`: `boolean`; `data?`: `object`; `multiResult?`: `boolean`; \} | Additional options. |
| `options.canOverlap?` | `boolean` | Allow several macros with the same name to run. |
| `options.data?` | `object` | Passed to the macros. |
| `options.multiResult?` | `boolean` | Collect a result from every macro rather than the first. |

#### Returns

`any`

***

### getActorAutomationStatus()

```ts
function getActorAutomationStatus(actor: Actor5e): number;
```

Defined in: [utilities/automationUtils.mjs:55](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L55)

The lowest automation status across this actor's items, ignoring items with nothing to automate.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to act on. |

#### Returns

`number`

A `constants.automationStatus` value, or -2 when no item qualifies.

***

### getAllGenericConfigs()

```ts
function getAllGenericConfigs(item: Item5e): object;
```

Defined in: [utilities/automationUtils.mjs:238](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L238)

Every generic macro config stored on this item, keyed by source and then identifier.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to act on. |

#### Returns

`object`

***

### getAnimationConfig()

```ts
function getAnimationConfig(
   document: Document, 
   settingKey: string, 
   key: string
): any;
```

Defined in: [utilities/automationUtils.mjs:572](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L572)

One animation config value for an animation chosen through an automation's own config.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to act on. |
| `settingKey` | `string` | Config key holding the animation selection. |
| `key` | `string` | Animation config key. |

#### Returns

`any`

Undefined when no animation is selected.

***

### getAnyAutomationStatus()

```ts
function getAnyAutomationStatus(document: ClientDocument): Promise<number>;
```

Defined in: [utilities/automationUtils.mjs:400](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L400)

The medkit status of any document, including the spell a cast activity points at.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`ClientDocument`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to act on. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`number`\>

A `constants.automationStatus` value.

***

### getAppliedOrPreferredAutomation()

```ts
function getAppliedOrPreferredAutomation(item: Item5e): Automation | undefined;
```

Defined in: [utilities/automationUtils.mjs:337](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L337)

The automation already applied to this item, or the best available one by source priority.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to act on. |

#### Returns

`Automation` \| `undefined`

***

### getAutomationSources()

```ts
function getAutomationSources(options?: object): string[];
```

Defined in: [utilities/automationUtils.mjs:256](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L256)

Enabled automation source ids, in the priority order the user configured.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | \{ `packsOnly?`: `boolean`; \} | Additional options. |
| `options.packsOnly?` | `boolean` | Only sources that supply a compendium. |

#### Returns

`string`[]

***

### getAutomationStatus()

```ts
function getAutomationStatus(document: ClientDocument): number;
```

Defined in: [utilities/automationUtils.mjs:43](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L43)

Automation status of an item, the lowest across an actor's items, or configurable for anything else carrying CAT config.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`ClientDocument`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to act on. |

#### Returns

`number`

A `constants.automationStatus` value.

***

### getAvailableAutomations()

```ts
function getAvailableAutomations(item: Item5e, options?: object): Automation[];
```

Defined in: [utilities/automationUtils.mjs:116](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L116)

Every registered automation that could be applied to this item, across all sources.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to act on. |
| `options?` | \{ `excludeSources?`: `string`[]; `rules?`: `string`; \} | Additional options. |
| `options.excludeSources?` | `string`[] | Sources to leave out. |
| `options.rules?` | `string` | Rules version to look up instead of the item's own. |

#### Returns

`Automation`[]

***

### getCompendiumDocumentByName()

```ts
function getCompendiumDocumentByName(
   name: string, 
   type: "monster" | "item" | "spell" | "macro", 
   options?: object
): Promise<
  | Document
| undefined>;
```

Defined in: [utilities/automationUtils.mjs:811](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L811)

Find a document by name, searching the configured compendiums for that type in priority order.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `name` | `string` | Document name to match. |
| `type` | `"monster"` \| `"item"` \| `"spell"` \| `"macro"` | Kind of source document. |
| `options?` | \{ `rules?`: `string`; \} | Additional options. |
| `options.rules?` | `string` | Only match documents with these rules, '2014' or '2024'. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)
  \| `undefined`\>

***

### getConfigValue()

```ts
function getConfigValue(item: Document, key: string): any;
```

Defined in: [utilities/automationUtils.mjs:128](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L128)

One config value for the automation on this document, falling back to the registered default.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Item to act on. |
| `key` | `string` | Config key. |

#### Returns

`any`

***

### getConfigValues()

```ts
function getConfigValues(item: Document, keys?: string[]): object;
```

Defined in: [utilities/automationUtils.mjs:182](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L182)

[getConfigValue](../wiki/automationUtils#getconfigvalue) for several keys at once.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `item` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | `undefined` | Item to act on. |
| `keys?` | `string`[] | `[]` | Config keys to read. |

#### Returns

`object`

Values keyed by config key.

***

### getCurrentAutomation()

```ts
function getCurrentAutomation(item: Item5e): Automation | undefined;
```

Defined in: [utilities/automationUtils.mjs:13](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L13)

The registered automation currently applied to this item, matched on its identifier, rules and source. With no source flagged, only an embedded macro automation belonging to this item matches.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to act on. |

#### Returns

`Automation` \| `undefined`

***

### getDataIssues()

```ts
function getDataIssues(item: Item5e): Promise<string[]>;
```

Defined in: [utilities/automationUtils.mjs:654](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L654)

Automation-relevant data where this item no longer matches its applied automation's source.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to act on. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`[]\>

Drifted areas: `uses`, `activities`, `consumption` and `effects`.

***

### getGenericAnimationConfig()

```ts
function getGenericAnimationConfig(
   document: Document, 
   source: string, 
   identifier: string, 
   settingKey: string, 
   key: string
): any;
```

Defined in: [utilities/automationUtils.mjs:562](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L562)

One animation config value for an animation chosen through a generic macro's config.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to act on. |
| `source` | `string` | Module that registered the generic macro. |
| `identifier` | `string` | Generic macro identifier. |
| `settingKey` | `string` | Config key holding the animation selection. |
| `key` | `string` | Animation config key. |

#### Returns

`any`

***

### getGenericConfigValue()

```ts
function getGenericConfigValue(
   item: Document, 
   source: string, 
   identifier: string, 
   key: string, 
   options?: object
): any;
```

Defined in: [utilities/automationUtils.mjs:151](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L151)

One config value for a generic macro applied to this document, falling back to its default.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Item to act on. |
| `source` | `string` | Module that registered the generic macro. |
| `identifier` | `string` | Generic macro identifier. |
| `key` | `string` | Config key. |
| `options?` | \{ `rules?`: `"2014"` \| `"2024"` \| `"all"`; \} | Additional options. |
| `options.rules?` | `"2014"` \| `"2024"` \| `"all"` | Defaults to the document's own rules. |

#### Returns

`any`

***

### getGenericConfigValues()

```ts
function getGenericConfigValues(
   item: Document, 
   source: string, 
   identifier: string, 
   keys?: string[]
): object;
```

Defined in: [utilities/automationUtils.mjs:197](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L197)

[getGenericConfigValue](../wiki/automationUtils#getgenericconfigvalue) for several keys at once.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `item` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | `undefined` | Item to act on. |
| `source` | `string` | `undefined` | Module that registered the generic macro. |
| `identifier` | `string` | `undefined` | Generic macro identifier. |
| `keys?` | `string`[] | `[]` | Config keys to read. |

#### Returns

`object`

Values keyed by config key.

***

### getMassApplyAutomations()

```ts
function getMassApplyAutomations(item: Item5e, options?: object): Automation[];
```

Defined in: [utilities/automationUtils.mjs:295](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L295)

Automations mass apply may put on this item.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to act on. |
| `options?` | \{ `rules?`: `string`; \} | Additional options. |
| `options.rules?` | `string` | Rules version to look up instead of the item's own. |

#### Returns

`Automation`[]

***

### getOriginConfigValue()

```ts
function getOriginConfigValue(document: Document, key: string): any;
```

Defined in: [utilities/automationUtils.mjs:137](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L137)

One config value for the automation on this document, reading an effect's origin item when the document is an effect.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to act on. |
| `key` | `string` | Config key. |

#### Returns

`any`

***

### getResolvedAnimation()

```ts
function getResolvedAnimation(
   document: Document, 
   settingKey: string, 
   options?: object
): object;
```

Defined in: [utilities/automationUtils.mjs:791](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L791)

The animation selected in a config key, together with its own config values.
Pass a source and identifier when the selection lives in a generic macro's config rather than an automation's.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to act on. |
| `settingKey` | `string` | Config key holding the animation selection. |
| `options?` | \{ `identifier?`: `string`; `rules?`: `"2014"` \| `"2024"` \| `"all"`; `source?`: `string`; \} | Additional options. |
| `options.identifier?` | `string` | Generic macro identifier. |
| `options.rules?` | `"2014"` \| `"2024"` \| `"all"` | Rules edition. Defaults to the document's own. |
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

***

### getSourceDataSources()

```ts
function getSourceDataSources(type: "Monster" | "Item" | "Spell" | "Macro", options?: object): string[] | undefined;
```

Defined in: [utilities/automationUtils.mjs:319](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L319)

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

***

### getSourceDocumentByIdentifier()

```ts
function getSourceDocumentByIdentifier(identifier: string, type: "Monster" | "Item" | "Spell" | "Macro"): Promise<
  | Document
| undefined>;
```

Defined in: [utilities/automationUtils.mjs:743](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L743)

Find a source document by identifier, searching the configured compendiums in priority order.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `identifier` | `string` | Identifier to match. |
| `type` | `"Monster"` \| `"Item"` \| `"Spell"` \| `"Macro"` | Kind of source document. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)
  \| `undefined`\>

***

### getSourceName()

```ts
function getSourceName(id: string): string;
```

Defined in: [utilities/automationUtils.mjs:305](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L305)

Display name for an automation source, resolving registered names, compendiums, modules and the system.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | Automation source id. |

#### Returns

`string`

The id itself when nothing else matches.

***

### isContentSource()

```ts
function isContentSource(source: string): boolean;
```

Defined in: [utilities/automationUtils.mjs:267](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L267)

Whether a source supplies plain content rather than automations: the system, official books, or DDBI
A single compendium is assumed to contain custom automations.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `source` | `string` | Source id. |

#### Returns

`boolean`

***

### isMassApplyBlocked()

```ts
function isMassApplyBlocked(item: Item5e, source: string): boolean;
```

Defined in: [utilities/automationUtils.mjs:285](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L285)

Whether mass apply must never put this source's automation on this item: content sources reset class advancement.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to act on. |
| `source` | `string` | Source id. |

#### Returns

`boolean`

***

### isMassApplySource()

```ts
function isMassApplySource(source: string, entry?: object): boolean;
```

Defined in: [utilities/automationUtils.mjs:276](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L276)

Whether a source takes part in mass apply, defaulting to off for content sources.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `source` | `string` | Source id. |
| `entry?` | `object` | The source's automationSources setting entry. |

#### Returns

`boolean`

***

### isSelfAutomation()

```ts
function isSelfAutomation(item: Item5e, options?: object): boolean;
```

Defined in: [utilities/automationUtils.mjs:35](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L35)

Whether this document is a registered automation rather than one an automation was applied to.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to act on. |
| `options?` | \{ `automation?`: `Automation`; \} | Additional options. |
| `options.automation?` | `Automation` | Already-resolved automation, to save a registry scan. |

#### Returns

`boolean`

***

### isUpToDate()

```ts
function isUpToDate(item: Item5e, options?: object): boolean;
```

Defined in: [utilities/automationUtils.mjs:94](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L94)

Whether the applied automation is current: a registered automation is compared by version, an embedded one by content hash. True when nothing is applied.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to act on. |
| `options?` | \{ `automation?`: `Automation`; \} | Additional options. |
| `options.automation?` | `Automation` | Automation to compare. Defaults to the applied one. |

#### Returns

`boolean`

***

### setAllGenericConfigs()

```ts
function setAllGenericConfigs(item: Item5e, configData: object): Promise<
  | Document
| undefined>;
```

Defined in: [utilities/automationUtils.mjs:247](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L247)

Replace every generic macro config on this item.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to act on. |
| `configData` | `object` | Keyed by source and then identifier. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)
  \| `undefined`\>

***

### setConfigValue()

```ts
function setConfigValue(
   item: Document, 
   key: string, 
   value: any
): Promise<Document>;
```

Defined in: [utilities/automationUtils.mjs:161](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L161)

Store one config value for the automation on this document.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Item to act on. |
| `key` | `string` | Config key. |
| `value` | `any` | Value to store. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)\>

***

### setConfigValues()

```ts
function setConfigValues(item: Document, values?: object): Promise<
  | Document
| undefined>;
```

Defined in: [utilities/automationUtils.mjs:210](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L210)

Store several automation config values in one update.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Item to act on. |
| `values?` | `object` | Values keyed by config key. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)
  \| `undefined`\>

***

### setGenericConfigValue()

```ts
function setGenericConfigValue(
   item: Document, 
   source: string, 
   identifier: string, 
   key: string, 
   value: any
): Promise<Document>;
```

Defined in: [utilities/automationUtils.mjs:173](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L173)

Store one config value for a generic macro applied to this document.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Item to act on. |
| `source` | `string` | Module that registered the generic macro. |
| `identifier` | `string` | Generic macro identifier. |
| `key` | `string` | Config key. |
| `value` | `any` | Value to store. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)\>

***

### setGenericConfigValues()

```ts
function setGenericConfigValues(
   item: Document, 
   source: string, 
   identifier: string, 
   values?: object
): Promise<
  | Document
| undefined>;
```

Defined in: [utilities/automationUtils.mjs:225](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L225)

Store several generic macro config values in one update.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Item to act on. |
| `source` | `string` | Module that registered the generic macro. |
| `identifier` | `string` | Generic macro identifier. |
| `values?` | `object` | Values keyed by config key. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)
  \| `undefined`\>

***

### sortByPriority()

```ts
function sortByPriority(automations: Automation[]): Automation[];
```

Defined in: [utilities/automationUtils.mjs:345](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L345)

Order automations by the configured source priority. Registered sources the setting doesn't list, such as modules, follow in registration order.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `automations` | `Automation`[] | Automations to order. |

#### Returns

`Automation`[]

A new, sorted array.

***

### updateItem()

```ts
function updateItem(item: Item5e, options?: object): Promise<void>;
```

Defined in: [utilities/automationUtils.mjs:495](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L495)

Apply an automation to an item, replacing it with the source document.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to act on. |
| `options?` | \{ `massApply?`: `boolean`; `openSheet?`: `boolean`; `rules?`: `string`; `skipEvent?`: `boolean`; `source?`: `string`; \} | Additional options. |
| `options.massApply?` | `boolean` | Tell medkit macros to take defaults instead of prompting. |
| `options.openSheet?` | `boolean` | Render the item sheet afterwards. |
| `options.rules?` | `string` | Apply the automation for this rules version instead of the item's own. Needs `source`. |
| `options.skipEvent?` | `boolean` | Do not fire the medkit item event. |
| `options.source?` | `string` | Force a source rather than using the preferred one. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

***

### updateScales()

```ts
function updateScales(item: Item5e, options?: object): Promise<void>;
```

Defined in: [utilities/automationUtils.mjs:612](https://github.com/chrisk123999/covens-automation-toolkit/blob/3b4a0f2a3ec5edcb442abb0fbb1136a6a6bb6d32/scripts/utilities/automationUtils.mjs#L612)

Write the scales an automation registers onto the actor's class or subclass, as named by the automation's
classIdentifier and subclassIdentifier config. Scales already matching are left alone.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to act on. |
| `options?` | \{ `automation?`: `Automation`; \} | Additional options. |
| `options.automation?` | `Automation` | Defaults to the automation currently applied. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>
