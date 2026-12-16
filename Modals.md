The modals show dialogs on top of the app, such as "create a new DM". Modals are not tied to a page or a route, as they can be opened, closed, or interact with their states from any page. Every modal's state lives in a single store, and every modal is rendered once, centrally, by a registry. Any component or page anywhere can ask for a modal to open.

There are three main parts.
File | Role
-- | --
#lib/stores/modalStore.ts | The store: which modals are open, and any data passed to them.
#components/app/modals/ModalRegistry.svelte | Renders every modal component once, so any route can trigger any modal.
#components/ui/modal.svelte | The presentational modal: backdrop (via Popup), card, header/body/footer slots.

The registry is mounted once in `/src/routes/(app)/+layout.svelte`, next to `<ModalRegistry />`, so modals appear above any pages.

# Opening and closing
```TypeScript
import {models} from "#lib/stores/modalStore.ts";

modals.open('createDirectMessage'); //opens the modal with that name
modals.open('createDirectMessage', {userId}); //Open the modal with that name and pass data to it
modals.close('createDirectMessage'); // Closes the modal
modals.toggle('createDirectMessage'); // a version of `.open` and `.close` if not open, it opens, if open, it closes
modals.closeAll(); //Closes all modals that are open.
```

In a component, subscribe with `$` to react to the state:

```TypeScript
<Modal isOpen={$modals.createDirectMessage}>
    <h1>Add a new DM</h1>
</Modal>
```

The store also keeps per-modal data, set by the second argument of `open()` and read back with `modals.getData('createDirectMessage')`. Data survives `close()`. It is only cleared by closeAll(), so reopening the same modal shows the data it was last opened with. Passing fresh data will override this data state to the new passed data.

## Adding a new modal
1. Add a key to the store in `#lib/stores/modalStore.ts`. Add it to the ModalType union **and** to `initialState`:
```TypeScript
export type ModalType =
    | 'createDirectMessage'
    | 'joinSpace';

const initialState: ModalState = {
    createDirectMessage: false,
    joinSpace: false,
};
```

2. Create the component under `#components/app/modals`, grouped by feature (or sensibly organised in directories within the `modals` directory). it reads its own state from the store, so nothing has to be passed to it. (Example of a modal svelte component below)
```TypeScript
<!-- #components/app/modals/spaces/JoinSpace.svelte -->
<script lang="ts">
    import {modals} from '#stores/modalStore.ts';
    import Modal from '#components/ui/modal.svelte';
</script>

<Modal isOpen={$modals.joinSpace} title="Join a space">
    <!-- body, with buttons that call modals.close('joinSpace') -->
</Modal>
```

3. Render it once in `ModalRegistry.svelte`
```TypeScript
<script lang="ts">
    import CreateDm from '#components/app/modals/dms/CreateDm.svelte';
    import JoinSpace from '#components/app/modals/spaces/JoinSpace.svelte';
</script>

<CreateDm />
<JoinSpace />
```

4. You can then open this modal from absolutely anywhere.
```TypeScript
modals.open('joinSpace', {spaceId});
```