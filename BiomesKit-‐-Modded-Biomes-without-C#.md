**BiomesKit** is a framework inside ReGrowth: Core created by [CosmicOdeum](https://github.com/CosmicOdeum) for the placement of biomes on the world map at worldgen without having to make a biomeWorker with C#. With BiomesKit, placement of a biome can be controlled with XML tags in the BiomeDef itself by using a simple modExtension. **It was integrated into ReGrowth: Core with 1.5.**

With BiomesKit as a dependency, you too can make your own biomes mod with minimal hassle! Features of BiomesKit includes but are not limited to:

* Spawning biomes based on factors like elevation, rainfall, hilliness and more!
* Restricting your biome to spawn only on specific vanilla biomes, or even biomes from other mods!
* Changing the hilliness of a tile to a specific level, or even randomizing it!
* Custom world map tile graphics for your biome!

BiomesKit works by adding tags in the BiomeDef through a modExtension. For example from [CosmicOdeum](https://github.com/CosmicOdeum) on how he did it on the tropical island for Biomes! once:

```xml
<modExtensions>
	<li Class="RegrowthCore.BiomesKitControl">
		<randomizeHilliness>True</randomizeHilliness>
		<usePerlin>True</usePerlin>
		<perlinCulling>0.5</perlinCulling>
		<allowOnWater>True</allowOnWater>
		<minTemperature>15</minTemperature>
		<minRainfall>600</minRainfall>
		<frequency>5</frequency>
		<materialPath>World/MapGraphics/TropicalIsland</materialPath>
		<materialLayer>3509</materialLayer>
	</li>
</modExtensions>
```

# Legacy Support

Any Biome using the old `"BiomesKit.BiomesKitControls"` modExtensions class will continue to work without any change needed. We will automatically replace your old class with our new one. The same applies to any old patch for the World Map Beautification Project, which was integrated into ReGrowth: Core as well.