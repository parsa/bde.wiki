```console
+ cmake_build.py --targets ball_recordstringformatter.t,balst_stacktraceutil.t,bdlma_aligningallocator.t,bdlma_bufferedsequentialallocator.t,bdlma_bufferedsequentialpool.t,bdlma_buffermanager.t,bdlma_localsequentialallocator.t,bdlma_sequentialallocator.t,bdlma_sequentialpool.t,bdlcc_sharedobjectpool.t,bdlma_concurrentmultipool.t,bdlma_concurrentpool.t,bdlma_concurrentpoolallocator.t,bslstl_simplepool.t,bslstl_treenodepool.t,bslstl_bidirectionalnodepool.t build --tests run --timeout=30 --keep-going
[1/250] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_factory.cpp.o
[2/250] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_managedallocator.cpp.o
[3/250] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp:2:
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.h:167:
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
[4/250] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.cpp.o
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
[5/250] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_infrequentdeleteblocklist.cpp.o
[6/250] Building CXX object CMakeFiles/bdlsta-obj.dir/groups/bdl/bdlsta/bdlsta_moment.cpp.o
[7/250] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_aligningallocator.cpp.o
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
[8/250] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_multipool.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_multipool.cpp:7:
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
[9/250] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_multipoolallocator.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_multipoolallocator.cpp:7:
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
[10/250] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_sequentialallocator.cpp.o
[11/250] Building CXX object CMakeFiles/bdlsta-obj.dir/groups/bdl/bdlsta/bdlsta_linefit.cpp.o
[12/250] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_guardingallocator.cpp.o
[13/250] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_memoryblockdescriptor.cpp.o
[14/250] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_sequentialpool.cpp.o
[15/250] Building CXX object CMakeFiles/bdlc-obj.dir/groups/bdl/bdlc/bdlc_packedintarrayutil.cpp.o
[16/250] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_pool.cpp.o
[17/250] Building CXX object CMakeFiles/bdls-obj.dir/groups/bdl/bdls/bdls_filesystemutil_unixplatform.cpp.o
[18/250] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_heapbypassallocator.cpp.o
[19/250] Building CXX object CMakeFiles/bdlc-obj.dir/groups/bdl/bdlc/bdlc_flathashtable_groupcontrol.cpp.o
[20/250] Building CXX object CMakeFiles/bdls-obj.dir/groups/bdl/bdls/bdls_memoryutil.cpp.o
[21/250] Building CXX object CMakeFiles/bdlc-obj.dir/groups/bdl/bdlc/bdlc_bitarray.cpp.o
[22/250] Building CXX object CMakeFiles/bdlbb-obj.dir/groups/bdl/bdlbb/bdlbb_pooledblobbufferfactory.cpp.o
[23/250] Building CXX object CMakeFiles/bdlbb-obj.dir/groups/bdl/bdlbb/bdlbb_simpleblobbufferfactory.cpp.o
[24/250] Building CXX object CMakeFiles/balxml-obj.dir/groups/bal/balxml/balxml_reader.cpp.o
[25/250] Building CXX object CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_datumdecoderoptions.cpp.o
[26/250] Building CXX object CMakeFiles/balb-obj.dir/groups/bal/balb/balb_filecleanerconfiguration.cpp.o
[27/250] Building CXX object CMakeFiles/bdls-obj.dir/groups/bdl/bdls/bdls_filesystemutil_transitionaluniximputil.cpp.o
[28/250] Building CXX object CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_datumencoderoptions.cpp.o
[29/250] Building CXX object CMakeFiles/bdlc-obj.dir/groups/bdl/bdlc/bdlc_flathashtable.cpp.o
[30/250] Building CXX object CMakeFiles/bdlc-obj.dir/groups/bdl/bdlc/bdlc_compactedarray.cpp.o
[31/250] Building CXX object CMakeFiles/bdlc-obj.dir/groups/bdl/bdlc/bdlc_queue.cpp.o
[32/250] Building CXX object CMakeFiles/bdlc-obj.dir/groups/bdl/bdlc/bdlc_hashtable.cpp.o
[33/250] Building CXX object CMakeFiles/balxml-obj.dir/groups/bal/balxml/balxml_base64parser.cpp.o
[34/250] Building CXX object CMakeFiles/balb-obj.dir/groups/bal/balb/balb_filecleanerutil.cpp.o
FAILED: CMakeFiles/balb-obj.dir/groups/bal/balb/balb_filecleanerutil.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bal/balscm -I$BDE/groups/bdl/bdlat -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlbb -I$BDE/groups/bdl/bdlc -I$BDE/groups/bdl/bdlcc -I$BDE/groups/bdl/bdld -I$BDE/groups/bdl/bdlde -I$BDE/groups/bdl/bdldfp -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlma -I$BDE/groups/bdl/bdlmt -I$BDE/groups/bdl/bdlpcre -I$BDE/groups/bdl/bdls -I$BDE/groups/bdl/bdlsb -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bdl/bdlsta -I$BDE/groups/bdl/bdlt -I$BDE/groups/bal/balb -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/balb-obj.dir/groups/bal/balb/balb_filecleanerutil.cpp.o -MF CMakeFiles/balb-obj.dir/groups/bal/balb/balb_filecleanerutil.cpp.o.d -o CMakeFiles/balb-obj.dir/groups/bal/balb/balb_filecleanerutil.cpp.o -c $BDE/groups/bal/balb/balb_filecleanerutil.cpp
In file included from $BDE/groups/bal/balb/balb_filecleanerutil.cpp:7:
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.h:167:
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
[35/250] Building CXX object CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_encodingstyle.cpp.o
[36/250] Building CXX object CMakeFiles/bdls-obj.dir/groups/bdl/bdls/bdls_filesystemutil_uniximputil.cpp.o
[37/250] Building CXX object CMakeFiles/bdlc-obj.dir/groups/bdl/bdlc/bdlc_indexclerk.cpp.o
[38/250] Building CXX object CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_decoderoptions.cpp.o
[39/250] Building CXX object CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_tokenizer.cpp.o
FAILED: CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_tokenizer.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bal/balscm -I$BDE/groups/bdl/bdlat -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlbb -I$BDE/groups/bdl/bdlc -I$BDE/groups/bdl/bdlcc -I$BDE/groups/bdl/bdld -I$BDE/groups/bdl/bdlde -I$BDE/groups/bdl/bdldfp -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlma -I$BDE/groups/bdl/bdlmt -I$BDE/groups/bdl/bdlpcre -I$BDE/groups/bdl/bdls -I$BDE/groups/bdl/bdlsb -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bdl/bdlsta -I$BDE/groups/bdl/bdlt -I$BDE/groups/bal/balb -I$BDE/groups/bal/balxml -I$BDE/groups/bal/baljsn -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_tokenizer.cpp.o -MF CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_tokenizer.cpp.o.d -o CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_tokenizer.cpp.o -c $BDE/groups/bal/baljsn/baljsn_tokenizer.cpp
In file included from $BDE/groups/bal/baljsn/baljsn_tokenizer.cpp:2:
In file included from $BDE/groups/bal/baljsn/baljsn_tokenizer.h:132:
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
[40/250] Building CXX object CMakeFiles/bdlc-obj.dir/groups/bdl/bdlc/bdlc_flathashmap.cpp.o
[41/250] Building CXX object CMakeFiles/bdls-obj.dir/groups/bdl/bdls/bdls_filedescriptorguard.cpp.o
[42/250] Building CXX object CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_encoderoptions.cpp.o
[43/250] Building CXX object CMakeFiles/bdls-obj.dir/groups/bdl/bdls/bdls_osutil.cpp.o
[44/250] Building CXX object CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_printutil.cpp.o
[45/250] Building CXX object CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_parserutil.cpp.o
FAILED: CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_parserutil.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bal/balscm -I$BDE/groups/bdl/bdlat -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlbb -I$BDE/groups/bdl/bdlc -I$BDE/groups/bdl/bdlcc -I$BDE/groups/bdl/bdld -I$BDE/groups/bdl/bdlde -I$BDE/groups/bdl/bdldfp -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlma -I$BDE/groups/bdl/bdlmt -I$BDE/groups/bdl/bdlpcre -I$BDE/groups/bdl/bdls -I$BDE/groups/bdl/bdlsb -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bdl/bdlsta -I$BDE/groups/bdl/bdlt -I$BDE/groups/bal/balb -I$BDE/groups/bal/balxml -I$BDE/groups/bal/baljsn -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_parserutil.cpp.o -MF CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_parserutil.cpp.o.d -o CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_parserutil.cpp.o -c $BDE/groups/bal/baljsn/baljsn_parserutil.cpp
In file included from $BDE/groups/bal/baljsn/baljsn_parserutil.cpp:7:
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
[46/250] Building CXX object CMakeFiles/bdls-obj.dir/groups/bdl/bdls/bdls_filesystemutil_windowsimputil.cpp.o
[47/250] Building CXX object CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_formatter.cpp.o
[48/250] Building CXX object CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_simpleformatter.cpp.o
[49/250] Building CXX object CMakeFiles/bdlc-obj.dir/groups/bdl/bdlc/bdlc_flathashset.cpp.o
[50/250] Building CXX object CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_decoder.cpp.o
FAILED: CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_decoder.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bal/balscm -I$BDE/groups/bdl/bdlat -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlbb -I$BDE/groups/bdl/bdlc -I$BDE/groups/bdl/bdlcc -I$BDE/groups/bdl/bdld -I$BDE/groups/bdl/bdlde -I$BDE/groups/bdl/bdldfp -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlma -I$BDE/groups/bdl/bdlmt -I$BDE/groups/bdl/bdlpcre -I$BDE/groups/bdl/bdls -I$BDE/groups/bdl/bdlsb -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bdl/bdlsta -I$BDE/groups/bdl/bdlt -I$BDE/groups/bal/balb -I$BDE/groups/bal/balxml -I$BDE/groups/bal/baljsn -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_decoder.cpp.o -MF CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_decoder.cpp.o.d -o CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_decoder.cpp.o -c $BDE/groups/bal/baljsn/baljsn_decoder.cpp
In file included from $BDE/groups/bal/baljsn/baljsn_decoder.cpp:2:
In file included from $BDE/groups/bal/baljsn/baljsn_decoder.h:147:
In file included from $BDE/groups/bal/baljsn/baljsn_tokenizer.h:132:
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
In file included from $BDE/groups/bal/baljsn/baljsn_decoder.cpp:2:
In file included from $BDE/groups/bal/baljsn/baljsn_decoder.h:161:
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.h:167:
$BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h:8:2: error: "NO SHIM YET"
#error "NO SHIM YET"
 ^
3 errors generated.
[51/250] Building CXX object CMakeFiles/bdls-obj.dir/groups/bdl/bdls/bdls_fdstreambuf.cpp.o
[52/250] Building CXX object CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_datumutil.cpp.o
FAILED: CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_datumutil.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bal/balscm -I$BDE/groups/bdl/bdlat -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlbb -I$BDE/groups/bdl/bdlc -I$BDE/groups/bdl/bdlcc -I$BDE/groups/bdl/bdld -I$BDE/groups/bdl/bdlde -I$BDE/groups/bdl/bdldfp -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlma -I$BDE/groups/bdl/bdlmt -I$BDE/groups/bdl/bdlpcre -I$BDE/groups/bdl/bdls -I$BDE/groups/bdl/bdlsb -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bdl/bdlsta -I$BDE/groups/bdl/bdlt -I$BDE/groups/bal/balb -I$BDE/groups/bal/balxml -I$BDE/groups/bal/baljsn -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_datumutil.cpp.o -MF CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_datumutil.cpp.o.d -o CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_datumutil.cpp.o -c $BDE/groups/bal/baljsn/baljsn_datumutil.cpp
In file included from $BDE/groups/bal/baljsn/baljsn_datumutil.cpp:9:
In file included from $BDE/groups/bal/baljsn/baljsn_tokenizer.h:132:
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
In file included from $BDE/groups/bal/baljsn/baljsn_datumutil.cpp:22:
$BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h:8:2: error: "NO SHIM YET"
#error "NO SHIM YET"
 ^
3 errors generated.
[53/250] Building CXX object CMakeFiles/balb-obj.dir/groups/bal/balb/balb_pipecontrolchannel.cpp.o
[54/250] Building CXX object CMakeFiles/bdls-obj.dir/groups/bdl/bdls/bdls_pathutil.cpp.o
[55/250] Building CXX object CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_encoder.cpp.o
[56/250] Building CXX object CMakeFiles/balb-obj.dir/groups/bal/balb/balb_controlmanager.cpp.o
[57/250] Building CXX object CMakeFiles/bdls-obj.dir/groups/bdl/bdls/bdls_pipeutil.cpp.o
[58/250] Building CXX object CMakeFiles/bdlcc-obj.dir/groups/bdl/bdlcc/bdlcc_deque.cpp.o
[59/250] Building CXX object CMakeFiles/bdlcc-obj.dir/groups/bdl/bdlcc/bdlcc_objectcatalog.cpp.o
[60/250] Building CXX object CMakeFiles/bdls-obj.dir/groups/bdl/bdls/bdls_testutil.cpp.o
[61/250] Building CXX object CMakeFiles/bdlcc-obj.dir/groups/bdl/bdlcc/bdlcc_boundedqueue.cpp.o
[62/250] Building CXX object CMakeFiles/bdls-obj.dir/groups/bdl/bdls/bdls_processutil.cpp.o
[63/250] Building CXX object CMakeFiles/bdlcc-obj.dir/groups/bdl/bdlcc/bdlcc_queue.cpp.o
[64/250] Building CXX object CMakeFiles/bdlcc-obj.dir/groups/bdl/bdlcc/bdlcc_singleconsumerqueue.cpp.o
[65/250] Building CXX object CMakeFiles/bdlc-obj.dir/groups/bdl/bdlc/bdlc_packedintarray.cpp.o
[66/250] Building CXX object CMakeFiles/bdlcc-obj.dir/groups/bdl/bdlcc/bdlcc_fixedqueue.cpp.o
[67/250] Building CXX object CMakeFiles/bdlcc-obj.dir/groups/bdl/bdlcc/bdlcc_singleproducersingleconsumerboundedqueue.cpp.o
[68/250] Building CXX object CMakeFiles/bdlcc-obj.dir/groups/bdl/bdlcc/bdlcc_multipriorityqueue.cpp.o
[69/250] Building CXX object CMakeFiles/bdlcc-obj.dir/groups/bdl/bdlcc/bdlcc_singleconsumerqueueimpl.cpp.o
[70/250] Building CXX object CMakeFiles/bdlcc-obj.dir/groups/bdl/bdlcc/bdlcc_singleproducerqueueimpl.cpp.o
[71/250] Building CXX object CMakeFiles/bdlcc-obj.dir/groups/bdl/bdlcc/bdlcc_singleproducerqueue.cpp.o
[72/250] Building CXX object CMakeFiles/bdldfp-obj.dir/groups/bdl/bdldfp/bdldfp_decimalplatform.cpp.o
[73/250] Building CXX object CMakeFiles/bdlcc-obj.dir/groups/bdl/bdlcc/bdlcc_timequeue.cpp.o
[74/250] Building CXX object CMakeFiles/bdlcc-obj.dir/groups/bdl/bdlcc/bdlcc_sharedobjectpool.cpp.o
[75/250] Building CXX object CMakeFiles/bdlcc-obj.dir/groups/bdl/bdlcc/bdlcc_fixedqueueindexmanager.cpp.o
[76/250] Building CXX object CMakeFiles/bdldfp-obj.dir/groups/bdl/bdldfp/bdldfp_decimalformatconfig.cpp.o
[77/250] Building CXX object CMakeFiles/bdlcc-obj.dir/groups/bdl/bdlcc/bdlcc_cache.cpp.o
[78/250] Building CXX object CMakeFiles/bdlcc-obj.dir/groups/bdl/bdlcc/bdlcc_skiplist.cpp.o
[79/250] Building CXX object CMakeFiles/bdlcc-obj.dir/groups/bdl/bdlcc/bdlcc_objectpool.cpp.o
[80/250] Building CXX object CMakeFiles/bdlcc-obj.dir/groups/bdl/bdlcc/bdlcc_stripedunorderedcontainerimpl.cpp.o
[81/250] Building CXX object CMakeFiles/balxml-obj.dir/groups/bal/balxml/balxml_elementattribute.cpp.o
[82/250] Building CXX object CMakeFiles/bdldfp-obj.dir/groups/bdl/bdldfp/bdldfp_uint128.cpp.o
[83/250] Building CXX object CMakeFiles/balscm-obj.dir/groups/bal/balscm/balscm_version.cpp.o
[84/250] Building CXX object CMakeFiles/bdlcc-obj.dir/groups/bdl/bdlcc/bdlcc_stripedunorderedmultimap.cpp.o
[85/250] Building CXX object CMakeFiles/balxml-obj.dir/groups/bal/balxml/balxml_errorinfo.cpp.o
[86/250] Building CXX object CMakeFiles/balscm-obj.dir/groups/bal/balscm/balscm_versiontag.cpp.o
[87/250] Linking CXX static library libbalscm.a
[88/250] Building CXX object CMakeFiles/bdls-obj.dir/groups/bdl/bdls/bdls_filesystemutil.cpp.o
[89/250] Building CXX object CMakeFiles/balb-obj.dir/groups/bal/balb/balb_performancemonitor.cpp.o
[90/250] Building CXX object CMakeFiles/bdlcc-obj.dir/groups/bdl/bdlcc/bdlcc_stripedunorderedmap.cpp.o
[91/250] Building CXX object CMakeFiles/balxml-obj.dir/groups/bal/balxml/balxml_decoderoptions.cpp.o
[92/250] Building CXX object CMakeFiles/balxml-obj.dir/groups/bal/balxml/balxml_encodingstyle.cpp.o
[93/250] Building CXX object CMakeFiles/bdldfp-obj.dir/groups/bdl/bdldfp/bdldfp_decimalstorage.cpp.o
[94/250] Building CXX object CMakeFiles/bdldfp-obj.dir/groups/bdl/bdldfp/bdldfp_intelimpwrapper.cpp.o
[95/250] Building CXX object CMakeFiles/balxml-obj.dir/groups/bal/balxml/balxml_util.cpp.o
[96/250] Building CXX object CMakeFiles/balxml-obj.dir/groups/bal/balxml/balxml_hexparser.cpp.o
[97/250] Building CXX object CMakeFiles/baljsn-obj.dir/groups/bal/baljsn/baljsn_encoder_testtypes.cpp.o
[98/250] Building CXX object CMakeFiles/balxml-obj.dir/groups/bal/balxml/balxml_validatingreader.cpp.o
[99/250] Building CXX object CMakeFiles/bdldfp-obj.dir/groups/bdl/bdldfp/bdldfp_decimalimputil_inteldfp.cpp.o
[100/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_calendarreverseiteratoradapter.cpp.o
[101/250] Building CXX object CMakeFiles/balxml-obj.dir/groups/bal/balxml/balxml_listparser.cpp.o
[102/250] Building CXX object CMakeFiles/balxml-obj.dir/groups/bal/balxml/balxml_namespaceregistry.cpp.o
[103/250] Building CXX object CMakeFiles/balxml-obj.dir/groups/bal/balxml/balxml_encoderoptions.cpp.o
[104/250] Building CXX object CMakeFiles/balxml-obj.dir/groups/bal/balxml/balxml_encoder.cpp.o
FAILED: CMakeFiles/balxml-obj.dir/groups/bal/balxml/balxml_encoder.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bal/balscm -I$BDE/groups/bdl/bdlat -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlbb -I$BDE/groups/bdl/bdlc -I$BDE/groups/bdl/bdlcc -I$BDE/groups/bdl/bdld -I$BDE/groups/bdl/bdlde -I$BDE/groups/bdl/bdldfp -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlma -I$BDE/groups/bdl/bdlmt -I$BDE/groups/bdl/bdlpcre -I$BDE/groups/bdl/bdls -I$BDE/groups/bdl/bdlsb -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bdl/bdlsta -I$BDE/groups/bdl/bdlt -I$BDE/groups/bal/balxml -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/balxml-obj.dir/groups/bal/balxml/balxml_encoder.cpp.o -MF CMakeFiles/balxml-obj.dir/groups/bal/balxml/balxml_encoder.cpp.o.d -o CMakeFiles/balxml-obj.dir/groups/bal/balxml/balxml_encoder.cpp.o -c $BDE/groups/bal/balxml/balxml_encoder.cpp
In file included from $BDE/groups/bal/balxml/balxml_encoder.cpp:10:
In file included from $BDE/groups/bal/balxml/balxml_encoder.h:130:
In file included from $BDE/groups/bal/balxml/balxml_formatter.h:204:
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
[105/250] Building CXX object CMakeFiles/balxml-obj.dir/groups/bal/balxml/balxml_prefixstack.cpp.o
[106/250] Building CXX object CMakeFiles/bdld-obj.dir/groups/bdl/bdld/bdld_datumbinaryref.cpp.o
[107/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_datetimeimputil.cpp.o
[108/250] Building CXX object CMakeFiles/bdld-obj.dir/groups/bdl/bdld/bdld_datumerror.cpp.o
[109/250] Building CXX object CMakeFiles/bdldfp-obj.dir/groups/bdl/bdldfp/bdldfp_decimalconvertutil_inteldfp.cpp.o
[110/250] Building CXX object CMakeFiles/balxml-obj.dir/groups/bal/balxml/balxml_formatter.cpp.o
FAILED: CMakeFiles/balxml-obj.dir/groups/bal/balxml/balxml_formatter.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bal/balscm -I$BDE/groups/bdl/bdlat -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlbb -I$BDE/groups/bdl/bdlc -I$BDE/groups/bdl/bdlcc -I$BDE/groups/bdl/bdld -I$BDE/groups/bdl/bdlde -I$BDE/groups/bdl/bdldfp -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlma -I$BDE/groups/bdl/bdlmt -I$BDE/groups/bdl/bdlpcre -I$BDE/groups/bdl/bdls -I$BDE/groups/bdl/bdlsb -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bdl/bdlsta -I$BDE/groups/bdl/bdlt -I$BDE/groups/bal/balxml -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/balxml-obj.dir/groups/bal/balxml/balxml_formatter.cpp.o -MF CMakeFiles/balxml-obj.dir/groups/bal/balxml/balxml_formatter.cpp.o.d -o CMakeFiles/balxml-obj.dir/groups/bal/balxml/balxml_formatter.cpp.o -c $BDE/groups/bal/balxml/balxml_formatter.cpp
In file included from $BDE/groups/bal/balxml/balxml_formatter.cpp:10:
In file included from $BDE/groups/bal/balxml/balxml_formatter.h:204:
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
[111/250] Building CXX object CMakeFiles/bdld-obj.dir/groups/bdl/bdld/bdld_datumudt.cpp.o
[112/250] Building CXX object CMakeFiles/bdlmt-obj.dir/groups/bdl/bdlmt/bdlmt_throttle.cpp.o
[113/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_datetimeintervalutil.cpp.o
[114/250] Building CXX object CMakeFiles/bdld-obj.dir/groups/bdl/bdld/bdld_datummaker.cpp.o
[115/250] Building CXX object CMakeFiles/bdld-obj.dir/groups/bdl/bdld/bdld_manageddatum.cpp.o
[116/250] Building CXX object CMakeFiles/bdld-obj.dir/groups/bdl/bdld/bdld_datumarraybuilder.cpp.o
[117/250] Building CXX object CMakeFiles/balxml-obj.dir/groups/bal/balxml/balxml_typesprintutil.cpp.o
[118/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_dateutil.cpp.o
[119/250] Building CXX object CMakeFiles/bdld-obj.dir/groups/bdl/bdld/bdld_datumintmapbuilder.cpp.o
[120/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_dayofweekutil.cpp.o
[121/250] Building CXX object CMakeFiles/bdldfp-obj.dir/groups/bdl/bdldfp/bdldfp_decimalconvertutil.cpp.o
[122/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_calendarloader.cpp.o
[123/250] Building CXX object CMakeFiles/bdldfp-obj.dir/groups/bdl/bdldfp/bdldfp_decimalimputil.cpp.o
[124/250] Building CXX object CMakeFiles/bdlmt-obj.dir/groups/bdl/bdlmt/bdlmt_signaler.cpp.o
[125/250] Building CXX object CMakeFiles/bdldfp-obj.dir/groups/bdl/bdldfp/bdldfp_decimalutil.cpp.o
[126/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_currenttime.cpp.o
[127/250] Building CXX object CMakeFiles/balxml-obj.dir/groups/bal/balxml/balxml_minireader.cpp.o
[128/250] Building CXX object CMakeFiles/bdld-obj.dir/groups/bdl/bdld/bdld_datummapbuilder.cpp.o
[129/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_calendar.cpp.o
[130/250] Building CXX object CMakeFiles/balxml-obj.dir/groups/bal/balxml/balxml_typesparserutil.cpp.o
[131/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_calendarutil.cpp.o
[132/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_date.cpp.o
[133/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_intervalconversionutil.cpp.o
[134/250] Building CXX object CMakeFiles/bdld-obj.dir/groups/bdl/bdld/bdld_datummapowningkeysbuilder.cpp.o
[135/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_serialdateimputil.cpp.o
[136/250] Building CXX object CMakeFiles/bdlmt-obj.dir/groups/bdl/bdlmt/bdlmt_threadmultiplexor.cpp.o
[137/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_timeunitratio.cpp.o
[138/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_datetime.cpp.o
[139/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_datetimeutil.cpp.o
[140/250] Building CXX object CMakeFiles/bdlat-obj.dir/groups/bdl/bdlat/bdlat_bdeatoverrides.cpp.o
[141/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_datetimetz.cpp.o
[142/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_dayofweek.cpp.o
[143/250] Building CXX object CMakeFiles/bdlmt-obj.dir/groups/bdl/bdlmt/bdlmt_fixedthreadpool.cpp.o
[144/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_epochutil.cpp.o
[145/250] Building CXX object CMakeFiles/bdlpcre-obj.dir/groups/bdl/bdlpcre/bdlpcre_regex.cpp.o
[146/250] Building CXX object CMakeFiles/balxml-obj.dir/groups/bal/balxml/balxml_decoder.cpp.o
[147/250] Building CXX object CMakeFiles/bdlat-obj.dir/groups/bdl/bdlat/bdlat_formattingmode.cpp.o
[148/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_datetimeinterval.cpp.o
[149/250] Building CXX object CMakeFiles/bdlmt-obj.dir/groups/bdl/bdlmt/bdlmt_threadpool.cpp.o
[150/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_dayofweekset.cpp.o
[151/250] Building CXX object CMakeFiles/bdlmt-obj.dir/groups/bdl/bdlmt/bdlmt_multiprioritythreadpool.cpp.o
[152/250] Building CXX object CMakeFiles/bdld-obj.dir/groups/bdl/bdld/bdld_datum.cpp.o
[153/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_posixdateimputil.cpp.o
[154/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_prolepticdateimputil.cpp.o
[155/250] Building CXX object CMakeFiles/bdlat-obj.dir/groups/bdl/bdlat/bdlat_attributeinfo.cpp.o
[156/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_datetz.cpp.o
[157/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_calendarcache.cpp.o
[158/250] Building CXX object CMakeFiles/bdlat-obj.dir/groups/bdl/bdlat/bdlat_enumeratorinfo.cpp.o
[159/250] Building CXX object CMakeFiles/bdldfp-obj.dir/groups/bdl/bdldfp/bdldfp_decimal.cpp.o
[160/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_monthofyear.cpp.o
[161/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_fixutilconfiguration.cpp.o
[162/250] Building CXX object CMakeFiles/bdlat-obj.dir/groups/bdl/bdlat/bdlat_selectioninfo.cpp.o
[163/250] Building CXX object CMakeFiles/bdlat-obj.dir/groups/bdl/bdlat/bdlat_arrayfunctions.cpp.o
[164/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_localtimeoffset.cpp.o
[165/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_iso8601utilconfiguration.cpp.o
[166/250] Building CXX object CMakeFiles/bdlat-obj.dir/groups/bdl/bdlat/bdlat_choicefunctions.cpp.o
[167/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_fixutil.cpp.o
[168/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_defaultcalendarcache.cpp.o
[169/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_timeutil.cpp.o
[170/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_time.cpp.o
[171/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_defaulttimetablecache.cpp.o
[172/250] Building CXX object CMakeFiles/bdlmt-obj.dir/groups/bdl/bdlmt/bdlmt_eventscheduler.cpp.o
[173/250] Building CXX object CMakeFiles/bdlat-obj.dir/groups/bdl/bdlat/bdlat_typetraits.cpp.o
[174/250] Building CXX object CMakeFiles/bdlat-obj.dir/groups/bdl/bdlat/bdlat_sequencefunctions.cpp.o
[175/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_iso8601util.cpp.o
[176/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_countingallocator.cpp.o
[177/250] Building CXX object CMakeFiles/bdlat-obj.dir/groups/bdl/bdlat/bdlat_arrayiterators.cpp.o
[178/250] Building CXX object CMakeFiles/bdlat-obj.dir/groups/bdl/bdlat/bdlat_enumfunctions.cpp.o
[179/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_timetableloader.cpp.o
[180/250] Building CXX object CMakeFiles/bdlmt-obj.dir/groups/bdl/bdlmt/bdlmt_multiqueuethreadpool.cpp.o
[181/250] Building CXX object CMakeFiles/bdlat-obj.dir/groups/bdl/bdlat/bdlat_customizedtypefunctions.cpp.o
[182/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_context.cpp.o
[183/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_timetz.cpp.o
[184/250] Building CXX object CMakeFiles/bdlat-obj.dir/groups/bdl/bdlat/bdlat_nullablevaluefunctions.cpp.o
[185/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_patternutil.cpp.o
[186/250] Building CXX object CMakeFiles/bdlat-obj.dir/groups/bdl/bdlat/bdlat_typecategory.cpp.o
[187/250] Building CXX object CMakeFiles/bdlat-obj.dir/groups/bdl/bdlat/bdlat_valuetypefunctions.cpp.o
[188/250] Building CXX object CMakeFiles/bdlat-obj.dir/groups/bdl/bdlat/bdlat_symbolicconverter.cpp.o
[189/250] Building CXX object CMakeFiles/bdlat-obj.dir/groups/bdl/bdlat/bdlat_typename.cpp.o
[190/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_attributecontainer.cpp.o
[191/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_loggermanagerdefaults.cpp.o
[192/250] Building CXX object CMakeFiles/bdlmt-obj.dir/groups/bdl/bdlmt/bdlmt_timereventscheduler.cpp.o
[193/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_timetablecache.cpp.o
[194/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_attribute.cpp.o
[195/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_attributecontainerlist.cpp.o
[196/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_category.cpp.o
[197/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_packedcalendar.cpp.o
[198/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_attributecollectorregistry.cpp.o
[199/250] Building CXX object CMakeFiles/bdlt-obj.dir/groups/bdl/bdlt/bdlt_timetable.cpp.o
[200/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_severity.cpp.o
[201/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_loggermanagerconfiguration.cpp.o
[202/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_recordbuffer.cpp.o
[203/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_logfilecleanerutil.cpp.o
[204/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_attributecontext.cpp.o
[205/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_transmission.cpp.o
[206/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_managedattribute.cpp.o
[207/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_administration.cpp.o
[208/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_filteringobserver.cpp.o
[209/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_defaultattributecontainer.cpp.o
[210/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_predicate.cpp.o
[211/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_observer.cpp.o
[212/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_predicateset.cpp.o
[213/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_categorymanager.cpp.o
[214/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_broadcastobserver.cpp.o
[215/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_thresholdaggregate.cpp.o
[216/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_recordattributes.cpp.o
[217/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_severityutil.cpp.o
[218/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_observeradapter.cpp.o
[219/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_rule.cpp.o
[220/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_logthrottle.cpp.o
[221/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_multiplexobserver.cpp.o
[222/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_log.cpp.o
[223/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_managedattributeset.cpp.o
[224/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_loggerfunctorpayloads.cpp.o
[225/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_record.cpp.o
[226/250] Building CXX object CMakeFiles/balb-obj.dir/groups/bal/balb/balb_testmessages.cpp.o
[227/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_userfieldtype.cpp.o
[228/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_scopedattributes.cpp.o
[229/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_fixedsizerecordbuffer.cpp.o
[230/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_fileobserver.cpp.o
[231/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_scopedattribute.cpp.o
[232/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_loggercategoryutil.cpp.o
[233/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_asyncfileobserver.cpp.o
[234/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_recordstringformatter.cpp.o
FAILED: CMakeFiles/ball-obj.dir/groups/bal/ball/ball_recordstringformatter.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bal/balscm -I$BDE/groups/bdl/bdlat -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlbb -I$BDE/groups/bdl/bdlc -I$BDE/groups/bdl/bdlcc -I$BDE/groups/bdl/bdld -I$BDE/groups/bdl/bdlde -I$BDE/groups/bdl/bdldfp -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlma -I$BDE/groups/bdl/bdlmt -I$BDE/groups/bdl/bdlpcre -I$BDE/groups/bdl/bdls -I$BDE/groups/bdl/bdlsb -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bdl/bdlsta -I$BDE/groups/bdl/bdlt -I$BDE/groups/bal/balb -I$BDE/groups/bal/balxml -I$BDE/groups/bal/baljsn -I$BDE/groups/bal/ball -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/ball-obj.dir/groups/bal/ball/ball_recordstringformatter.cpp.o -MF CMakeFiles/ball-obj.dir/groups/bal/ball/ball_recordstringformatter.cpp.o.d -o CMakeFiles/ball-obj.dir/groups/bal/ball/ball_recordstringformatter.cpp.o -c $BDE/groups/bal/ball/ball_recordstringformatter.cpp
In file included from $BDE/groups/bal/ball/ball_recordstringformatter.cpp:24:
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
[235/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_streamobserver.cpp.o
[236/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_ruleset.cpp.o
[237/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_userfieldvalue.cpp.o
[238/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_userfields.cpp.o
[239/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_fileobserver2.cpp.o
[240/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_testobserver.cpp.o
[241/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_recordjsonformatter.cpp.o
In file included from $BDE/groups/bal/ball/ball_recordjsonformatter.cpp:2:
$BDE/groups/bal/ball/ball_recordjsonformatter.h:546:9: warning: unused variable 'rc' [-Wunused-variable]
    int rc = setFormat(d_formatSpec);
        ^
$BDE/groups/bal/ball/ball_recordjsonformatter.h:573:13: warning: unused variable 'rc' [-Wunused-variable]
        int rc = setFormat(d_formatSpec);
            ^
$BDE/groups/bal/ball/ball_recordjsonformatter.h:592:17: warning: unused variable 'rc' [-Wunused-variable]
            int rc = setFormat(MoveUtil::access(rhs).d_formatSpec);
                ^
$BDE/groups/bal/ball/ball_recordjsonformatter.cpp:1303:50: warning: unused parameter 'v' [-Wunused-parameter]
int AttributesFormatter::parse(bdld::DatumMapRef v)
                                                 ^
$BDE/groups/bal/ball/ball_recordjsonformatter.cpp:1460:9: warning: unused variable 'rc' [-Wunused-variable]
    int rc = setFormat(k_DEFAULT_FORMAT_SPEC);
        ^
$BDE/groups/bal/ball/ball_recordjsonformatter.cpp:1499:13: warning: unused variable 'rc' [-Wunused-variable]
        int rc = setFormat(rhs.d_formatSpec);
            ^
6 warnings generated.
[242/250] Building CXX object CMakeFiles/ball-obj.dir/groups/bal/ball/ball_loggermanager.cpp.o
[243/250] Building CXX object CMakeFiles/ball_recordstringformatter.t.dir/groups/bal/ball/ball_recordstringformatter.t.cpp.o
$BDE/groups/bal/ball/ball_recordstringformatter.t.cpp:1817:19: warning: explicitly assigning value of variable of type 'Obj' (aka 'BloombergLP::ball::RecordStringFormatter') to itself [-Wself-assign-overloaded]
                u = u;
                ~ ^ ~
1 warning generated.
ninja: build stopped: cannot make progress due to previous errors.
[1/22] Building CXX object CMakeFiles/balst-obj.dir/groups/bal/balst/balst_objectfileformat.cpp.o
[2/22] Building CXX object CMakeFiles/balst-obj.dir/groups/bal/balst/balst_stacktraceresolverimpl_xcoff.cpp.o
[3/22] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.cpp.o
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
[4/22] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp:2:
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.h:167:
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
[5/22] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_aligningallocator.cpp.o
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
[6/22] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_multipoolallocator.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_multipoolallocator.cpp:7:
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
[7/22] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_multipool.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_multipool.cpp:7:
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
[8/22] Building CXX object CMakeFiles/balst-obj.dir/groups/bal/balst/balst_stacktraceresolverimpl_windows.cpp.o
[9/22] Building CXX object CMakeFiles/balst-obj.dir/groups/bal/balst/balst_stacktraceresolverimpl_dladdr.cpp.o
[10/22] Building CXX object CMakeFiles/balst-obj.dir/groups/bal/balst/balst_stacktraceresolver_dwarfreader.cpp.o
[11/22] Building CXX object CMakeFiles/balst-obj.dir/groups/bal/balst/balst_stacktraceprintutil.cpp.o
[12/22] Building CXX object CMakeFiles/balst-obj.dir/groups/bal/balst/balst_stacktraceresolver_filehelper.cpp.o
[13/22] Building CXX object CMakeFiles/balst-obj.dir/groups/bal/balst/balst_stacktraceframe.cpp.o
[14/22] Building CXX object CMakeFiles/balst-obj.dir/groups/bal/balst/balst_stacktrace.cpp.o
[15/22] Building CXX object CMakeFiles/balst-obj.dir/groups/bal/balst/balst_stacktraceutil.cpp.o
[16/22] Building CXX object CMakeFiles/balst-obj.dir/groups/bal/balst/balst_stacktraceresolverimpl_elf.cpp.o
[17/22] Building CXX object CMakeFiles/balst-obj.dir/groups/bal/balst/balst_stacktracetestallocator.cpp.o
[18/22] Linking CXX static library libbalst.a
[19/22] Building CXX object CMakeFiles/balst_stacktraceutil.t.dir/groups/bal/balst/balst_stacktraceutil.t.cpp.o
$BDE/groups/bal/balst/balst_stacktraceutil.t.cpp:478:31: warning: use of logical '&&' with constant operand [-Wconstant-logical-operand]
        else if (FORMAT_XCOFF && DEBUG_ON) {
                              ^  ~~~~~~~~
$BDE/groups/bal/balst/balst_stacktraceutil.t.cpp:478:31: note: use '&' for a bitwise operation
        else if (FORMAT_XCOFF && DEBUG_ON) {
                              ^~
                              &
$BDE/groups/bal/balst/balst_stacktraceutil.t.cpp:478:31: note: remove constant to silence this warning
        else if (FORMAT_XCOFF && DEBUG_ON) {
                             ~^~~~~~~~~~~
1 warning generated.
ninja: build stopped: cannot make progress due to previous errors.
[1/9] Linking CXX static library libbdlb.a
[2/9] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp:2:
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.h:167:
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
[3/9] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.cpp.o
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
[4/9] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_aligningallocator.cpp.o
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
[5/9] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_multipoolallocator.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_multipoolallocator.cpp:7:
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
[6/9] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_multipool.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_multipool.cpp:7:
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
[7/9] Building CXX object CMakeFiles/bdlma_aligningallocator.t.dir/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp.o
FAILED: CMakeFiles/bdlma_aligningallocator.t.dir/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlma -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma_aligningallocator.t.dir/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp.o -MF CMakeFiles/bdlma_aligningallocator.t.dir/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp.o.d -o CMakeFiles/bdlma_aligningallocator.t.dir/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp:5:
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
ninja: build stopped: cannot make progress due to previous errors.
[1/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp:2:
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.h:167:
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
[2/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.cpp.o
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
[3/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_aligningallocator.cpp.o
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
[4/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_multipoolallocator.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_multipoolallocator.cpp:7:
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
[5/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_multipool.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_multipool.cpp:7:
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
[6/8] Building CXX object CMakeFiles/bdlma_bufferedsequentialallocator.t.dir/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp.o
FAILED: CMakeFiles/bdlma_bufferedsequentialallocator.t.dir/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlma -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma_bufferedsequentialallocator.t.dir/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp.o -MF CMakeFiles/bdlma_bufferedsequentialallocator.t.dir/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp.o.d -o CMakeFiles/bdlma_bufferedsequentialallocator.t.dir/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp:2:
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
ninja: build stopped: cannot make progress due to previous errors.
[1/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp:2:
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.h:167:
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
[2/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.cpp.o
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
[3/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_multipoolallocator.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_multipoolallocator.cpp:7:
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
[4/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_aligningallocator.cpp.o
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
[5/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_multipool.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_multipool.cpp:7:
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
[6/8] Building CXX object CMakeFiles/bdlma_bufferedsequentialpool.t.dir/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp.o
ninja: build stopped: cannot make progress due to previous errors.
[1/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.cpp.o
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
[2/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp:2:
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.h:167:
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
[3/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_aligningallocator.cpp.o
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
[4/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_multipoolallocator.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_multipoolallocator.cpp:7:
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
[5/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_multipool.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_multipool.cpp:7:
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
[6/8] Building CXX object CMakeFiles/bdlma_buffermanager.t.dir/groups/bdl/bdlma/bdlma_buffermanager.t.cpp.o
ninja: build stopped: cannot make progress due to previous errors.
[1/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp:2:
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.h:167:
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
[2/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.cpp.o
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
[3/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_multipoolallocator.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_multipoolallocator.cpp:7:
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
[4/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_aligningallocator.cpp.o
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
[5/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_multipool.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_multipool.cpp:7:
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
[6/8] Building CXX object CMakeFiles/bdlma_localsequentialallocator.t.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp.o
FAILED: CMakeFiles/bdlma_localsequentialallocator.t.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlma -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma_localsequentialallocator.t.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp.o -MF CMakeFiles/bdlma_localsequentialallocator.t.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp.o.d -o CMakeFiles/bdlma_localsequentialallocator.t.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp:2:
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.h:167:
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
ninja: build stopped: cannot make progress due to previous errors.
[1/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp:2:
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.h:167:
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
[2/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.cpp.o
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
[3/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_aligningallocator.cpp.o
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
[4/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_multipoolallocator.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_multipoolallocator.cpp:7:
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
[5/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_multipool.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_multipool.cpp:7:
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
[6/8] Building CXX object CMakeFiles/bdlma_sequentialallocator.t.dir/groups/bdl/bdlma/bdlma_sequentialallocator.t.cpp.o
ninja: build stopped: cannot make progress due to previous errors.
[1/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp:2:
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.h:167:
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
[2/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.cpp.o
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
[3/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_aligningallocator.cpp.o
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
[4/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_multipool.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_multipool.cpp:7:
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
[5/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_multipoolallocator.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_multipoolallocator.cpp:7:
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
[6/8] Building CXX object CMakeFiles/bdlma_sequentialpool.t.dir/groups/bdl/bdlma/bdlma_sequentialpool.t.cpp.o
ninja: build stopped: cannot make progress due to previous errors.
[1/12] Linking CXX static library libbdlc.a
[2/12] Linking CXX static library libbdlsb.a
[3/12] Linking CXX static library libbdlcc.a
[4/12] Linking CXX static library libbdlt.a
[5/12] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.cpp.o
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
[6/12] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp:2:
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.h:167:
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
[7/12] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_multipoolallocator.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_multipoolallocator.cpp:7:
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
[8/12] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_aligningallocator.cpp.o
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
[9/12] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_multipool.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_multipool.cpp:7:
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
[10/12] Building CXX object CMakeFiles/bdlcc_sharedobjectpool.t.dir/groups/bdl/bdlcc/bdlcc_sharedobjectpool.t.cpp.o
$BDE/groups/bdl/bdlcc/bdlcc_sharedobjectpool.t.cpp:641:58: warning: arithmetic on a null pointer treated as a cast from integer to pointer is a GNU extension [-Wnull-pointer-arithmetic]
                                  static_cast<char *>(0) + i);
                                  ~~~~~~~~~~~~~~~~~~~~~~ ^
1 warning generated.
ninja: build stopped: cannot make progress due to previous errors.
[1/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.cpp.o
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
[2/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp:2:
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.h:167:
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
[3/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_aligningallocator.cpp.o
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
[4/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_multipoolallocator.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_multipoolallocator.cpp:7:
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
[5/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_multipool.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_multipool.cpp:7:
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
[6/8] Building CXX object CMakeFiles/bdlma_concurrentmultipool.t.dir/groups/bdl/bdlma/bdlma_concurrentmultipool.t.cpp.o
FAILED: CMakeFiles/bdlma_concurrentmultipool.t.dir/groups/bdl/bdlma/bdlma_concurrentmultipool.t.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlma -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma_concurrentmultipool.t.dir/groups/bdl/bdlma/bdlma_concurrentmultipool.t.cpp.o -MF CMakeFiles/bdlma_concurrentmultipool.t.dir/groups/bdl/bdlma/bdlma_concurrentmultipool.t.cpp.o.d -o CMakeFiles/bdlma_concurrentmultipool.t.dir/groups/bdl/bdlma/bdlma_concurrentmultipool.t.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_concurrentmultipool.t.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentmultipool.t.cpp:17:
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
$BDE/groups/bdl/bdlma/bdlma_concurrentmultipool.t.cpp:193:17: warning: cast from 'char *' to 'Header *' increases required alignment from 1 to 16 [-Wcast-align]
    Header *h = (Header *)address - 1;
                ^~~~~~~~~~~~~~~~~
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentmultipool.t.cpp:10:
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentmultipool.h:460:
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentallocatoradapter.h:228:
In file included from $BDE/groups/bsl/bslma/bslma_allocator.h:370:
$BDE/groups/bsl/bslma/bslma_deleterhelper.h:168:9: warning: destructor called on 'my_Message' that is abstract but has non-virtual destructor [-Wdelete-abstract-non-virtual-dtor]
        object->~TYPE();
        ^
$BDE/groups/bdl/bdlma/bdlma_concurrentmultipool.h:738:27: note: in instantiation of function template specialization 'BloombergLP::bslma::DeleterHelper::deleteObject<my_Message, BloombergLP::bdlma::ConcurrentMultipool>' requested here
    bslma::DeleterHelper::deleteObject(object, this);
                          ^
$BDE/groups/bdl/bdlma/bdlma_concurrentmultipool.t.cpp:502:21: note: in instantiation of function template specialization 'BloombergLP::bdlma::ConcurrentMultipool::deleteObject<my_Message>' requested here
        d_multipool.deleteObject(message);
                    ^
$BDE/groups/bsl/bslma/bslma_deleterhelper.h:168:18: note: qualify call to silence this warning
        object->~TYPE();
                 ^
                 my_Message::
2 warnings and 2 errors generated.
ninja: build stopped: cannot make progress due to previous errors.
[1/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp:2:
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.h:167:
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
[2/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_aligningallocator.cpp.o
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
[3/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.cpp.o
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
[4/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_multipoolallocator.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_multipoolallocator.cpp:7:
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
[5/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_multipool.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_multipool.cpp:7:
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
[6/8] Building CXX object CMakeFiles/bdlma_concurrentpool.t.dir/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp.o
$BDE/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp:552:9: warning: private field 'x' is not used [-Wunused-private-field]
    int x;
        ^
$BDE/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp:559:9: warning: private field 'x' is not used [-Wunused-private-field]
    int x;
        ^
$BDE/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp:566:9: warning: private field 'x' is not used [-Wunused-private-field]
    int x;
        ^
$BDE/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp:573:9: warning: private field 'x' is not used [-Wunused-private-field]
    int x;
        ^
4 warnings generated.
ninja: build stopped: cannot make progress due to previous errors.
[1/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp:2:
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.h:167:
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
[2/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.cpp.o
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
[3/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_aligningallocator.cpp.o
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
[4/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipoolallocator.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_multipoolallocator.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_multipoolallocator.cpp:7:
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
[5/8] Building CXX object CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o
FAILED: CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I$BDE/groups/bdl/bdlscm -I$BDE/groups/bsl/bsl+bslhdrs -I$BDE/groups/bsl/bsla -I$BDE/groups/bsl/bslalg -I$BDE/groups/bsl/bsldoc -I$BDE/groups/bsl/bslfwd -I$BDE/groups/bsl/bslh -I$BDE/groups/bsl/bslim -I$BDE/groups/bsl/bslma -I$BDE/groups/bsl/bslmf -I$BDE/groups/bsl/bslmt -I$BDE/groups/bsl/bsls -I$BDE/groups/bsl/bslscm -I$BDE/groups/bsl/bslstl -I$BDE/groups/bsl/bslstp -I$BDE/groups/bsl/bsltf -I$BDE/groups/bsl/bslx -I$BDE/thirdparty/inteldfp/LIBRARY/src -I$BDE/thirdparty -I$BDE/groups/bdl/bdlf -I$BDE/groups/bdl/bdlb -I$BDE/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o -MF CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o.d -o CMakeFiles/bdlma-obj.dir/groups/bdl/bdlma/bdlma_multipool.cpp.o -c $BDE/groups/bdl/bdlma/bdlma_multipool.cpp
In file included from $BDE/groups/bdl/bdlma/bdlma_multipool.cpp:7:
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
[6/8] Building CXX object CMakeFiles/bdlma_concurrentpoolallocator.t.dir/groups/bdl/bdlma/bdlma_concurrentpoolallocator.t.cpp.o
ninja: build stopped: cannot make progress due to previous errors.
[1/2] Building CXX object CMakeFiles/bslstl_simplepool.t.dir/groups/bsl/bslstl/bslstl_simplepool.t.cpp.o
[2/2] Linking CXX executable bslstl_simplepool.t
[1/2] Building CXX object CMakeFiles/bslstl_treenodepool.t.dir/groups/bsl/bslstl/bslstl_treenodepool.t.cpp.o
[2/2] Linking CXX executable bslstl_treenodepool.t
[1/2] Building CXX object CMakeFiles/bslstl_bidirectionalnodepool.t.dir/groups/bsl/bslstl/bslstl_bidirectionalnodepool.t.cpp.o
[2/2] Linking CXX executable bslstl_bidirectionalnodepool.t
Test project $BDE/_build
      Start  73: ball_recordstringformatter.t
      Start 121: balst_stacktraceutil.t
      Start 270: bdlcc_sharedobjectpool.t
      Start 337: bdlma_aligningallocator.t
      Start 340: bdlma_bufferedsequentialallocator.t
      Start 341: bdlma_bufferedsequentialpool.t
      Start 343: bdlma_buffermanager.t
      Start 346: bdlma_concurrentmultipool.t
      Start 348: bdlma_concurrentpool.t
      Start 349: bdlma_concurrentpoolallocator.t
      Start 357: bdlma_localsequentialallocator.t
      Start 363: bdlma_sequentialallocator.t
      Start 364: bdlma_sequentialpool.t
      Start 780: bslstl_bidirectionalnodepool.t
      Start 845: bslstl_simplepool.t
      Start 858: bslstl_treenodepool.t
 1/16 Test #348: bdlma_concurrentpool.t ................***Failed    0.06 sec
$BDE/_build/bdlma_concurrentpool.t does not exist

 2/16 Test #340: bdlma_bufferedsequentialallocator.t ...***Failed    0.07 sec
$BDE/_build/bdlma_bufferedsequentialallocator.t does not exist

 3/16 Test #341: bdlma_bufferedsequentialpool.t ........***Failed    0.07 sec
$BDE/_build/bdlma_bufferedsequentialpool.t does not exist

 4/16 Test #343: bdlma_buffermanager.t .................***Failed    0.07 sec
$BDE/_build/bdlma_buffermanager.t does not exist

 5/16 Test #349: bdlma_concurrentpoolallocator.t .......***Failed    0.06 sec
$BDE/_build/bdlma_concurrentpoolallocator.t does not exist

 6/16 Test  #73: ball_recordstringformatter.t ..........***Failed    0.08 sec
$BDE/_build/ball_recordstringformatter.t does not exist

 7/16 Test #121: balst_stacktraceutil.t ................***Failed    0.08 sec
$BDE/_build/balst_stacktraceutil.t does not exist

 8/16 Test #270: bdlcc_sharedobjectpool.t ..............***Failed    0.07 sec
$BDE/_build/bdlcc_sharedobjectpool.t does not exist

 9/16 Test #337: bdlma_aligningallocator.t .............***Failed    0.07 sec
$BDE/_build/bdlma_aligningallocator.t does not exist

10/16 Test #357: bdlma_localsequentialallocator.t ......***Failed    0.06 sec
$BDE/_build/bdlma_localsequentialallocator.t does not exist

11/16 Test #346: bdlma_concurrentmultipool.t ...........***Failed    0.07 sec
$BDE/_build/bdlma_concurrentmultipool.t does not exist

12/16 Test #363: bdlma_sequentialallocator.t ...........***Failed    0.06 sec
$BDE/_build/bdlma_sequentialallocator.t does not exist

13/16 Test #364: bdlma_sequentialpool.t ................***Failed    0.06 sec
$BDE/_build/bdlma_sequentialpool.t does not exist

14/16 Test #858: bslstl_treenodepool.t .................   Passed    0.09 sec
15/16 Test #845: bslstl_simplepool.t ...................   Passed    0.09 sec
16/16 Test #780: bslstl_bidirectionalnodepool.t ........   Passed    0.10 sec

19% tests passed, 13 tests failed out of 16

Total Test time (real) =   0.23 sec

The following tests FAILED:
	 73 - ball_recordstringformatter.t (Failed)
	121 - balst_stacktraceutil.t (Failed)
	270 - bdlcc_sharedobjectpool.t (Failed)
	337 - bdlma_aligningallocator.t (Failed)
	340 - bdlma_bufferedsequentialallocator.t (Failed)
	341 - bdlma_bufferedsequentialpool.t (Failed)
	343 - bdlma_buffermanager.t (Failed)
	346 - bdlma_concurrentmultipool.t (Failed)
	348 - bdlma_concurrentpool.t (Failed)
	349 - bdlma_concurrentpoolallocator.t (Failed)
	357 - bdlma_localsequentialallocator.t (Failed)
	363 - bdlma_sequentialallocator.t (Failed)
	364 - bdlma_sequentialpool.t (Failed)
Errors while running CTest

```