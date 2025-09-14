## Database Configuration Options (Experimental)

1. `dbOptions.setKeyValueCacheSize()`: This option sets the maximum size for the in-memory key-value cache.
A larger cache can significantly speed up searches for frequently accessed keys by reducing the need for disk reads. The default value is 100MB.
2. `dbOptions.setClusterSize()`: This setting determines the number of key-value pairs stored together in a single cluster within an SST file. Default is 10
Which also means that 10% of keys are going to stay in memory, This value is inversely proportional to how many keys will stay in memory. 
For example if we set it to 20, then 5% of keys will stay in memory. If we set it to 5, then 20% of keys will stay in memory.
3. `dbOptions.setCompressionType()`: This option allows you to set the compression algorithm for SST files, default is LZ4. The available compression types are:
   1. `DBConstant.COMPRESSION_TYPE.LZ4`
   2. `DBConstant.COMPRESSION_TYPE.NONE`
   3. `DBConstant.COMPRESSION_TYPE.SNAPPY`
4. `dbOptions.setComparator()`: While not currently implemented, this option is designed to allow developers to set a custom comparator for keys in the future.
5. `dbOptions.disallowUseOfMMap()`: This option disables the usage of Memory Mapped Files and uses FileChannel instead to perform IO, with this mode the DB is compatible with FileSystems like [JIMFS](https://github.com/google/jimfs) which allows the whole database to be in memory, helpful for testing and simulation