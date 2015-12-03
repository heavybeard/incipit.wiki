## Architecture
```
::ROOT/source/style
├── component
│   ├── _component-1.scss
│   ├── ...
│   └── _component-n.scss
├── layout
│   ├── _layout-1.scss
│   ├── ...
│   └── _layout-n.scss
├── module
│   ├── _module-1.scss
│   ├── ...
│   └── _module-n.scss
├── pattern
│   ├── _pattern-1.scss
│   ├── ...
│   └── _pattern-n.scss
├── vendor
│   ├── _vendor-1.scss
│   ├── ...
│   └── _vendor-n.scss
├── .scss-lint.yml
└── style.scss
```

## File

### Divide stuff
Don't use the same file for styling different stuff: **divide them in multiple files**.
```
component
├── _button.scss
├── _icon.scss
├── ...
```

### Describe it
Describe with a sentence what kind of style there is and list the macro features.
```
//
// EXAMPLE
// Short description about the file contents
//
// - list
// - the macro feature
// - that you find here
// ---------------------------------------------------------------------------
// ---------------------------------------------------------------------------
```

### Positioning
* **/components/** - styles that describe a component of the site, like an icon or a button
* **/layout/** - styles that describe a layout with exception respect default, like a different color for a single page
* **/module/** - a list of variables, mixins or extends useful for compiling styles, like font and colors
* **/pattern/** - styles that describe that skeleton of the layouts, like the structure or the typography
* **/vendor/** - styles from vendors

* **style.scss** - import all in this order: module - vendor - pattern - component - layout
