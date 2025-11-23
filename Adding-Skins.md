# Getting Started
You can find the rig for Sonic [here](https://github.com/DS-GAMING-SE/Sonic/blob/master/SonicUnityProject/Assets/SonicAssets/Mesh/SonicModel21.fbx).


## Import Settings
When importing your skin into Unity. Be sure to import it at **0.14** scale and with convert units **off**

## Flying/Metal-Sonic Animations
If you want your skin to have flying animations instead of running, like the Metal Sonic skin does, that can be added to your skin with a tiny bit of coding. There is a method in the MetalSonicAnimation component that will give the flying animations to the skin of the given name token. Run this method at any point while your mod is loading
```cs
SonicTheHedgehog.Components.MetalSonicAnimation.AddSkin("YOUR_SKIN_NAME_TOKEN");
```

## Custom Super Form Model
Changing what a survivor/skin's super form looks like does require doing a bit of coding. If coding doesn't scare you away, you can find more information [here](https://github.com/DS-GAMING-SE/HedgehogUtils/wiki/Forms)