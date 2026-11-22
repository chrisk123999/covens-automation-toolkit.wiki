[CAT API](../wiki/API) / itemUtils

# itemUtils

> **itemUtils**: `object`

Defined in: [utilities/itemUtils.mjs:510](https://github.com/chrisk123999/covens-automation-toolkit/blob/fbc6e7f2e5c21b30bf216b1f7e4576964aa68d51/scripts/utilities/itemUtils.mjs#L510)

## Type Declaration

### addDamageBonus

> **addDamageBonus**: (`itemData`, `bonus`) => `void`

Append a bonus to the first damage part of every activity in this item's data, in place.

#### Parameters

##### itemData

`object`

Item source data to modify.

##### bonus

`string` \| `number`

Formula appended to each part.

#### Returns

`void`

### attachCastActivity

> **attachCastActivity**: (`item`, `activityData`, `spell`, `parent`, `options?`) => `Promise`\<`any`\>

Add a copy of a cast activity to an item, casting a chosen spell, removed when its parent effect is deleted.

#### Parameters

##### item

`Item5e`

Item that receives the activity.

##### activityData

`object`

Cast activity data to copy.

##### spell

`Item5e`

Spell the activity casts.

##### parent

`ActiveEffect`

Effect the activity depends on.

##### options?

Additional options.

###### caster?

`any`

Actor whose spell attack bonus and save DC the spell uses.

###### updates?

`object` = `{}`

Merged into the copied activity data.

#### Returns

`Promise`\<`any`\>

### canCast

> **canCast**: (`item`) => `boolean`

Whether this spell could be cast right now, accounting for preparation, casting method and anything its linked activity would consume.

#### Parameters

##### item

`Item5e`

Item to read from.

#### Returns

`boolean`

False for anything that is not a spell.

### canUseMastery

> **canUseMastery**: (`item`, `mastery?`) => `boolean`

Whether a weapon's wielder can use a mastery with it. Characters need it among the weapon's mastery options.

#### Parameters

##### item

`Item5e`

Weapon to check.

##### mastery?

`string` = `item.system.mastery`

Mastery key. Defaults to the weapon's mastery.

#### Returns

`boolean`

### createItems

> **createItems**: (`actor`, `itemDatas`, `options?`) => `Promise`\<`Item`[]\>

Create items on an actor, optionally favoriting them and tying their lifetime to a parent document.

#### Parameters

##### actor

`Actor`

Actor the items belong to.

##### itemDatas

`object`[]

Item data to create.

##### options?

Additional options.

###### favorite?

`boolean` = `false`

Add the created items to the actor's favorites.

###### parentEntity?

`any`

Delete the created items when this document is deleted.

#### Returns

`Promise`\<`Item`[]\>

### deleteWorldItemsByFlag

> **deleteWorldItemsByFlag**: (`scope`, `key`, `value`) => `Promise`\<`string`[]\>

Delete every item in the world whose flag matches a value, delegating to a GM when the user is not one.

#### Parameters

##### scope

`string`

Flag scope, such as a module id.

##### key

`string`

Dot-separated flag path inside the scope.

##### value

`any`

Value the flag must equal.

#### Returns

`Promise`\<`string`[]\>

Uuids of the deleted items.

### enchantItem

> **enchantItem**: (`item`, `effectData`, `options?`) => `Promise`\<`any`\>

Apply an enchantment to an item. The effect data must carry an origin.

#### Parameters

##### item

`Item5e`

Item on which to apply effects.

##### effectData

`object`

Coerced to an applied enchantment (`transfer` on, `disabled` off).

##### options?

Additional options.

###### effectOptions?

`object`

Passed to the creation when it goes through a GM.

###### effects?

`object`[] = `[]`

Data for additional effects created on the actor, dependent on the enchantment.

###### favoriteItems?

`boolean`

Add created items to favorites on the character sheet.

###### forceGM?

`boolean`

Create through a GM even when the user has permission.

###### items?

`object`[] = `[]`

Data for additional items created on the actor, dependent on the enchantment.

#### Returns

`Promise`\<`any`\>

### getActivityByIdentifier

> **getActivityByIdentifier**: (`item`, `identifier`) => `any`

Find one of this item's activities by its identifier, which midi derives from
`midiProperties.identifier`, falling back to a slug of the activity name.

#### Parameters

##### item

`Item5e`

Item to read from.

##### identifier

`string`

Activity identifier to match.

#### Returns

`any`

### getAdvancementSourceItem

> **getAdvancementSourceItem**: (`item`, `options?`) => `any`

Fetch the class, race, feat, etc. that granted an item. Works on actor items only.

#### Parameters

##### item

`Item5e`

Item to read from.

##### options?

`any` = `{}`

Passed through to dnd5e's advancement lookup.

#### Returns

`any`

### getAdvancementSourceKey

> **getAdvancementSourceKey**: (`item`) => `string` \| `undefined`

Fetch a key representing the class, race, feat, etc. that granted an item ('type:identifier').

#### Parameters

##### item

`Item5e`

Item to read from.

#### Returns

`string` \| `undefined`

### getBaseWeaponLabel

> **getBaseWeaponLabel**: (`key`) => `string` \| `undefined`

Label of a system base weapon.

#### Parameters

##### key

`string`

Base weapon key, such as 'longsword'.

#### Returns

`string` \| `undefined`

### getDependencies

> **getDependencies**: (`item`) => `Set`\<`string`\>

Collect the ids every activity on this item depends on.

#### Parameters

##### item

`Item5e`

Item to read from.

#### Returns

`Set`\<`string`\>

### getEquipmentState

> **getEquipmentState**: (`item`) => `boolean`

Whether this item is currently active: equipped, attuned when attunement is required, and with its magic available when it is magical.

#### Parameters

##### item

`Item5e`

Item to read from.

#### Returns

`boolean`

True for items that cannot be equipped at all.

### getItemDamageTypes

> **getItemDamageTypes**: (`item`) => `Set`\<`string`\>

Get every damage type an item can deal across its attack, damage and save activities, including flavor-declared types.

#### Parameters

##### item

`Item5e`

Item to read from.

#### Returns

`Set`\<`string`\>

### getMasteryLabel

> **getMasteryLabel**: (`mastery`) => `string`

Localized label of a weapon mastery.

#### Parameters

##### mastery

`string`

Mastery key.

#### Returns

`string`

### getRange

> **getRange**: (`item`) => `object`

Get the item's range, long range and reach in feet.

#### Parameters

##### item

`Item5e`

Item to read from.

#### Returns

`object`

##### long

> **long**: `number` \| `undefined`

##### reach

> **reach**: `number` \| `undefined`

##### value

> **value**: `number` \| `undefined`

### getSaveDC

> **getSaveDC**: (`item`) => `number`

Returns the DC of the first Save activity on an item, otherwise the save DC of the appropriate ability on the item, otherwise 10

#### Parameters

##### item

`Item5e`

Item to read from.

#### Returns

`number`

### getSavedCastData

> **getSavedCastData**: (`item`) => `object`

Get the cast data stashed on this item, with its current save DC.

#### Parameters

##### item

`Item5e`

Item to read from.

#### Returns

`object`

Levels are -1 when nothing is stashed.

##### baseLevel

> **baseLevel**: `number`

##### castLevel

> **castLevel**: `number`

##### saveDC

> **saveDC**: `number`

##### school

> **school**: `string` \| `undefined`

### getSpellAttackBonus

> **getSpellAttackBonus**: (`item`) => `number`

The spell attack bonus this item's owner rolls with, including their ranged spell attack bonus.

#### Parameters

##### item

`Item5e`

Item to read from.

#### Returns

`number`

### getWorldItemsByFlag

> **getWorldItemsByFlag**: (`scope`, `key`, `value`) => `Item5e`[]

Every item stored in the world whose flag matches a value: sidebar items, actor items and items on unlinked token deltas.

#### Parameters

##### scope

`string`

Flag scope, such as a module id.

##### key

`string`

Dot-separated flag path inside the scope.

##### value

`any`

Value the flag must equal.

#### Returns

`Item5e`[]

### isMagical

> **isMagical**: (`item?`) => `boolean`

Whether the item counts as magical: a spell or an item with the magical property.

#### Parameters

##### item?

`any`

Item to check.

#### Returns

`boolean`

### rehideActivities

> **rehideActivities**: (`item`, `identifiers?`, `options?`) => `Promise`\<`void`\>

Undo unhideActivities, dropping the whole enchantment once nothing is left revealed.

#### Parameters

##### item

`Item5e`

Item to read from.

##### identifiers?

`string`[] = `[]`

Activity identifiers to act on.

##### options?

Additional options.

###### all?

`boolean` = `false`

Re-hide everything, ignoring identifiers.

###### favorite?

`boolean` = `false`

Also drop the re-hidden activities from the actor's favorites.

#### Returns

`Promise`\<`void`\>

### resolveDescriptionEnrichers

> **resolveDescriptionEnrichers**: (`html`, `item`) => `string`

Bake an item's damage and save data into bare enrichers so a kept description still resolves after its activities are replaced.

#### Parameters

##### html

`string`

Description html to work on.

##### item

`Item5e`

The item the description currently belongs to.

#### Returns

`string`

### setDescriptionBlock

> **setDescriptionBlock**: (`item`, `content`) => `Promise`\<`void`\>

Replace CAT's generated description block on an item, skipping the update when nothing changed.

#### Parameters

##### item

`Item5e`

Item to read from.

##### content

`string`

Empty removes the block.

#### Returns

`Promise`\<`void`\>

### stripDescriptionBlock

> **stripDescriptionBlock**: (`html`) => `string`

Remove CAT's generated description block from an item description.

#### Parameters

##### html

`string`

Description html to work on.

#### Returns

`string`

### syntheticItem

> **syntheticItem**: (`itemData`, `actor`) => `Item5e`

Build a prepared, unsaved item owned by an actor, for handing a modified copy to a workflow.

#### Parameters

##### itemData

`object`

Item data to build an in-memory item from.

##### actor

`Actor`

Actor the items belong to.

#### Returns

`Item5e`

### unhideActivities

> **unhideActivities**: (`item`, `identifiers`, `options?`) => `Promise`\<`any`\>

Reveal activities hidden by `flags.cat.hidden`, through a `catHiddenActivities` enchantment on the item.

#### Parameters

##### item

`Item5e`

Item to read from.

##### identifiers

`string`[]

Activity identifiers to act on.

##### options?

Additional options.

###### favorite?

`boolean` = `false`

Also add the revealed activities to the actor's favorites.

###### ids?

`boolean` = `false`

Treat identifiers as activity ids rather than identifiers.

#### Returns

`Promise`\<`any`\>

The enchantment holding the overrides.
