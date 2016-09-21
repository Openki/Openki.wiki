####Technology used
* [Sass](http://sass-lang.com/) as our stylesheet language
  * We use the Scss-syntax and not the indented one because of [a bug](https://github.com/englue/meteor-bootstrap3-sass/issues/31)
* [Bootstrap](https://getbootstrap.com/) as our framework. See this page's [section on bootstrap](#bootstrap)

####Styling Openki with GitHub
* For issues concerning the style use the label [`Style`](https://github.com/Openki/Openki/labels/Style)
* ...and [`Mobile`](https://github.com/Openki/Openki/labels/Mobile) for the ones that specifically concern mobile devices
* Changes to the style get done on seperate branches, all starting with `styles/`:
  * [`styles/general`](https://github.com/Openki/Openki/tree/styles/general) for general styling
  * [`styles/variables`](https://github.com/Openki/Openki/tree/styles/variables) for changes regarding the variables
  * if styling something new, create a branch at `styles/new`

##Stylesheets
####Location
* Stylesheets containing styles _used across multiple views_ go to [`client/styles`](https://github.com/Openki/Openki/tree/master/client/styles)
* _Widget_ styles are stored under [`client/widgets`](https://github.com/Openki/Openki/tree/master/client/widgets)
* Styles _specifically for views_ get stored under [`client/views`](https://github.com/Openki/Openki/tree/master/client/views)

####Naming
Stylesheets in [`client/widgets`](https://github.com/Openki/Openki/tree/master/client/widgets) and [`client/views`](https://github.com/Openki/Openki/tree/master/client/views) get named according to their html/javascript counterpart(s).

For stylesheets in [`client/styles`](https://github.com/Openki/Openki/tree/master/client/styles) choose a short name to describe what it contains.

##Bootstrap
We use the [`reywood:bootstrap3-sass` package](https://atmospherejs.com/reywood/bootstrap3-sass) ([GitHub Repository](https://github.com/englue/meteor-bootstrap3-sass)).

[`_bootstrap-variables.scss`](https://github.com/Openki/Openki/tree/master/client/styles/_bootstrap-variables.scss) contains the customizable bootstrap variables and get's imported in [`_bootstrap.scss`](https://github.com/Openki/Openki/tree/master/client/styles/_bootstrap.scss). We use our own [`_bootstrap.scss`](https://github.com/Openki/Openki/tree/master/client/styles/_bootstrap.scss) in order to be able to only load the bootstrap components we need.
##Variables
####Location
Variables get stored the nearest possible to where they are used. Meaning:
* Variables used only in the same scss block get defined locally:
```scss
.mycelium {
    $background-color: $blue;

    background-color: $background-color;
    color: darken($background-color, 10%);
}
```
* Variables used only in the same stylesheet get defined there:
```scss
// _fungus.scss
$fungus-stress: 0;

.fungus-cap {
    stress: $fungus-stress;
}

.fungus-stipe {
    stress: $fungus-stress;
}
```
* Variables used across stylesheets get defined in [`_variables.scss`](https://github.com/Openki/Openki/tree/master/client/styles/_variables.scss)

####Naming
* Local variables are named after the property they define _e.g._ ```$border-color```
* Global variables are named in a way they contain information about their use and the property they define _e.g._ ```$course-border```

##Code Style
####Nesting
Nest `pseudo-classes`, `appended classes`, `pseudo-elements` and `@media statements` if more than one. Everything else get's its own rule.
```scss
.armillaria {
    //...

    &:hover { }

    &.solidipes { }

    &::after { }

    @media (min-width: 768px) { }
}

.armillaria > .cap { }

.armillaria > .stipe {
    //...

    &:active { }
}

.armillaria > .spore::before { }
```
####Order
We try to keep the following order:

1. Extends
2. Mixins
3. Properties (in alphabetical order, except for cases where it's not possible -> _documentation needed_)
4. Pseudo-Classes
5. Appended Classes
6. Pseudo-Elements
7. @Media Statements
```scss
.agaricales {
    @extend %agaricomycetes;
    @include foxfire;
    align-content: center;
    //...
    z-index: 999;
    
    &:first-child { }

    &.physalacriaceae { }

    &::after { }

    @media (max-width: 1920px) { }
}
```

