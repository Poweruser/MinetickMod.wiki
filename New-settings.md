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

