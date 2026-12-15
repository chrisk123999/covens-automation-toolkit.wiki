[CAT API](../wiki/API) / automationUtils

# automationUtils

Automations applied to items: status, config values, source priority and applying an automation. Also covers generic
macro config, animation selections stored in config, and called events.

## Functions

### [calledEvent()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L934)

```ts
function calledEvent(
   pass: string, 
   actor: Actor5e, 
   options?: object
): Promise<any>;
```

Run a called event on an actor, so macros on the actor can respond to something that is not a workflow. Macros run in
priority order. Without `multiResult`, the first truthy result is returned and the remaining macros are skipped.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `pass` | `string` | Called event pass to run. |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor whose macros run. |
| `options?` | \{ `canOverlap?`: `boolean`; `data?`: `object`; `multiResult?`: `boolean`; \} | Additional options. |
| `options.canOverlap?` | `boolean` | Let several macros with the same name run. |
| `options.data?` | `object` | Data passed to the macros as `data`. |
| `options.multiResult?` | `boolean` | Run every macro and collect each truthy result. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`any`\>. The first truthy result, an array of results with `multiResult`, or
                                        undefined.

#### Example

```ts
const edits = await automationUtils.calledEvent('preCreateRageEffect', workflow.actor, {canOverlap: true, multiResult: true, data: {effectData}});
```

***

### [calledEventSync()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L950)

```ts
function calledEventSync(
   pass: string, 
   actor: Actor5e, 
   options?: object
): any;
```

[calledEvent](../wiki/automationUtils#calledevent) for synchronous callers, such as data preparation. Macros that return promises are not awaited.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `pass` | `string` | Called event pass to run. |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor whose macros run. |
| `options?` | \{ `canOverlap?`: `boolean`; `data?`: `object`; `multiResult?`: `boolean`; \} | Additional options. |
| `options.canOverlap?` | `boolean` | Let several macros with the same name run. |
| `options.data?` | `object` | Data passed to the macros as `data`. |
| `options.multiResult?` | `boolean` | Run every macro and collect each truthy result. |

**Returns:** `any`. The first truthy result, an array of results with `multiResult`, or
                                        undefined.

#### Example

```ts
const bonuses = automationUtils.calledEventSync('myPass', actor, {multiResult: true});
```

***

### [getActorAutomationStatus()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L70)

```ts
function getActorAutomationStatus(actor: Actor5e): number;
```

The lowest automation status across an actor's items, ignoring items that are `UNAVAILABLE`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor` | [`Actor5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/actor/actor.mjs) | Actor to check. |

**Returns:** `number`. A `constants.automationStatus` value. `UNAVAILABLE` when no item qualifies.

#### Example

```ts
const status = automationUtils.getActorAutomationStatus(actor);
```

***

### [getAllGenericConfigs()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L290)

```ts
function getAllGenericConfigs(item: Item5e): object;
```

Every generic macro config stored on an item, keyed by source and then identifier. Registered defaults are not
included.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to read. |

**Returns:** `object`. An empty object when none are stored.

#### Example

```ts
const configs = automationUtils.getAllGenericConfigs(item);
const myConfig = configs['my-module']?.myGeneric;
```

***

### [getAnimationConfig()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L711)

```ts
function getAnimationConfig(
   document: Document, 
   settingKey: string, 
   key: string
): any;
```

Read one animation config value for an animation selected in an automation's own config. Checks the document's stored
animation config first, then the animation's registered default.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document holding the config. |
| `settingKey` | `string` | Config key holding the animation selection. |
| `key` | `string` | Animation config key. |

**Returns:** `any`. Undefined when no animation is selected.

#### Example

```ts
const color = automationUtils.getAnimationConfig(workflow.item, 'animation', 'color');
```

***

### [getAnyAutomationStatus()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L484)

```ts
function getAnyAutomationStatus(document: ClientDocument): Promise<number>;
```

[getAutomationStatus](../wiki/automationUtils#getautomationstatus) for any document, including activities. A cast activity reports the status of its spell
from the preferred spell compendium.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`ClientDocument`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document or activity to check. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`number`\>. A `constants.automationStatus` value.

#### Example

```ts
const status = await automationUtils.getAnyAutomationStatus(activity);
```

***

### [getAppliedOrPreferredAutomation()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L415)

```ts
function getAppliedOrPreferredAutomation(item: Item5e): Automation | undefined;
```

The automation already applied to an item, or else the highest priority available one from [sortByPriority](../wiki/automationUtils#sortbypriority).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to look up. |

**Returns:** `Automation` \| `undefined`

#### Example

```ts
const automation = automationUtils.getAppliedOrPreferredAutomation(item);
```

***

### [getAutomationSources()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L312)

```ts
function getAutomationSources(options?: object): string[];
```

Enabled automation source ids from the Automation Sources setting, sorted by the priority the GM configured.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | \{ `packsOnly?`: `boolean`; \} | Additional options. |
| `options.packsOnly?` | `boolean` | Only include sources that supply a compendium. |

**Returns:** `string`[]

#### Example

```ts
const [preferredSource] = automationUtils.getAutomationSources();
```

***

### [getAutomationStatus()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L56)

```ts
function getAutomationStatus(document: ClientDocument): number;
```

Automation status of a document. Items report their own status and actors the lowest across their items. Any other
document carrying CAT config is `CONFIGURABLE`, a scene otherwise reports the lowest across its token actors, and
everything else is `UNAVAILABLE`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`ClientDocument`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to check. |

**Returns:** `number`. A `constants.automationStatus` value.

#### Example

```ts
const status = automationUtils.getAutomationStatus(item);
if (status === constants.automationStatus.OUTDATED) await automationUtils.updateItem(item);
```

***

### [getAvailableAutomations()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L139)

```ts
function getAvailableAutomations(item: Item5e, options?: object): Automation[];
```

Every registered automation matching the item's identifier, across all sources and in registration order. Items
without rules match every rules version.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to look up. |
| `options?` | \{ `excludeSources?`: `string`[]; `rules?`: `string`; \} | Additional options. |
| `options.excludeSources?` | `string`[] | Source ids to leave out. |
| `options.rules?` | `string` | Rules version to match instead of the item's own. |

**Returns:** `Automation`[]

#### Example

```ts
const automations = automationUtils.getAvailableAutomations(item, {excludeSources: ['dnd5e']});
```

***

### [getCompendiumDocumentByName()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L1043)

```ts
function getCompendiumDocumentByName(
   name: string, 
   type: "monster" | "item" | "spell" | "macro", 
   options?: object
): Promise<
  | Document
| undefined>;
```

Find a document by name, searching the enabled compendiums for that type in the priority order the GM configured.
Returns the first match.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `name` | `string` | Document name to match. |
| `type` | `"monster"` \| `"item"` \| `"spell"` \| `"macro"` | Kind of source document. |
| `options?` | \{ `rules?`: `string`; \} | Additional options. |
| `options.rules?` | `string` | Only match documents with these rules, `2014` or `2024`. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) \| `undefined`\>. Undefined when nothing matches or the type is unsupported.

#### Example

```ts
const wolf = await automationUtils.getCompendiumDocumentByName('Wolf', 'monster', {rules: '2024'});
```

***

### [getConfigValue()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L154)

```ts
function getConfigValue(item: Document, key: string): any;
```

Read one automation config value from a document. Falls back to the default registered on the matching automation, or
undefined when neither exists.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document holding the config, usually an item. |
| `key` | `string` | Config key. |

**Returns:** `any`

#### Example

```ts
const formula = automationUtils.getConfigValue(workflow.item, 'formula');
```

***

### [getConfigValues()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L221)

```ts
function getConfigValues(item: Document, keys?: string[]): object;
```

[getConfigValue](../wiki/automationUtils#getconfigvalue) for several keys at once.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `item` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | `undefined` | Document holding the config. |
| `keys?` | `string`[] | `[]` | Config keys to read. |

**Returns:** `object`. Values keyed by config key.

#### Example

```ts
const {formula, bonus} = automationUtils.getConfigValues(workflow.item, ['formula', 'bonus']);
```

***

### [getCurrentAutomation()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L19)

```ts
function getCurrentAutomation(item: Item5e): Automation | undefined;
```

The registered automation applied to an item, matched on its identifier, rules and flagged source. With no source
flagged, only an automation whose own document is this item matches. Returns undefined when the item has no
identifier or rules.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to look up. |

**Returns:** `Automation` \| `undefined`

#### Example

```ts
const automation = automationUtils.getCurrentAutomation(item);
if (automation) console.log(automation.source, automation.version);
```

***

### [getDataIssues()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L817)

```ts
function getDataIssues(item: Item5e): Promise<string[]>;
```

Areas where an item has drifted from its applied automation's source document. Uses are skipped when CAT preserves
them across updates. Returns an empty array when no automation is applied or the item is the automation's own
document.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to compare. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`[]\>. Any of `uses`, `activities`, `consumption` and `effects`.

#### Example

```ts
const issues = await automationUtils.getDataIssues(item);
if (issues.length) await automationUtils.updateItem(item);
```

***

### [getGenericAnimationConfig()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L698)

```ts
function getGenericAnimationConfig(
   document: Document, 
   source: string, 
   identifier: string, 
   settingKey: string, 
   key: string
): any;
```

Read one animation config value for an animation selected in a generic macro's config. Checks the document's stored
animation config first, then the animation's registered default.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document holding the config. |
| `source` | `string` | Module that registered the generic macro. |
| `identifier` | `string` | Generic macro identifier. |
| `settingKey` | `string` | Config key holding the animation selection. |
| `key` | `string` | Animation config key. |

**Returns:** `any`. Undefined when no animation is selected.

#### Example

```ts
const color = automationUtils.getGenericAnimationConfig(item, 'my-module', 'myGeneric', 'animation', 'color');
```

***

### [getGenericConfigValue()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L184)

```ts
function getGenericConfigValue(
   item: Document, 
   source: string, 
   identifier: string, 
   key: string, 
   options?: object
): any;
```

Read one config value for a generic macro applied to a document. Falls back to the generic macro's registered
default, or undefined when neither exists.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document holding the config. |
| `source` | `string` | Module that registered the generic macro. |
| `identifier` | `string` | Generic macro identifier. |
| `key` | `string` | Config key. |
| `options?` | \{ `rules?`: `"2014"` \| `"2024"` \| `"all"`; \} | Additional options. |
| `options.rules?` | `"2014"` \| `"2024"` \| `"all"` | Rules version of the generic macro whose default is used. Defaults to the document's own. |

**Returns:** `any`

#### Example

```ts
const range = automationUtils.getGenericConfigValue(item, 'my-module', 'myGeneric', 'range');
```

***

### [getGenericConfigValues()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L241)

```ts
function getGenericConfigValues(
   item: Document, 
   source: string, 
   identifier: string, 
   keys?: string[], 
   options?: object
): object;
```

[getGenericConfigValue](../wiki/automationUtils#getgenericconfigvalue) for several keys at once. Defaults are read for the document's own rules unless `rules`
is given.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `item` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | `undefined` | Document holding the config. |
| `source` | `string` | `undefined` | Module that registered the generic macro. |
| `identifier` | `string` | `undefined` | Generic macro identifier. |
| `keys?` | `string`[] | `[]` | Config keys to read. |
| `options?` | \{ `rules?`: `"2014"` \| `"2024"` \| `"all"`; \} | `{}` | Additional options. |
| `options.rules?` | `"2014"` \| `"2024"` \| `"all"` | `undefined` | Rules version of the generic macro whose defaults are used. |

**Returns:** `object`. Values keyed by config key.

#### Example

```ts
const config = automationUtils.getGenericConfigValues(item, 'my-module', 'myGeneric', ['range', 'color']);
```

***

### [getMassApplyAutomations()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L365)

```ts
function getMassApplyAutomations(item: Item5e, options?: object): Automation[];
```

Automations mass apply may put on an item: [getAvailableAutomations](../wiki/automationUtils#getavailableautomations) minus sources excluded from mass apply and
sources blocked for this item.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to look up. |
| `options?` | \{ `rules?`: `string`; \} | Additional options. |
| `options.rules?` | `string` | Rules version to match instead of the item's own. |

**Returns:** `Automation`[]

#### Example

```ts
if (automationUtils.getMassApplyAutomations(item).length) await automationUtils.updateItem(item, {massApply: true});
```

***

### [getOriginConfigValue()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L166)

```ts
function getOriginConfigValue(document: Document, key: string): any;
```

[getConfigValue](../wiki/automationUtils#getconfigvalue) that reads the origin item's config when the document is an active effect. Falls back to the
effect itself when it has no origin item.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document holding the config, or an effect whose origin holds it. |
| `key` | `string` | Config key. |

**Returns:** `any`

#### Example

```ts
const bonus = automationUtils.getOriginConfigValue(effect, 'bonus');
```

***

### [getResolvedAnimation()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L1006)

```ts
function getResolvedAnimation(
   document: Document, 
   settingKey: string, 
   options?: object
): object;
```

The animation selected in a config key, with its resolved config values. Pass `source` and `identifier` when the
selection lives in a generic macro's config. Returns no animation when none is selected, CAT Animations defers to
AA/BLFX for the item, Sequencer is unavailable, or a requirement is not met. A missing requirement also shows a
warning. When a Sound is configured, the first animation macro called also plays it.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `document` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document holding the config, or an activity. |
| `settingKey` | `string` | Config key holding the animation selection. |
| `options?` | \{ `identifier?`: `string`; `rules?`: `"2014"` \| `"2024"` \| `"all"`; `source?`: `string`; \} | Additional options. |
| `options.identifier?` | `string` | Generic macro identifier. |
| `options.rules?` | `"2014"` \| `"2024"` \| `"all"` | Rules version of the generic macro. Defaults to the document's own. |
| `options.source?` | `string` | Module that registered the generic macro. |

**Returns:** `object`. Options are keyed by animation config key, and empty
                                                              when there is no animation.

##### animation

```ts
animation: Animation | undefined;
```

##### options

```ts
options: object;
```

#### Example

```ts
const {animation, options} = automationUtils.getResolvedAnimation(item, 'animation');
if (animation?.macros?.play) animation.macros.play(workflow.token.document, target, options);
```

***

### [getSourceDataSources()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L395)

```ts
function getSourceDataSources(type: "Monster" | "Item" | "Spell" | "Macro", options?: object): string[] | undefined;
```

Enabled source ids for one kind of source document, read from that kind's compendium setting and sorted by the
priority the GM configured.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `type` | `"Monster"` \| `"Item"` \| `"Spell"` \| `"Macro"` | Kind of source document. |
| `options?` | \{ `packsOnly?`: `boolean`; \} | Additional options. |
| `options.packsOnly?` | `boolean` | Only include sources that supply a compendium. |

**Returns:** `string`[] \| `undefined`. Undefined for an unsupported type.

#### Example

```ts
const spellPacks = automationUtils.getSourceDataSources('Spell');
```

***

### [getSourceDocumentByIdentifier()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L909)

```ts
function getSourceDocumentByIdentifier(identifier: string, type: "Monster" | "Item" | "Spell" | "Macro"): Promise<
  | Document
| undefined>;
```

Find a source document by identifier, searching the compendiums from [getSourceDataSources](../wiki/automationUtils#getsourcedatasources) in priority order.
Returns the first match.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `identifier` | `string` | Identifier to match. |
| `type` | `"Monster"` \| `"Item"` \| `"Spell"` \| `"Macro"` | Kind of source document. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) \| `undefined`\>. Undefined when nothing matches or the type is unsupported.

#### Example

```ts
const spell = await automationUtils.getSourceDocumentByIdentifier('fireball', 'Spell');
```

***

### [getSourceName()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L378)

```ts
function getSourceName(id: string): string;
```

Display name for an automation source. Checks registered source names, then compendium titles, module titles and the
system title.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | Automation source id. |

**Returns:** `string`. The id itself when nothing matches.

#### Example

```ts
automationUtils.getSourceName(automation.source);
```

***

### [isContentSource()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L326)

```ts
function isContentSource(source: string): boolean;
```

Whether a source supplies plain content rather than automations. Content sources are the system, the official
Player's Handbook and Dungeon Master's Guide modules, and DDBI.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `source` | `string` | Source id. |

**Returns:** `boolean`

#### Example

```ts
automationUtils.isContentSource('dnd5e'); // true
automationUtils.isContentSource('chris-premades'); // false
```

***

### [isMassApplyBlocked()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L350)

```ts
function isMassApplyBlocked(item: Item5e, source: string): boolean;
```

Whether mass apply must skip this item for a source. True when the item is flagged to be ignored in CAT or DDBI, or
when replacing it from a content source would reset its advancements.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to check. |
| `source` | `string` | Source id. |

**Returns:** `boolean`

#### Example

```ts
if (automationUtils.isMassApplyBlocked(item, automation.source)) return;
```

***

### [isMassApplySource()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L338)

```ts
function isMassApplySource(source: string, entry?: object): boolean;
```

Whether a source takes part in mass apply. Uses the source's `massApply` setting, which defaults to off for content
sources and on for the rest.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `source` | `string` | Source id. |
| `entry?` | `object` | The source's Automation Sources setting entry. Defaults to the stored one. |

**Returns:** `boolean`

#### Example

```ts
if (!automationUtils.isMassApplySource(automation.source)) return;
```

***

### [isSelfAutomation()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L43)

```ts
function isSelfAutomation(item: Item5e, options?: object): boolean;
```

Whether the item is the registered automation's own source document, rather than a copy an automation was applied to.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to check. |
| `options?` | \{ `automation?`: `Automation`; \} | Additional options. |
| `options.automation?` | `Automation` | Already-resolved automation. Defaults to [getCurrentAutomation](../wiki/automationUtils#getcurrentautomation). |

**Returns:** `boolean`

#### Example

```ts
if (automationUtils.isSelfAutomation(item)) return;
```

***

### [isUpToDate()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L114)

```ts
function isUpToDate(item: Item5e, options?: object): boolean;
```

Whether the applied automation is current. A registered automation is compared by version, and an embedded one by
content hash. Returns true when nothing is applied.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to check. |
| `options?` | \{ `automation?`: `Automation`; \} | Additional options. |
| `options.automation?` | `Automation` | Automation to compare against. Defaults to [getCurrentAutomation](../wiki/automationUtils#getcurrentautomation). |

**Returns:** `boolean`

#### Example

```ts
if (!automationUtils.isUpToDate(item)) await automationUtils.updateItem(item);
```

***

### [remoteMacro()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L979)

```ts
function remoteMacro(
   source: string, 
   identifier: string, 
   rules: "2014" | "2024" | "all", 
   macroData: object, 
   userId: string
): Promise<any>;
```

Run a macro on another client. The macro must be registered as a remote macro. Its scope gets `signal`, an
AbortSignal that aborts just before the call times out. Pass it as `signal` in dialog configs and `dialogUtils`
options so those dialogs close at that point.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `source` | `string` | Module id. |
| `identifier` | `string` | Macro identifier. |
| `rules` | `"2014"` \| `"2024"` \| `"all"` | - |
| `macroData` | `object` | Data provided to the macro scope. Must be serializable. |
| `userId` | `string` | - |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`any`\>. Return data from the macro, or an array of return data
                                   if the registered macro has many entries. Undefined when the other client
                                   doesn't answer within MidiQOL's reaction timer.

#### Example

```ts
// register
cat.api.registerFnMacro({
   identifier: 'buildComplicatedDialog',
   source: 'chris-premades',
   rules: 'all',
   macros: {
       remote: [{macro: () => console.log('Hello')}]
   }
})
// call
const userId = queryUtils.firstOwner(targetActor, true);
const prompt = await automationUtils.remoteMacro('chris-premades', 'buildComplicatedDialog', 'all', {}, userId);
```

***

### [setAllGenericConfigs()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L301)

```ts
function setAllGenericConfigs(item: Item5e, configData: object): Promise<
  | Document
| undefined>;
```

Replace every generic macro config on an item in one update.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to update. |
| `configData` | `object` | Config keyed by source and then identifier. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) \| `undefined`\>. The updated item.

#### Example

```ts
await automationUtils.setAllGenericConfigs(targetItem, automationUtils.getAllGenericConfigs(item));
```

***

### [setConfigValue()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L196)

```ts
function setConfigValue(
   item: Document, 
   key: string, 
   value: any
): Promise<Document>;
```

Store one automation config value in the document's `flags.cat.config`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to update. |
| `key` | `string` | Config key. |
| `value` | `any` | Value to store. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)\>. The updated document.

#### Example

```ts
await automationUtils.setConfigValue(item, 'formula', '2d6');
```

***

### [setConfigValues()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L256)

```ts
function setConfigValues(item: Document, values?: object): Promise<
  | Document
| undefined>;
```

Store several automation config values in one document update.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to update. |
| `values?` | `object` | Values keyed by config key. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) \| `undefined`\>. The updated document.

#### Example

```ts
await automationUtils.setConfigValues(item, {formula: '2d6', bonus: 2});
```

***

### [setGenericConfigValue()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L210)

```ts
function setGenericConfigValue(
   item: Document, 
   source: string, 
   identifier: string, 
   key: string, 
   value: any
): Promise<Document>;
```

Store one generic macro config value in the document's `flags.cat.genericConfig`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to update. |
| `source` | `string` | Module that registered the generic macro. |
| `identifier` | `string` | Generic macro identifier. |
| `key` | `string` | Config key. |
| `value` | `any` | Value to store. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html)\>. The updated document.

#### Example

```ts
await automationUtils.setGenericConfigValue(item, 'my-module', 'myGeneric', 'range', 60);
```

***

### [setGenericConfigValues()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L273)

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

Store several generic macro config values in one document update.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) | Document to update. |
| `source` | `string` | Module that registered the generic macro. |
| `identifier` | `string` | Generic macro identifier. |
| `values?` | `object` | Values keyed by config key. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Document`](https://foundryvtt.com/api/v14/classes/foundry.abstract.Document.html) \| `undefined`\>. The updated document.

#### Example

```ts
await automationUtils.setGenericConfigValues(item, 'my-module', 'myGeneric', {range: 60, color: 'blue'});
```

***

### [sortByPriority()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L426)

```ts
function sortByPriority(automations: Automation[]): Automation[];
```

Sort automations by the priority set in the Automation Sources setting. Automations from sources that are disabled or
not listed keep their input order after the rest.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `automations` | `Automation`[] | Automations to sort. |

**Returns:** `Automation`[]. A new sorted array. The input is not changed.

#### Example

```ts
const [best] = automationUtils.sortByPriority(automationUtils.getAvailableAutomations(item));
```

***

### [updateItem()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L585)

```ts
function updateItem(item: Item5e, options?: object): Promise<void>;
```

Apply an automation to an item by overwriting the item with the automation's source document. Paths CAT preserves, a
custom image and the description are kept, and the source and version are flagged. On an actor, the automation's
scales are then written with [updateScales](../wiki/automationUtils#updatescales) and the medkit item event fires. Does nothing when no automation
matches or the item was already replaced.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item to update. |
| `options?` | \{ `massApply?`: `boolean`; `openSheet?`: `boolean`; `rules?`: `string`; `skipEvent?`: `boolean`; `source?`: `string`; \} | Additional options. |
| `options.massApply?` | `boolean` | Tell medkit macros to take defaults instead of prompting. |
| `options.openSheet?` | `boolean` | Render the item sheet afterwards. |
| `options.rules?` | `string` | Rules version to apply instead of the item's own. Only used with `source`. |
| `options.skipEvent?` | `boolean` | Skip the medkit item event. |
| `options.source?` | `string` | Source id to apply instead of the applied or preferred one. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

#### Example

```ts
await automationUtils.updateItem(item, {source: 'chris-premades', openSheet: true});
```

***

### [updateItems()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L604)

```ts
function updateItems(entries: object[], options?: object): Promise<Item5e[]>;
```

Apply automations to several items with one write per actor or compendium instead of one per item. Each entry is
prepared as [updateItem](../wiki/automationUtils#updateitem) would, then scales are written and medkit item events fire in entry order.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `entries` | `object`[] | Items to update, with the source and rules each would pass to [updateItem](../wiki/automationUtils#updateitem). |
| `options?` | \{ `massApply?`: `boolean`; `onProgress?`: [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function); `skipEvent?`: `boolean`; \} | Additional options. |
| `options.massApply?` | `boolean` | Tell medkit macros to take defaults instead of prompting. |
| `options.onProgress?` | [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) | Called with the count done and the item after each item finishes. |
| `options.skipEvent?` | `boolean` | Skip the medkit item events. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs)[]\>. The items an automation was applied to.

#### Example

```ts
await automationUtils.updateItems(actor.items.map(item => ({item})), {massApply: true});
```

***

### [updateScales()](https://github.com/chrisk123999/covens-automation-toolkit/blob/c56c01a87da999d8f61f4e648ad1f0881367a02b/scripts/utilities/automationUtils.mjs#L760)

```ts
function updateScales(item: Item5e, options?: object): Promise<void>;
```

Write the scale advancements an automation registers onto the owning actor's class or subclass. The target comes from
the item's `classIdentifier` and `subclassIdentifier` config values. Scales that already match are left alone, and
all changes go out in one embedded update.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `item` | [`Item5e`](https://github.com/foundryvtt/dnd5e/blob/master/module/documents/item.mjs) | Item on an actor. |
| `options?` | \{ `automation?`: `Automation`; \} | Additional options. |
| `options.automation?` | `Automation` | Automation whose scales are written. Defaults to [getCurrentAutomation](../wiki/automationUtils#getcurrentautomation). |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

#### Example

```ts
await automationUtils.updateScales(item);
```
