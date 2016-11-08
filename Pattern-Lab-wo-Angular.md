Thoughts on decoupling Angular & Pattern Lab.

## Introduction

To service the BC ecosystem better, Pattern Lab needs to not be dependent on Angular so that legacy and new applications that are unable to use Angular can still benefit from the Plab design system.

## Things to note about how Angular Microapps work in BigCommerce

[Microapp architecture](https://intranet.bigcommerce.com/pages/viewpage.action?pageId=65870915) has it where the main Pattern Lab styles are included in the [template index](https://github.com/bigcommerce/bigcommerce/blob/master/app/templates/admin/angularmicroapp/index.html) file. 

When Microapps want to include Pattern Lab, they include bcapp-pattern-lab using either bower or npm:

```
"bcapp-pattern-lab": "git@github.com:bigcommerce-labs/bcapp-pattern-lab.git#{{version #}}"
```

This will include the bcapp-pattern-lab.min.css file bundled in the /dist/ folder into the template index.

Pattern Lab is then also included as an `@import` in the scss so that developers can utilize the mixins and variables available in Plab. The additional styles are built as application.scss / application.css and is also inserted into the template via the container.

## What Now?

Since we don't have this container, we need to make sure that any sites that aren't using it can still import the styles (and maybe even the JS) found in pattern lab.

We need these files:

Inserted in `<header>`

- source_sans_pro.css
- bcapp-pattern-lab.min.css
- [application styles].css

Inserted at the bottom of the document
- bcapp-pattern-lab.min.js (still pending - not sure if this is even useful at all)

## There are three types of apps

- Legacy apps that live within CP (can use Twig Templates)
- Current application within the BCApp infrastructure
- Independent apps that can live in CP, but is self-contained (Possibly Omnichannel / Catalog Transfer Team)

First two option gets the benefit that they can just use the template to include both the font & bcapp-pattern-lab.min.css file since it's self contained.

Last one needs to call it in particular and make sure the files are transferred to the project and hosted there or else it will not work.

## To not include Angular

Using .bowerrc, add the following to ignore dependencies:

```
ignoreDependencies: {
    "angular",
    "angular-animate",
    "angular-credit-cards",
    "angular-gettext",
    "angular-messages",
    "angular-sanitize",
    "angular-ui-router"
}
```


