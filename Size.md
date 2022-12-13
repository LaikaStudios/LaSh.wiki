<a name="Top"></a>
# Size

**From [Merriam-Webster](https://www.merriam-webster.com/)**:

> [size](https://www.merriam-webster.com/dictionary/size) /s&#299;z/ **1a** : physical magnitude, extent, or bulk : relative or proportionate dimensions.

Much like [ACES](https://acescentral.com/) describes the relationship between rendered RGB values and the real world (or at least our perception of it), **Size** relates shaded variations to the 3d virtual world in which they exist.

Put succinctly, Size is the measure of a variation's extent.
This is best visualized as the variation's dominant or most significant wavelength when it's used to create patterns on a surface, and as its displacement magnitude when the variation is used to produce [surface displacement](https://en.wikipedia.org/wiki/Displacement_mapping).
While these have traditionally been controlled independently of each other, 
they are in fact both aspects of the same variation:
displacement is simply expressed perpendicularly to the surface rather than within the surface &mdash; or more accurately, *both* are expressed within the same *volume* of space.

Recognizing that shaded variations exist within a volume allows us to use a single Size parameter to specify both the variation's wavelength and its displacement magnitude simultaneously.
Using this type of Size control makes pattern adjustments siginificantly easier, quicker, less error prone, and more intuitive, while giving up no flexibility or control whatsoever.

## Table of Contents

1. [Usage](#usage)
    1. [Space Size](#space-size)
    1. [Pattern Size](#pattern-size)
    1. [Displacement Size](#displacement-size)
1. [Implementation](#implementation)
    1. [3d Computation](#3d-computation)
    1. [2d Computation](#2d-computation)
1. [Physical Size](#physical-size)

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
To get from Space Size to Pattern Size, the connected Space Size attribute (or the Size of the Space the pattern uses implicitly in the absence of a connection), is scaled according to the size of the variations the Pattern produces. 
This scaling is controlled primarily with the Pattern shader's Size parameter.

In cases where the Space Size and the Pattern Size are significantly different, as they typically are when using texture-based patterns, an additional Size Multiplier parameter is provided to ensure the proper scaling is easily obtained so the output pattern variations become relative to the rendered scene.

### Displacement Size

When a Pattern is used to produce surface displacement, its Size attribute value may not correspond exactly to the desired displacement.
As such, shading nodes that produce displacement all have a Magnitude parameter that scales the connected Pattern Size value, and its corresponding displacement, so the desired displacement amount is produced.
In this way, a large Size surface variation can produce small magnitude displacements, or a small Size variation can produce large spiky displacements, while both aspects of the shaded pattern are still controlled using a single Size parameter.

[Bumped shading normals](https://www.microsoft.com/en-us/research/wp-content/uploads/1978/01/p286-blinn.pdf), as well as [Surface Gradients](https://jcgt.org/published/0009/03/04/paper.pdf), are simply byproducts of displacement, so this same Magnitude adjustment applies equally to those shaded variation types.

[Top](#Top)

## Implementation

Size is the measure of a variation's extent.
As explained earlier, that extent exists within a volume of space.
As such, Size is defined as the [geometric mean](https://en.wikipedia.org/wiki/Geometric_mean) of that extent's volumetric dimensions.
This reduces the dimensionality of Size from three to one, so only a single float value is needed to contain it.
This also gives computations involving Size a much more predictable and intuitive behavior, since this definition of Size is immune from any anisotropic scaling or Cartesian transformation that may exist between the two spaces.

Also, since displacement is specified as a separate Magnitude scalar applied to Size, it creates its own relativistic Size value.
In this way, Size and displacement Magnitude effectively represent two individual measurements of variation extent, bxdf and displacement, while Size still controls and represents the overall shaded patterning scale.

### 3d Computation

Given that Size is the measure of the relative change in volume between two spaces, it's simple to compute it from the matrix transformation from one space to the other.
If **M***ab* is the matrix transformation from space *a* to space *b*, the Size of *b* relative to *a* is:

**Size** = |det( **M***ab* )|^(1/3)

The absolute value of the determinant is used because we're only interested in the change in volume between the spaces; any change in handedness is irrelevant, as are translations and rotations.
The cube root then results in the geometric mean of the volume's change in dimensions.

### 2d Computation

The method for computing 3d Size also works for 2d spaces, such as the texture mapping UV space. In this case, the Size value represents the ratio of areas, and so the cube root becomes a square root:

**Size** = |det( **M***ab* )|^(1/2)

Also, since we ignore translation and rotation, and if we assume there is no shear between the two spaces, it's often simpler to compute the Size ratio directly from the scale factors used to transform area *a* into area *b* using a simple 2d geometric mean:

**Size** = |( xs * ys )|^(1/2); where xs and ys are the scale factors for the x and y dimensions.

## Physical Size

While Size is used in the
[LaSh](https://github.com/LaikaStudios/LaSh/wiki/Home)
system to manage relative changes in scale and to contain a measure of a displacement's bulk for Displacement Accumulation, with some additional infrastructure Size can be used to represent absolute physical units. When this is done, shaded patterns correspond directly to the physical counterparts they are meant to reproduce.
This is how Size is implemented in Laika's production shading system.

[Top](#Top)





