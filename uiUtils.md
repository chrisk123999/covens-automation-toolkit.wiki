[CAT API](../wiki/API) / uiUtils

# uiUtils

Window placement, dragging and detaching for CAT's application windows, plus html enrichment and popover positioning.

## Functions

### [applyStoredWindowPosition()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/uiUtils.mjs#L70)

```ts
function applyStoredWindowPosition(options: object): void;
```

Copy a remembered position from [storedWindowPosition](../wiki/uiUtils#storedwindowposition) onto a window's initial options. Width and height set to
`'auto'` stay auto.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options` | `object` | Initial application options, mutated in place. |

**Returns:** `void`

#### Example

```ts
_initializeApplicationOptions(options) {
    const initialized = super._initializeApplicationOptions(options);
    uiUtils.applyStoredWindowPosition(initialized);
    return initialized;
}
```

***

### [bringToFront()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/uiUtils.mjs#L194)

```ts
function bringToFront(app: ApplicationV2): void;
```

Raise an application above the other windows and make it `ui.activeWindow`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `app` | [`ApplicationV2`](https://foundryvtt.com/api/v14/classes/foundry.applications.api.ApplicationV2.html) | Application to raise. Ignored if it is not rendered. |

**Returns:** `void`

#### Example

```ts
uiUtils.bringToFront(actor.sheet);
```

***

### [centerWindow()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/uiUtils.mjs#L209)

```ts
function centerWindow(app: ApplicationV2, options?: object): void;
```

Center an application in the browser window it is shown in.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `app` | [`ApplicationV2`](https://foundryvtt.com/api/v14/classes/foundry.applications.api.ApplicationV2.html) | Application to center. Ignored if it is not rendered. |
| `options?` | \{ `height?`: `number`; `width?`: `number`; \} | Additional options. |
| `options.height?` | `number` | Fallback height, used before the element has been laid out. |
| `options.width?` | `number` | Fallback width, used before the element has been laid out. |

**Returns:** `void`

#### Example

```ts
uiUtils.centerWindow(app, {width: 400, height: 300});
```

***

### [detachContext()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/uiUtils.mjs#L181)

```ts
function detachContext(app: ApplicationV2, options?: object): object;
```

Render context for the detach header button, with a label and icon matching [isDetached](../wiki/uiUtils#isdetached).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `app` | [`ApplicationV2`](https://foundryvtt.com/api/v14/classes/foundry.applications.api.ApplicationV2.html) | Application to check. |
| `options?` | `object` | Render options. |

**Returns:** `object`. An unlocalized label key and a Font Awesome icon class.

##### detachIcon

```ts
detachIcon: string;
```

##### detachLabel

```ts
detachLabel: string;
```

#### Example

```ts
Object.assign(context, uiUtils.detachContext(this, options));
```

***

### [enableWindowDrag()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/uiUtils.mjs#L109)

```ts
function enableWindowDrag(
   app: ApplicationV2, 
   handleSelector?: string, 
   options?: object
): void;
```

Let a rendered application be dragged by any element inside it, such as a custom header. Wires the app element once,
so later renders do nothing. Does nothing when the app is not rendered or the handle is missing.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `app` | [`ApplicationV2`](https://foundryvtt.com/api/v14/classes/foundry.applications.api.ApplicationV2.html) | `undefined` | Application to make draggable. |
| `handleSelector?` | `string` | `':scope > header'` | CSS selector for the drag handle within the app. Defaults to the app's direct `header` child. |
| `options?` | \{ `ignore?`: `string`; `resizable?`: `boolean`; \} | `{}` | Additional options. |
| `options.ignore?` | `string` | `'button, a, input, select, textarea, [data-action], cat-multi-combobox, multi-select, .resize-handle'` | CSS selector for descendants that do not start a drag. Defaults to buttons, links, form fields and actions. |
| `options.resizable?` | `boolean` | `true` | Add a corner grabber that resizes the window. Defaults to true. |

**Returns:** `void`

#### Example

```ts
_onRender(context, options) {
    uiUtils.enableWindowDrag(this, '.window-title');
}
```

***

### [enrichHTML()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/uiUtils.mjs#L225)

```ts
function enrichHTML(html: string, rollData?: object): Promise<string>;
```

Enrich html with Foundry's `TextEditor.enrichHTML`, resolving links, inline rolls and system enrichers.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `html` | `string` | Html to enrich, such as an item description. |
| `rollData?` | `object` | Roll data for `@` references in formulas. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`\>. Enriched html.

#### Example

```ts
const description = await uiUtils.enrichHTML(item.system.description.value, item.getRollData());
```

***

### [fadeOut()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/uiUtils.mjs#L27)

```ts
function fadeOut(element: HTMLElement, timeout?: number): Promise<void>;
```

Add the `is-closing` class to an element and resolve when its CSS transition ends. Does not remove the element.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `element` | `HTMLElement` | `undefined` | Element to fade. Resolves at once without one. |
| `timeout?` | `number` | `250` | Milliseconds to wait before resolving anyway, if no transition fires. Defaults to 250. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

#### Example

```ts
await uiUtils.fadeOut(this.element);
```

***

### [fallbackIcon()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/uiUtils.mjs#L13)

```ts
function fallbackIcon(value: string): string | null;
```

The sidebar icon class for the document type a uuid points at, for use when a document has no image. Embedded uuids
use the type of their top-level document.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `value` | `string` | A document uuid. |

**Returns:** `string` \| `null`. A Font Awesome class string. Null when the uuid is missing or its type has no icon.

#### Example

```ts
uiUtils.fallbackIcon(item.uuid); // CONFIG.Actor.sidebarIcon for an actor's item
```

***

### [followAnchor()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/uiUtils.mjs#L249)

```ts
function followAnchor(
   anchor: HTMLElement, 
   popover: HTMLElement, 
   onDetached: Function
): Function;
```

Keep a popover directly under its anchor and the same width, checking every animation frame until stopped. Sets the
popover's `left`, `top` and `width` styles in pixels.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `anchor` | `HTMLElement` | Element to sit under. |
| `popover` | `HTMLElement` | Element to position. |
| `onDetached` | [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) | Called once when the anchor leaves the document, which also stops following. |

**Returns:** [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function). Call to stop following.

#### Example

```ts
const stopFollow = uiUtils.followAnchor(input, list, () => list.remove());
```

***

### [isDetached()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/uiUtils.mjs#L168)

```ts
function isDetached(app: ApplicationV2, options?: object): boolean;
```

Whether a window is detached into its own browser window. A pending attach or detach in the render options wins over
the current state.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `app` | [`ApplicationV2`](https://foundryvtt.com/api/v14/classes/foundry.applications.api.ApplicationV2.html) | Application to check. |
| `options?` | `object` | Render options. |

**Returns:** `boolean`

#### Example

```ts
const detached = uiUtils.isDetached(this, options);
```

***

### [minimizeWindows()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/uiUtils.mjs#L274)

```ts
function minimizeWindows(): Promise<Function>;
```

Minimize every rendered window that is not already minimized, skipping unpositioned ones such as the sidebar.

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function)\>. Call to restore the windows this minimized.

#### Example

```ts
const restoreWindows = await uiUtils.minimizeWindows();
// Let the player pick a spot on the canvas
await restoreWindows();
```

***

### [showDC()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/uiUtils.mjs#L236)

```ts
function showDC(actor?: Actor): boolean;
```

Whether the current user may see the DC of a save imposed by this actor, as decided by Midi-QOL's
`shouldDisplaySaveDC`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor?` | [`Actor`](https://foundryvtt.com/api/v14/classes/foundry.documents.Actor.html) | Actor imposing the save. |

**Returns:** `boolean`

#### Example

```ts
const label = uiUtils.showDC(token.actor) ? 'DC ' + dc : '';
```

***

### [storedWindowPosition()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/uiUtils.mjs#L46)

```ts
function storedWindowPosition(options: object): 
  | {
  height: number;
  left: number;
  top: number;
  width: number;
}
  | undefined;
```

Read a window's remembered position from CAT's Window Positions setting, keyed by the application id. Windows with a
`{id}` placeholder in their id are never remembered.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options` | `object` | Application options, or the initial options being built. |

#### Returns

\{
  `height`: `number`;
  `left`: `number`;
  `top`: `number`;
  `width`: `number`;
\} \| `undefined`

Undefined when nothing is stored.

#### Example

```ts
if (uiUtils.storedWindowPosition(this.options)) return;
```

***

### [toggleDetached()](https://github.com/chrisk123999/covens-automation-toolkit/blob/22afbd20365da07a08df45a89d535c8fc06eb2ab/scripts/utilities/uiUtils.mjs#L137)

```ts
function toggleDetached(app: ApplicationV2): Promise<any>;
```

Detach an application into its own browser window sized to match it, or re-attach it when it is already detached.
Then re-renders the header so the detach button updates.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `app` | [`ApplicationV2`](https://foundryvtt.com/api/v14/classes/foundry.applications.api.ApplicationV2.html) | Application to detach or attach. |

**Returns:** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`any`\>. The header render.

#### Example

```ts
await uiUtils.toggleDetached(app);
```
