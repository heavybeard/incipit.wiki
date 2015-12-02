## Gulp
The Gulp file's architeture is composed by
```
::ROOT
├── gulp
│   ├── task
│   │   ├── base
│   │   │   ├── compileStyle.js
│   │   │   ├── concatScript.js
│   │   │   ├── optimizeImage.js
│   │   │   └── uglifyScript.js
│   │   ├── useful
│   │   │   ├── clean.js
│   │   │   └── watch.js
│   │   ├── default.js
│   │   ├── dev.js
│   │   └── dist.js
│   └── config.js
├── node_modules
│   ├── module 1
│   ├── ...
│   └── module n
├── package.json
└── gulpfile.js
```