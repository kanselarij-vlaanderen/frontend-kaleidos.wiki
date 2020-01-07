_Note January 7 2020 - This is a work in progress, the rules will change a little bit depending on the strategy we choose, and how far we will get in terms of refactoring the front-end._

---

Kaleidos's CSS architecture uses a combination of the BEM naming convention and the Inverted Triangle CSS architecture in order to have a maintainable, readable and scalable code structure.

---

## General principles and methodologies

### BEM

BEM stands for Block Element Modifier and it categorizes the code into three groups:

* Blocks which are a standalone entities that are meaningful on their own, for example `.c-menu`.
* Elements which are part of a block and have no standalone meaning and are semantically tied to a block, for example `c-menu__item`.
* Modifiers which are variants or flags on a block or element and are used to change the appearance or behavior, for example `c-menu--disabled`.

The BEM naming convention helps to see how classes are related to each other.

For more information about BEM, please refer to this [excellent article](http://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/) by Harry Roberts.

### Namespacing and ITCSS

Kaleidos's CSS architecture uses namespacing. This means that every class in the codebase is prefixed with a certain string to explain what the code does and to avoid style leakage.

The namespaces are also used to separate the code base into different layers and this is where ITCSS comes into place.

The different layers that you find within the ITCSS architecture are, in the following order:

* **Settings**, which are used with preprocessors and contain font, colors variables.
* **Tools**, which is a layer used for mixins and functions.
* In the **generic** layer you can find ground-zero styles like resets, normalize styles and box-sizing.
* **Base Elements** which styles bare, unclassed HTML elements to redefine the default styling from browsers.
* **Objects**, which is a layer used for undecorated design patterns, it is prefixed with `o-`.
* **Components**, which is used to style specific UI components, here you will find the majority of the code and classes within this layer are prefixed with `c-`.
* **Utilities**, which are helper and override styles and namespaced with `u-`.

The codebase is structured in this order so that it is ordered from generic to explicit styles, low-specificity to more specificity (ID selectors are avoided as much as possible) and far reaching to local styles, which makes the framework scalable and maintainable.

For more information on ITCSS, please refer to this [slideshow](https://speakerdeck.com/dafed/managing-css-projects-with-itcss).

## Project specific code strategy

We want to build on the existing web components as much as possible. The custom components are documented in this project using a `.vlc` namespace so that it is clear from the code which parts belong to Vlaanderen and which parts are custom.

This provides a clear upgrade path. The web component team can also choose to integrate our components in their main version.

<table class="c-data-table">

<thead>

<tr>

<th>Type</th>

<th>Comment</th>

<th>Namespace</th>

</tr>

</thead>

<tbody>

<tr>

<td>Component</td>

<td>A component</td>

<td><code>.c</code></td>

</tr>

<tr>

<td>Utility</td>

<td>Utility category</td>

<td><code>.u</code></td>

</tr>

</tbody>

</table>

## CSS component structure

Here's a starting point for a new component:


<pre>/* ==========================================================================
   My component name
   ========================================================================== */

/* Variables
   ========================================================================== */

/* Component
   ========================================================================== */
</pre>

Note the first level and second level block comment. Check Necolas's [Idiomatic CSS repo](https://github.com/necolas/idiomatic-css#3-comments) for more information.

Here's what the component would look like a bit further down the line:


<pre>/* ==========================================================================
   Custom component
   ---
   Does something custom
   ========================================================================== */

/* Variables
   ========================================================================== */

$c-custom-bg: #FFF !default;

/* Component
   ========================================================================== */

.c-custom {
  background: $c-custom-bg;
}

.c-custom--modifier {
  background: #000;
}

.c-custom__child {
  // Code for child
}

.c-custom__child--modifier {
  // Code for child with modifier
}
</pre>

</div>

### SCSS formatting

We use 2 spaces and no tabs. Please see the .editorconfig file in the repository for more specifics. It is helpful to download an editorconfig plugin for your editor. Please see [editorconfig.org](https://editorconfig.org/).
