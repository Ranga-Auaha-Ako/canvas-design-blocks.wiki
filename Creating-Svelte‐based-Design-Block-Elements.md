# Creating Svelte-based Design Block Elements

While all of Design Blocks uses Svelte, this guide is specifically for creating new Design Block elements which use a Svelte component to render their content within the TinyMCE editor.

## Creating a new Svelte Design Block Element

To get started, create a new folder in the `src/lib/elements` directory. This folder will contain all of the files for your new element. The name of the folder should be the name of your element, in `camelCase`.

Inside this folder, create the following files, replacing `elementName` with the name of your element:

- [`elementNameManager.ts`](files/elementManager.md)
- [`elementName.ts`](files/element-svelte.md)
- [`elementNameInner.svelte`](files/elementInner-svelte.md)
- [`elementName.postcss`](files/elementStyles.md)

Check out the links above for more information on each file.
