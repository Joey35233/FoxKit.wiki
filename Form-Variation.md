# Preferences
FormVarations store names as hashes, and thus FoxKit needs to reference some dictionaries in order to attempt to unhash this data. FormVariation preferences can be configured in the menu accessed by clicking FoxKit > Preferences > Parts Builder > Form Variation.

# Overview of Form Variations
The Fox Engine uses fv2 files to easily manipulate models during the game in a variety of ways. It can do so in five main ways:
1. Hide mesh groups
2. Show mesh groups
3. Swap a texture in a given material for another
4. Attach another model via bones (this means that the attached model will be rigged to the original model's skeleton.)
5. Attach another model to a connection point (this means that the attached model will be connected to the connection point and will be modified by it, and will not be rigged to the original model's skeleton.)