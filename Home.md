<a name="Top"></a>
# Layered Shading (LaSh)

![LashLayers](https://github.com/LaikaStudios/LaSh/wiki/images/LashLayers1280x640.jpg)

**Note:** this wiki's content is outdated and is being revised based on the latest reference implementation, both of which will be made available soon.

**LaSh** is a bxdf+displacement layering system for use with RenderMan.
It is derived from the [Laika Production Shading Library for RenderMan 20](https://github.com/LaikaStudios/shading-library/wiki/prman_20.Home), but has been reimplemented using the latest [RenderMan](https://renderman.pixar.com/product) and [Katana](https://www.foundry.com/products/katana) [Bridge Tool](https://renderman.pixar.com/bridge-tools) capabilities.
Like its predecessor, LaSh implements two key concepts.

First, it combines a material's bxdf response(s) and its displacement into an encapsulated Material definition.
In this way, a LaSh Material contains all the information about a material's optical and physical properties in a single atomic object,
representing a true physical substance.

Second, it provides a physically plausible displacement layering capability.
This displacement layering implementation uses the artistically intuitive notions of Thickness and Accumulation, along with the layered Materials' displacements and bxdfs, to produce a new physically plausible Material result representing their layered combination.
This allows the LaSh system to easily layer Materials in a flexible yet physically meaningful way based on their combined bxdf and displacement properties.

The strength of the LaSh system is derived from these two capabilities, resulting in its ability to pre-define a library of self-contained bxdf+displacement Materials that can later be combined or layered in any desired configuration.

In addition, LaSh introduces the concept of a pattern's [Size](https://github.com/LaikaStudios/LaSh/wiki/Size),
which is used both as a measure of the pattern variation's extent within the scene, and as the name of a universal control parameter.
Size is also of particular significance to the implementation of a
[LaSh Displacement](#the-lash-displacement-lad).

## Table of Contents

1. [The LaSh Material (LaM)](#the-lash-material-lam)
1. [Examples](#examples)
    1. [Thickness and Accumulation](#thickness-and-accumulation)
    1. [Basic Layering](#basic-layering)
    1. [Enable Parameters](#enable-parameters)
    1. [Mixing](#mixing)
    1. [Rusting Painted Metal](#rusting-painted-metal)
1. [The LaSh Bxdf (LaB)](#the-lash-bxdf-lab)
1. [The LaSh Displacement (LaD)](#the-lash-displacement-lad)
1. [Katana Macros](#katana-macros)
    1. [LashMaterial](#lashmaterial)
    1. [LashMix](#lashmix)
    1. [LashLayer](#lashlayer)
    1. [LashLayers](#lashlayers)
    1. [LashSelect](#lashselect)

<a name="TheLaShMaterial"></a>
## The LaSh Material (LaM)

A LaSh Material (**LaM**) is composed of two parts: its LaSh Bxdf (**LaB**) and its LaSh Displacement (**LaD**).
This is similar to a [MaterialX](https://materialx.org/) Material Node that contains both a surface shader and a displacement shader.


A **LaB** is composed of a [Lama Bxdf](https://rmanwiki.pixar.com/display/REN24/MaterialX+Lama) - which can itself be composed of any number of Lama Bxdfs combined in whatever way you want - plus its Mask. The Mask defines where the LaB is present and where it isn't (or any intermediate value as well). The LaB Mask typically has a relatively sharp transition to 0 at the edge of where the Material ends (assuming it's not present everywhere, in which case the Mask is a constant value of 1 ).

A **LaD** is composed of several parts. The first is the displacement itself, which is represented as the change in the surface point: DeltaP. As explained in the [OSL Shaders for RenderMan](https://dl.acm.org/doi/abs/10.1145/3532724.3535604)
    course, this is a much more efficient and useful displacement representation than the displaced point itself. The LaD Size (DeltaP magnitude) is another critical displacement-related value. It allows the LaDs to accumulate as they're layered over each other. The LaD Mask defines the displacement transition at the edge of the Material. A LaD Mask needs a "softer" transition than the LaB Mask, since rendered displacement does not respond well to severe discontinuities, and abrupt displacement transitions also aren't very realistic looking. A new **util_StepWidths** shading node has been created to allow the LaB Mask and LaD Mask to be generated from the same masking pattern, but with individually adjustable transition widths. When using a painted LaB Mask with a "hard" transition, a slightly blurred texture result can be used for the LaD Mask. Thickness and Accululation control how a LaD is layered over the underlying LaDs. Thickness controls how much of the LaD's displacement "covers over" the underlying displacements, removing them from the result. Accumulation controls how "built up" the displacement is relative to the underlying LaDs.

While the LaD is a single connection (an OSL struct), because the LaB contains a Lama Bxdf, and since the Lama system is closed-source, no nodes can be written that incorporate them, so the LaB requires two separate connections.

<a name="Examples"></a>
## Examples

I'll let these pictures do the talking before we get into the details of how it all works:

<a name="ThicknessandAccumulation"></a>
### Thickness and Accumulation

![CherrySyrupThin](https://github.com/LaikaStudios/LaSh/wiki/images/CherrySyrupThin.png)
![CherrySyrupThick](https://github.com/LaikaStudios/LaSh/wiki/images/CherrySyrupThick.png)

[Top](#Top)

<a name="BasicLayering"></a>
### Basic Layering

![GreenOverBlue](https://github.com/LaikaStudios/LaSh/wiki/images/GreenOverBlue.png)
![GreenOverGold](https://github.com/LaikaStudios/LaSh/wiki/images/GreenOverGold.png)

[Top](#Top)

<a name="EnableParameters"></a>
### Enable Parameters

![Disable43](https://github.com/LaikaStudios/LaSh/wiki/images/Disable43.png)

<a name="Mixing"></a>
### Mixing

![Mix0.0](https://github.com/LaikaStudios/LaSh/wiki/images/Mix0.0.png)
![Mix0.5](https://github.com/LaikaStudios/LaSh/wiki/images/Mix0.5.png)
![Mix1.0](https://github.com/LaikaStudios/LaSh/wiki/images/Mix1.0.png)

[Top](#Top)

<a name="RustingPaintedMetal"></a>
### Rusting Painted Metal

Here's a slightly more interesting example. Two LaSh Materials are used: *Paint* and *RustUnderPaint*. Here they are separately:

![BluePaint](https://github.com/LaikaStudios/LaSh/wiki/images/BluePaint.jpg)
![RustUnderPaint](https://github.com/LaikaStudios/LaSh/wiki/images/RustUnderPaint.jpg)

And here they are when used together. Note that the *RustUnderPaint* Material has a LaD Mask that's different than its LaB Mask: its LaD extends further than its LaB. This allows that Material to create the "bubbling paint" effect caused by rusting under the paint. Its displacement is also flatter in the visible rust area than it is in the LaD area extending outward from the visible rust. This is all part of and controlled by the self-contained *RustUnderPaint* Material.

![RustingPaintedMetal](https://github.com/LaikaStudios/LaSh/wiki/images/RustingPaintedMetal.jpg)
![RustingPaintedMetal](https://github.com/LaikaStudios/LaSh/wiki/images/RustingPaintedMetal.png)

[Top](#Top)

<a name="TheLaShBxdf"></a>
## The LaSh Bxdf (LaB)

The LaSh Bxdf is composed of any number of RenderMan [MaterialX Lama Bxdf](https://rmanwiki.pixar.com/display/REN24/MaterialX+Lama) responses combined in any desired way using the [Lama Layering](https://rmanwiki.pixar.com/display/REN24/MaterialX+Lama+Layering) nodes. The resulting **Bxdf** is combined with a **Mask** value to define where the response is to be used and where it isn't. Unless the Bxdf responses of adjoining LaBs are intended to be mixed, the Mask transition from 1 to 0 at its edge should be abrupt so the LaB's extent is well-defined and distinct from the material it's being applied to.

[Top](#Top)

<a name="TheLaShDisplacement"></a>
## The LaSh Displacement (LaD)

In order for materials to layer in a physically plausible way, the layer being applied must have some information about the existing surface displacement created by the layer(s) it is applied over. A physical substance, when applied thinly to another, will follow the surface irregularities that already exist on the surface. However, when applied thickly, the overlying substance will obliterate any surface irregularities that already exist, and replace them with its own. This characteristic of a LaD - how much it combines with or obliterates the existing surface displacement - is controlled by its **Thickness** parameter. When Thickness is 0, the layer's displacement is combined with the existing surface displacement. When Thickness is 1, the layer's displacement will obliterate any existing surface displacement.

Another characteristic of physical materials is that they can accumulate as one is applied over another, building up the surface as more layers are applied. This characteristic of a LaD is controlled by its **Accumulation** parameter. When Accumulation is 1, the layer's displacement is offset by an amount equal to the magnitude of the existing displacement, thereby increasing the buildup of material. When Accumulation is 0, the layer's displacement is applied directly to the existing surface displacement with no added offset. Note that Accumulation can also be negative, which can be used to account for a material that erodes the surface rather than adds to it (although this type of behavior would more appropriately be implemented directly into the material's displacement).

Then there is the LaD displacement itself. Rather than representing this as the displaced surface point, the LaD's displacement is represented as the change in the surface location, which is a vector value: **DeltaP**. This was the same displacement representation used in the [Laika Production Shading Library for RenderMan 20](https://github.com/LaikaStudios/shading-library/wiki/prman_20.Home) and in the [OSL Shaders for RenderMan](https://dl.acm.org/doi/abs/10.1145/3532724.3535604) Siggraph course. Delta representations of surface displacement or their related bumped shading normal representations &ndash; as described in [Surface Gradient–Based Bump Mapping Framework](http://jcgt.org/published/0009/03/04/) &ndash; have many advantages over using the displaced surface location itself, which is why this representation was chosen.

The **Size** of the displacement is the next quantity of a LaD. Size represents the magnitude of the LaD's displacement and is used in conjunction with Accumulation to produce the desired build-up of material as layers accumulate. Size is a general characteristic of any pattern variation. As described in the [Size](https://github.com/LaikaStudios/LaSh/wiki/Size) document, it is a measure of a pattern variation's volumetric extent, which can be visualized as its dominant wavelength when used as a pattern on a surface, and as its magnitude when used as a displacement. The LaD Size is used as the amount by which the surface is offset when a layer's Accumulation is set to 1.

And finally, there is the **Mask** value to control where the displacement is and how it transitions to where it isn't. As mentioned previously, the LaD Mask needs to have a more gradual or "softer" transition at the edge of a Material than does its LaB, since rendered displacement does not respond well to severe discontinuities, and abrupt displacement transitions between layers also aren't very realistic looking. The LaD Mask can also be used to create more complex interactions with other material layers, as in the [Rusting Painted Metal](#RustingPaintedMetal) example.

[Top](#Top)

## Katana Macros

These are all ShadingGroup macros that implement the various LaSh system components and functionalities.

### LashMaterial

The LashMaterial macro contains a simple but complete **LaM** network as a starting point for creating your own LaSh Material.

![LashMaterialContents.png](https://github.com/LaikaStudios/LaSh/wiki/images/LashMaterialContents.png)

[Top](#Top)

### LashMix

The LashMix macro linearly blends between two input LaMs: A and B.

![LashMixContents.png](https://github.com/LaikaStudios/LaSh/wiki/images/LashMixContents.png)

[Top](#Top)

### LashLayer

The LashLayer macro implements the core layering functionality for LaSh Materials. Note that the LaD Thickness parameter is also used as the Top Thickness value for the LamaLayer node. This worked well during testing. However, if production use proves this to be inadequate, a separate LaB Thickness parameter could be added to the LaB definition so the LaD and LaB Thicknesses can be controlled individually.

![LashLayerContents.png](https://github.com/LaikaStudios/LaSh/wiki/images/LashLayerContents.png)

[Top](#Top)

### LashLayers

The LashLayers macro simply cascades a number of LashLayer SG nodes to create a stacked set of layered LaSh Materials. Switch nodes are used to provide the Enable layer user parameter functionality. These simply connect or disconnect the associated layer based on its corresponding Enable parameter setting.

![LashLayersContents.png](https://github.com/LaikaStudios/LaSh/wiki/images/LashLayersContents.png)

[Top](#Top)

### LashSelect

The LashSelect macro selects one from a number of Bxdf + Displacement (LaD) inputs. Since this macro contains a **bxdf_Select** node, if a **LamaSurface** node is used anywhere in the shading network, that must come *before* LashSelect. This limitation is imposed by the lack of an open Lama system API.

![LashSelectContents.png](https://github.com/LaikaStudios/LaSh/wiki/images/LashSelectContents.png)

[Top](#Top)











