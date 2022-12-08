<a name="Top"></a>
# Size

**From [Merriam-Webster](https://www.merriam-webster.com/)**:
<div style="margin-left:30px;line-height:50%">
<b><a href="https://www.merriam-webster.com/dictionary/size">size</a></b> \s&imacr;z\  [noun (1)](https://www.merriam-webster.com/dictionary/noun)
<p>
**1 a** : physical magnitude, extent, or bulk : relative or proportionate dimensions.
</p>
</div>

Much like [ACES](https://acescentral.com/) describes the relationship between rendered RGB values and the real world (or at least our perception of it), **Size** relates shaded variations to the 3d virtual world in which they exist.

Put succinctly, Size is the measure of a variation's extent.
This is best visualized as the variation's dominant or most significant wavelength when it's used to create patterns on a surface, and as its displacement magnitude when the variation is used to produce [surface displacement](https://en.wikipedia.org/wiki/Displacement_mapping).
While these have traditionally been controlled independently of each other, 
they are in fact both aspects of the same variation:
displacement is simply expressed perpendicularly to the surface rather than within the surface &mdash; or more accurately, *both* are expressed within the same *volume* of space.

Recognizing that shaded variations exist within a volume allows us to use a single Size parameter to specify both the variation's wavelength and its displacement magnitude simultaneously.
Using this type of Size control makes pattern adjustments siginificantly easier, quicker, less error prone, and more intuitive, while giving up no flexibility or control whatsoever.

Shading nodes that produce displacement have an additional Magnitude control to scale the displacement as needed relative to the pattern's in-surface variation.
In this way, a large-sized surface variation can produce small magnitude displacements, or a small-sized variation can produce large spiky displacements, while both aspects of the shaded pattern are still controlled using a single Size parameter.

## Usage

Size is used both as the name of a control parameter and as an attribute of a Space, Pattern, or Displacement result.
When used as a control parameter, Size directly adjusts the scale of the generated variation: bigger Size, bigger result; smaller Size, smaller result.
When used as an attribute, Size contains the corresponding variation's extent.
In this way, shading nodes have an understanding of a connected variation's Size, and this information can be passed throughout a shading network to control its results wherever it's used.

### Space Size

All shaded patterns begin as a function of the **Space** used to generate them.
Typically, procedural patterns are based on a three-dimensional (3d) space.
Texture patterns are most often applied using a two-dimensional (2d) space.
Some spaces exist as pre-defined components of the scene, while others are unique to a specific object's surface.

For 3d patterns, the space most typically used is the one in which the object was originally defined: its "object" space.
However, even though object space might be used to form the basis of the shaded pattern, ultimately the space can be completely arbitrary.
It could be scaled, rotated, translated, or manipulated in any possible way prior to being used.
In other cases, the space may have nothing at all to do with the object, but is instead defined by an arbitrary coordinate system within the scene, or is based on the space in which the scene itself is defined.

For 2d patterns, such as those contained in textures, the 2d space most typically used is one created specifically for the object using a modeling or 3d painting application: its texture mapping "UVs".
An object's UV space is completely abstact and bears no relation whatsoever to the object's or the scene's physical measurements.

Whatever its origin, the **Size** of a Space is the measure of its transformed volume (or 2d area) relative to its initial, un-transformed state: a Space's Size is relative to its original basis space, which is defined to have a Size of 1. Only when a Space is transformed beyond its original state will its Size value change. Space transformations occur in shading nodes that are specifically designed to transform 2d or 3d Spaces.

### Pattern Size

**Pattern Size** relates the volume of a shaded pattern's variations to the rendered scene.
To get from Space Size to Pattern Size, the connected Space Size attribute (or the Size of the Space it uses implicitly in the absence of a connection), is scaled according to the size of the variations the Pattern produces. 
This scaling is controlled primarily with the Pattern shader's Size parameter.

In cases where the Space Size and the Pattern Size are significantly different, as they typically are when using texture-based patterns, an additional Size Multiplier parameter is provided to ensure the proper scaling is easily obtained so the output pattern variations become relative to the rendered scene.

### Displacement Size

When a Pattern is used to produce surface displacement, its raw Size attribute value may not correspond exactly to the desired displacement Size.
As such, shading nodes that produce displacement all have a Magnitude parameter that scales the connected Pattern Size value, and its corresponding displacement, so the desired displacement amount is produced.

[Bumped shading normals](https://www.microsoft.com/en-us/research/wp-content/uploads/1978/01/p286-blinn.pdf), as well as [Surface Gradients](https://jcgt.org/published/0009/03/04/paper.pdf), are simply byproducts of displacement, so this same Magnitude adjustment applies equally to those shaded variation types.

[Top](#Top)





