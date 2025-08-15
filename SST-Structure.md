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