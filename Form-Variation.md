# Overview of Form Variations
The Fox Engine uses fv2 files to easily manipulate models while the game is running in a variety of ways. It can do so in five main ways:
1. Hide mesh groups
2. Show mesh groups
3. Swap a texture in a given material for another
4. Attach another model via bones (this means that the attached model will be rigged to the original model's skeleton.)
5. Attach another model to a connection point (this means that the attached model will be connected to the connection point and will be modified by it, and will not be rigged to the original model's skeleton.)

*Note: There can only be 256 of* each type *of Form Variation operation.*

*Note: There is an as-of-yet-unsupported section in the file (section 2) which appears to control automatic operation application based on gender, and the random application of a given operation in a list.*

# Preferences
FormVarations store names as hashes, and thus FoxKit needs to reference some dictionaries in order to attempt to unhash this data. FormVariation preferences can be configured in the menu accessed by clicking FoxKit > Preferences > Parts Builder > Form Variation.

# Importing a .fv2 file
.fv2 files are MGSV's binary Form Variation format, which can be easily imported and exported with FoxKit.

1. Drag and drop a .fv2 file into Unity. You've now imported the .fv2 as a Form Variation asset into your project.
2. To visualize the .fv2, select it in the asset manager.

# Creating a new mesh group operation

## Introduction
The Fox Engine's model format, `.fmdl`, divides the model up into sub-meshes which it then groups into named mesh groups. Mesh groups can be recognized by their prefix, `MESH_`.

## Designating a mesh group to be hidden
To order a certain mesh group to be hidden when the Form Variation is applied, simply create a new `Hidden Mesh Group` entry and enter the *name of the mesh group* you want to be hidden in the field that appears. Again, this name should start with `MESH_`.

## Designating a mesh group to be shown
To order a certain mesh group to be shown when the Form Variation is applied, simply create a new `Shown Mesh Group` entry and enter the *name of the mesh group* you want to be shown in the field that appears. Again, this name should start with `MESH_`.

# Creating a new texture swap operation

## Introduction
The Fox Engine also uses to swap textures that are currently during the game. This technique is used in a variety of places, for example, to allow one model to be used for all FOB swimsuits. The game simply uses a Form Variation to switch the skin and clothes textures out for new ones. Similarly, the technique is used in the fatigue camouflage system in order to allow the game to efficiently swap camp textures without having to change anything else.

## Designating a texture to be swapped.
To create a new texture swap operation, simply create a new `Texture Swap` entry and fill out the fields, for which three things are required. The first is the *name of the texture*, which goes in the `Texture File Name` field. The next two are a bit trickier, but still make intuitive sense. Fox Engine models can have many materials and there might be conflicts if a material isn't specified for the swapped texture. For this reason, a *material instance name* needs to be provided, and goes in the `Material Instance Name` field. Fox Engine materials often use three or more textures, and so if only a texture name is provided, how will the game know which "slot" the texture should go into? To avoid this potential issue, a *texture type name* is required, and goes in the `Texture Type Name` field. An example of a texture type is "Base_Tex_SRGB", which is the albedo texture type name.

*Note: material instance names are* not *the same as material type names, which will start with something that looks like `fox3DDC_`, `fox3DDF_`, or `fox3DFW_`, while material instance names will typically be entirely lowercase with no `fox3D...` prefixing the name.*

*Note: a full list of materials, including their respective material type names and utilized texture type names for standard model shaders in TPP can be found [here](https://github.com/TinManTex/mgsv-deminified-lua/blob/master/data1/shaders/dx11/GrModelShaders_dx11.lua), while a list of TPP-exclusive shaders can be found [here](https://github.com/TinManTex/mgsv-deminified-lua/blob/master/data1/shaders/dx11/TppShaders_dx11.lua).*

# Model attachments

## Introduction
The Fox Engine also used Form Variations to attach one model to the targeted model. One simple example is the MGO hat system; a Form Variation is used with a model attachment operation to attach the hat to the model. There are two ways a model can be attached to the target, the first being bones, which means that the attached model will be positioned at its position relative to the origin of the target's object space and will be skinned to the target's skeleton, thus deforming with it, and the second way is via a connection point. The attached model will be modified by the connection point it is attached to, and will not deform (move) with the target's skeleton. The model attachment operation can also apply some auxiliary (helper) files with the model itself, including a .frdv and .sim.

## Designating a model to be attached via bones.
To attach a model to the target via bones, only one parameter is necessary: *the name of the model to be attached*, and it goes in the `Model File Name` field, but a *frdv file name*, which goes in the `Frdv File Name` field, and/or a *sim file name*, which goes in the `Sim File Name` can, optionally, be used as well. If you do not want to use any of these optional fields, simply leave their fields blank.

## Designating a model to be attached via connection points.
To attach a model to the target via a connection point, two parameters are necessary: *the name of the connection point*, which goes in the `CNP Name` field, and *the name of the model to be attached*, which goes in the `Model File Name` field, but a *frdv file name*, which goes in the `Frdv File Name` field, and/or a *sim file name*, which goes in the `Sim File Name` field can, optionally, be used as well. Connection point names can be recognized by their prefix, `CNP_`. If you do not want to use any of these optional fields, simply leave them as blank strings.

# Exporting a Form Variation to a .fv2 file

Once you're finished making your Form Variation, the next step is make it usable in-game!

1. Select the Form Variation asset in the asset manager.
2. Click on the Export button in the editor.

Once that's done, you have your own .fv2 file! If there are any errors, please report them.

# Gotchas
There may be some importation failures when attempting to import soldier (both enemy and DD)-based fv2s, as the soldier system appears to rely on section 2 for the variation (the non-Form Variation kind!) of outfits.