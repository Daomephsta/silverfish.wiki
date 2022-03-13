This feature replaces the `toString()` implementations for certain vanilla classes to make them more consistent and informative.  
The implementations for registry objects (e.g. blocks, items) include the fully qualified class name and registry ID. If the object is unregistered `not yet registered` is used instead of the registry ID, and the hash code is included to make it easier to differentiate unregistered registry objects.

## Configuration
`toString()` improvements are configured by editing [silverfish.json](https://github.com/Daomephsta/silverfish/wiki/FAQ#where-is-silverfishjson)

* `improveToStrings` - Object
    * `enabled` - Boolean - Enables `toString()` improvements if `true`

**Example silverfish.json**  
Configuration of other features is required, but not included in this example
```json
{
    "improveToStrings": 
    {
        "enabled": true	
    }
}
```

## Affected Classes
* Activity
* Biome
* Block
* BlockEntityType
* BlockStateProviderType
* Carver
* ChunkStatus
* ConfiguredStructureFeature
* DimensionOptions
* DimensionType
* Enchantment
* EntityAttribute
* EntityType
* Feature
* FeatureSizeType
* Fluid
* FoliagePlacerType
* Item
* LootConditionType
* LootFunctionType
* LootNbtProviderType
* LootNumberProviderType
* LootPoolEntryType
* LootScoreProviderType
* MemoryModuleType
* NoiseParameters
* PaintingMotive
* ParticleType
* PointOfInterestType
* Potion
* Schedule
* ScreenHandlerType
* SensorType
* SoundEvent
* StatType
* StatusEffect
* StructureFeature
* StructurePool
* StructureProcessorList
* TreeDecoratorType
* TrunkPlacerType
* VillagerProfession
* VillagerType