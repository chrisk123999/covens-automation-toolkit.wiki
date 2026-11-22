[CAT API](../wiki/API) / compendiumUtils

# compendiumUtils

> **compendiumUtils**: `object`

Defined in: [utilities/compendiumUtils.mjs:330](https://github.com/chrisk123999/covens-automation-toolkit/blob/fbc6e7f2e5c21b30bf216b1f7e4576964aa68d51/scripts/utilities/compendiumUtils.mjs#L330)

## Type Declaration

### getDocumentByIdentifier

> **getDocumentByIdentifier**: (`packId`, `identifier`, `options?`) => `Promise`\<`any`\>

Fetch a compendium document by its system or CAT identifier.

#### Parameters

##### packId

`string`

Compendium to search.

##### identifier

`string`

Identifier to match.

##### options?

Additional options.

###### description?

`string`

Set the description.

###### flatAttack?

`number`

Set a flat attack bonus.

###### flatDC?

`number`

Set a flat save DC.

###### object?

`boolean` = `false`

Return an object rather than a document.

###### translate?

`string`

A localization key for the document and effect names.

#### Returns

`Promise`\<`any`\>

### getDocumentByName

> **getDocumentByName**: (`packId`, `name`, `options?`) => `Promise`\<`any`\>

Fetch a compendium document by exact name.

#### Parameters

##### packId

`string`

Compendium to search.

##### name

`string`

Document name to match.

##### options?

Additional options.

###### rules?

`string`

Only match documents with these rules, '2014' or '2024'. Documents without rules count as 2014.

#### Returns

`Promise`\<`any`\>

### getDocumentsBySlug

> **getDocumentsBySlug**: (`packId`, `slugs`) => `Promise`\<`Document`[]\>

Documents in a compendium whose slugified names match, in the order of the slugs given.

#### Parameters

##### packId

`string`

Compendium to search.

##### slugs

`string`[]

Slugified document names to match.

#### Returns

`Promise`\<`Document`[]\>

Empty when the compendium is missing.

### getDocumentUuidByIdentifier

> **getDocumentUuidByIdentifier**: (`packId`, `identifier`) => `Promise`\<`string` \| `undefined`\>

Find the compendium uuid of a document by its identifier, without loading the document.

#### Parameters

##### packId

`string`

Compendium to search.

##### identifier

`string`

Identifier to match.

#### Returns

`Promise`\<`string` \| `undefined`\>

### getEnabledCompendiumIds

> **getEnabledCompendiumIds**: (`settingKey`) => `string`[]

Pack ids for an enabled compendium setting, in priority order.

#### Parameters

##### settingKey

`string`

A CAT setting holding compendium configuration, e.g. 'spellCompendiums'.

#### Returns

`string`[]

### getFilteredActors

> **getFilteredActors**: (`options?`) => `Promise`\<`object`[]\>

Filter the monster compendiums by CR, creature type, subtype and name without opening the compendium browser.

#### Parameters

##### options?

Additional options.

###### creatureSubtypes?

`string`[]

Creature subtypes kept, matched case-insensitively against the subtype text.

###### creatureTypes?

`string`[]

Creature types kept.

###### maxCR?

`number`

Highest challenge rating kept.

###### names?

`string`[]

Actor names kept.

###### packIds?

`string`[]

Pack ids to use instead of the monster compendiums configured in settings.

#### Returns

`Promise`\<`object`[]\>

Index entries, one per actor name, sorted by CR then name.

### getPackLabel

> **getPackLabel**: (`pack`) => `string`

Single-line picker label for a compendium: its title followed by its origin.

#### Parameters

##### pack

`CompendiumCollection`

Compendium to label.

#### Returns

`string`

e.g. "Monsters (Player's Handbook • Sources / 2024)".

### getPackOrigin

> **getPackOrigin**: (`pack`) => `object`

Where a compendium comes from: the package that provides it and its sidebar folder path.

#### Parameters

##### pack

`CompendiumCollection`

Compendium to describe.

#### Returns

`object`

e.g. {source: "Player's Handbook", folders: "Sources / 2024"}.

##### folders

> **folders**: `string`

##### source

> **source**: `string`

### getSpell

> **getSpell**: (`identifier`, `options?`) => `Promise`\<`any`\>

Fetch a compendium spell by identifier.

#### Parameters

##### identifier

`string`

Identifier to match.

##### options?

Additional options.

###### actor?

`any`

An actor parent for the spell. Used only when object is false.

###### description?

`string`

Set the description.

###### flatAttack?

`number`

Set a flat attack bonus.

###### flatDC?

`number`

Set a flat save DC.

###### object?

`boolean` = `false`

Return an object rather than a document.

###### packIds?

`string`[]

Pack ids to search instead of the spell compendiums configured in settings.

###### translate?

`string`

A localization key for the spell and effect names.

#### Returns

`Promise`\<`any`\>

### getSpellUuid

> **getSpellUuid**: (`identifier`, `options?`) => `Promise`\<`string` \| `undefined`\>

Find the compendium uuid of a spell by its identifier, searching the configured spell compendiums in priority order.

#### Parameters

##### identifier

`string`

Identifier to match.

##### options?

Additional options.

###### packIds?

`string`[]

Search these compendiums instead of the configured ones.

#### Returns

`Promise`\<`string` \| `undefined`\>

### isSpellPack

> **isSpellPack**: (`pack`) => `boolean`

Whether an Item compendium holds any spells.

#### Parameters

##### pack

`CompendiumCollection`

Item compendium to check.

#### Returns

`boolean`

### selectActor

> **selectActor**: (`options?`) => `Promise`\<`Actor`[] \| `undefined`\>

Open the compendium browser for a choice of actor document.

#### Parameters

##### options?

Additional options.

###### amount?

`number` = `1`

The number of actors that can be chosen.

###### creatureTypes?

`string`[]

Include provided types. Allowed types are defined in CONFIG.DND5E.creatureTypes.

###### exceptions?

`string`[]

Uuids for actors that should be offered despite failing other filters.

###### excludeMovement?

`string`[]

Exclude provided types. Allowed types are defined in CONFIG.DND5E.movementTypes.

###### filters?

`object`[]

Additional filters, see dnd5e.Filter.

###### icon?

`string`

Window icon.

###### maxCR?

`number`

The maxmium challenge rating offered as an option.

###### minCR?

`number`

The minimum challenge rating offered as an option.

###### packIds?

`string`[]

Pack ids to use instead of the monster compendiums configured in settings.

###### title?

`string` = `'CAT.CompendiumBrowser.Title'`

Window title.

#### Returns

`Promise`\<`Actor`[] \| `undefined`\>

### selectFromCompendiumBrowser

> **selectFromCompendiumBrowser**: (`tab`, `options?`) => `Promise`\<`Document`[] \| `undefined`\>

Prompt the compendium browser for a selection of documents.

#### Parameters

##### tab

`string`

The browser tab to open, e.g. 'spells' or 'monsters'.

##### options?

Additional options.

###### exceptionIdentifiers?

`string`[]

Identifiers offered despite failing other filters.

###### exceptionUuids?

`string`[]

Uuids offered despite failing other filters.

###### filterPredicate?

`Function`

Receives each index entry; only entries returning true are offered.

###### filters?

`object`[]

Additional filters, see dnd5e.Filter.

###### hint?

`string`

Hint shown above the list.

###### icon?

`string`

Window icon.

###### lockedFilters?

`object`

Filters the user cannot change.

###### maxAmount?

`number`

Most documents that may be chosen.

###### minAmount?

`number` = `1`

Fewest documents that may be chosen.

###### packIds?

`string`[]

Restrict the browser to these compendiums.

###### position?

`object`

Initial window position.

###### title?

`string`

Window title.

#### Returns

`Promise`\<`Document`[] \| `undefined`\>

### selectSpellFromLists

> **selectSpellFromLists**: (`listKeys`, `options?`) => `Promise`\<`Item`[] \| `undefined`\>

Open the compendium browser for a choice of spell from the provided classes.

#### Parameters

##### listKeys

`string`[]

Class list keys in the form 'type:identifier'. Allowed types are defined in CONFIG.DND5E.spellListTypes.

##### options?

Additional options.

###### amount?

`number` = `1`

The number of spells that can be chosen.

###### castTime?

`string`[]

Allowed casting times for the spell.

###### exceptions?

`string`[]

Item identifiers for spells that should be offered despite failing other filters.

###### filters?

`object`[]

Additional filters, see dnd5e.Filter.

###### icon?

`string`

Window icon.

###### maxLevel?

`number`

The maxmium spell level offered as an option.

###### minLevel?

`number`

The minimum spell level offered as an option.

###### packIds?

`string`[]

Pack ids to use instead of the spell compendiums configured in settings.

###### title?

`string` = `'CAT.CompendiumBrowser.Title'`

Window title.

#### Returns

`Promise`\<`Item`[] \| `undefined`\>
