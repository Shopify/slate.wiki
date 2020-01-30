After re-evaluating Slate and its current state, Shopify has decided to officially end support for Slate.

### Why?

With the launch of our new [section theme architecture](https://help.shopify.com/en/themes/development/sections-architecture) we're taking a step back to examine our current tooling and how we can deliver the best theming experience to our theme developers. 

Slate is not in line with our vision for themes moving forward and it does not solve two of the larger asks our theme developers have made:

* Local development of a Shopify theme
* Support for code versioning within themes

### I’m a theme developer that is using Slate. What should I do now?

Slate was built upon [Theme Kit](https://github.com/Shopify/themekit) as an opinionated way to setup up a Shopify theme build. Shopify will continue to actively maintain and support the growth of Theme Kit through the open-source community.

You can continue using Slate the way you have been. While we will not be maintaining it any longer, you can still fork the repo to suit your own needs.

![slate animated banner](https://user-images.githubusercontent.com/4837696/47506317-cbe22400-d83d-11e8-9867-1dc874943833.gif)

Slate is a command line tool for developing Shopify Themes. It is designed to assist your development workflow and speed up the process of developing, testing, and deploying themes to Shopify. [Read more](https://github.com/Shopify/slate/wiki/About)

🚀 [Get started with a new Slate project](https://github.com/Shopify/slate/wiki/Getting-Started)

### Features

* Dependency management via [Webpack](https://webpack.js.org/)
* ES6+ support via [Babel](https://babeljs.io/)
* [Local development asset server](https://github.com/Shopify/slate/wiki/Local-development)
* [Local SASS compilation](https://github.com/Shopify/slate/wiki/Styles-with-Liquid#liquid-with-css-custom-properties)
* [Theme Linting](https://github.com/Shopify/slate/wiki/Theme-linting)
* [Starter Themes](https://github.com/Shopify/slate/wiki/Starter-Themes)
* [Deploy Environments](https://github.com/Shopify/slate/wiki/Deploy-environments)
* [Safe watch and deploy](https://github.com/Shopify/slate/wiki/Local-development#prompt-if-deploying-to-published-theme)
* [Asset minification](https://github.com/Shopify/slate/wiki/Asset-minification)
* [Configuration via slate.config.js](https://github.com/Shopify/slate/wiki/Slate-Configuration)

### Contributing

For help on setting up the repo locally, building, testing, and contributing
please see [CONTRIBUTING.md](https://github.com/Shopify/slate/blob/master/CONTRIBUTING.md).