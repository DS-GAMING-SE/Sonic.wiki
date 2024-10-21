# Getting Started
You can find the rig for Sonic [here](https://github.com/DS-GAMING-SE/Sonic/blob/master/SonicUnityProject/Assets/SonicAssets/Mesh/SonicModel18.fbx).


# Import Settings
When importing your skin into Unity. Be sure to import it at **0.14** scale and with convert units **off**

# Custom Super Form Model
This is how you add survivor-specific changes to your appearance when transforming into a form (i.e. Sonic turning gold and his quills spiking up). This can be made for any survivor and any form. This is done using the AddSkinForForm method in Forms.cs. The method takes three parameters: the name token of the skin, the RenderReplacements, and a ref of the FormDef.
## Render Replacements
The mesh and material for a form are stored in a struct called a RenderReplacement. These will replace a survivor's default mesh and default material in their CharacterModel's baseRendererInfos[0] when they transform. The mesh or material can be null if you don't want them to change when transforming.
## Example
Example of adding a new skin for the Super form.
```
SonicTheHedgehog.Modules.Forms.Forms.AddSkinForForm(
"DS_GAMING_EXAMPLE_SKIN_NAME_TOKEN", 
new RenderReplacements { material = yourMaterial, mesh = yourMesh }, 
ref Forms.superSonicDef);
```