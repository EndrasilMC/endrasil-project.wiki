# (Basic) Creating a Custom Weapon 2D Texture (1.21.1+)
To create your own texture, either 2D or 3D, requires you understand how Minecraft organizes its texture and resourcepack data. In this guide we will focus on the basics of applying a custom 2D texture over an item. In practice, this guide is applicable to not just weapons, but all items and creating your own custom resourcepack.

## 1. File Structure
All resourcespacks should follow this file structure convention. When working with Oraxen, ItemAdder, or custom item plugin, they will store their resources in the same way. Get familiar with this file structure and it'll help with troubleshooting or fixing broken textures and or resourcepacks.

```
(resourcepack name).zip
⊢pack.png
⊢pack.mcmeta
⨽assets
_⨽minecraft
__⨽textures
___⨽item
____⨽(custom_model_texture).png
__⨽models
___⨽item
____⨽(the mc item you are overriding, ex: wooden_axe).json
____⨽(custom_model_texture).json
```
## 2. assets folder

### pack.png
The pack.png can support any 16x16, 32x32, 64x64 or higher resolution image

### pack.mcmeta configuration
```
{
  "pack": {
    "pack_format": 34,
    "description": "Endrasil Example Resourcepack"
  }
}
```
The pack.mcmeta file is required in order to determine what the resourcepack is. You can copy the resourcepack from a vanilla default minecraft.jar (or from %appdata%) of the version you wish to use as a template for your own custom resourcepack. *WARNING* Older version may have some different configuration rules and are not covered in this guide.

The `34` in `"pack_format":` represents a 1.21.1+ resourcepacks. If its another value, the resourcepack may present with a red highlight in the resourcepack menu to inform the player that it is not compatible with the MC version they are using

## 3. minecraft folder
Inside the minecraft folder will be two file folders, textures and models. Textures control the .png textures a model will use. models controls the .json that assign the correct texture png to an item and controls how the item is modeled (scaled, view in first-person left/right or third-person, and translated [x,y,z axis]).

In the example `resourcepack.zip`, you may see `wooden_greataxe32x32.png` in the `assets\minecraft\textures\item` folder and the `wooden_axe.json` & `wooden_greataxe32x32.json` files in the `assets\minecraft\models\item` folders respectively.