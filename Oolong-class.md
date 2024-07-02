# `Oolong` class

## Purpose

The `Oolong` class represent a chunk of data, containing all the informations needed by [Lofe core](https://github.com/othelarian/lofe/wiki) to handle data. All the data (settings, articles, etc) and all module components (icons, code, text) are an `Oolong`.

## How to use

The `Oolong` class is used internally, so you don't have to work with it directly, as the [Lofe core](https://github.com/othelarian/lofe/wiki) already have all the methods to managed `Oolong` objects. If you really need to play with them, consider them as entities to store persistent data.

## API reference

Note: this API use LiveScript's notation in kebab-case, but compile in JavaScript's CamelCase.

### Constructor

(WIP)

```
(
@id      = void,
@name    = 'Unnamed',
@tags    = [],
@props   = {},
@created = void,
@mod     = '',
@content = ''
) -> Oolong Object
```

For the details of each parameters see the `Oolong` object attributes below.

### Static methods

* `check (Json Object, res = void) -> Boolean | Array` : check if a Json object is a valid Json to generate an `Oolong` object (ie. verify if there's all mandatory values and only them). If `res` is `void` (ie. `null` in JS) then returns a Boolean at `true` if the Json object is valid, otherwise if res is an Array then returns all parameters needed by the `Oolong` constructor. If the Json object is invalid then `check` throws an error.
* `from-json (Json Object) -> Oolong Object` : Convert a Json object into an `Oolong` object. Use the `check` method above (doesn't catch error from `check`).
* `from-string (String) -> Oolong Object` : Convert a String into a Json Object and then use the `from-json` method above to generate a new `Oolong` object. Can throw an error on String-to-Json conversion, and doesn't catch errors from `from-json`.
* `gen-date -> String` : Generate the date for filling the `created` and `mod` attributes.

### Static attributes

This class has no static attributes.

### Methods

When instanciated, a Oolong object has the following methods:

* `to-json -> Json Object` : return the object's internal struture as a Json object.
* `to-string -> String` : return the same result as `to-json` but as a String.

### Attributes

* `id` : default value is `void` (ie. `null` in JS), when set to `void` the constructor will automatically generate a new [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) for the `Oolong` object.
* `name` : default value is `Unnamed`, can be see as the title of the `Oolong` object.
* `tags` : default value is an empty array, it's an array of tags used by [Darjeeling](https://github.com/othelarian/lofe/wiki) to manage data internally.
* `props` : default value is an empty Json object, useful for customizing `Oolong` object, like its type (ie. icons, text, json, etc) or some specific process (inside a module, for example).
* `created` : the creation date of the `Oolong` object.
* `mod` : the date of the last modification of the `Oolong` object, an empty String by default.
* `content` : the content of the `Oolong` object, the real data the object has to contains. By default an empty String, but can be anything (type isn't checked into the `check` static method).
