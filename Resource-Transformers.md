> [!IMPORTANT]
> Resource Transformers may not work with all target programs depending on how they load data! See compatibility notes below.
# Overview
Resource Transformers are a utility for programmatically modifying static assets bundled into a running JAR (or ZIP) file. Most methods require passing an outer class to target the owning JAR and a relative string path to target the resource within.

# Operations
All methods below can be found in [`io.github.sianabeeblebrox.specter.Resources`](https://github.com/SianaBeeblebrox/Specter/blob/main/src/main/java/io/github/sianabeeblebrox/specter/Resources.java) and may throw exceptions if something goes wrong.

## `read()`, `write()`, and `delete()`
Most methods work with `byte[]`; however, there's overloads for UTF-8 encoded `String`s (or `readString()` since return type can't be overloaded). `write()` will automatically create directories and files as needed and has overloads for appending to existing content instead of overwriting it.

## `transform()` and `copy()`
`transform()` applies a `byte[] -> byte[]` mapping to a given resource in place, and `copy()` applies a transform to data copied from one path to another. `copy()` can also be used to copy external files into a JAR (or ZIP) either recursively or individually with a transform.

Several built-in mapping helpers are provided in [`io.github.sianabeeblebrox.specter.Resources.ResourceTransformer`](https://github.com/SianaBeeblebrox/Specter/blob/main/src/main/java/io/github/sianabeeblebrox/specter/Resources.java):
+ `replaceFirst()`/`replaceAll()` - Regex replacement of a textual resource supporting direct substitution or callbacks
+ `json()` - allows manipulating JSON data as an object (Map, List, String, Double, etc...) or returning completely new data
+ `image()` - for processing a resource as a `java.awt.image.BufferedImage`

# Examples
## Overwriting a Text File
<img width="auto" height="300" alt="Minecraft title screen with splash text uwu" src="https://github.com/user-attachments/assets/d142653d-527d-4c33-b26f-c8998f61b9b0" />

```groovy
Resources.write(net.minecraft.client.Minecraft, '/assets/minecraft/texts/splashes.txt', 'uwu')
```

## Grayscaling a Texture
<img width="auto" height="300" alt="Grayscaled Minecraft Creeper" src="https://github.com/user-attachments/assets/92009eb7-dc9f-41a4-8b75-849d39b9ce80" />

```groovy
Resources.transform(net.minecraft.client.Minecraft, '/assets/minecraft/textures/entity/creeper/creeper.png', Resources.ResourceTransformer.image { image ->
    final BufferedImage result = new BufferedImage(image.getWidth(), image.getHeight(), BufferedImage.TYPE_BYTE_GRAY)
    final Graphics2D g2d = result.createGraphics()
    g2d.drawImage(image, 0, 0, null)
    g2d.dispose()

    return result
})
```

## Modifying a JSON File
<img width="auto" height="300" alt="Modified Minecraft crafting recipe giving Netherite Block instead of an ingot" src="https://github.com/user-attachments/assets/289adcac-c9df-4c45-9dca-9dcfb4eeb431" />

```groovy
Resources.transform(net.minecraft.client.Minecraft, '/data/minecraft/recipe/netherite_ingot.json', Resources.ResourceTransformer.json { json ->
    json.result.id = 'minecraft:netherite_block'
    json
})
```

## Overwriting an Image
<img width="591" height="158" alt="image" src="https://github.com/user-attachments/assets/d253e12e-c5a9-4ded-b5ea-6ce6e0927bb9" />

```groovy
// (edition.png is a sibling of this script file)
Resources.copy(this.class, 'edition.png', net.minecraft.client.Minecraft, '/assets/minecraft/textures/gui/title/edition.png')
```

## Copying a Directory
<img width="257" height="115" alt="image" src="https://github.com/user-attachments/assets/51f0aec7-e2b8-473d-a8fc-2c95927c032b" />

```groovy
Resources.copy(this.class, './pack/assets', net.minecraft.client.Minecraft, '/assets')
```


# Compatibility
Resource Transformers modify an in-memory `java.nio.file.FileSystem` of the zipped JAR contents and should work with programs that also use the `java.nio.file.*` API to load resources. Below is a list of know (in)compatibilities:
+ Minecraft Java Edition - works with resources bundled in the JAR, but not those downloaded externally (e.g. [sounds](https://minecraft.wiki/w/Tutorial:Sound_directory))

# Notes
+ The [`Resources`](https://github.com/SianaBeeblebrox/Specter/blob/main/src/main/java/io/github/sianabeeblebrox/specter/Resources.java) class can be used independent of the rest of Specter!
+ For more details, see the [Javadoc](https://github.com/SianaBeeblebrox/Specter/blob/main/src/main/java/io/github/sianabeeblebrox/specter/Resources.java).