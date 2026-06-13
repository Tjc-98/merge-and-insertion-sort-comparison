# Merge and Insertion Sort Comparison

A Java program that measures and compares the execution time of merge sort and insertion sort on integer arrays.

---

## About

Written in Java, this program benchmarks two classic sorting algorithms - merge sort and insertion sort - against arrays of varying sizes. Both implementations are based on the algorithms described in *Algorithms, 4th Edition* by Robert Sedgewick and Kevin Wayne. The program runs each sort multiple times and reports individual run times and an average, making it straightforward to observe how each algorithm scales with input size.

## Usage

When run, the program sorts randomly generated integer arrays using both algorithms and prints the time taken for each run (in milliseconds) along with the average across all runs.

Example output:

```
The time taken to finish (Merge sort): 42
The time taken to finish (Merge sort): 38
...
Average time taken (Merge sort): 40

The time taken to finish (Insertion sort): 1823
The time taken to finish (Insertion sort): 1791
...
Average time taken (Insertion sort): 1807
```

Three test modes are available in `Main.java`:

- `Test.testRandomArrays` - sorts randomly generated arrays (default)
- `Test.testBestCaseScenario` - sorts an already-sorted array (best case for insertion sort)
- `Test.testReadFromFile` - reads input from one of the provided `.txt` files

Uncomment the desired method call in `main()` to switch modes.

## Getting Started

### Prerequisites

- Java Development Kit (JDK) 21 or later

### Building

**Unix/macOS**
```bash
javac -d out src/se/kth/*.java
```

**Windows**
```cmd
javac -d out src\se\kth\*.java
```

### Running

**Unix/macOS**
```bash
java -cp out se.kth.Main
```

**Windows**
```cmd
java -cp out se.kth.Main
```

## Configuration

All parameters are set as constants at the top of `main()` in `Main.java`.

| Constant        | Default        | Description                                                  |
|-----------------|----------------|--------------------------------------------------------------|
| `arraySize`     | `200000`       | Number of elements in the array to sort                      |
| `maxIntegerSize`| `200000`       | Upper bound for randomly generated integers (inclusive)      |
| `tests`         | `10`           | Number of timed runs per algorithm                           |
| `file`          | `"input100000.txt"` | Input file to use when running `testReadFromFile`       |

Pre-generated input files (`input100000.txt` through `input1000000.txt`) are included in the project root and can be used directly with `testReadFromFile`.

## License

MIT - see [LICENSE](LICENSE)
