Template and layout bundles are a build-time optimization which ensures that only the JS and CSS needed for the current page is downloaded and executed. This optimization results in improved page load speed, especially on mobile devices with limited computing power and network capacity.


## Project file structure
In order to take advantage of template and layout bundles, your Slate project's `script/` folder must include the following folders:

```
└── src
   ├── assets
       ├── scripts
           ├── layout
           └── templates
   ├── layout
   └── templates
```

On build, Slate will look each file in the `scripts/layout` and `scripts/templates` folders and see if there is a matching file in the `src/layout` and `src/templates` folders. If there is a match, a template or layout bundle is created for that match.

Let's take a look at an example file structure and explore how Slate matches files to create bundles:

```
└── src
   ├── assets
   │   └── scripts
   │       ├── layout
   │       │   ├── password.js
   │       │   └── theme.js
   │       └── templates
   │           ├── index.js
   │           └── product.js
   ├── layout
   │   └── theme.liquid
   └── templates
       ├── collection.liquid
       ├── index.liquid
       └── product.liquid
```

In the example above, we have some typical files and folders you might find within a Slate project. We have our main layout file (`theme.liquid`), some template files (`collection.liquid`, `index.liquid`, and `product.liquid`), and various JS files within our `scripts/` folder.

Upon calling `slate-tools build`, Slate will look for matching template and layout files inside the `scripts/` folder and generate the following JS bundles:

- layout.theme.js: Both `theme.liquid` and `theme.js` exist.
- template.index.js: Both `index.liquid` and `index.js` exist.
- template.product.js: Both `product.liquid` and `product.js` exist. 

Note that the follow bundles **are not** generated:

- layout.password.js: Slate cannot find a `layout/product.liquid` file.
- template.collection.js: Slate cannot find a `scripts/templates/collection.js` file.

## Shared dependencies between bundles

A critical optimization needed for template and layout bundles to be successful is to split shared dependencies between bundles into separate chunks. This reduces the amount of duplicate code included in each bundle and further improves page load performance.

Let's continue with the file structure from the previous example, and see how shared dependencies are separated:

*index.js*
```
@import depA from 'depA';
@import depB from 'depB';
```

*product.js*
```
@import depB from 'depB';
@import depC from 'depC';
```

In the example above, we have 2 files which each import 2 dependencies. Both files have a shared dependency, `depB`. Instead of bundling `depB` into `template.index.js` and again in `template.product.js`, Slate splits `depB` into its own bundle chunk. The resulting generated files are:

- template.index.js: Code that is only used on the index template.
- template.product.js: Code that is only used on the product template.
- template.index@template.product.js: Code that is used on both index and product templates.