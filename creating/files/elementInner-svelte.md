# `elementNameInner.svelte` <br/>(for Svelte-based elements)

This file is responsible for the element's appearance in the editor. You can use any Svelte components you like here, but it's important that any styles are defined in the `elementName.postcss` file so that they are correctly displayed in the editor and in the published page.

The file should follow this structure:

```Svelte
<script lang="ts">
  import { ElementNameData } from "./elementName";
  import { createEventDispatcher } from "svelte";

  const dispatch = createEventDispatcher();

  export let state: ElementNameData;
</script>

<h1>{state.text}</h1>
<p>
  <!-- WARNING: Only do this with state data which has passed thorugh Canvas's sanitisation -->
  {@html state.htmlBody}
</p>
```
