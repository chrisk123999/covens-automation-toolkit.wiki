[CAT API](../wiki/API) / compendiumUtils

# compendiumUtils

Compendium lookups by identifier, name or slug, and pickers built on CAT's compendium browser. Spell and monster
lookups default to the compendiums enabled in CAT's settings.

## Functions

### [getDocumentByIdentifier()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/compendiumUtils.mjs#L71)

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

Fetch a compendium document by its `system.identifier` or `flags.cat.identifier`, returning the first match in the
index. With `object`, returns its source data with the overrides below applied. The overrides are ignored without
`object`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `packId` | `string` | Compendium to search. |
| `identifier` | `string` | Identifier to match. |
| `options?` | \{ `description?`: `string`; `flatAttack?`: `number`; `flatDC?`: `number`; `object?`: `boolean`; `translate?`: `string`; \} | Additional options. |
| `options.description?` | `string` | Replace the description. |
| `options.flatAttack?` | `number` | Give every attack activity this flat attack bonus. |
| `options.flatDC?` | `number` | Give every save activity this flat DC. |
| `options.object?` | `boolean` | Return the document's source data instead of the document. |
| `options.translate?` | `string` | Localization key used as the document name and every effect name. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`object` \| [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) \| `undefined`\>. Undefined if the compendium or a match is missing.

#### Example

```ts
const itemData = await compendiumUtils.getDocumentByIdentifier('dnd5e.spells', 'fire-bolt', {object: true, flatAttack: 7});
```

***

### [getDocumentByName()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/compendiumUtils.mjs#L120)

```ts
function getDocumentByName(
   packId: string, 
   name: string, 
   options?: object
): Promise<
  | Document
| undefined>;
```

Fetch a compendium document by exact, case-sensitive name, returning the first match in the index.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `packId` | `string` | Compendium to search. |
| `name` | `string` | Document name to match. |
| `options?` | \{ `rules?`: `string`; \} | Additional options. |
| `options.rules?` | `string` | Only match documents with these rules, `'2014'` or `'2024'`. Documents without rules count as 2014. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) \| `undefined`\>. Undefined if the compendium or a match is missing.

#### Example

```ts
const goblin = await compendiumUtils.getDocumentByName('dnd5e.monsters', 'Goblin', {rules: '2014'});
```

***

### [getDocumentsBySlug()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/compendiumUtils.mjs#L137)

```ts
function getDocumentsBySlug(packId: string, slugs: string[]): Promise<Document[]>;
```

Fetch the documents in a compendium whose slugified names match, in the order of the slugs given. Slugs with no match
are skipped.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `packId` | `string` | Compendium to search. |
| `slugs` | `string`[] | Slugified document names to match. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)[]\>. Empty when the compendium is missing.

#### Example

```ts
const familiars = await compendiumUtils.getDocumentsBySlug('dnd5e.monsters', ['bat', 'cat', 'owl']);
```

***

### [getDocumentUuidByIdentifier()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/compendiumUtils.mjs#L352)

```ts
function getDocumentUuidByIdentifier(packId: string, identifier: string): Promise<string | undefined>;
```

Find the uuid of a compendium document by its `system.identifier` or `flags.cat.identifier`, without loading the
document.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `packId` | `string` | Compendium to search. |
| `identifier` | `string` | Identifier to match. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string` \| `undefined`\>. Undefined if the compendium or a match is missing.

#### Example

```ts
const uuid = await compendiumUtils.getDocumentUuidByIdentifier('dnd5e.spells', 'fireball');
```

***

### [getEnabledCompendiumIds()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/compendiumUtils.mjs#L162)

```ts
function getEnabledCompendiumIds(settingKey: string): string[];
```

Ids of the compendiums enabled in a CAT compendium setting, lowest priority number first.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `settingKey` | `string` | CAT setting holding compendium configuration, such as `'spellCompendiums'` or `'monsterCompendiums'`. |

**Returns:** `string`[]

#### Example

```ts
const packIds = compendiumUtils.getEnabledCompendiumIds('spellCompendiums');
```

***

### [getFilteredActors()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/compendiumUtils.mjs#L320)

```ts
function getFilteredActors(options?: object): Promise<object[]>;
```

Filter the NPCs in the monster compendiums by challenge rating, creature type, subtype and name without opening the
compendium browser. When several compendiums hold an actor with the same name, the first in priority order wins.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | \{ `creatureSubtypes?`: `string`[]; `creatureTypes?`: `string`[]; `identifiers?`: `string`[]; `maxCR?`: `number`; `names?`: `string`[]; `packIds?`: `string`[]; `rules?`: `string`; \} | Additional options. |
| `options.creatureSubtypes?` | `string`[] | Creature subtypes kept, matched case-insensitively as part of the subtype text. |
| `options.creatureTypes?` | `string`[] | Creature types kept. |
| `options.identifiers?` | `string`[] | Actor identifiers kept. |
| `options.maxCR?` | `number` | Highest challenge rating kept. Actors without one are dropped. |
| `options.names?` | `string`[] | Actor names kept, matched case-insensitively. |
| `options.packIds?` | `string`[] | Compendiums to search instead of the enabled monster compendiums. |
| `options.rules?` | `string` | Ruleset kept, `'2014'` or `'2024'`. Also searches that ruleset's SRD. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`object`[]\>. Index entries, one per actor name, sorted by challenge rating then
                                              name.

#### Example

```ts
const entries = await compendiumUtils.getFilteredActors({maxCR: 0.25, creatureTypes: ['beast']});
const actor = await fromUuid(entries[0].uuid);
```

***

### [getPackLabel()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/compendiumUtils.mjs#L199)

```ts
function getPackLabel(pack: CompendiumCollection): string;
```

Single-line picker label for a compendium: its title followed by its origin from [getPackOrigin](../wiki/compendiumUtils#getpackorigin).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `pack` | [`CompendiumCollection`](https://foundryvtt.com/api/v14/classes/foundry.documents.collections.CompendiumCollection.html) | Compendium to label. |

**Returns:** `string`

#### Example

```ts
compendiumUtils.getPackLabel(pack); // "Monsters (Player's Handbook • Sources / 2024)"
```

***

### [getPackOrigin()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/compendiumUtils.mjs#L186)

```ts
function getPackOrigin(pack: CompendiumCollection): object;
```

Where a compendium comes from: the name of the package that provides it, or World, and its sidebar folder path.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `pack` | [`CompendiumCollection`](https://foundryvtt.com/api/v14/classes/foundry.documents.collections.CompendiumCollection.html) | Compendium to describe. |

**Returns:** `object`. `folders` joins folder names with ` / `, and is empty when the
                                              compendium is not in a folder.

##### folders

```ts
folders: string;
```

##### source

```ts
source: string;
```

#### Example

```ts
compendiumUtils.getPackOrigin(pack); // {source: "Player's Handbook", folders: 'Sources / 2024'}
```

***

### [getSpell()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/compendiumUtils.mjs#L394)

```ts
function getSpell(identifier: string, options?: object): Promise<
  | object
  | Item5e
| undefined>;
```

Fetch a spell by identifier from the enabled spell compendiums, in priority order. Returns an unsaved synthetic item
built with [itemUtils.syntheticItem](../wiki/itemUtils#syntheticitem), or its source data with `object`. With `rules`, a copy written for that
rules version is preferred over the first match. Warns when no spell compendium is enabled.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `identifier` | `string` | Identifier to match. |
| `options?` | \{ `actor?`: [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html); `description?`: `string`; `flatAttack?`: `number`; `flatDC?`: `number`; `object?`: `boolean`; `packIds?`: `string`[]; `rules?`: `string`; `translate?`: `string`; \} | Additional options. |
| `options.actor?` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Parent actor for the synthetic item. Ignored with `object`. |
| `options.description?` | `string` | Replace the description. |
| `options.flatAttack?` | `number` | Give every attack activity this flat attack bonus. |
| `options.flatDC?` | `number` | Give every save activity this flat DC. |
| `options.object?` | `boolean` | Return the spell's source data instead of an item. |
| `options.packIds?` | `string`[] | Compendiums to search instead of the enabled spell compendiums. |
| `options.rules?` | `string` | Rules version to prefer, `'2014'` or `'2024'`. |
| `options.translate?` | `string` | Localization key used as the spell name and every effect name. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`object` \| [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) \| `undefined`\>. Undefined when no compendium has the spell.

#### Example

```ts
const spell = await compendiumUtils.getSpell('command', {actor, flatDC: 15});
const guidance = await compendiumUtils.getSpell('guidance', {object: true, rules: '2014'});
```

***

### [getSpellUuid()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/compendiumUtils.mjs#L368)

```ts
function getSpellUuid(identifier: string, options?: object): Promise<string | undefined>;
```

Find the uuid of a spell by its identifier, searching the enabled spell compendiums in priority order with
[getDocumentUuidByIdentifier](../wiki/compendiumUtils#getdocumentuuidbyidentifier).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `identifier` | `string` | Identifier to match. |
| `options?` | \{ `packIds?`: `string`[]; \} | Additional options. |
| `options.packIds?` | `string`[] | Compendiums to search instead of the enabled ones, in order. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string` \| `undefined`\>. Undefined if no compendium has a match.

#### Example

```ts
const uuid = await compendiumUtils.getSpellUuid('misty-step');
```

***

### [isSpellPack()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/compendiumUtils.mjs#L175)

```ts
function isSpellPack(pack: CompendiumCollection): boolean;
```

Whether an Item compendium holds any spells. Reads the index already loaded and does not fetch it.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `pack` | [`CompendiumCollection`](https://foundryvtt.com/api/v14/classes/foundry.documents.collections.CompendiumCollection.html) | Item compendium to check. |

**Returns:** `boolean`

#### Example

```ts
const spellPacks = game.packs.filter(pack => pack.documentName === 'Item' && compendiumUtils.isSpellPack(pack));
```

***

### [selectActor()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/compendiumUtils.mjs#L279)

```ts
function selectActor(options?: object): Promise<
  | Actor[]
| undefined>;
```

Open the compendium browser's monsters tab for a choice of actors, locked to the given challenge rating, creature
type and movement limits. Warns when no monster compendium is enabled.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | \{ `amount?`: `number`; `creatureTypes?`: `string`[]; `exceptions?`: `string`[]; `excludeMovement?`: `string`[]; `filters?`: `object`[]; `hint?`: `string`; `icon?`: `string`; `maxCR?`: `number`; `minCR?`: `number`; `packIds?`: `string`[]; `title?`: `string`; \} | Additional options. |
| `options.amount?` | `number` | Most actors that can be chosen. Defaults to 1. |
| `options.creatureTypes?` | `string`[] | Creature types offered, from `CONFIG.DND5E.creatureTypes`. |
| `options.exceptions?` | `string`[] | Uuids of actors offered despite failing other filters. |
| `options.excludeMovement?` | `string`[] | Movement types that rule an actor out, from `CONFIG.DND5E.movementTypes`. |
| `options.filters?` | `object`[] | Additional filters, see `dnd5e.Filter`. |
| `options.hint?` | `string` | Hint shown above the list. |
| `options.icon?` | `string` | Window icon. |
| `options.maxCR?` | `number` | Highest challenge rating offered. |
| `options.minCR?` | `number` | Lowest challenge rating offered. |
| `options.packIds?` | `string`[] | Compendiums to search instead of the enabled monster compendiums. |
| `options.title?` | `string` | Window title. Defaults to the compendium browser title. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html)[] \| `undefined`\>. The chosen actors. Undefined if nothing is chosen or the
                                                         browser is closed.

#### Example

```ts
const [beast] = await compendiumUtils.selectActor({creatureTypes: ['beast'], maxCR: 1, excludeMovement: ['fly']}) ?? [];
```

***

### [selectFromCompendiumBrowser()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/compendiumUtils.mjs#L32)

```ts
function selectFromCompendiumBrowser(tab: string, options?: object): Promise<
  | Document[]
| undefined>;
```

Open CAT's compendium browser for the current user to choose documents, and load the chosen ones. Chosen uuids that
no longer resolve are dropped.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `tab` | `string` | Browser tab to open, such as `'spells'` or `'monsters'`. |
| `options?` | \{ `exceptionIdentifiers?`: `string`[]; `exceptionUuids?`: `string`[]; `filterPredicate?`: [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function); `filters?`: `object`[]; `hint?`: `string`; `icon?`: `string`; `lockedFilters?`: `object`; `maxAmount?`: `number`; `minAmount?`: `number`; `packIds?`: `string`[]; `position?`: `object`; `title?`: `string`; \} | Additional options. |
| `options.exceptionIdentifiers?` | `string`[] | Identifiers offered despite failing other filters. |
| `options.exceptionUuids?` | `string`[] | Uuids offered despite failing other filters. |
| `options.filterPredicate?` | [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) | Receives each index entry. Only entries returning true are offered. |
| `options.filters?` | `object`[] | Additional filters, see `dnd5e.Filter`. |
| `options.hint?` | `string` | Hint shown above the list. |
| `options.icon?` | `string` | Window icon. |
| `options.lockedFilters?` | `object` | Filters the user cannot change. |
| `options.maxAmount?` | `number` | Most documents that may be chosen. |
| `options.minAmount?` | `number` | Fewest documents that may be chosen. Defaults to 1. |
| `options.packIds?` | `string`[] | Restrict the browser to these compendiums. |
| `options.position?` | `object` | Initial window position. |
| `options.title?` | `string` | Window title. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)[] \| `undefined`\>. The chosen documents. Undefined if nothing is chosen or
                                                           the browser is closed.

#### Example

```ts
const [weapon] = await compendiumUtils.selectFromCompendiumBrowser('equipment', {maxAmount: 1, filterPredicate: entry => entry.type === 'weapon'}) ?? [];
```

***

### [selectSpellFromLists()](https://github.com/chrisk123999/covens-automation-toolkit/blob/9d6d77adb455725404552e6738958078cee994ab/scripts/utilities/compendiumUtils.mjs#L226)

```ts
function selectSpellFromLists(listKeys: string[], options?: object): Promise<
  | Item[]
| undefined>;
```

Open the compendium browser for a choice of spells from registered spell lists, locked to those lists and any level
or casting time limits. List keys that are not registered are skipped with a warning. Warns and returns nothing when
no spell compendium is enabled.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `listKeys` | `string`[] | Spell list keys in the form `type:identifier`, such as `class:wizard`. Allowed types are defined in `CONFIG.DND5E.spellListTypes`. |
| `options?` | \{ `amount?`: `number`; `castTime?`: `string`[]; `exceptions?`: `string`[]; `filters?`: `object`[]; `icon?`: `string`; `maxLevel?`: `number`; `minLevel?`: `number`; `packIds?`: `string`[]; `title?`: `string`; \} | Additional options. |
| `options.amount?` | `number` | Most spells that can be chosen. Defaults to 1. |
| `options.castTime?` | `string`[] | Activation types offered, such as `action` or `bonus`. |
| `options.exceptions?` | `string`[] | Identifiers of spells offered despite failing other filters. |
| `options.filters?` | `object`[] | Additional filters, see `dnd5e.Filter`. |
| `options.icon?` | `string` | Window icon. |
| `options.maxLevel?` | `number` | Highest spell level offered. |
| `options.minLevel?` | `number` | Lowest spell level offered. |
| `options.packIds?` | `string`[] | Compendiums to search instead of the enabled spell compendiums. |
| `options.title?` | `string` | Window title. Defaults to the compendium browser title. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Item`](https://foundryvtt.com/api/v14/classes/foundry.documents.Item.html)[] \| `undefined`\>. The chosen spells. Undefined if nothing is chosen, the
                                                        browser is closed, or no list key is registered.

#### Example

```ts
const [spell] = await compendiumUtils.selectSpellFromLists(['class:wizard'], {maxLevel: 2, castTime: ['action']}) ?? [];
```
