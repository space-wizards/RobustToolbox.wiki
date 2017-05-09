Prototypes define most of the raw types of the game. While primarily used for objects to set things like components, name, ..., the system can be used for any sort of "prototype". Chemical mixtures, microwave recipes. You name it.

All `.yml` files under a certain folder (probably `./prototypes`) will be collected and loaded into a master prototype database, each prototype sorted by prototype-type.

A prototype file is simple, a YAML list of dictionaries. Each lowest level dictionary has a key "type" that defines the, well, type of prototype.

```yml
- type: entity
  name: Wrench
  class: Prototypes.Items.Tools.Wrench
  components:
  - type: sprite
    icon: wrench.png
```

Other types of prototypes should be able to be defined, take for example microwave recipes:
```yml
- type: microwave_recipe
  result: "hamburger"
  ingredients:
  - meat: 3
    flour: 5
```

Notice that the schema is completely dependent on what the prototype-type is.

Let's focus on entity types:

An entity template defines the following things:

* `id`, this is the "in code" name of the object.
* `name`, name of the object in game.
* `class`*, the C# class this object corresponds to. The class is referenced by full path, although `SS14.*.Content` is implicitly prepended. (where `*` is either `Client` or `Server` depending on context)
* `parent`*, `id` of the parent template. This is a linear inheritance mechanism. The C# class must be a parent of the parent prototype's class too.
* `data`*, a list of values that the C# class can load to set settings on itself.
* `components`*, a list of component declarations. See below.

<sup>*: optional fields</sup>

Components have one specific field, `type`, which is the type of that component. Unlike the class field, these are simple strings and they are assigned through an attribute on the component itself. All other attributes on a list of components is for providing data to the component.
