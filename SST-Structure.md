The sst structure is divided into 3 sections
```
{
  "Header",
  "Middle Section",
  "End Section"
}
```
### Header.
The header section contains essential metadata necessary to understand the SST, including the components and libraries used in its creation.
Things like
1. Version of SST
2. Level
3. Checksum Type
4. Compression Type
5. Cluster Size
6. Is the shortest common prefix used
7. Number of Entries in SST
8. Bloom Filter position
9. First Pointer Position

Since the header size is fixed at 18 bytes, we can read it directly without checking its length.

### Middle Section.
The middle section is used to hold multiple clusters. Each cluster contains the following:
1. List of checksums of keys in cluster, size=NumberOfEntriesInCluster
2. List of locations of each KV block in cluster, size=NumberOfEntriesInCluster+1
3. Shortest Common Prefix
4. List of Compressed KV Block

### End Section.
The end section contains the following:
1. Bloom Filter
2. List of Pointers
3. End of file Marker

Each Pointer contains the position of the cluster start and the first key in the cluster.

### Cluster structure
```text
-------------------------------------
|1st Key checksum                   | All stored as long (8 bytes each)
|2nd Key checksum                   |
|...                                |
|nth Key checksum                   |
+++++++++++++++++++++++++++++++++++++
|Start file position of 1st KV-Pair | All stored as int (4 bytes each)
|Start file position of 2nd KV-Pair |
|...                                |
|Start file position of nth KV-Pair |
|End file position of last KV-Pair  |
+++++++++++++++++++++++++++++++++++++
|commonPrefix Length                | Stored as int (4 bytes)
+++++++++++++++++++++++++++++++++++++
|Compressed KV-Pair 1               | All has variable size.
|Compressed KV-Pair 2               |
|...                                |
|Compressed KV-Pair n               |
-------------------------------------
```
Since each key–value (KV) pair can vary in size, we need to know how much data to read for each entry.
To achieve this, we store the start file position of the nth KV pair along with the start file position of the (n+1)th KV pair.
This is why there are n+1 file positions for n KV pairs.

If the number of key-value pairs in a cluster is less then the specified size, we store dummy data for checksums and locations. This ensures that the size of these two fields remains fixed.

#### Structure of a KV Pair in Cluster
```text
-----------------------------------------
|Key length - common prefix length      | Int 
|Key (from common prefix onwards)       | n Bytes
|isTomeStone Marker                     | Byte
|Value length                           | Int
|Value                                  | n Bytes
-----------------------------------------
```
For deleted keys, only the key and the tombstone marker are stored — the value is omitted.