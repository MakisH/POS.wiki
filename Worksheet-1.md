# Worksheet 1

## Definitions

**Grind Time:**  Grind time gives the time it takes to update a single zone for one iteration of the tilmestep loop


**FOM:** is a quantity used to characterize the performance of a device relative to it's alternatives(Figure of merit)-->  best metric.  [LULESH documentation](https://asc.llnl.gov/CORAL-benchmarks/Summaries/LULESH_Summary_v1.pdf)

## Compiler flags
### Intel icc/icpc (v.15.0)
* -xHost: generate instructions for the highest instruction set and processor available on the compilation host machine. (It looks like it does the same with the '-march="native"' in our case.)

* -unroll: perform loop urnolling with the default heuristics.

* -ipo: enables interprocedural optimization between files, i.e. inline function expansion for calls to functions defined in separate files.

In total, we see around 17+24+8+49+19 = 117 optimization flags in 5 categories (Optimization, Code generation, Interprocedural Optimization (IPO), Advanced Optimizations, Profile Guided Optimization (PGO)).

Note: calling icc on a C++ code will invoke the icpc, as expected.

### GCC (v.4.9)
(add info)

### For both
* -w: Hide all the warnings.

* -I: Where to find the files to include. E.g. for "-I.", it uses the current directory. 

* -march="native": produce code for a specific CPU architecture. With march="native" produces code for the architecture of the current machine.

## Pragma definition lookup
### GCC

* \#pragma GCC optimize: The optimize attribute is used to specify that a function is to be compiled with different optimization options than specified on the command line. Arguments can either be numbers or strings. Numbers are assumed to be an optimization level. Strings that begin with O are assumed to be an optimization option, while other options are assumed to be used with a -f prefix. You can also use the ‘#pragma GCC optimize’ pragma to set the optimization options that affect more than one function.
This can be used for instance to have frequently-executed functions compiled with more aggressive optimization options that produce faster and larger code, while other functions can be compiled with less aggressive options. [Source1](https://gcc.gnu.org/onlinedocs/gcc/Common-Function-Attributes.html) [Source2](https://gcc.gnu.org/onlinedocs/gcc/Function-Specific-Option-Pragmas.html)

* \#pragma GCC ivdep:   With this pragma, the programmer asserts that there are no loop-carried dependencies which would prevent consecutive iterations of the following loop from executing concurrently with SIMD (single instruction multiple data) instructions. [Source](https://gcc.gnu.org/onlinedocs/gcc/Loop-Specific-Pragmas.html)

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

### Intel

[Source](https://software.intel.com/en-us/node/524491)
#### Vectorization
* \#pragma simd: Enforces vectorisazation of loops [More](https://software.intel.com/node/30ebc6a0-0a7d-4a1d-a2e8-50734e355643#30EBC6A0-0A7D-4A1D-A2E8-50734E355643)

* \#pragma ivdep: overrides potential dependencies, but the compiler still performs a dependency analysis, and will not vectorize if it finds a proven dependency that would affect results. [More](https://software.intel.com/en-us/node/524501#5E79B208-7CB0-466E-BCF2-2A1EF6544A76)

* \#pragma vector: The vector pragma indicates that the loop should be vectorized, if it is legal to do so, ignoring normal heuristic decisions about profitability. The vector pragma takes several argument keywords to specify the kind of loop vectorization required. These keywords are aligned, unaligned, always, temporal, and nontemporal. The compiler does not apply the vector pragma to nested loops, each nested loop needs a preceding pragma statement. Place the pragma before the loop control statement. [More](https://software.intel.com/en-us/node/524559)

[Differences between simd, ivdep and vector](http://stackoverflow.com/questions/21681300/diferences-between-pragmas-simd-and-ivdep-vector-always)

#### Inlining
* \#pragma inline: The inline pragma is a hint to the compiler that the user prefers that the calls in question be inlined, but expects the compiler not to inline them if its heuristics determine that the inlining would be overly aggressive and might slow down the compilation of the source code excessively, create too large of an executable, or degrade performance.

* \#pragma noinline: The noinline pragma indicates that the calls in question should not be inlined.

* \#pragma forceinline:  The forceinline pragma indicates that the calls in question should be inlined whenever the compiler is capable of doing so.

[More for inline / noinline / forceinline](https://software.intel.com/en-us/node/524498#58970A14-E2AE-4801-B8A1-2011A29E1A5F)

#### Unrolling / Unroll and jam
* \#pragma unroll:  The unroll[n] pragma tells the compiler how many times to unroll a counted loop.

* \#pragma nounroll: When unrolling a loop increases register pressure and code size it may be necessary to prevent unrolling of a loop. In such cases, use the nounroll pragma. The nounroll pragma instructs the compiler not to unroll a specified loop.

[More for unroll / nounroll](https://software.intel.com/en-us/node/524556)

* \#pragma unroll_and_jam:  The unroll_and_jam pragma partially unrolls one or more loops higher in the nest than the innermost loop and fuses/jams the resulting loops back together. This transformation allows more reuses in the loop. This pragma is not effective on innermost loops. Ensure that the immediately following loop is not the innermost loop after compiler-initiated interchanges are completed.
Specifying this pragma is a hint to the compiler that the unroll and jam sequence is legal and profitable. The compiler enables this transformation whenever possible. [More](https://software.intel.com/en-us/node/524557)

#### Other loop transformations
* \#pragma loop_count: The loop_count pragma specifies the minimum, maximum, or average number of iterations for a for loop. In addition, a list of commonly occurring values can be specified to help the compiler generate multiple versions and perform complete unrolling.
You can specify more than one pragma for a single loop; however, do not duplicate the pragma. [More](https://software.intel.com/en-us/node/524502#645E047B-BE1D-46DC-A80C-240A5C755CAA)

* \#pragma no fusion:  The nofusion pragma lets you fine tune your program on a loop-by-loop basis. This pragma should be placed immediately before the loop that should not be fused. [More](https://software.intel.com/en-us/node/524503)

* \#pragma distribute_point:  The distribute_point pragma is used to suggest to the compiler to split large loops into smaller ones; this is particularly useful in cases where optimizations like vectorization cannot take place due to excessive register usage.
The following rules apply to this pragma:
 * When the pragma is placed inside a loop, the compiler distributes the loop at that point. All loop-carried dependencies are ignored.
 * When inside the loop, pragmas cannot be placed within an if statement.
 * When the pragma is placed outside the loop, the compiler distributes the loop based on an internal heuristic. The compiler determines where to distribute the loops and observes data dependency. If the pragmas are placed inside the loop, the compiler supports multiple instances of the pragma.
[More](https://software.intel.com/en-us/node/524497)