# CPU Cache Simulator

How does sharing a cache between instructions and data change the number of misses? This Java simulator replays a memory-access trace against a configurable CPU cache. You can compare unified and split caches, vary the block size and associativity, and see how write policies affect traffic to main memory.

## Run an example

From the repository root, run the simulator with Java 11 or later. This example uses a 64-byte direct-mapped cache with 16-byte blocks, write-back, and write-allocate.

```sh
java src/CacheSimulator.java <<'EOF_TRACE'
16 - 0 - 1 - wb - wa
64
0 00
1 04
2 40
0 08
2 44
EOF_TRACE
```

The first two accesses read address `00` and write to `04`, both in the same block. The next access fetches an instruction at `40` (hexadecimal). In this unified cache, the instruction maps to the same set as the data and evicts the modified block. The final two accesses then each miss as the data and instruction blocks displace each other.

To compare layouts with the same total capacity, change the first line to `16 - 1 - 1 - wb - wa` and the second to `32 - 32`. Keep the five accesses unchanged.

| Result for this trace | Unified (64 bytes) | Split (32 bytes each) |
| --- | ---: | ---: |
| Data misses / accesses | 2 / 3 | 1 / 3 |
| Instruction misses / accesses | 2 / 2 | 1 / 2 |
| Words fetched from memory | 16 | 8 |
| Words written to memory | 4 | 4 |

With separate caches, the instruction and data blocks can both stay resident. Each cache misses on its first access and hits on later accesses to the same block. Both runs write four words back to memory. The unified cache does so on eviction, and the split cache does so when the simulator flushes dirty blocks at the end.

## Use your own trace

Save the configuration and accesses in a text file and run `java src/CacheSimulator.java < trace.txt`. The simulator reads until a blank line or the end of the file.

**Line 1** sets five fields separated by a space, a hyphen, and a space.

| Field, in order | Values |
| --- | --- |
| Block size | Bytes per block. Use a power of two of at least 4 bytes. |
| Layout | `0` for a unified cache or `1` for separate instruction and data caches. |
| Associativity | Number of blocks per set. Use `1` for direct-mapped or a higher value for set-associative. A full set evicts its least recently used block. |
| Write policy | `wb` for write-back or `wt` for write-through. |
| Write-miss policy | `wa` for write-allocate or `nw` for no-write-allocate. |

**Line 2** sets capacity in bytes. Enter one size for a unified cache. For a split cache, enter two equal sizes separated by ` - `, as in `32 - 32`. The current implementation uses the second value for both caches. Choose a capacity per cache such that `capacity / (block size × associativity)` is a whole power of two and gives at least two sets.

**Lines 3 onward** contain one access per line. Write an operation code, a single space, and a hexadecimal byte address without a `0x` prefix. The address parser accepts nonnegative values through `7fffffff`.

| Code | Operation |
| --- | --- |
| `0` | Read data |
| `1` | Write data |
| `2` | Fetch an instruction |

The report lists accesses, misses, miss and hit rates, and replacements separately for instructions and data. It also reports total memory traffic in four-byte words.
