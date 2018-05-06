# Preferences
FormVarations store names as hashes, and thus FoxKit needs to reference some dictionaries in order to attempt to unhash this data. FormVariation preferences can be configured in the menu accessed by clicking FoxKit > Preferences > Parts Builder > Form Variation.

# Overview of Form Variations
The Fox Engine uses fv2 files to easily manipulate models during the game in a variety of ways. It can do so in five main ways:
1. Hide mesh groups
2. Show mesh groups
3. Swap a texture in a given material for another
4. Attach another model via bones (this means that the attached model will be rigged to the original model's skeleton.)
5. Attach another model to a connection point (this means that the attached model will be connected to the connection point and will be modified by it, and will not be rigged to the original model's skeleton.)

# Importing a .fv2 file
.frt files are MGSV's binary routeset format, which can be easily imported and exported with FoxKit.

1. Drag and drop a .fv2 file into Unity. You've now imported the .fv2 as a FormVariation asset into your project.
2. To visualize the .fv2, select it in the asset manager.

# Creating a new mesh group operation

## Introduction
Fox Engine's model format, .fmdl, divides the model up into sub-meshes which it then groups into named mesh groups. Mesh groups can be recognized by their prefix, `MESH_`.

## Designating a mesh group to be hidden
To order a certain mesh group to be hidden when the FormVariation is applied, simply create an new `Hidden Mesh Group` entry and enter the name of the mesh group you want to be hidden in the field that appears. Again, this name should start with `MESH_`.

## Designating a mesh group to be shown
To order a certain mesh group to be shown when the FormVariation is applied, simply create an new `Shown Mesh Group` entry and enter the name of the mesh group you want to be shown in the field that appears. Again, this name should start with `MESH_`.