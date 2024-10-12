# How to create decals for use with Extra Assets Importer

* First you should read the original wiki by AlphaGaming7780 https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/Custom-Decals

## Files to create a decal

_BaseColorMap.png: You will need the image file, that will give the color and the transparency of the decal.
_MaskMap.png: This is used for the shine and metallic effect, you can avoid this file in many situations. Also parameters in the Json will dictate how the decal is affected by light. Is quite tricky, because is separated in channels. The GREEN channel dictates the Smoothness, the RED channel dictates the Metallicity, the BLUE channel should remain full black. The alpha channel is the opacity.
_NormalMap.png: This file create a tridimensional effect (not technically is called this way), and is used to generate small details in the decal. Most of decals wouldn't need this file.
decal.json: This file contains parameters to configure the decal, the size, the places where it it draw, etc.

## Json File
This file will allow you to configure the aspect of the decal. Here a basic json file:

`{
  "UiPriority": 5571,
  "Float": {
    "_Metallic": 0,
    "_Smoothness": 0,
    "colossal_DecalLayerMask": 7,
    "_NormalOpacity": 0.5,
    "_MetallicOpacity": 0
  },
  "Vector": {
    "colossal_MeshSize": {
      "x": 5,
      "y": 1,
      "z": 5,
      "w": 0
    }
  }
}`

## What does each parameter
UiPriority: Is the position in the in game menu. Every modder use an undefined number for it's decals, I use 87xxx, 88xxx, 89xxx for example.

"_Metallic": This value will dictate how metallic is your decal. Leave it 0.
"_Smoothness": This value will dictate how smooth is your decal. If you use 0, it will not shine, will be opaque. If you set to 1 it will reflect light.
"colossal_DecalLayerMask": This value will dictate where the decal will be shaded. On ground, on roads, on buildings, on props, on vehicles, etc.
"_MetallicOpacity": Set this value in 1 if you want that your decal be fully opaque and not be affected for anything under it.
"_NormalOpacity": Is the opacity of the normal, is to fine tune the _NormalMap