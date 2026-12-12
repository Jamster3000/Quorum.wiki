The side panel is a second column that opens next to `<main>`. It can show any registered view, such as settings or a direct message, while the main page stays where it is.

Right now, any authenticated page should be able to open as a new page or a side panel.

- **Open page (click)** - This opens as a new page entirely via `goto`, which acts as a actual navigation as would `<a>`. This renders the page in `<main>`
- **Shift+click** - Skips navigating to a new page and instead opens a sidebar on the right with the same content. This avoids rendering the page content in `<main>` which allows us to view two different things at once.

There are three whole parts to this:

| File | Role |
| --- | --- |
| `#lib/stores/sidePanel.svelte.ts` | Reactive state: which view is open, its props, and whether the panel is expanded. |
| `#lib/panels/registry.ts` | The list of views that can be opened, with a title and component for each. |
| `_layout.svelte` | Renders the panel next to `<main>` using whatever the store says is open. |

## Opening and closing

```ts
import {sidePanel} from '#lib/stores/sidePanel.svelte.ts';

sidePanel.open('settings');          // no props
sidePanel.open('dms', {id: '42'});   // props are passed to the component
sidePanel.close();                   // starts the closing animation
```

Closing keeps the content until the animation finishes, then clears it. The layout calls `sidePanel.settle()` automaticaly, so you don't need to.

Esc closes the panel **only** when focus is inside it. The layout checks `document.activeElement` against the panel element, so pressing Esc in the `<main>` area does not affect the panel.

## Adding a view

1. Create the component, for example `src/lib/components/app/pageViews/dms/DmView.svelte`.
2. Declare the props it needs (if any):

   ```svelte
   <script lang="ts">
       let {id}: {id: string} = $props();
   </script>
   ```
3. Import it in `registry.ts` and add an entry:

   ```ts
   dms: {
       title: 'Direct Messages',
       component: DmView,
   },
   ```
4. Open it with the same key:

   ```ts
   sidePanel.open('dms', {id});
   ```

They key in the registry must match the string passed to `open` otherwise it won't open any side panel.

## Keeping a view in sync with its route

A view can also be a page. Put the page's content in a component under `pageViews/`, and have the route render that component. Both the route and the panel then use the same component.

```svelte
<!-- src/routes/(app)/settings/+page.svelte -->
<script lang="ts">
    import SettingsView from '#components/app/pageViews/settings/SettingsView.svelte';
</script>

<SettingsView />
```

Keep the page logic in the component and out of the route file, so there's one implementation for both places.

## Shift-click vs plain click

Plain click navigates, as usual. Shift-click opens the item in the panel and leaves the current page alone.

```ts
function handleSelect(id: string, event: MouseEvent) {
    if (event.shiftKey) {
        sidePanel.open('dms', {id});
        return;
    }
    goto(`/dm/${id}`);
}
```

Anything that can open in a side panel should **not** use `<Button>` href as that is navigation only.