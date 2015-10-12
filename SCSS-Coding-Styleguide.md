#SCSS Coding Styleguide

*A reasonable approach to CSS and Sass* (adapted from [airbnb/css](https://github.com/airbnb/css))


##IMPORTANT:

Before continuing, install SCSS Lint and update dependencies:

```
gem install scss_lint
npm install
```

## Table of Contents

  1. [Terminology](#terminology)
    - [Rule Declaration](#rule-declaration)
    - [Selectors](#selectors)
    - [Properties](#properties)
  1. [CSS](#css)
    - [Formatting](#formatting)
    - [Comments](#comments)
  1. [Sass](#sass)
    - [Syntax](#syntax)
    - [Ordering](#ordering-of-property-declarations)
    - [Variables](#variables)
    - [Mixins](#mixins)
    - [Placeholders](#placeholders)
    - [Nested selectors](#nested-selectors)

## Terminology

### Rule declaration

A “rule declaration” is the name given to a selector (or a group of selectors) with an accompanying group of properties. Here's an example:

```css
.vzb-bubblechart {
  font-size: 18px;
  line-height: 1.2;
}
```

### Selectors

In a rule declaration, “selectors” are the bits that determine which elements in the DOM tree will be styled by the defined properties. Selectors can match HTML elements, as well as an element's class, ID, or any of its attributes. Here are some examples of selectors:

```css
.vzb-icon {
  /* ... */
}

[aria-hidden] {
  /* ... */
}
```

### Properties

Finally, properties are what give the selected elements of a rule declaration their style. Properties are key-value pairs, and a rule declaration can contain one or more property declarations. Property declarations look like this:

```css
/* some selector */ {
  background: #f1f1f1;
  color: #333;
}
```

## CSS

### Formatting

* Use soft tabs (2 spaces) for indentation
* Prefix class names with `vzb`
* Use dashes over camelCasing in class names (hyphenated lowercase).
* Do not use BEM (most of our code is not ready for it)
* Do not use ID selectors
* When using multiple selectors in a rule declaration, give each selector its own line.
* Put a space before the opening brace `{` in rule declarations
* In properties, put a space after, but not before, the `:` character.
* Put closing braces `}` of rule declarations on a new line
* Put blank lines between rule declarations
* HEX colors should be lowercased and, whenever possible, written in the shorthand format: `#fc0` instead of `#FFCC00`.
* Decimal numbers should not include a leading 0: `rgba(0,0,0,.5)` instead of `rgba(0,0,0,0.5)`.
* `0` instead of `0px` or `none`.
* All properties should end with `;`.
* Properties should be ordered in alphabetical order.
* Do not include vendor prefixes `-webkit-, -moz-, etc.`.

**Bad**

```css
.vzb-className{
    width: 0px;
    border-radius:50%;
    border:2px solid #CCCCCC
}
.not_good--even, .reallyNotGood{
    // ...
}
#lol-no {
    // ...
}
```

**Good**

```css
.vzb-tool-treemenu {
  border: 2px solid #ccc;
  border-radius: 50%;
  width: 0;
}

.vzb-mc-axis-x,
.vzb-mc-tooltip,
.vzb-mc-axis-info {
  // ...
}
```

### Comments

* Prefer line comments (`//` in Sass-land) to block comments.
* Prefer comments on their own line. Avoid end-of-line comments.
* Write detailed comments for code that isn't self-documenting:
  - Uses of z-index
  - Compatibility or browser-specific hacks

### ID selectors

While it is possible to select elements by ID in CSS, it should generally be considered an anti-pattern. ID selectors introduce an unnecessarily high level of [specificity](https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity) to your rule declarations, and they are not reusable.

For more on this subject, read [CSS Wizardry's article](http://csswizardry.com/2014/07/hacks-for-dealing-with-specificity/) on dealing with specificity.

## Sass

### Syntax

* Use the `.scss` syntax, never the original `.sass` syntax
* Order your `@extend`, `@include` and regular CSS declarations logically (see below)

### Ordering of property declarations

1. `@extend` declarations

    Just as in other OOP languages, it's helpful to know right away that this “class” inherits from another.

    ```scss
    .vzb-icon-warning {
      @extend %vzb-icon;
      // ...
    }
    ```

3. `@include` declarations

    ```scss
    .vzb-icon-warning {
      @extend %vzb-icon;
      @include transition(background .5s ease);
      // ...
    }
    ```

3. Property declarations

    Now list all standard property declarations, anything that isn't an `@extend`, `@include`, or a nested selector. Order them alphabetically `border, color, font-weight, width ...`.

    ```scss
    .vzb-icon-warning {
      @extend %vzb-icon;
      @include transition(background .5s ease);
      background: $vzb-color-green;
      font-weight: bold;
      // ...
    }
    ```

4. Nested selectors

    Nested selectors, _if necessary_, go last, and nothing goes after them. Add whitespace between your rule declarations and nested selectors, as well as between adjacent nested selectors. Apply the same guidelines as above to your nested selectors.

    ```scss
    .vzb-icon-warning {
      @extend %vzb-icon;
      @include transition(background .5s ease);
      background: $vzb-color-green;
      font-weight: bold;

      .vzb-icon-shadow {
        margin-right: 10px;
      }
    }
    ```

### Variables

All variables should start with `vzb` and be hyphenated and lowercased:

**Bad**

```scss
$colorRed: #f00;
```

**Good**

```scss
$vzb-color-red: #f00;
```

In general, they follow the naming convention: general -> specific `E.g: $vzb-font-size-tiny`

Most of them are declared under `_common.scss`.

### Mixins

Mixins, defined via `@mixin` and called with `@include`, should be used sparingly and only when function arguments are necessary. A mixin without function arguments (i.e. `@mixin hide { display: none; }`) is better accomplished using a placeholder selector (see below) in order to prevent code duplication.

### Placeholders

Placeholders in Sass, defined via `%selector` and used with `@extend`, are a way of defining rule declarations that aren't automatically output in your compiled stylesheet. Instead, other selectors “inherit” from the placeholder, and the relevant selectors are copied to the point in the stylesheet where the placeholder is defined. This is best illustrated with the example below.

Placeholders are powerful but easy to abuse, especially when combined with nested selectors. **As a rule of thumb, avoid creating placeholders with nested rule declarations, or calling `@extend` inside nested selectors.** Placeholders are great for simple inheritance, but can easily result in the accidental creation of additional selectors without paying close attention to how and where they are used.

**Sass**

```sass
// Unless we call `@extend %icon` these properties won't be compiled!
%icon {
  font-family: "Airglyphs";
}

.icon-error {
  @extend %icon;
  color: red;
}

.icon-success {
  @extend %icon;
  color: green;
}
```

**CSS**

```css
.icon-error,
.icon-success {
  font-family: "Airglyphs";
}

.icon-error {
  color: red;
}

.icon-success {
  color: green;
}
```

### Nested selectors

**Do not nest selectors more than three levels deep!**

```scss
.page-container {
  .content {
    .profile {
      // STOP!
    }
  }
}
```

When selectors become this long, you're likely writing CSS that is:

* Strongly coupled to the HTML (fragile) *—OR—*
* Overly specific (powerful) *—OR—*
* Not reusable


Again: **never nest ID selectors!**

If you must use an ID selector in the first place (and you should really try not to), they should never be nested. If you find yourself doing this, you need to revisit your markup, or figure out why such strong specificity is needed. If you are writing well formed HTML and CSS, you should **never** need to do this.