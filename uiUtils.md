[CAT API](../wiki/API) / uiUtils

# uiUtils

```ts
uiUtils: object;
```

Defined in: [utilities/uiUtils.mjs:227](https://github.com/chrisk123999/covens-automation-toolkit/blob/b96e82c169680c47c571cf795576d64f3754b08e/scripts/utilities/uiUtils.mjs#L227)

## Type Declaration

### applyStoredWindowPosition

```ts
applyStoredWindowPosition: (options: object) => void;
```

Restore a remembered position onto a window's initial options, leaving auto-sized axes auto.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options` | `object` | Initial application options, mutated in place. |

#### Returns

`void`

### bringToFront

```ts
bringToFront: (app: ApplicationV2) => void;
```

Raise an application above the other windows and mark it active.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `app` | `ApplicationV2` | Application to raise. Ignored if it is not rendered. |

#### Returns

`void`

### centerWindow

```ts
centerWindow: (app: ApplicationV2, options?: object) => void;
```

Center an application in the viewport.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `app` | `ApplicationV2` | Application to center. Ignored if it is not rendered. |
| `options?` | \{ `height?`: `number`; `width?`: `number`; \} | Additional options. |
| `options.height?` | `number` | Fallback height, used before the element has been laid out. |
| `options.width?` | `number` | Fallback width, used before the element has been laid out. |

#### Returns

`void`

### detachContext

```ts
detachContext: (app: ApplicationV2, options?: object) => object;
```

Header context for the detach button, so its label and glyph match the window's state.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `app` | `ApplicationV2` | Application to act on. |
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

### enableWindowDrag

```ts
enableWindowDrag: (app: ApplicationV2, handleSelector?: string, options?: object) => void;
```

Let an application be dragged by an element that is not its header, bound to the app element so re-renders do not re-wire it.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `app` | `ApplicationV2` | `undefined` | Application to make draggable. |
| `handleSelector?` | `string` | `':scope > header'` | CSS selector for the drag handle within the app. |
| `options?` | \{ `ignore?`: `string`; `resizable?`: `boolean`; \} | `{}` | Additional options. |
| `options.ignore?` | `string` | `'button, a, input, select, textarea, [data-action], cat-multi-combobox, multi-select, .resize-handle'` | CSS selector for descendants that should not start a drag. |
| `options.resizable?` | `boolean` | `true` | Add a corner grabber that resizes the window. |

#### Returns

`void`

### enrichHTML

```ts
enrichHTML: (html: string, rollData?: object) => Promise<string>;
```

Resolve the enrichers in a block of html so it can be displayed.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `html` | `string` | A description containing enrichers, inline rolls, and so on. |
| `rollData?` | `object` | Data used to replace enrichers within a description. |

#### Returns

`Promise`\<`string`\>

Enriched html content.

### fadeOut

```ts
fadeOut: (element: HTMLElement, timeout?: number) => Promise<void>;
```

Play an element's closing transition and resolve once it finishes.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `element` | `HTMLElement` | `undefined` | Element to fade. Nothing happens without one. |
| `timeout?` | `number` | `250` | Milliseconds to wait before resolving anyway, if no transition fires. |

#### Returns

`Promise`\<`void`\>

### fallbackIcon

```ts
fallbackIcon: (value: string) => string | null;
```

The sidebar icon for whatever document type a uuid points at, for use when a document has no image.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `value` | `string` | A document uuid. |

#### Returns

`string` \| `null`

Null when the uuid is missing or its type has no icon.

### followAnchor

```ts
followAnchor: (anchor: HTMLElement, popover: HTMLElement, onDetached: Function) => Function;
```

Keep a popover under its anchor every frame until stopped.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `anchor` | `HTMLElement` | Element to sit under. |
| `popover` | `HTMLElement` | Element to position. |
| `onDetached` | `Function` | Called when the anchor leaves the document. |

#### Returns

`Function`

Stops following.

### isDetached

```ts
isDetached: (app: ApplicationV2, options?: object) => boolean;
```

Whether a window is detached, reading the pending state from the render options first.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `app` | `ApplicationV2` | Application to act on. |
| `options?` | `object` | Render options. |

#### Returns

`boolean`

### minimizeWindows

```ts
minimizeWindows: () => Promise<Function>;
```

Minimize every open window.

#### Returns

`Promise`\<`Function`\>

Restores them.

### onToggleDetach

```ts
onToggleDetach: (this: ApplicationV2) => Promise<any>;
```

The `toggleDetach` action handler every CAT window registers.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `this` | `ApplicationV2` | - |

#### Returns

`Promise`\<`any`\>

### rememberWindowPosition

```ts
rememberWindowPosition: any;
```

Remember where a window was left, debounced so a drag writes once.

#### Param

**app**

Application to act on.

#### Param

**position**

Current application position.

### showDC

```ts
showDC: (actor?: any) => boolean;
```

Evaluate dnd5e's challenge visibility setting.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `actor?` | `any` | The actor imposing the roll. |

#### Returns

`boolean`

### storedWindowPosition

```ts
storedWindowPosition: (options: object) => object | undefined;
```

Restore a window's remembered position.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options` | `object` | Application options, or the initial options being built. |

#### Returns

`object` \| `undefined`

Stored {left, top, width, height}, if any.

### toggleDetached

```ts
toggleDetached: (app: ApplicationV2) => Promise<any>;
```

Detach an application into its own popout, or re-attach it when it is already detached.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `app` | `ApplicationV2` | Application to act on. |

#### Returns

`Promise`\<`any`\>
