# Worksheet 1

## Definitions:

**Grind Time:**  Grind time gives the time it takes to update a single zone for one iteration of the tilmestep loop


**FOM:** is a quantity used to characterize the performance of a device relative to it's alternatives(Figure of merit)-->  best metric.  See:  https://asc.llnl.gov/CORAL-benchmarks/Summaries/LULESH_Summary_v1.pdf

## Pragma definition lookup

* #pragma GCC optimize: This pragma allows you to set global optimization options for functions defined later in the source file. One or more strings can be specified. Each function that is defined after this point is as if attribute((optimize("STRING"))) was specified for that function. The parenthesis around the options is optional. See Function Attributes, for more information about the optimize attribute and the attribute syntax.
* #pragma GCC ivdep:   With this pragma, the programmer asserts that there are no loop-carried dependencies which would prevent consecutive iterations of the following loop from executing concurrently with SIMD (single instruction multiple data) instructions.

For example, the compiler can only unconditionally vectorize the following loop with the pragma:

     void foo (int n, int *a, int *b, int *c)
     {
       int i, j;
     #pragma GCC ivdep
       for (i = 0; i < n; ++i)
         a[i] = b[i] + c[i];
     }
In this example, using the restrict qualifier had the same effect. In the following example, that would not be possible. Assume k < -m or k >= m. Only with the pragma, the compiler knows that it can unconditionally vectorize the following loop:

     void ignore_vec_dep (int *a, int k, int c, int m)
     {
     #pragma GCC ivdep
       for (int i = 0; i < m; i++)
         a[i] = a[i + k] * c;
     }
Second, investigate the purpose of the following #pragma directives in Intel’s documentation:

* #pragma sims: Enforces vectorisazation of loops 

* #pragma iviep: overrides potential dependencies, but the compiler still performs a dependency analysis, and will not vectorize if it finds a proven dependency that would affect results.

* #pragma loop_count
* #pragma vector
* #pragma inline
* #pragma noinline
* #pragma forceinline
* #pragma unroll
* #pragma nounroll
* #pragma unroll_and_jam
* #pragma nofusion
* #pragma distribute_point