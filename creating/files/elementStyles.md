# `elementName.postcss`

This is the simplest file to create - you have access to Tailwind's utility classes, as well as CSS nesting and variables.

```css
#tinymce {
  /* Anything in here will only appear in the editor */
  .ElementName {
    @apply text-1xl;
  }
}

/* Put anything you want to appear in both places here, e.g.: */
.ElementName {
  @apply text-2xl;
}
```
