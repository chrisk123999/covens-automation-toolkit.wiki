[CAT API](../wiki/API) / uiUtils

# uiUtils

Window placement and UI helpers.

## Functions

### applyStoredWindowPosition()

```ts
function applyStoredWindowPosition(options: object): void;
```

Defined in: [utilities/uiUtils.mjs:54](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/uiUtils.mjs#L54)

Restore a remembered position onto a window's initial options, leaving auto-sized axes auto.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options` | `object` | Initial application options, mutated in place. |

#### Returns

`void`

***

### bringToFront()

```ts
function bringToFront(app: ApplicationV2): void;
```

Defined in: [utilities/uiUtils.mjs:161](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/uiUtils.mjs#L161)

Raise an application above the other windows and mark it active.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `app` | [`ApplicationV2`](https://foundryvtt.com/api/v14/classes/foundry.applications.api.ApplicationV2.html) | Application to raise. Ignored if it is not rendered. |

#### Returns

`void`

***

### centerWindow()

```ts
function centerWindow(app: ApplicationV2, options?: object): void;
```

Defined in: [utilities/uiUtils.mjs:174](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/uiUtils.mjs#L174)

Center an application in the viewport.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `app` | [`ApplicationV2`](https://foundryvtt.com/api/v14/classes/foundry.applications.api.ApplicationV2.html) | Application to center. Ignored if it is not rendered. |
| `options?` | \{ `height?`: `number`; `width?`: `number`; \} | Additional options. |
| `options.height?` | `number` | Fallback height, used before the element has been laid out. |
| `options.width?` | `number` | Fallback width, used before the element has been laid out. |

#### Returns

`void`

***

### detachContext()

```ts
function detachContext(app: ApplicationV2, options?: object): object;
```

Defined in: [utilities/uiUtils.mjs:150](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/uiUtils.mjs#L150)

Header context for the detach button, so its label and glyph match the window's state.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `app` | [`ApplicationV2`](https://foundryvtt.com/api/v14/classes/foundry.applications.api.ApplicationV2.html) | Application to act on. |
| `options?` | `object` | Render options. |

#### Returns

`object`

##### detachIcon

```ts
detachIcon: string;
```

##### detachLabel

```ts
detachLabel: string;
```

***

### enableWindowDrag()

```ts
function enableWindowDrag(
   app: ApplicationV2, 
   handleSelector?: string, 
   options?: object
): void;
```

Defined in: [utilities/uiUtils.mjs:86](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/uiUtils.mjs#L86)

Let an application be dragged by an element that is not its header, bound to the app element so re-renders do not re-wire it.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `app` | [`ApplicationV2`](https://foundryvtt.com/api/v14/classes/foundry.applications.api.ApplicationV2.html) | `undefined` | Application to make draggable. |
| `handleSelector?` | `string` | `':scope > header'` | CSS selector for the drag handle within the app. |
| `options?` | \{ `ignore?`: `string`; `resizable?`: `boolean`; \} | `{}` | Additional options. |
| `options.ignore?` | `string` | `'button, a, input, select, textarea, [data-action], cat-multi-combobox, multi-select, .resize-handle'` | CSS selector for descendants that should not start a drag. |
| `options.resizable?` | `boolean` | `true` | Add a corner grabber that resizes the window. |

#### Returns

`void`

***

### enrichHTML()

```ts
function enrichHTML(html: string, rollData?: object): Promise<string>;
```

Defined in: [utilities/uiUtils.mjs:188](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/uiUtils.mjs#L188)

Resolve the enrichers in a block of html so it can be displayed.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `html` | `string` | A description containing enrichers, inline rolls, and so on. |
| `rollData?` | `object` | Data used to replace enrichers within a description. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`\>

Enriched html content.

***

### fadeOut()

```ts
function fadeOut(element: HTMLElement, timeout?: number): Promise<void>;
```

Defined in: [utilities/uiUtils.mjs:22](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/uiUtils.mjs#L22)

Play an element's closing transition and resolve once it finishes.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `element` | `HTMLElement` | `undefined` | Element to fade. Nothing happens without one. |
| `timeout?` | `number` | `250` | Milliseconds to wait before resolving anyway, if no transition fires. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

***

### fallbackIcon()

```ts
function fallbackIcon(value: string): string | null;
```

Defined in: [utilities/uiUtils.mjs:10](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/uiUtils.mjs#L10)

The sidebar icon for whatever document type a uuid points at, for use when a document has no image.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `value` | `string` | A document uuid. |

#### Returns

`string` \| `null`

Null when the uuid is missing or its type has no icon.

***

### followAnchor()

```ts
function followAnchor(
   anchor: HTMLElement, 
   popover: HTMLElement, 
   onDetached: Function
): Function;
```

Defined in: [utilities/uiUtils.mjs:206](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/uiUtils.mjs#L206)

Keep a popover under its anchor every frame until stopped.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `anchor` | `HTMLElement` | Element to sit under. |
| `popover` | `HTMLElement` | Element to position. |
| `onDetached` | [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) | Called when the anchor leaves the document. |

#### Returns

[`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function)

Stops following.

***

### isDetached()

```ts
function isDetached(app: ApplicationV2, options?: object): boolean;
```

Defined in: [utilities/uiUtils.mjs:139](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/uiUtils.mjs#L139)

Whether a window is detached, reading the pending state from the render options first.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `app` | [`ApplicationV2`](https://foundryvtt.com/api/v14/classes/foundry.applications.api.ApplicationV2.html) | Application to act on. |
| `options?` | `object` | Render options. |

#### Returns

`boolean`

***

### minimizeWindows()

```ts
function minimizeWindows(): Promise<Function>;
```

Defined in: [utilities/uiUtils.mjs:227](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/uiUtils.mjs#L227)

Minimize every open window.

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function)\>

Restores them.

***

### showDC()

```ts
function showDC(actor?: Actor): boolean;
```

Defined in: [utilities/uiUtils.mjs:196](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/uiUtils.mjs#L196)

Evaluate dnd5e's challenge visibility setting.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor?` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | The actor imposing the roll. |

#### Returns

`boolean`

***

### storedWindowPosition()

```ts
function storedWindowPosition(options: object): object | undefined;
```

Defined in: [utilities/uiUtils.mjs:37](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/uiUtils.mjs#L37)

Restore a window's remembered position.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options` | `object` | Application options, or the initial options being built. |

#### Returns

`object` \| `undefined`

Stored {left, top, width, height}, if any.

***

### toggleDetached()

```ts
function toggleDetached(app: ApplicationV2): Promise<any>;
```

Defined in: [utilities/uiUtils.mjs:111](https://github.com/chrisk123999/covens-automation-toolkit/blob/8968193b0558d180e8be6536feecb8b36cc16d89/scripts/utilities/uiUtils.mjs#L111)

Detach an application into its own popout, or re-attach it when it is already detached.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `app` | [`ApplicationV2`](https://foundryvtt.com/api/v14/classes/foundry.applications.api.ApplicationV2.html) | Application to act on. |

#### Returns

[`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`any`\>
