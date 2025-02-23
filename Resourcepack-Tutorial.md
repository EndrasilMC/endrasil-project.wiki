# (Basic) Creating a Custom Weapon 2D Texture (1.21.1+)
To create your own texture, either 2D or 3D, requires you understand how Minecraft organizes its texture and resourcepack data. In this guide we will focus on the basics of applying a custom 2D texture over an item. In practice, this guide is applicable to not just weapons, but all items and creating your own custom resourcepack.

You can download an example resourcepack to follow along with the guide. 
[Endrasil MC Google Drive: example resourcepack.zip](https://drive.google.com/file/d/1GE0wFUyE0rC3x0oyfMDiBi5zomEMUmzw/view?usp=sharing)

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
The pack.png can support any 16x16, 32x32, 64x64 or higher resolution image.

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
Inside the minecraft folder will be two file folders, textures and models. Textures control the .png textures a model will use. models controls the .json that assign the correct texture png to an item and controls how the item is modeled (viewed in first-person left/right or third-person, by scale, rotation, and translated [x,y,z axis]).

You will also see the following files, `wooden_greataxe32x32.png` in the `assets\minecraft\textures\item` folder and the `wooden_axe.json` & `wooden_greataxe32x32.json` files in the `assets\minecraft\models\item` folders respectively. These two file paths will be the location for any of your textures and custom .json files.

## 4. assets\minecraft\textures\item\ (custom_model_texture).png
Here in `assets\minecraft\textures\item` you can store the .png or animiated.png files here. (animated.png and png.mcmeta will be covered in another guide). Make sure that the .png file is correctly named and has no spaces (you can use _ to space). Otherwise the the .json won't call the correct texture.

### (custom_model_texture).png
The (custom_model_texture).png can support any 16x16, 32x32, 64x64 or higher resolution image. It can also support an animated.png with a png.mcmeta file. I recommend looking at an animated resourcepack to understand how they work.

## 5. assets\minecraft\models\item\ (mc item).json and (custom_model_texture).json
Here in `assets\minecraft\models\item` you can store the .json files that modify your minecraft items to assign the correct .png to a `custom model data` value. Be careful to make sure that every texture has a unique `custom model data` otherwise there will be a texture conflict and it won't work. You will need the template mc item of which you are modifying and a unique .json for the actual item itself. Think of it as a general (mc item) and specific (custom texture) method of handling custom textures. The name of the mc item should follow minecraft's item id naming convention (wooden_axe, stick, acacia_boat, etc).

### (mc item).json
```
{
  "parent": "minecraft:item/handheld",
  "textures": {
    "layer0": "minecraft:item/wooden_axe"
  },
  "overrides": [
    {
      "predicate": {
        "custom_model_data": 33
      },
      "model": "minecraft:item/wooden_greataxe32x32"
    }
  ]
}
```
The value of `custom_model_data` predicates the `model` you want assigned.

### (custom_model_texture).json
```
{
  "parent": "minecraft:item/handheld",
  "textures": {
    "layer0": "minecraft:item/wooden_greataxe32x32"
  },
	"display": {
        "ground": {
            "rotation": [ 0, 0, 0 ],
            "translation": [ 0, 3, 0],
            "scale":[ 1, 1, 1 ]
        },
        "fixed": {
            "rotation": [ 0, 0, 0 ],
            "translation": [ 0, 0, 0],
            "scale":[ 1, 1, 1 ]
        },
        "thirdperson_righthand": {
            "rotation": [ 0, 270, 40 ],
            "translation": [ 0, 0, 2 ],
            "scale": [ 2.0, 2.0, 2.0 ]
        },
        "firstperson_righthand": {
            "rotation": [ 0, 270, 40 ],
            "translation": [ 0, 0, 2 ],
            "scale": [ 2.0, 2.0, 2.0 ]
        },
        "firstperson_lefthand": {
            "rotation": [ 0, 270, 40 ],
            "translation": [ 0, 0, 2 ],
            "scale": [ 2.0, 2.0, 2.0 ]
        }
    }
}
```
Quick overview
`textures` handles the layer of a texture. Make sure the `minecraft:item/(value)` matches the name of the custom model file.png you have made. Otherwise it won't work.

`parent` controls how the item behaves while held. `"minecraft:item/handheld"` like a tool, `"minecraft:item/generated"` like a generic item, or `"minecraft:block/cube_all"` like a block.

Perspective is controlled under `display` by `fixed`, `ground` `thirdperson_righthand`, `firstperson_right`, and `firstperson_lefthand` by values of `[ Z, X, Y ]` for `rotation`, `translation`, and `scale`. If you use blockbench, it will be easier to understand how these values effect your textures and models. Otherwise you can still manually modify these values and edit via any image editor (paint, paint.net, gimp, photoshop etc.)

![Blockbench example item for reference](https://i.imgur.com/3TMOeaj.png)