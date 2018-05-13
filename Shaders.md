We allow loading rendering shaders to be used on sprites and in the future even more things. The system closely matches Godot's system because, well, it's easy to implement.

# Defining a shader.

Shaders are defined through the prototype system. The arch-type you want is `shader`.
Shaders can be defined to load Godot shader source code, or use the preset shader options (aking to Godot's `CanvasItemMaterial`). This can be configured through the `kind` property of the prototype.

Every shader needs an ID for it to be referenced by. This can be set through the `id` property of the prototype.

## The `canvas` kind:

`canvas` matches Godot's `CanvasItemMaterial`. There are a whopping two properties:

* `blend_mode`: The way the object is drawn over the scene. These are the same as the [equivalent for Godot](https://godot.readthedocs.io/en/3.0/classes/class_canvasitemmaterial.html). Barring the naming being slightly different. Possible values are `mix`, `add`, `subtract`, `multiply` and `premultiplied_alpha`
* `light_mode`: The way the object interacts with light. Again equivalent to Godot's, with the values being `normal`, `unshaded` and `light_only`.

For example, the `unshaded` prototype used for computer displays:

```yml
- type: shader
  id: unshaded
  kind: canvas
  light_mode: unshaded
```


## The `source` kind:

`source` allows you to load shaders from source code. The source code used here is Godot's shading language, which you can read about [here](https://godot.readthedocs.io/en/3.0/tutorials/shading/shading_language.html).

`source` has one property, `path`, the path to a file containing the actual source code. Right now I settled on `.gdsl` for the file extension of these shaders.
