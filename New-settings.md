This server mod offers a few new settings within the settings file of CraftBukkit: bukkit.yml
These are (with their default values):

    minetickmod:
      profiler-log-interval: 30
      profiler-write-log: false
      profiler-write-interval: 10
      orebfuscatedWorlds: []
      packetCompressionLevel: 7
      antixrayThreadPoolSize: -1
      packetBuilderThreadPoolSize: -1
      packetsPerTick: 1
      notGeneratingWorlds: []
      maxEntityLifeTime: 10
      entitiesWithLimitedLifeTime: []
      customOreRates: []
      maxChunkGenerationRates:
        DEFAULT: 0.5
        FLAT: 1.0
        LARGEBIOMES: 0.5
        AMPLIFIED: 0.5


In Detail:

`profiler-log-interval`      
Value type: Integer    
Defines the time interval in seconds over which an average of the measured tick durations will be calculated.

`profiler-write-log`     
Value type: Boolean    
Enable or disable the writing of profiler logs to the harddrive. The logs will be written to the subdirectory `.\Profiler\<MONTH.YEAR>\<DAY>\`. The format of the logs is very basic, it just serves my personal preference for creating diagrams from them in Excel.

`profiler-write-interval`    
Value type: Integer    
Defines the interval in minutes in which the profiler will write down measured data

`orebfuscatedWorlds`    
Value type: List of strings (world names)    
Enable antixray for a single world by adding the name of that world to this list. Disable antixray in that world by removing its name again. At runtime you can enable/disable antixray in worlds with the command `/antixray add|remove worldname`, but this command does not add the world to the list in the setting, add/remove names here manually

`packetCompressionLevel`    
Value type: Integer (between 1 and 9)    
Sets the compression rate for the algorithm (java.util.zip.Deflater) used during compression of chunk packets. 1 stands for lowest, but fast compression, 9 stands of highest, but slow compression

`antixrayThreadPoolSize`    
Value type: Integer (lower than 64)    
Sets the number of threads in the thread pool used for orebfuscating chunk data. Negative values stand for auto-select, which will set the pool size to the number of available cores determined by the Java JVM.

`packetBuilderThreadPoolSize`    
Value type: Integer (lower than 64)    
Sets the number of threads in the thread pool used for creating and compressing chunk data. Negative values stand for auto-select, which will set the pool size to the number of available cores determind by the Java JVM.

`packetsPerTick`     
Value type: Integer (between 1 and 20)     
Sets the number of chunk packets which will be created each tick (remember: 20 ticks each second) for each player (as long as the player got chunks left to be sent). Be careful here, setting it too high can easily cause cpu load spikes when players load many chunks at once (e.g. when teleporting). Anything above 2 packets per tick is purely for testing purposes.

`notGeneratingWorlds`      
Value type: List of Strings (world names)     
Deactivate generating of new chunks in a specific world, by adding its name to this list.

`maxEntityLifeTime`     
Value type: Integer       
Set the maximum life span in minutes of certain entities. The entities that shall be removed can be defined in the setting `entitiesWithLimitedLifeTime`. After the life span is exceeded the entity is deleted without dropping any loot.

`entitiesWithLimitedLifeTime`      
Value type: List of Strings (Bukkit entity type names)     
This list holds all the types of entities that shall be removed when such an entity's life span    
exceeds the maximum duration, that is set in `maxEntityLifeTime`.     
The names that you can set here are the ones defined in the Bukkit API: [EntityType.java](https://github.com/Bukkit/Bukkit/blob/master/src/main/java/org/bukkit/entity/EntityType.java). There are a few restrictions to this. Only sub-types of EntityLiving are checked for their life span.      
The following list of types are ignored and will not be removed when you set them: PLAYER, ENDER_DRAGON, WITHER    
**!! Warning, be very careful with this setting !!** When you use a npc-plugin that controls certain entities and adds new behaviour to them, like Citizens and Denizen, then DO NOT add those entity types to this list.

`customOreRates`     
Value type: List of Strings (block name and value pairs)     
This list defines custom spawn rates for ores in new generated overworld chunks, when using the default generator. The format of the list entries is: `block name:int value`      
Example of all adjustable ores with their default values:

        customOreRates:
        - coal_ore:16
        - iron_ore:8
        - gold_ore:8
        - redstone_ore:7
        - diamond_ore:7
        - lapis_ore:6
The higher the value, the larger the deposits are. The value and the amount of ore do not scale linear. For example, lowering the rate of diamond_ore from 7 to 4 gave us on average a reduction of 60%.

`maxChunkGenerationRates`               
Value type: Node list of key-value pairs (WorldType: rate)            
Here you can define the maximum rates at which chunk may be generated by the world type. Possible world types are: `DEFAULT` (the normal Overworld, Nether and End), `FLAT` (any flatland world), `LARGEBIOMES` (worlds that are generated with the option "large biomes") and `AMPLIFIED` (worlds that are generated with the option "amplified")            
The rates are decimal numbers which define how many chunks may be generated at most per world (of that certain type) within one server tick. A rate of 1.0 sets the limit to 1 chunk per tick per world of that type. Lower rates will skip tick for chunk generation. 0.5 will allow the generation of a chunk every 2nd tick on average. The individual chunks are still completely generated within one tick, with lower rates than 1.0 there are just ticks in between that do not generate, to give the server the time to catch up if it was overloaded.

