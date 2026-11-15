# Overview
Class Transformers use [Lenni0451/ClassTransform](https://github.com/Lenni0451/ClassTransform/tree/main) to provide an abstraction around ASM inspired by [SpongePowered/Mixin](https://github.com/SpongePowered/Mixin) that allows manipulating and injecting into compiled bytecode at runtime.

# Annotations
Class Transformers are defined by annotating normal source files using [`io.github.sianabeeblebrox.specter.annotations.*`](https://github.com/SianaBeeblebrox/Specter/tree/main/src/main/java/io/github/sianabeeblebrox/specter/annotations) and are applied automatically during [mod loading](https://github.com/SianaBeeblebrox/Specter/wiki/Mod-Loading-Process). Most features of [SpongePowered/Mixin](https://github.com/SpongePowered/Mixin) and [LlamaLad7/MixinExtras](https://github.com/LlamaLad7/MixinExtras) are supported. Of note:

+ `Transformer` marks a class as a Class Transformer and specifies the target class.
+ `Inject` allows hooking into methods, constructors (using name `<init>`), and static blocks (using name `<clinit>`) to invoke callbacks with captured variables and parameters.
  + `Target` specifies where in a method to apply changes (valid values are `HEAD`, `RETURN`, `THROW`, `TAIL`, `INVOKE`, `FIELD`, `GETFIELD`, `PUTFIELD`, `NEW`, `OPCODE`, and `CONSTANT`; however, modification of constructors and static blocks may lead to errors when not targeting `RETURN`).
+ [`Requires`](https://github.com/SianaBeeblebrox/Specter/wiki/Conditional-Compilation) is a Specter addition to enable the creation of optional Class Transformers.
+ `Static` marks a transformer method as static without needing the `static` keyword (Use when targeting a Java static interface method since Groovy does not allow static interface methods).
+ And more...

# Examples
```groovy
import io.github.sianabeeblebrox.specter.Specter
import io.github.sianabeeblebrox.specter.annotations.*

@Transformer(name='net/minecraft/world/item/Items')
class AddItems {
    @Inject(method = '<clinit>', target = @Target('RETURN'))
    static void clinit() {
        Specter.EVENT_BUS.dispatch('register_items')
    }
}
```

```groovy
// IncreasePistonPushLimit.groovy
import io.github.sianabeeblebrox.specter.annotations.*

@Requires(name='net.minecraft.world.level.block.piston.PistonStructureResolver')
@Transformer(name='net.minecraft.world.level.block.piston.PistonStructureResolver')
class IncreasePistonPushLimit {
    @Shadow(makeMutable=true)
    public static int MAX_PUSH_DEPTH = 64

    @ModifyConstant(method='Lnet/minecraft/world/level/block/piston/PistonStructureResolver;addBlockLine(Lnet/minecraft/core/BlockPos;Lnet/minecraft/core/Direction;)Z', intValue=12)
    private int getMaxPushDepth() {
        return MAX_PUSH_DEPTH
    }
}
```

# Notes
+ Most annotations in `io.github.sianabeeblebrox.specter.annotations.*` are aliases for those in `net.lenni0451.classtransform.annotations.*`; however, there are a few differences:
  + Some names were changed to match [SpongePowered/Mixin](https://github.com/SpongePowered/Mixin) or [LlamaLad7/MixinExtras](https://github.com/LlamaLad7/MixinExtras) (`COverride` &rarr; `Overwrite`, `CLocalVariable` &rarr; `Local`).
  + [`Requires`](https://github.com/SianaBeeblebrox/Specter/wiki/Conditional-Compilation) and `Static` are unique to Specter.
  + Only Specter's `Transformer` is discoverable and automatically applied during mod loading. 
+ For more details, see the [Javadoc](https://github.com/SianaBeeblebrox/Specter/tree/main/src/main/java/io/github/sianabeeblebrox/specter/annotations) or check out the [upstream wiki](https://github.com/Lenni0451/ClassTransform/wiki). 