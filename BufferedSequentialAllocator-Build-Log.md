```console
+ cmake_build.py build
[220/1330] Linking CXX static library libbslscm.a
$BDE/groups/bsl/bsls/bsls_outputredirector.cpp:305:49: warning: result of comparison 'unsigned long' > 18446744073709551615 is always false [-Wtautological-type-limit-compare]
    if (static_cast<unsigned long>(incremented) >
        ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ^
1 warning generated.
[352/1330] Linking CXX static library libbsla.a
$BDE/groups/bsl/bsls/bsls_timeinterval.cpp:50:57: warning: arithmetic between floating-point type 'double' and enumeration type 'BloombergLP::bsls::TimeInterval::(anonymous enum at $BDE/groups/bsl/bsls/bsls_timeinterval.h:258:5)' [-Wenum-float-conversion]
             (static_cast<double>(d_seconds) - seconds) * k_NANOSECS_PER_SEC;
             ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ^ ~~~~~~~~~~~~~~~~~~
$BDE/groups/bsl/bsls/bsls_timeinterval.cpp:69:59: warning: arithmetic between floating-point type 'double' and enumeration type 'BloombergLP::bsls::TimeInterval::(anonymous enum at $BDE/groups/bsl/bsls/bsls_timeinterval.h:258:5)' [-Wenum-float-conversion]
               (seconds - static_cast<double>(d_seconds)) * k_NANOSECS_PER_SEC;
               ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ^ ~~~~~~~~~~~~~~~~~~
2 warnings generated.
[362/1330] Linking CXX static library libbsls.a
[466/1330] Linking CXX static library libbslmf.a
[467/1330] Linking CXX static library libbslh.a
[523/1330] Linking CXX static library libbslma.a
[566/1330] Linking CXX static library libbsltf.a
[590/1330] Linking C static library libinteldfp.a
[616/1330] Linking CXX static library libbslalg.a
$BDE/groups/bsl/bslx/bslx_testinstream.cpp:27:18: warning: unused variable 'k_SIZEOF_VERSION' [-Wunused-const-variable]
static const int k_SIZEOF_VERSION = Util::k_SIZEOF_INT8;   // size of version
                 ^
1 warning generated.
[818/1330] Linking CXX static library libbslstp.a
[826/1330] Linking CXX static library libbdlscm.a
$BDE/groups/bsl/bslmt/bslmt_turnstile.cpp:38:61: warning: arithmetic between enumeration type 'BloombergLP::(anonymous namespace)::(anonymous enum at $BDE/groups/bsl/bslmt/bslmt_turnstile.cpp:17:1)' and floating-point type 'double' [-Wenum-float-conversion]
    d_interval  = static_cast<Int64>(k_MICROSECS_PER_SECOND / rate);
                                     ~~~~~~~~~~~~~~~~~~~~~~ ^ ~~~~
1 warning generated.
[861/1330] Linking CXX static library libbdlf.a
[866/1330] Linking CXX static library libbslim.a
[868/1330] Linking CXX static library libbslstl.a
[869/1330] Linking CXX static library libbsl.a
[871/1330] Linking C static library libpcre2.a
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.cpp:2:
$BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h:8:2: error: "NO SHIM YET"
#error "NO SHIM YET"
 ^
$BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h:486:9: error: unknown type name 'ShimBufferedSequentialAllocator'; did you mean 'BufferedSequentialAllocator_REAL'?
typedef ShimBufferedSequentialAllocator BufferedSequentialAllocator;
        ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
        BufferedSequentialAllocator_REAL
$BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h:215:7: note: 'BufferedSequentialAllocator_REAL' declared here
class BufferedSequentialAllocator_REAL : public ManagedAllocator {
      ^
2 errors generated.
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_aligningallocator.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_aligningallocator.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_aligningallocator.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_aligningallocator.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_aligningallocator.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_aligningallocator.cpp:7:
$BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h:8:2: error: "NO SHIM YET"
#error "NO SHIM YET"
 ^
$BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h:486:9: error: unknown type name 'ShimBufferedSequentialAllocator'; did you mean 'BufferedSequentialAllocator_REAL'?
typedef ShimBufferedSequentialAllocator BufferedSequentialAllocator;
        ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
        BufferedSequentialAllocator_REAL
$BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h:215:7: note: 'BufferedSequentialAllocator_REAL' declared here
class BufferedSequentialAllocator_REAL : public ManagedAllocator {
      ^
2 errors generated.
ninja: build stopped: subcommand failed.
Error: Command '['cmake', '--build', '_build', '--']' returned non-zero exit status 1.
srun: error: medusa02: task 0: Exited with exit code 1
```