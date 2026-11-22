[CAT API](../wiki/API) / compendiumUtils

# compendiumUtils

Compendium lookups and pickers.

## Functions

### getDocumentByIdentifier()

```ts
function getDocumentByIdentifier(
   packId: string, 
   identifier: string, 
   options?: object
): Promise<
  | object
  | Document
| undefined>;
```

Defined in: [utilities/compendiumUtils.mjs:60](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/compendiumUtils.mjs#L60)

Fetch a compendium document by its system or CAT identifier.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `packId` | `string` | Compendium to search. |
| `identifier` | `string` | Identifier to match. |
| `options?` | \{ `description?`: `string`; `flatAttack?`: `number`; `flatDC?`: `number`; `object?`: `boolean`; `translate?`: `string`; \} | Additional options. |
| `options.description?` | `string` | Set the description. |
| `options.flatAttack?` | `number` | Set a flat attack bonus. |
| `options.flatDC?` | `number` | Set a flat save DC. |
| `options.object?` | `boolean` | Return an object rather than a document. |
| `options.translate?` | `string` | A localization key for the document and effect names. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| `object`
  \| [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)
  \| `undefined`\>

***

### getDocumentByName()

```ts
function getDocumentByName(
   packId: string, 
   name: string, 
   options?: object
): Promise<
  | Document
| undefined>;
```

Defined in: [utilities/compendiumUtils.mjs:106](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/compendiumUtils.mjs#L106)

Fetch a compendium document by exact name.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `packId` | `string` | Compendium to search. |
| `name` | `string` | Document name to match. |
| `options?` | \{ `rules?`: `string`; \} | Additional options. |
| `options.rules?` | `string` | Only match documents with these rules, '2014' or '2024'. Documents without rules count as 2014. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)
  \| `undefined`\>

***

### getDocumentsBySlug()

```ts
function getDocumentsBySlug(packId: string, slugs: string[]): Promise<Document[]>;
```

Defined in: [utilities/compendiumUtils.mjs:120](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/compendiumUtils.mjs#L120)

Documents in a compendium whose slugified names match, in the order of the slugs given.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `packId` | `string` | Compendium to search. |
| `slugs` | `string`[] | Slugified document names to match. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)[]\>

Empty when the compendium is missing.

***

### getDocumentUuidByIdentifier()

```ts
function getDocumentUuidByIdentifier(packId: string, identifier: string): Promise<string | undefined>;
```

Defined in: [utilities/compendiumUtils.mjs:293](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/compendiumUtils.mjs#L293)

Find the compendium uuid of a document by its identifier, without loading the document.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `packId` | `string` | Compendium to search. |
| `identifier` | `string` | Identifier to match. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string` \| `undefined`\>

***

### getEnabledCompendiumIds()

```ts
function getEnabledCompendiumIds(settingKey: string): string[];
```

Defined in: [utilities/compendiumUtils.mjs:142](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/compendiumUtils.mjs#L142)

Pack ids for an enabled compendium setting, in priority order.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `settingKey` | `string` | A CAT setting holding compendium configuration, e.g. 'spellCompendiums'. |

#### Returns

`string`[]

***

### getFilteredActors()

```ts
function getFilteredActors(options?: object): Promise<object[]>;
```

Defined in: [utilities/compendiumUtils.mjs:267](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/compendiumUtils.mjs#L267)

Filter the monster compendiums by CR, creature type, subtype and name without opening the compendium browser.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | \{ `creatureSubtypes?`: `string`[]; `creatureTypes?`: `string`[]; `maxCR?`: `number`; `names?`: `string`[]; `packIds?`: `string`[]; \} | Additional options. |
| `options.creatureSubtypes?` | `string`[] | Creature subtypes kept, matched case-insensitively against the subtype text. |
| `options.creatureTypes?` | `string`[] | Creature types kept. |
| `options.maxCR?` | `number` | Highest challenge rating kept. |
| `options.names?` | `string`[] | Actor names kept. |
| `options.packIds?` | `string`[] | Pack ids to use instead of the monster compendiums configured in settings. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`object`[]\>

Index entries, one per actor name, sorted by CR then name.

***

### getPackLabel()

```ts
function getPackLabel(pack: CompendiumCollection): string;
```

Defined in: [utilities/compendiumUtils.mjs:172](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/compendiumUtils.mjs#L172)

Single-line picker label for a compendium: its title followed by its origin.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `pack` | [`CompendiumCollection`](https://foundryvtt.com/api/v14/classes/foundry.documents.collections.CompendiumCollection.html) | Compendium to label. |

#### Returns

`string`

e.g. "Monsters (Player's Handbook • Sources / 2024)".

***

### getPackOrigin()

```ts
function getPackOrigin(pack: CompendiumCollection): object;
```

Defined in: [utilities/compendiumUtils.mjs:161](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/compendiumUtils.mjs#L161)

Where a compendium comes from: the package that provides it and its sidebar folder path.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `pack` | [`CompendiumCollection`](https://foundryvtt.com/api/v14/classes/foundry.documents.collections.CompendiumCollection.html) | Compendium to describe. |

#### Returns

`object`

e.g. {source: "Player's Handbook", folders: "Sources / 2024"}.

##### folders

```ts
folders: string;
```

##### source

```ts
source: string;
```

***

### getSpell()

```ts
function getSpell(identifier: string, options?: object): Promise<
  | object
  | Item5e
| undefined>;
```

Defined in: [utilities/compendiumUtils.mjs:326](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/compendiumUtils.mjs#L326)

Fetch a compendium spell by identifier.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `identifier` | `string` | Identifier to match. |
| `options?` | \{ `actor?`: [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html); `description?`: `string`; `flatAttack?`: `number`; `flatDC?`: `number`; `object?`: `boolean`; `packIds?`: `string`[]; `translate?`: `string`; \} | Additional options. |
| `options.actor?` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | An actor parent for the spell. Used only when `object` is false. |
| `options.description?` | `string` | Set the description. |
| `options.flatAttack?` | `number` | Set a flat attack bonus. |
| `options.flatDC?` | `number` | Set a flat save DC. |
| `options.object?` | `boolean` | Return an object rather than a document. |
| `options.packIds?` | `string`[] | Pack ids to search instead of the spell compendiums configured in settings. |
| `options.translate?` | `string` | A localization key for the spell and effect names. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| `object`
  \| [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs)
  \| `undefined`\>

Undefined when no spell compendium is configured.

***

### getSpellUuid()

```ts
function getSpellUuid(identifier: string, options?: object): Promise<string | undefined>;
```

Defined in: [utilities/compendiumUtils.mjs:306](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/compendiumUtils.mjs#L306)

Find the compendium uuid of a spell by its identifier, searching the configured spell compendiums in priority order.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `identifier` | `string` | Identifier to match. |
| `options?` | \{ `packIds?`: `string`[]; \} | Additional options. |
| `options.packIds?` | `string`[] | Search these compendiums instead of the configured ones. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string` \| `undefined`\>

***

### isSpellPack()

```ts
function isSpellPack(pack: CompendiumCollection): boolean;
```

Defined in: [utilities/compendiumUtils.mjs:153](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/compendiumUtils.mjs#L153)

Whether an Item compendium holds any spells.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `pack` | [`CompendiumCollection`](https://foundryvtt.com/api/v14/classes/foundry.documents.collections.CompendiumCollection.html) | Item compendium to check. |

#### Returns

`boolean`

***

### selectActor()

```ts
function selectActor(options?: object): Promise<
  | Actor[]
| undefined>;
```

Defined in: [utilities/compendiumUtils.mjs:237](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/compendiumUtils.mjs#L237)

Open the compendium browser for a choice of actor document.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | \{ `amount?`: `number`; `creatureTypes?`: `string`[]; `exceptions?`: `string`[]; `excludeMovement?`: `string`[]; `filters?`: `object`[]; `icon?`: `string`; `maxCR?`: `number`; `minCR?`: `number`; `packIds?`: `string`[]; `title?`: `string`; \} | Additional options. |
| `options.amount?` | `number` | The number of actors that can be chosen. |
| `options.creatureTypes?` | `string`[] | Include provided types. Allowed types are defined in CONFIG.DND5E.creatureTypes. |
| `options.exceptions?` | `string`[] | Uuids for actors that should be offered despite failing other filters. |
| `options.excludeMovement?` | `string`[] | Exclude provided types. Allowed types are defined in CONFIG.DND5E.movementTypes. |
| `options.filters?` | `object`[] | Additional filters, see dnd5e.Filter. |
| `options.icon?` | `string` | Window icon. |
| `options.maxCR?` | `number` | The maxmium challenge rating offered as an option. |
| `options.minCR?` | `number` | The minimum challenge rating offered as an option. |
| `options.packIds?` | `string`[] | Pack ids to use instead of the monster compendiums configured in settings. |
| `options.title?` | `string` | Window title. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html)[]
  \| `undefined`\>

***

### selectFromCompendiumBrowser()

```ts
function selectFromCompendiumBrowser(tab: string, options?: object): Promise<
  | Document[]
| undefined>;
```

Defined in: [utilities/compendiumUtils.mjs:26](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/compendiumUtils.mjs#L26)

Prompt the compendium browser for a selection of documents.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `tab` | `string` | The browser tab to open, e.g. 'spells' or 'monsters'. |
| `options?` | \{ `exceptionIdentifiers?`: `string`[]; `exceptionUuids?`: `string`[]; `filterPredicate?`: [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function); `filters?`: `object`[]; `hint?`: `string`; `icon?`: `string`; `lockedFilters?`: `object`; `maxAmount?`: `number`; `minAmount?`: `number`; `packIds?`: `string`[]; `position?`: `object`; `title?`: `string`; \} | Additional options. |
| `options.exceptionIdentifiers?` | `string`[] | Identifiers offered despite failing other filters. |
| `options.exceptionUuids?` | `string`[] | Uuids offered despite failing other filters. |
| `options.filterPredicate?` | [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) | Receives each index entry; only entries returning true are offered. |
| `options.filters?` | `object`[] | Additional filters, see dnd5e.Filter. |
| `options.hint?` | `string` | Hint shown above the list. |
| `options.icon?` | `string` | Window icon. |
| `options.lockedFilters?` | `object` | Filters the user cannot change. |
| `options.maxAmount?` | `number` | Most documents that may be chosen. |
| `options.minAmount?` | `number` | Fewest documents that may be chosen. |
| `options.packIds?` | `string`[] | Restrict the browser to these compendiums. |
| `options.position?` | `object` | Initial window position. |
| `options.title?` | `string` | Window title. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)[]
  \| `undefined`\>

***

### selectSpellFromLists()

```ts
function selectSpellFromLists(listKeys: string[], options?: object): Promise<
  | Item[]
| undefined>;
```

Defined in: [utilities/compendiumUtils.mjs:191](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/compendiumUtils.mjs#L191)

Open the compendium browser for a choice of spell from the provided classes.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `listKeys` | `string`[] | Class list keys in the form 'type:identifier'. Allowed types are defined in CONFIG.DND5E.spellListTypes. |
| `options?` | \{ `amount?`: `number`; `castTime?`: `string`[]; `exceptions?`: `string`[]; `filters?`: `object`[]; `icon?`: `string`; `maxLevel?`: `number`; `minLevel?`: `number`; `packIds?`: `string`[]; `title?`: `string`; \} | Additional options. |
| `options.amount?` | `number` | The number of spells that can be chosen. |
| `options.castTime?` | `string`[] | Allowed casting times for the spell. |
| `options.exceptions?` | `string`[] | Item identifiers for spells that should be offered despite failing other filters. |
| `options.filters?` | `object`[] | Additional filters, see dnd5e.Filter. |
| `options.icon?` | `string` | Window icon. |
| `options.maxLevel?` | `number` | The maxmium spell level offered as an option. |
| `options.minLevel?` | `number` | The minimum spell level offered as an option. |
| `options.packIds?` | `string`[] | Pack ids to use instead of the spell compendiums configured in settings. |
| `options.title?` | `string` | Window title. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<
  \| [`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html)[]
  \| `undefined`\>
