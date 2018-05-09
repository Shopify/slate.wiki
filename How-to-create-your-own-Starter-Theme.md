## Introduction

We understand that not everyone shares the same taste in libraries and solutions as the Shopify Themes team. For cases like this, Slate lets you optionally specify your own Starter Theme. Introduced in Slate v1, starter themes are structured to be used as a starting point when creating a new Slate project

## Getting Started

The easiest way to create your very own starter theme is by customizing an existing one. You can find a [list of community made starter themes in the Slate wiki](https://github.com/Shopify/slate/wiki/Starter-Themes#community-starter-themes), or you can use one of Shopify’s starter themes:
* [@shopify/starter-theme](https://github.com/Shopify/starter-theme)
* [@shopify/skeleton-theme](https://github.com/Shopify/skeleton-theme)

#### @shopify/starter-theme

[@shopify/starter-theme](https://github.com/Shopify/starter-theme) can help you build a theme using best practices and solutions the Shopify Themes Team applies on the majority of all themes we build. Compared to Skeleton Theme, Starter Theme provides a lot of helpful features such as:
* Templates with minimal structure
* CSS predefined styles and helper classes
* UI interaction with our theme scripts
* Internationalization-ready for multiple languages
* Responsives images that are performant and optimized for any devices
* Social meta tags ready to boost your search engine rankings
* Standard sections that are required in order to submit a theme to the Shopify Theme Store

#### @shopify/skeleton-theme

If you’re someone who likes to develop a theme from scratch, you can take a look at our [@shopify/skeleton-theme](https://github.com/Shopify/skeleton-theme) repository. Skeleton theme is a blank theme so you have the freedom start with nothing in your way and to customized as you desire.

#### Create Slate Theme

Whichever starter theme you choose, you can use Create Slate Theme to load it on your machine.

```
yarn create slate-theme my-new-starter-theme shopify/starter-theme
```

Where `shopify/starter-theme` is the name of the repo you wish to use as a starter theme.

## Setup a repository

After creating your theme, you can create [a repository](https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/) under Git version control. The Shopify Themes team works a lot with GitHub and we find it extremely convenient for addressing issues, creating releases and collaborating with one another.

## Connect to your store and start developing

In order to start working on your local machine, first you will need to [connect to your store](https://github.com/Shopify/slate/wiki/2.-Connect-to-your-store). Once this setup is done, you can [start developing](https://github.com/Shopify/slate/wiki/3.-Start-developing)!

#### Required files and folders

In order to successfully compile your theme with Slate and upload it to Shopify, you need to ensure the list of mandatory files and folders are there. We encourage you to take a look at the [Shopify's required files and folder](https://github.com/Shopify/slate/wiki/Slate-Themes#12-shopify-required-files-and-folders) to view the complete list of required files and folders.

#### Create a GitHub repository

After developing and testing your theme, you are ready to set up [your project on GitHub](https://help.github.com/articles/create-a-repo/) and share it with everyone. 

#### Start a new project with your new starter theme

Now that your project is hosted on Github, you can start new theme projects with it! Do so, type the following into you terminal:

```
yarn create slate-theme my-new-theme-project tobi/custom-starter-theme
```

Where `tobi/custom-starter-theme` would reference as {username}/{repository}

### Contributing to the community

Don’t forget to add your new starter theme to the list of community themes on [the Starter Themes page of the Slate wiki](https://github.com/Shopify/slate/wiki/Starter-Themes#community-starter-themes)!