# bench_t
A benchmarking object. Represents the benchmark and holds data about it's sub-benchmarks and their methods. Used in all the benchmarking functions.
```c
typedef struct {...} bench_t
```


# bench_func_t
A pointer to one of the sub-benchmarking functions.

```c
typedef int (*bench_func_t)(void *data)
```
### Parameters:
- data - Additional data for the function to use while being executed.

### Returns:
- Returns 0 on success and a negative integer on failure.


# createBenchmark()
Create a new benchmark object.
```c
bench_t* createBenchmark(const char *title)
```
### Parameters:
- title - The title of the benchmark to display when benchmarking.

### Returns:
- A benchmark object that is needed for the rest of the benchmark functions.


# benchSub()
Register a new sub-benchmark with a specified benchmark.
```c
int benchSub(bench_t *bench, const char *name, void *data, bench_func_t init, bench_func_t benchmark, bench_func_t release)
```
### Parameters:
- bench - The benchmark to register the sub into.
- name - The name of the sub-benchmark to display after benchmarking.
- data - Additional data to pass around when initializing, benchmarking, and releasing. If none needed, can be NULL.
- init - An initialization function to call on the sub-benchmark's data BEFORE benchmarking. If no initialization is need, can be NULL.
- benchmark - The benchmark function to measure and display the time of.
- release - A function to realease the sub-benchmark's data's memory if any was allocated. If no releasing is need, can be NULL.

### Returns:
- Returns 0 on success or a negative number in case of a memory error.


# benchSub()
Register a new sub-benchmark with a specified benchmark.
```c
int benchRun(const bench_t *bench)
```
### Parameters:
- bench - The benchmark object to run.

### Returns:
- Returns 0 on success, or the return value of the first function that fails. In case of failure no further functions in the benchmark are run.


# benchRelease()
Releases all the memory of the benchmark.
```c
void benchRelease(bench_t *bench)
```
### Parameters:
- bench - The benchmark to release the memory of.

### Notes
- The data of the sub-benchmarks is not touched. Releasing it is the user's responsibility.
