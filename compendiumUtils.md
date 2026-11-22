[CAT API](../wiki/API) / compendiumUtils

# compendiumUtils

```ts
compendiumUtils: object;
```

Defined in: [utilities/compendiumUtils.mjs:330](https://github.com/chrisk123999/covens-automation-toolkit/blob/b96e82c169680c47c571cf795576d64f3754b08e/scripts/utilities/compendiumUtils.mjs#L330)

## Type Declaration

### getDocumentByIdentifier

```ts
getDocumentByIdentifier: (packId: string, identifier: string, options?: object) => Promise<any>;
```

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

`Promise`\<`any`\>

### getDocumentByName

```ts
getDocumentByName: (packId: string, name: string, options?: object) => Promise<any>;
```

Fetch a compendium document by exact name.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `packId` | `string` | Compendium to search. |
| `name` | `string` | Document name to match. |
| `options?` | \{ `rules?`: `string`; \} | Additional options. |
| `options.rules?` | `string` | Only match documents with these rules, '2014' or '2024'. Documents without rules count as 2014. |

#### Returns

`Promise`\<`any`\>

### getDocumentsBySlug

```ts
getDocumentsBySlug: (packId: string, slugs: string[]) => Promise<Document[]>;
```

Documents in a compendium whose slugified names match, in the order of the slugs given.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `packId` | `string` | Compendium to search. |
| `slugs` | `string`[] | Slugified document names to match. |

#### Returns

`Promise`\<`Document`[]\>

Empty when the compendium is missing.

### getDocumentUuidByIdentifier

```ts
getDocumentUuidByIdentifier: (packId: string, identifier: string) => Promise<string | undefined>;
```

Find the compendium uuid of a document by its identifier, without loading the document.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `packId` | `string` | Compendium to search. |
| `identifier` | `string` | Identifier to match. |

#### Returns

`Promise`\<`string` \| `undefined`\>

### getEnabledCompendiumIds

```ts
getEnabledCompendiumIds: (settingKey: string) => string[];
```

Pack ids for an enabled compendium setting, in priority order.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `settingKey` | `string` | A CAT setting holding compendium configuration, e.g. 'spellCompendiums'. |

#### Returns

`string`[]

### getFilteredActors

```ts
getFilteredActors: (options?: object) => Promise<object[]>;
```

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

`Promise`\<`object`[]\>

Index entries, one per actor name, sorted by CR then name.

### getPackLabel

```ts
getPackLabel: (pack: CompendiumCollection) => string;
```

Single-line picker label for a compendium: its title followed by its origin.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `pack` | `CompendiumCollection` | Compendium to label. |

#### Returns

`string`

e.g. "Monsters (Player's Handbook • Sources / 2024)".

### getPackOrigin

```ts
getPackOrigin: (pack: CompendiumCollection) => object;
```

Where a compendium comes from: the package that provides it and its sidebar folder path.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `pack` | `CompendiumCollection` | Compendium to describe. |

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

### getSpell

```ts
getSpell: (identifier: string, options?: object) => Promise<any>;
```

Fetch a compendium spell by identifier.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `identifier` | `string` | Identifier to match. |
| `options?` | \{ `actor?`: `any`; `description?`: `string`; `flatAttack?`: `number`; `flatDC?`: `number`; `object?`: `boolean`; `packIds?`: `string`[]; `translate?`: `string`; \} | Additional options. |
| `options.actor?` | `any` | An actor parent for the spell. Used only when object is false. |
| `options.description?` | `string` | Set the description. |
| `options.flatAttack?` | `number` | Set a flat attack bonus. |
| `options.flatDC?` | `number` | Set a flat save DC. |
| `options.object?` | `boolean` | Return an object rather than a document. |
| `options.packIds?` | `string`[] | Pack ids to search instead of the spell compendiums configured in settings. |
| `options.translate?` | `string` | A localization key for the spell and effect names. |

#### Returns

`Promise`\<`any`\>

### getSpellUuid

```ts
getSpellUuid: (identifier: string, options?: object) => Promise<string | undefined>;
```

Find the compendium uuid of a spell by its identifier, searching the configured spell compendiums in priority order.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `identifier` | `string` | Identifier to match. |
| `options?` | \{ `packIds?`: `string`[]; \} | Additional options. |
| `options.packIds?` | `string`[] | Search these compendiums instead of the configured ones. |

#### Returns

`Promise`\<`string` \| `undefined`\>

### isSpellPack

```ts
isSpellPack: (pack: CompendiumCollection) => boolean;
```

Whether an Item compendium holds any spells.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `pack` | `CompendiumCollection` | Item compendium to check. |

#### Returns

`boolean`

### selectActor

```ts
selectActor: (options?: object) => Promise<Actor[] | undefined>;
```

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

`Promise`\<`Actor`[] \| `undefined`\>

### selectFromCompendiumBrowser

```ts
selectFromCompendiumBrowser: (tab: string, options?: object) => Promise<Document[] | undefined>;
```

Prompt the compendium browser for a selection of documents.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `tab` | `string` | The browser tab to open, e.g. 'spells' or 'monsters'. |
| `options?` | \{ `exceptionIdentifiers?`: `string`[]; `exceptionUuids?`: `string`[]; `filterPredicate?`: `Function`; `filters?`: `object`[]; `hint?`: `string`; `icon?`: `string`; `lockedFilters?`: `object`; `maxAmount?`: `number`; `minAmount?`: `number`; `packIds?`: `string`[]; `position?`: `object`; `title?`: `string`; \} | Additional options. |
| `options.exceptionIdentifiers?` | `string`[] | Identifiers offered despite failing other filters. |
| `options.exceptionUuids?` | `string`[] | Uuids offered despite failing other filters. |
| `options.filterPredicate?` | `Function` | Receives each index entry; only entries returning true are offered. |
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

`Promise`\<`Document`[] \| `undefined`\>

### selectSpellFromLists

```ts
selectSpellFromLists: (listKeys: string[], options?: object) => Promise<Item[] | undefined>;
```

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

`Promise`\<`Item`[] \| `undefined`\>
