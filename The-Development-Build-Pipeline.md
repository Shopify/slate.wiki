## Local Development Assets Server

Slate v1.0 introduces a local server which compiles and serves theme assets locally. By serving assets locally, developers don't need to wait for assets to be uploaded to Shopify servers to see the changes they are making. When combined with Hot Module Reloading, developers see changes in their code reflected almost instantly.

Local Development Asset Server only serves assets, not `.liquid` files. There is currently no easy way to compile Liquid files off of Shopify servers. We are aware of how this impacts development and doing our best to find a solution.

## Local SASS compilation with vendor prefixing and Liquid

In the past, if theme developers wanted to include Liquid variables in their styles (`.scss.liquid` files), those stylesheets could only be compiled on Shopify servers. This is because using Liquid in SASS results in invalid SASS syntax that local SASS compilers cannot read. Theme developers need access to Liquid values in their styles, especially if they want styles to be configurable in the Shopify Theme Editor.

Slate introduces a new way of handling styles made possible through CSS Custom Properties. CSS Custom Properties are the perfect mechanism to link styles to Theme Editor Liquid settings. They allow you you to write valid CSS and SCSS that doesn’t break build tools like PostCSS vendor prefixing, and are supported in all modern browsers.

When local SASS compilation is combined with Slate's Local Development Assets Server, style changes are instantly injected into the page, without waiting for Shopify servers, resulting in a lightning fast development experience.

To support legacy browsers, Slate includes a transpiler that replaces CSS Variables with matching Liquid Variables as a last step in the production `build` script.

For an example, take a look at `Shopify/starter-theme` or contine reading below:

- We define all of our CSS Variables in a snippet called `css-variables.liquid` which is included in the `<head>` of the `theme.liquid file`.

- We create each variable like so, using CSS Custom Properties as described above:

```html
<style>
  :root {
    --color-primary: {{ settings.color_primary }};
    --color-body-text: {{ settings.color_body_text }}
    --color-main-background: {{ settings.color_main_bg }};
  }
</style>
```
- What we did here is create a CSS Custom Variable which is tied to the value from the theme editor (that the client can change). This way we can access these variables in our .scss files:

```scss
$color-primary: var(--color-primary);
$color-body: var(--color-main-background);
```

- In doing so, we successfully linked up the values from the shopify theme editor to our .scss files without the need of using the `.scss.liquid` files which are currently not supported by Slate v1.x

> ⓘ Slate v1.0 currently only supports .scss and .css files. We are working on getting legacy support for `.scss.liquid` and `.css.liquid` files, however they will not be able to take advantage of the features noted above and will rely on Shopify servers for compilation.
