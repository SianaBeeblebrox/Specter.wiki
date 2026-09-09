# Overview
Class Transformers use [Lenni0451/ClassTransform](https://github.com/Lenni0451/ClassTransform/tree/main) to provide an abstraction around ASM inspired by [SpongePowered/Mixin](https://github.com/SpongePowered/Mixin) that allows manipulating and injecting into compiled bytecode at runtime.

# Annotations

# Examples

# Notes
+ Most annotations in `io.github.sianabeeblebrox.specter.annotations.*` are aliases for those in `net.lenni0451.classtransform.annotations.*`; however, there are a few differences:
  + Some names were changed to match [SpongePowered/Mixin](https://github.com/SpongePowered/Mixin) or [LlamaLad7/MixinExtras](https://github.com/LlamaLad7/MixinExtras) (`COverride` &rarr; `Overwrite`, `CLocalVariable` &rarr; `Local`).
  + [`Requires`](../Conditional-Compilation) and `Static` are unique to Specter.
  + Only Specter's `Transformer` is discoverable and automatically applied during mod loading. 
+ For more details, see the [Javadoc](https://github.com/SianaBeeblebrox/Specter/tree/main/src/main/java/io/github/sianabeeblebrox/specter/annotations) or check out the [upstream wiki](https://github.com/Lenni0451/ClassTransform/wiki). 