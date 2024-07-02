# `EarlGrey` class

## Purpose

The `EarlGrey` class is used to generate the html (or svg, or xml) output, internally it contains a tree representing the page's structure. It can also be used to generate DOM structure before anchoring them into the page DOM.

## How to use

The `EarlGrey` class has to be instanciate first, and then you can inflate the generated object with new elements by using its methods. One `EarlGrey` object represent an html tag, like `a` or `div`. Internally the class keep track of children object in an array, building a tree like in plain html. A child can be an `EarlGrey` object too (a child tag) or a String.

Here is an example of creating an `EarlGrey` object and adding 2 children, one String and one `div` tag with a `class` attribute:

```LiveScript
tea = new EarlGrey!
tea.push 'This is a text'
tea.push(EarlGrey.tag 'div', {class: 'a-class'})

console.log tea.to-string!
# => <!DOCTYPE html><html>This is a text<div class="a-class"/></html>
```

You can set up the `EarlGrey` class with aliases to avoid using `EarlGrey.tag` method, replacing it by the tag's name. Also, you can add multiple children at once by calling the `object.bag` method. Here the same example but using this alternative (not ethat we use `EarlGrey.compile` to do the `EarlGrey` tags setup, which is done in the [core lib](https://github.com/othelarian/lofe/wiki) for the default **Lofe** project):

```
EarlGrey.compile <[div]>
tea = new EarlGrey!bag do
  'This is a text'
  EarlGrey.div {class: 'a-class'}

console.log tea.to-string!
# => <!DOCTYPE html><html>This is a text<div class="a-class"/></html>
```

In a **Lofe** project `EarlGrey` is used to compose the body structure of the page (see ['src/default.ls'](https://github.com/othelarian/lofe/blob/main/src/default.ls)), and in the [core lib (source code link)](https://github.com/othelarian/lofe/blob/main/libs/core.ls) to generate the html `head` tag structure with title, meta, script and style tags.

## API reference

Note: this API use LiveScript's notation in kebab-case, but compile in JavaScript's CamelCase.

### Constructor

```
(
@dt       = '',
@name     = '',
@attrs    = {},
@children = []
) -> EarlGrey Object
```

For the details of each parameters see the `EarlGrey` object attributes below.

### Static method

(WIP)

* `c-elt (tag::String, attrs::Json, txt::String, html::String, svg = void) -> DOMElement` : ??
* `compile (Array)` : ??
* `from-json (Json) -> EarlGrey Object` : ??
* `tag (name::String, ...opts) -> EarlGrey Object` : ??

### Static attributes

* `no-auto-close` : setted by default to `["script", "textarea"]`, this array is checked by the `to-string` method to handle tags which need to have a dedicated closing tag and so cannot be autoclosing (ie. `<textarea></textarea>` and not `<textarea/>`). Can be overwritten to add more tags.
* `svg-tags` : array of tags used by `inflate` and `c-elt` methods to set the right namespace when generating DOM element. Can be overwritten. By default this attributes is set with this tags:
  `["animate", "circle", "defs", "filter", "g", "image", "line", "linearGradient", "marker", "mask", "path", "pattern", "polygon", "polyline", "radialGradient", "rect", "stop", "svg", "symbol", "text", "use", "view"]`

### Methods

(WIP)

### Attributes

* `dt` : the doctype, if left blank then the `EarlGrey` class will define it as "html". The `EarlGrey.tag` static method set the doctype with the same value as the `tag` parameter, and this can be overwritten later by using the `doctype` object method. This attribute is only used in the `to-string` method.
* `name` : the tag's name, an empty String by default. If the `name` and the `dt` attributes are empty, or if the `name` is empty and the `dt` is set to "html", then the tag's name is automatically set to "html" in the constructor.
* `attrs` : the tag's attributes, as a Json object, set by default to `{}`.
* `children` : an array of `EarlGrey` object or String.
