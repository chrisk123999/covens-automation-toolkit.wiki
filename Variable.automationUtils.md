[CAT API](../wiki/API) / automationUtils

# automationUtils

> **automationUtils**: `object`

Defined in: [utilities/automationUtils.mjs:807](https://github.com/chrisk123999/covens-automation-toolkit/blob/fbc6e7f2e5c21b30bf216b1f7e4576964aa68d51/scripts/utilities/automationUtils.mjs#L807)

## Type Declaration

### calledEvent

> **calledEvent**: (`pass`, `actor`, `options?`) => `Promise`\<`any`\>

Run a called event, letting macros respond to something that is not a workflow.

#### Parameters

##### pass

`string`

Called event pass to run.

##### actor

`Actor5e`

Actor to act on.

##### options?

Additional options.

###### canOverlap?

`boolean`

Allow several macros with the same name to run.

###### data?

`object`

Passed to the macros.

###### multiResult?

`boolean`

Collect a result from every macro rather than the first.

#### Returns

`Promise`\<`any`\>

### calledEventSync

> **calledEventSync**: (`pass`, `actor`, `options?`) => `any`

calledEvent for synchronous callers, such as data preparation.

#### Parameters

##### pass

`string`

Called event pass to run.

##### actor

`Actor5e`

Actor to act on.

##### options?

Additional options.

###### canOverlap?

`boolean`

Allow several macros with the same name to run.

###### data?

`object`

Passed to the macros.

###### multiResult?

`boolean`

Collect a result from every macro rather than the first.

#### Returns

`any`

### countDescendantGenerics

> **countDescendantGenerics**: (`document`) => `number`

How many documents nested under this one have a generic automation applied.

#### Parameters

##### document

`ClientDocument`

Document to act on.

#### Returns

`number`

Count of descendants carrying a generic config.

### getActorAutomationStatus

> **getActorAutomationStatus**: (`actor`) => `number`

The lowest automation status across this actor's items, ignoring items with nothing to automate.

#### Parameters

##### actor

`Actor5e`

Actor to act on.

#### Returns

`number`

A constants.automationStatus value, or -2 when no item qualifies.

### getAllGenericConfigs

> **getAllGenericConfigs**: (`item`) => `object`

Every generic macro config stored on this item, keyed by source and then identifier.

#### Parameters

##### item

`Item5e`

Item to act on.

#### Returns

`object`

### getAnimationConfig

> **getAnimationConfig**: (`document`, `settingKey`, `key`) => `any`

One animation config value for an animation chosen through an automation's own config.

#### Parameters

##### document

`Document`

Document to act on.

##### settingKey

`string`

Config key holding the animation selection.

##### key

`string`

Animation config key.

#### Returns

`any`

Undefined when no animation is selected.

### getAnyAutomationStatus

> **getAnyAutomationStatus**: (`document`) => `Promise`\<`number`\>

The medkit status of any document, including the spell a cast activity points at.

#### Parameters

##### document

`ClientDocument`

Document to act on.

#### Returns

`Promise`\<`number`\>

A constants.automationStatus value.

### getAppliedOrPreferredAutomation

> **getAppliedOrPreferredAutomation**: (`item`) => `any`

The automation already applied to this item, or the best available one by source priority.

#### Parameters

##### item

`Item5e`

Item to act on.

#### Returns

`any`

### getAutomationSources

> **getAutomationSources**: (`options?`) => `string`[]

Enabled automation source ids, in the priority order the user configured.

#### Parameters

##### options?

Additional options.

###### packsOnly?

`boolean` = `false`

Only sources that supply a compendium.

#### Returns

`string`[]

### getAutomationStatus

> **getAutomationStatus**: (`document`) => `number`

Automation status of an item, the lowest across an actor's items, or configurable for anything else carrying CAT config.

#### Parameters

##### document

`ClientDocument`

Document to act on.

#### Returns

`number`

A constants.automationStatus value.

### getAutomationTree

> **getAutomationTree**: (`document`) => `Promise`\<`any`[]\>

Every medkit-editable document beneath this one, pruned to branches that hold an automation.

#### Parameters

##### document

`ClientDocument`

Document to act on.

#### Returns

`Promise`\<`any`[]\>

Nested {uuid, documentName, name, status, automated, children} nodes.

### getAvailableAutomations

> **getAvailableAutomations**: (`item`, `options?`) => `Automation`[]

Every registered automation that could be applied to this item, across all sources.

#### Parameters

##### item

`Item5e`

Item to act on.

##### options?

Additional options.

###### excludeSources?

`string`[] = `[]`

Sources to leave out.

###### rules?

`string` = `...`

Rules version to look up instead of the item's own.

#### Returns

`Automation`[]

### getCatConfigKinds

> **getCatConfigKinds**: (`document`) => `string`[]

Which kinds of CAT configuration a document carries.

#### Parameters

##### document

`ClientDocument`

Document to act on.

#### Returns

`string`[]

Flag keys holding content, in declaration order.

### getCompendiumDocumentByName

> **getCompendiumDocumentByName**: (`name`, `type`, `options?`) => `Promise`\<`any`\>

Find a document by name, searching the configured compendiums for that type in priority order.

#### Parameters

##### name

`string`

Document name to match.

##### type

`"monster"` \| `"item"` \| `"spell"` \| `"macro"`

Kind of source document.

##### options?

Additional options.

###### rules?

`string`

Only match documents with these rules, '2014' or '2024'.

#### Returns

`Promise`\<`any`\>

### getConfigValue

> **getConfigValue**: (`item`, `key`) => `any`

One config value for the automation on this document, falling back to the registered default.

#### Parameters

##### item

`Document`

Item to act on.

##### key

`string`

Config key.

#### Returns

`any`

### getConfigValues

> **getConfigValues**: (`item`, `keys?`) => `object`

getConfigValue for several keys at once.

#### Parameters

##### item

`Document`

Item to act on.

##### keys?

`string`[] = `[]`

Config keys to read.

#### Returns

`object`

Values keyed by config key.

### getCurrentAutomation

> **getCurrentAutomation**: (`item`) => `any`

The registered automation currently applied to this item, matched on its identifier, rules and source. With no source flagged, only an embedded macro automation belonging to this item matches.

#### Parameters

##### item

`Item5e`

Item to act on.

#### Returns

`any`

### getDataIssues

> **getDataIssues**: (`item`) => `Promise`\<`string`[]\>

Automation-relevant data where this item no longer matches its applied automation's source.

#### Parameters

##### item

`Item5e`

Item to act on.

#### Returns

`Promise`\<`string`[]\>

Drifted areas: `uses`, `activities`, `consumption` and `effects`.

### getDocumentHash

> **getDocumentHash**: (`document`) => `number`

Hash of this document's meaningful data, ignoring ids, sorting, ownership,
artwork and any path the medkit preserves across an update.

#### Parameters

##### document

`Document`

Document to act on.

#### Returns

`number`

### getGenericAnimationConfig

> **getGenericAnimationConfig**: (`document`, `source`, `identifier`, `settingKey`, `key`) => `any`

One animation config value for an animation chosen through a generic macro's config.

#### Parameters

##### document

`Document`

Document to act on.

##### source

`string`

Module that registered the generic macro.

##### identifier

`string`

Generic macro identifier.

##### settingKey

`string`

Config key holding the animation selection.

##### key

`string`

Animation config key.

#### Returns

`any`

### getGenericConfigValue

> **getGenericConfigValue**: (`item`, `source`, `identifier`, `key`, `options?`) => `any`

One config value for a generic macro applied to this document, falling back to its default.

#### Parameters

##### item

`Document`

Item to act on.

##### source

`string`

Module that registered the generic macro.

##### identifier

`string`

Generic macro identifier.

##### key

`string`

Config key.

##### options?

Additional options.

###### rules?

`"all"` \| `"2014"` \| `"2024"`

Defaults to the document's own rules.

#### Returns

`any`

### getGenericConfigValues

> **getGenericConfigValues**: (`item`, `source`, `identifier`, `keys?`) => `object`

getGenericConfigValue for several keys at once.

#### Parameters

##### item

`Document`

Item to act on.

##### source

`string`

Module that registered the generic macro.

##### identifier

`string`

Generic macro identifier.

##### keys?

`string`[] = `[]`

Config keys to read.

#### Returns

`object`

Values keyed by config key.

### getMassApplyAutomations

> **getMassApplyAutomations**: (`item`, `options?`) => `Automation`[]

Automations mass apply may put on this item.

#### Parameters

##### item

`Item5e`

Item to act on.

##### options?

Additional options.

###### rules?

`string`

Rules version to look up instead of the item's own.

#### Returns

`Automation`[]

### getMedkitChildren

> **getMedkitChildren**: (`document`) => `any`[]

Documents nested under this one that have their own medkit.

#### Parameters

##### document

`ClientDocument`

Document to act on.

#### Returns

`any`[]

Child documents, in display order.

### getOriginConfigValue

> **getOriginConfigValue**: (`document`, `key`) => `any`

One config value for the automation on this document, reading an effect's origin item when the document is an effect.

#### Parameters

##### document

`Document`

Document to act on.

##### key

`string`

Config key.

#### Returns

`any`

### getResolvedAnimation

> **getResolvedAnimation**: (`document`, `settingKey`, `options?`) => `object`

The animation selected in a config key, together with its own config values.
Pass a source and identifier when the selection lives in a generic macro's config rather than an automation's.

#### Parameters

##### document

`Document`

Document to act on.

##### settingKey

`string`

Config key holding the animation selection.

##### options?

Additional options.

###### identifier?

`string`

Generic macro identifier.

###### rules?

`"all"` \| `"2014"` \| `"2024"`

Rules edition. Defaults to the document's own.

###### source?

`string`

Module that registered the generic macro.

#### Returns

`object`

Animation is undefined when none is selected.

##### animation

> **animation**: `Animation` \| `undefined`

##### options

> **options**: `object`

### getSourceDataSources

> **getSourceDataSources**: (`type`, `options?`) => `string`[] \| `undefined`

Enabled compendium ids for one kind of source document, in the priority order the user configured.

#### Parameters

##### type

`"Monster"` \| `"Item"` \| `"Spell"` \| `"Macro"`

Kind of source document.

##### options?

Additional options.

###### packsOnly?

`boolean` = `false`

Only sources that supply a compendium.

#### Returns

`string`[] \| `undefined`

Undefined for an unsupported type.

### getSourceDocumentByIdentifier

> **getSourceDocumentByIdentifier**: (`identifier`, `type`) => `Promise`\<`any`\>

Find a source document by identifier, searching the configured compendiums in priority order.

#### Parameters

##### identifier

`string`

Identifier to match.

##### type

`"Monster"` \| `"Item"` \| `"Spell"` \| `"Macro"`

Kind of source document.

#### Returns

`Promise`\<`any`\>

### getSourceName

> **getSourceName**: (`id`) => `string`

Display name for an automation source, resolving registered names, compendiums, modules and the system.

#### Parameters

##### id

`string`

Automation source id.

#### Returns

`string`

The id itself when nothing else matches.

### getStoredHash

> **getStoredHash**: (`document`) => `number` \| `undefined`

The hash stored by setDocumentHash, if any.

#### Parameters

##### document

`Document`

Document to act on.

#### Returns

`number` \| `undefined`

### isContentSource

> **isContentSource**: (`source`) => `boolean`

Whether a source supplies plain content rather than automations: the system, official books, or DDBI
A single compendium is assumed to contain custom automations.

#### Parameters

##### source

`string`

Source id.

#### Returns

`boolean`

### isMassApplyBlocked

> **isMassApplyBlocked**: (`item`, `source`) => `boolean`

Whether mass apply must never put this source's automation on this item: content sources reset class advancement.

#### Parameters

##### item

`Item5e`

Item to act on.

##### source

`string`

Source id.

#### Returns

`boolean`

### isMassApplySource

> **isMassApplySource**: (`source`, `entry?`) => `boolean`

Whether a source takes part in mass apply, defaulting to off for content sources.

#### Parameters

##### source

`string`

Source id.

##### entry?

`object` = `...`

The source's automationSources setting entry.

#### Returns

`boolean`

### isSelfAutomation

> **isSelfAutomation**: (`item`, `options?`) => `boolean`

Whether this document is a registered automation rather than one an automation was applied to.

#### Parameters

##### item

`Item5e`

Item to act on.

##### options?

Additional options.

###### automation?

`any` = `...`

Already-resolved automation, to save a registry scan.

#### Returns

`boolean`

### isUpToDate

> **isUpToDate**: (`item`, `__namedParameters`) => `boolean`

Whether the applied automation is current: a registered automation is compared by version, an embedded one by content hash. True when nothing is applied.

#### Parameters

##### item

`Item5e`

Item to act on.

##### \_\_namedParameters?

\{ \}

#### Returns

`boolean`

### setAllGenericConfigs

> **setAllGenericConfigs**: (`item`, `configData`) => `Promise`\<`any`\>

Replace every generic macro config on this item.

#### Parameters

##### item

`Item5e`

Item to act on.

##### configData

`object`

Keyed by source and then identifier.

#### Returns

`Promise`\<`any`\>

### setConfigValue

> **setConfigValue**: (`item`, `key`, `value`) => `Promise`\<`Document`\>

Store one config value for the automation on this document.

#### Parameters

##### item

`Document`

Item to act on.

##### key

`string`

Config key.

##### value

`any`

Value to store.

#### Returns

`Promise`\<`Document`\>

### setConfigValues

> **setConfigValues**: (`item`, `values?`) => `Promise`\<`any`\>

Store several automation config values in one update.

#### Parameters

##### item

`Document`

Item to act on.

##### values?

`object` = `{}`

Values keyed by config key.

#### Returns

`Promise`\<`any`\>

### setDocumentHash

> **setDocumentHash**: (`document`, `hash`) => `Promise`\<`Document`\>

Store a document hash so later edits can be detected.

#### Parameters

##### document

`Document`

Document to act on.

##### hash

`number`

Hash to store.

#### Returns

`Promise`\<`Document`\>

### setGenericConfigValue

> **setGenericConfigValue**: (`item`, `source`, `identifier`, `key`, `value`) => `Promise`\<`Document`\>

Store one config value for a generic macro applied to this document.

#### Parameters

##### item

`Document`

Item to act on.

##### source

`string`

Module that registered the generic macro.

##### identifier

`string`

Generic macro identifier.

##### key

`string`

Config key.

##### value

`any`

Value to store.

#### Returns

`Promise`\<`Document`\>

### setGenericConfigValues

> **setGenericConfigValues**: (`item`, `source`, `identifier`, `values?`) => `Promise`\<`any`\>

Store several generic macro config values in one update.

#### Parameters

##### item

`Document`

Item to act on.

##### source

`string`

Module that registered the generic macro.

##### identifier

`string`

Generic macro identifier.

##### values?

`object` = `{}`

Values keyed by config key.

#### Returns

`Promise`\<`any`\>

### sortByPriority

> **sortByPriority**: (`automations`) => `Automation`[]

Order automations by the configured source priority. Registered sources the setting doesn't list, such as modules, follow in registration order.

#### Parameters

##### automations

`Automation`[]

Automations to order.

#### Returns

`Automation`[]

A new, sorted array.

### updateItem

> **updateItem**: (`item`, `options?`) => `Promise`\<`void`\>

Apply an automation to an item, replacing it with the source document.

#### Parameters

##### item

`Item5e`

Item to act on.

##### options?

Additional options.

###### massApply?

`boolean` = `false`

Tell medkit macros to take defaults instead of prompting.

###### openSheet?

`boolean`

Render the item sheet afterwards.

###### rules?

`string` = `...`

Apply the automation for this rules version instead of the item's own. Needs `source`.

###### skipEvent?

`boolean`

Do not fire the medkit item event.

###### source?

`string`

Force a source rather than using the preferred one.

#### Returns

`Promise`\<`void`\>

### updateScales

> **updateScales**: (`item`, `options?`) => `Promise`\<`void`\>

Write the scales an automation registers onto the actor's class or subclass, as named by the automation's
classIdentifier and subclassIdentifier config. Scales already matching are left alone.

#### Parameters

##### item

`Item5e`

Item to act on.

##### options?

Additional options.

###### automation?

`any`

Defaults to the automation currently applied.

#### Returns

`Promise`\<`void`\>
