[CAT API](../wiki/API) / uiUtils

# uiUtils

> **uiUtils**: `object`

Defined in: [utilities/uiUtils.mjs:227](https://github.com/chrisk123999/covens-automation-toolkit/blob/fbc6e7f2e5c21b30bf216b1f7e4576964aa68d51/scripts/utilities/uiUtils.mjs#L227)

## Type Declaration

### applyStoredWindowPosition

> **applyStoredWindowPosition**: (`options`) => `void`

Restore a remembered position onto a window's initial options, leaving auto-sized axes auto.

#### Parameters

##### options

`object`

Initial application options, mutated in place.

#### Returns

`void`

### bringToFront

> **bringToFront**: (`app`) => `void`

Raise an application above the other windows and mark it active.

#### Parameters

##### app

`ApplicationV2`

Application to raise. Ignored if it is not rendered.

#### Returns

`void`

### centerWindow

> **centerWindow**: (`app`, `options?`) => `void`

Center an application in the viewport.

#### Parameters

##### app

`ApplicationV2`

Application to center. Ignored if it is not rendered.

##### options?

Additional options.

###### height?

`number` = `0`

Fallback height, used before the element has been laid out.

###### width?

`number` = `0`

Fallback width, used before the element has been laid out.

#### Returns

`void`

### detachContext

> **detachContext**: (`app`, `options?`) => `object`

Header context for the detach button, so its label and glyph match the window's state.

#### Parameters

##### app

`ApplicationV2`

Application to act on.

##### options?

`object`

Render options.

#### Returns

`object`

##### detachIcon

> **detachIcon**: `string`

##### detachLabel

> **detachLabel**: `string`

### enableWindowDrag

> **enableWindowDrag**: (`app`, `handleSelector?`, `options?`) => `void`

Let an application be dragged by an element that is not its header, bound to the app element so re-renders do not re-wire it.

#### Parameters

##### app

`ApplicationV2`

Application to make draggable.

##### handleSelector?

`string` = `':scope > header'`

CSS selector for the drag handle within the app.

##### options?

Additional options.

###### ignore?

`string` = `'button, a, input, select, textarea, [data-action], cat-multi-combobox, multi-select, .resize-handle'`

CSS selector for descendants that should not start a drag.

###### resizable?

`boolean` = `true`

Add a corner grabber that resizes the window.

#### Returns

`void`

### enrichHTML

> **enrichHTML**: (`html`, `rollData?`) => `Promise`\<`string`\>

Resolve the enrichers in a block of html so it can be displayed.

#### Parameters

##### html

`string`

A description containing enrichers, inline rolls, and so on.

##### rollData?

`object`

Data used to replace enrichers within a description.

#### Returns

`Promise`\<`string`\>

Enriched html content.

### fadeOut

> **fadeOut**: (`element`, `timeout?`) => `Promise`\<`void`\>

Play an element's closing transition and resolve once it finishes.

#### Parameters

##### element

`HTMLElement`

Element to fade. Nothing happens without one.

##### timeout?

`number` = `250`

Milliseconds to wait before resolving anyway, if no transition fires.

#### Returns

`Promise`\<`void`\>

### fallbackIcon

> **fallbackIcon**: (`value`) => `string` \| `null`

The sidebar icon for whatever document type a uuid points at, for use when a document has no image.

#### Parameters

##### value

`string`

A document uuid.

#### Returns

`string` \| `null`

Null when the uuid is missing or its type has no icon.

### followAnchor

> **followAnchor**: (`anchor`, `popover`, `onDetached`) => `Function`

Keep a popover under its anchor every frame until stopped.

#### Parameters

##### anchor

`HTMLElement`

Element to sit under.

##### popover

`HTMLElement`

Element to position.

##### onDetached

`Function`

Called when the anchor leaves the document.

#### Returns

`Function`

Stops following.

### isDetached

> **isDetached**: (`app`, `options?`) => `boolean`

Whether a window is detached, reading the pending state from the render options first.

#### Parameters

##### app

`ApplicationV2`

Application to act on.

##### options?

`object`

Render options.

#### Returns

`boolean`

### minimizeWindows

> **minimizeWindows**: () => `Promise`\<`Function`\>

Minimize every open window.

#### Returns

`Promise`\<`Function`\>

Restores them.

### onToggleDetach

> **onToggleDetach**: (`this`) => `Promise`\<`any`\>

The `toggleDetach` action handler every CAT window registers.

#### Parameters

##### this

`ApplicationV2`

#### Returns

`Promise`\<`any`\>

### rememberWindowPosition

> **rememberWindowPosition**: `any`

Remember where a window was left, debounced so a drag writes once.

#### Param

**app**

Application to act on.

#### Param

**position**

Current application position.

### showDC

> **showDC**: (`actor?`) => `boolean`

Evaluate dnd5e's challenge visibility setting.

#### Parameters

##### actor?

`any`

The actor imposing the roll.

#### Returns

`boolean`

### storedWindowPosition

> **storedWindowPosition**: (`options`) => `object` \| `undefined`

Restore a window's remembered position.

#### Parameters

##### options

`object`

Application options, or the initial options being built.

#### Returns

`object` \| `undefined`

Stored {left, top, width, height}, if any.

### toggleDetached

> **toggleDetached**: (`app`) => `Promise`\<`any`\>

Detach an application into its own popout, or re-attach it when it is already detached.

#### Parameters

##### app

`ApplicationV2`

Application to act on.

#### Returns

`Promise`\<`any`\>
