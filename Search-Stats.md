## Search Statistics (Experimental)
This class provides insights into the performance and behavior of search operations within the database.
It is currently under active development and should not be considered a final source of truth.

`SearchStats searchStats = db.getSearchStats();`

The SearchStats record contains the following information:

1. `fileSeekHistogram()`: A map that records how many searches required a specific number of file seeks to find a key. The key of the map is the number of seeks, and the value is the count of searches that performed that many seeks. For example, a result of `{ 1: 5, 2: 3, 3: 2 }` means that 5 searches required one file seek, 3 searches required two, and 2 searches required three.
2. `successfulSearchCount()`: The total number of successful search operations that returned a value.
3. `unsuccessfulSearchCount()`: The total number of searches that did not find a value and returned null.
4. `totalSearches()`: The sum of successful and unsuccessful searches.
5. `totalValuesFromCache()`: The number of successful searches that were fulfilled from an in-memory cache, without requiring a file seek.