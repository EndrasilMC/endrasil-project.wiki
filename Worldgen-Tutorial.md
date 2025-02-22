# Generating a World via Commands & Plugins

## Primary Method: TerraformGenerator
Required Plugins
1. TerraformGenerator
2. A World Generation Plugin: Preferably Multiverse-Core 
3. A World Prechunk Loader: Preferably Chunky

### First, Install Plugins
Let the plugins create their default ```config.yml```
Specifically we're looking for ```plugins/terraformgenerator/config.yml```

### Second, Configure TerraformGenerator Config.yml Generation Parameters
- [TerraformGeneration; FAQ, Configuration](https://github.com/Hex27/TerraformGenerator/wiki/FAQ#configuration)
#### Biome Size
To adjust how "wide" or big a biome is, modify the ```biomesection-bitshifts:``` ```(value)```. The biome size operates on a 2^X

"Q: How can I increase Biome size?

A: Increase biome.biomesection-bitshifts in config. By default (with a value of 7), one biome section is 128 (2 pow 7) blocks wide. You cannot increase this number by too much, the plugin tries to optimise generation based on section size. That means that there exists an upper bound based on how much memory the server has. I recommend that you only change this value by 1 or 2."

_TerraformGenerator Dev, Hex27_

### Biome Height


## Third, Run Multiverse World Generation Command
- [TerraformGenerator; Getting Started, Using a World Management plugin](https://github.com/Hex27/TerraformGenerator/wiki/Getting-Started#using-a-world-management-plugin)

Run the command ```/mvcreate (name of world) normal -g TerraformGenerator```