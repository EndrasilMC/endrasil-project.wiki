# Creating a Custom Weapon Texture (1.21.1+)

## File Structure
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
## assets folder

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

The `34` in `"pack_format":` represents a 1.21.1+ resourcepacks. If its another value, the resourcepack may present with a red highlight in the resourcepack menu to inform the player that it is not compatible with the MC version they are using