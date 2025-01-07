# Sonic
Sonic's body name is "SonicTheHedgehog". unfinished
# Assets
Assets.cs file in the mod contains all of the Sonic meshes, vfx prefabs, and the assetbundle itself with which you can load any other assets you need.
### Boost VFX
Assets.cs contains the CreateNewBoostFlash and CreateNewBoostAura methods that will create new boost vfx prefabs of the given size and color values.
# SkillDefs
All of Sonic's normal skillDefs can be found in the SonicSkillDefs class under the SonicTheHedgehog.Modules.Survivors namespace. If you are going to use these as a starting point for changed versions of the skill, be sure to use UnityEngine.Object.Instantiate(SonicSkillDefs.whateverOriginalSkillDef) so you make a copy of the skillDef and don't change the original