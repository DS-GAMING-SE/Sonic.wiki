# Getting Started
You can find the rig for Sonic [here](https://github.com/DS-GAMING-SE/Sonic/blob/master/SonicUnityProject/Assets/SonicAssets/Mesh/SonicModel18.fbx)

# Import Settings
When importing your skin into Unity. Be sure to import it at **0.14** scale and with convert units **off**

# Custom Super Form Model
## Render Replacements
The mesh and material for a form are stored in a struct called a RenderReplacement. The mesh or material can be null if you don't want them to change when transforming
## Example
Example of me adding a new skin for the Super form
```
SonicTheHedgehog.Modules.Forms.AddSkinForForm(
"DS_GAMING_EXAMPLE_SKIN_NAME_TOKEN", 
new RenderReplacements { material = yourMaterial, mesh = yourMesh }, 
ref Forms.superSonicDef);
```