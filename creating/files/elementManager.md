# elementNameManager.ts

This file is responsible for registering your element with the Design Blocks library. It should look like this:

```ts
import { stateObject } from "src/main";
import ElementManager from "../generic/elementManager";
import { ElementName } from "./elementName";
import "./elementName.postcss";
import editorStyles from "./elementName.postcss?inline";

export class ElementNameManager extends ElementManager {
  // This is the CSS selector that will be used to find the element in the editor.
  selector = ".ElementName[data-cdb-version]";
  // This should be the class which will be used to instantiate new elements.
  public elementClass: ElementManager["elementClass"] = ElementName;
  // This is the name of the element. It will be used in the sidebar to refer to the element.
  elementName = "Header";

  constructor(
    public readonly state: stateObject,
    public readonly editor = window.tinymce.activeEditor
  ) {
    super(state, editor, editorStyles);

    this.importAll();
  }
}
```
