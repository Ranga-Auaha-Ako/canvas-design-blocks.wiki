# `elementName.ts` <br/>(for Svelte-based elements)

This file is responsible for rendering the element in the editor. There are two things you need to define here - the class for creating instances of the element, and the class for managing state.

## Element State Management

The state management class should extend `ElementState`. It should look like this:

```ts
import { Writable, get, writable } from "svelte/store";
import { SvelteState } from "../generic/svelteElement";

export interface ElementNameData {
  text: string;
  htmlBody: string;
}

class ElementNameState implements SvelteState<ElementNameData> {
  static defaultState: ElementNameData = {
    text: "Example",
    htmlBody: "<p>Example</p>",
  };
  state: Writable<ElementNameData> = writable();
  public set = this.state.set;
  public update = this.state.update;
  public subscribe = this.state.subscribe;
  constructor(
    unsafeState: Partial<ElementNameData> | undefined,
    node?: HTMLElement
  ) {
    // IMPORTANT: UnsafeState is not passed through Canvas's sanitizer. This means that it is not safe to use as HTML, and should be treated as plain text (innerText) ONLY.
    let state: ElementNameData = {
      text: unsafeState?.text || "",
      htmlBody: "<p>Example</p>",
    };
    // Check out the Header element's state management for an example of pulling sanitized HTML from the DOM. This is the recommended way to handle HTML.
    this.state.set(state);
  }
  get stateString() {
    const state = get(this.state);
    // IMPORTANT: Make sure to remove any HTML from the state before returning it. This is because the state is not sanitized, and could be used to inject malicious code into the editor.
    const { htmlBody: _, ...headerData } = state;
    return JSON.stringify(headerData);
  }
}
```

## Element Class

The element class should extend `SvelteElement`. It should look like this:

```ts
import MceElement from "../generic/mceElement";
import ElementNameInner from "./elementNameInner.svelte";
import { stateObject } from "src/main";
import { Editor } from "tinymce";
import { nanoid } from "nanoid";
import { ElementNameManager } from "./elementNameManager";
import { SvelteElement } from "../generic/svelteElement";

export class ElementName extends SvelteElement<ElementNameData> {
  attributes: MceElement["attributes"] = new Map([]);
  defaultClasses = new Set(["ElementName"]);

  public static import(
    state: stateObject,
    node: HTMLElement,
    manager: any,
    editor: Editor
  ) {
    return new this(state, editor, manager, node);
  }
  public static create(
    state: stateObject,
    manager: any,
    atCursor: boolean,
    editor: Editor,
    highlight: boolean
  ) {
    const node = this.createInsertNode(atCursor, editor);
    return new this(state, editor, manager, node);
  }

  constructor(
    public state: stateObject,
    public editor: Editor = window.tinymce.activeEditor,
    public manager: ElementNameManager,
    public node: HTMLElement,
    public readonly id = nanoid(),
    highlight = false
  ) {
    super(
      editor,
      manager,
      node,
      ElementNameInner,
      ElementNameState,
      id,
      highlight
    );

    this.setupObserver();
  }
}
```
