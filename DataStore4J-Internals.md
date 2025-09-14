## DataStore4J Internals
DataStore4J is inspired by LevelDB, utilizing a Log-Structured Merge-Tree (LSM Tree) design.
Below is an overview of its core components and their interactions.

### Write Ahead Log (WAL)
The database consists of SST files, which store key–value pairs in sorted order.

Since data is only flushed to disk when a threshold is reached, new key–value pairs are first stored in the MemTable (in-memory map).
To ensure durability, these pairs are written to a Write-Ahead Log (WAL). If the database crashes or shuts down,
the WAL File is read at startup to restore the MemTable.

WAL files are strictly opened using FileChannel and is always the first component to hit when `db.put` is called.

### Memtable
The Memtable is an in-memory data structure that holds key-value pairs that have not yet been flushed to disk.
It acts as the primary buffer for all incoming write operations. In DataStore4J, the `ConcurrentSkipListMap` is used as the Memtable.

Once the Memtable reaches a specific size threshold, it is marked as an immutable Memtable and a new, empty Memtable is created to handle incoming writes.
This allows the database to serve recent reads from the immutable Memtable.

When a read request arrives, the search always begins in the active Memtable. If the key is not found, the search falls back to the immutable Memtable before checking the SST files on disk.

### Static Sorted Table (SST)
SST files are the persistent, on-disk storage for the key-value pairs. As their name suggests, the key-value pairs within each file are sorted,
which allows for efficient data retrieval. Each SST file follows a specific [internal structure](https://github.com/theuntamed839/DataStore4J/wiki/SST-Structure) optimized for reads

SST files are named in a way that indicates their level and sequence number. For example,
a file might be named SST_7_123.sst, indicating it is at Level 7 and is the 123rd SST file created.

### Compaction
As MemTables are flushed to disk as SSTs, the data becomes fragmented and spread across multiple files containing duplicate keys and deleted entries (tombstones),
which can lead to redundant disk seeks.
Compaction addresses this by merging overlapping SSTs across levels, improving read performance and reclaiming disk space.

During compaction, the database reads multiple overlapping SST files from a given level (n) and the next level (n + 1). It then merges the data,
discards duplicate keys and deleted entries (marked by tombstones), and writes out a new set of highly compact SST files to level n + 1.
This process is performed in the background to avoid blocking active read and write operations.

Deleted and updated keys are not immediately removed from the database, they remain until they are part of a compaction process

For example:
If a key originally at Level 7 is deleted, a tombstone is inserted at Level 0. The old key persists
until the tombstone propagates through compactions back to Level 7, at this point the tombstone will instruct the database to discard the original key

Similarly, an update creates two versions of the same key until compaction resolves it.

This design makes DataStore4J less efficient for high-volume delete and update operations compared to databases that perform in-place updates.

### Search:
Search follows this sequence:
1. Current MemTable
2. Immutable MemTable
3. SST files from Level 0 → N and within each level from newest to oldest SST

To minimize disk I/O, DataStore4J uses:

* Key ranges to quickly determine which files could potentially contain the key.
* To further reduce unnecessary disk seeks, a Bloom filter check is performed on each candidate file.

Once a file is identified, a binary search is conducted on [cluster pointers](https://github.com/theuntamed839/DataStore4J/wiki/SST-Structure#end-section) to quickly narrow down the cluster where the key resides.
Checksums of the keys in that cluster are then retrieved and compared with the checksum of the key being searched.
If found, its exact key–value pair location is determined using the checksum index on the locations list.

This allows for the precise location of the key's data without loading the entire cluster into memory.

Caching optimizations:
1. By default, a 100MB cache stores recently retrieved key–value pairs for faster subsequent lookups.
2. checksums are cached with soft references, allowing the garbage collector to reclaim the memory if needed.

### Features & Design Notes
DataStore4J leverages memory-mapped files for efficient OS-level management of file I/O and uses FileChannel-based I/O for direct access to disk data.

In-memory execution support: By leveraging java.nio and libraries like [JIMFS](https://github.com/google/jimfs), DataStore4J can operate entirely in memory. For this, we need to disable the mmap usage with `opt.disallowUseOfMMap();`, its an experimental feature as of now.
This capability emerged as a byproduct of development and is particularly useful for testing.
