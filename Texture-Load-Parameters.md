It is possible to tell the rendering system to load textures differently. Currently this encompasses texture filtering and wrapping modes.

The relevant struct for doing this programmatically is `SS14.Client.Graphics.TextureLoadParameters`. Do read those doc comments. This quick wiki page will talk about how to specify this for direct PNG files so it's written down SOMEWHERE.

As you may know, you can load direct PNG files by doing `IResourceCache.GetResource<TextureResource>(path)`. Parameters for this loaded texture are loaded from a file called `path+".yml"`, so if the path is `/Textures/honk.png`, the metadata file is `/Textures/honk.png.yml`.

The contents of this file are:
```yml
sample: # Sampling parameters.
  filter: true or false
  wrap: none, repeat or mirrored_repeat
```

Cross reference this with `SS14.Client.Graphics.TextureLoadParameters` and you'll figure it out.

Things can be left out no problem it'll pick defaults.