```console
+ cmake_build.py --targets ball_recordstringformatter.t,balst_stacktraceutil.t,bdlma_aligningallocator.t,bdlma_bufferedsequentialallocator.t,bdlma_bufferedsequentialpool.t,bdlma_buffermanager.t,bdlma_localsequentialallocator.t,bdlma_sequentialallocator.t,bdlma_sequentialpool.t,bdlcc_sharedobjectpool.t,bdlma_concurrentmultipool.t,bdlma_concurrentpool.t,bdlma_concurrentpoolallocator.t,bslstl_simplepool.t,bslstl_treenodepool.t,bslstl_bidirectionalnodepool.t build --tests run --timeout=30 --keep-going
[1/7] Linking CXX static library libbalscm.a
[2/7] Linking CXX static library libbalb.a
[3/7] Linking CXX static library libbaljsn.a
[4/7] Linking CXX static library libbalxml.a
[5/7] Linking CXX static library libball.a
[6/7] Building CXX object CMakeFiles/ball_recordstringformatter.t.dir/groups/bal/ball/ball_recordstringformatter.t.cpp.o
$BDE/groups/bal/ball/ball_recordstringformatter.t.cpp:1817:19: warning: explicitly assigning value of variable of type 'Obj' (aka 'BloombergLP::ball::RecordStringFormatter') to itself [-Wself-assign-overloaded]
                u = u;
                ~ ^ ~
1 warning generated.
[7/7] Linking CXX executable ball_recordstringformatter.t
[1/3] Linking CXX static library libbalst.a
[2/3] Building CXX object CMakeFiles/balst_stacktraceutil.t.dir/groups/bal/balst/balst_stacktraceutil.t.cpp.o
In file included from $BDE/groups/bal/balst/balst_stacktraceutil.t.cpp:18:
In file included from $BDE/groups/bdl/bdlma/bdlma_sequentialallocator.h:201:
In file included from $BDE/groups/bdl/bdlma/bdlma_sequentialpool.h:291:
In file included from $BDE/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from $CHEAPX/shim_buffermanager.hpp:22:
$CHEAPX/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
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
2 warnings generated.
[3/3] Linking CXX executable balst_stacktraceutil.t
FAILED: balst_stacktraceutil.t 
: && /opt/apps/llvm/12.0.0/bin/clang++ -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG  CMakeFiles/balst_stacktraceutil.t.dir/groups/bal/balst/balst_stacktraceutil.t.cpp.o -o balst_stacktraceutil.t  libbalst.a  libbalscm.a  libs_baltst.a  libbdl.a  libinteldfp.a  libpcre2.a  libbsl.a  -lrt  -lstdc++  -lpthread && :
CMakeFiles/balst_stacktraceutil.t.dir/groups/bal/balst/balst_stacktraceutil.t.cpp.o: In function `BloombergLP::bdlma::SequentialAllocator::allocateAndExpand(unsigned long*)':
balst_stacktraceutil.t.cpp:(.text._ZN11BloombergLP5bdlma19SequentialAllocator17allocateAndExpandEPm[_ZN11BloombergLP5bdlma19SequentialAllocator17allocateAndExpandEPm]+0x13d): undefined reference to `BloombergLP::bdlma::ShimBufferManager::expand(void*, unsigned long)'
clang-12: error: linker command failed with exit code 1 (use -v to see invocation)
ninja: build stopped: cannot make progress due to previous errors.
[1/4] Linking CXX static library libbdlma.a
[2/4] Linking CXX static library libbdlb.a
[3/4] Building CXX object CMakeFiles/bdlma_aligningallocator.t.dir/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp.o
In file included from $BDE/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp:5:
In file included from $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h:198:
In file included from $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.h:308:
In file included from $BDE/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from $CHEAPX/shim_buffermanager.hpp:22:
$CHEAPX/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
[4/4] Linking CXX executable bdlma_aligningallocator.t
[1/2] Building CXX object CMakeFiles/bdlma_bufferedsequentialallocator.t.dir/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp.o
In file included from $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp:2:
In file included from $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h:198:
In file included from $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.h:308:
In file included from $BDE/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from $CHEAPX/shim_buffermanager.hpp:22:
$CHEAPX/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
[2/2] Linking CXX executable bdlma_bufferedsequentialallocator.t
[1/2] Building CXX object CMakeFiles/bdlma_bufferedsequentialpool.t.dir/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp.o
In file included from $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp:2:
In file included from $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.h:308:
In file included from $BDE/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from $CHEAPX/shim_buffermanager.hpp:22:
$CHEAPX/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
[2/2] Linking CXX executable bdlma_bufferedsequentialpool.t
[1/2] Building CXX object CMakeFiles/bdlma_buffermanager.t.dir/groups/bdl/bdlma/bdlma_buffermanager.t.cpp.o
In file included from $BDE/groups/bdl/bdlma/bdlma_buffermanager.t.cpp:10:
In file included from $BDE/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from $CHEAPX/shim_buffermanager.hpp:22:
$CHEAPX/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
[2/2] Linking CXX executable bdlma_buffermanager.t
FAILED: bdlma_buffermanager.t 
: && /opt/apps/llvm/12.0.0/bin/clang++ -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG  CMakeFiles/bdlma_buffermanager.t.dir/groups/bdl/bdlma/bdlma_buffermanager.t.cpp.o -o bdlma_buffermanager.t  libbdlma.a  libbdlb.a  libbdlf.a  libbdlscm.a  libbsl.a  -lrt  -lstdc++  -lpthread  libinteldfp.a  libpcre2.a && :
CMakeFiles/bdlma_buffermanager.t.dir/groups/bdl/bdlma/bdlma_buffermanager.t.cpp.o: In function `main':
bdlma_buffermanager.t.cpp:(.text+0x1dc4): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
bdlma_buffermanager.t.cpp:(.text+0x20ad): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
bdlma_buffermanager.t.cpp:(.text+0x3472): undefined reference to `BloombergLP::bdlma::ShimBufferManager::expand(void*, unsigned long)'
bdlma_buffermanager.t.cpp:(.text+0x3698): undefined reference to `BloombergLP::bdlma::ShimBufferManager::expand(void*, unsigned long)'
bdlma_buffermanager.t.cpp:(.text+0x383f): undefined reference to `BloombergLP::bdlma::ShimBufferManager::expand(void*, unsigned long)'
bdlma_buffermanager.t.cpp:(.text+0x56bf): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
bdlma_buffermanager.t.cpp:(.text+0x5833): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
bdlma_buffermanager.t.cpp:(.text+0x586d): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
bdlma_buffermanager.t.cpp:(.text+0x59e3): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
bdlma_buffermanager.t.cpp:(.text+0x6d95): undefined reference to `BloombergLP::bdlma::ShimBufferManager::expand(void*, unsigned long)'
bdlma_buffermanager.t.cpp:(.text+0x6ee9): undefined reference to `BloombergLP::bdlma::ShimBufferManager::expand(void*, unsigned long)'
clang-12: error: linker command failed with exit code 1 (use -v to see invocation)
ninja: build stopped: cannot make progress due to previous errors.
[1/2] Building CXX object CMakeFiles/bdlma_localsequentialallocator.t.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp.o
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp:2:
In file included from $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.h:167:
In file included from $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h:198:
In file included from $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.h:308:
In file included from $BDE/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from $CHEAPX/shim_buffermanager.hpp:22:
$CHEAPX/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
[2/2] Linking CXX executable bdlma_localsequentialallocator.t
[1/2] Building CXX object CMakeFiles/bdlma_sequentialallocator.t.dir/groups/bdl/bdlma/bdlma_sequentialallocator.t.cpp.o
In file included from $BDE/groups/bdl/bdlma/bdlma_sequentialallocator.t.cpp:2:
In file included from $BDE/groups/bdl/bdlma/bdlma_sequentialallocator.h:201:
In file included from $BDE/groups/bdl/bdlma/bdlma_sequentialpool.h:291:
In file included from $BDE/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from $CHEAPX/shim_buffermanager.hpp:22:
$CHEAPX/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
[2/2] Linking CXX executable bdlma_sequentialallocator.t
FAILED: bdlma_sequentialallocator.t 
: && /opt/apps/llvm/12.0.0/bin/clang++ -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG  CMakeFiles/bdlma_sequentialallocator.t.dir/groups/bdl/bdlma/bdlma_sequentialallocator.t.cpp.o -o bdlma_sequentialallocator.t  libbdlma.a  libbdlb.a  libbdlf.a  libbdlscm.a  libbsl.a  -lrt  -lstdc++  -lpthread  libinteldfp.a  libpcre2.a && :
CMakeFiles/bdlma_sequentialallocator.t.dir/groups/bdl/bdlma/bdlma_sequentialallocator.t.cpp.o: In function `main':
bdlma_sequentialallocator.t.cpp:(.text+0x1c5a): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
bdlma_sequentialallocator.t.cpp:(.text+0x1f1d): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
bdlma_sequentialallocator.t.cpp:(.text+0x2582): undefined reference to `BloombergLP::bdlma::ShimBufferManager::expand(void*, unsigned long)'
bdlma_sequentialallocator.t.cpp:(.text+0x2858): undefined reference to `BloombergLP::bdlma::ShimBufferManager::expand(void*, unsigned long)'
bdlma_sequentialallocator.t.cpp:(.text+0x7475): undefined reference to `BloombergLP::bdlma::ShimBufferManager::expand(void*, unsigned long)'
bdlma_sequentialallocator.t.cpp:(.text+0x77c4): undefined reference to `BloombergLP::bdlma::ShimBufferManager::expand(void*, unsigned long)'
bdlma_sequentialallocator.t.cpp:(.text+0x786d): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
bdlma_sequentialallocator.t.cpp:(.text+0x7a19): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
bdlma_sequentialallocator.t.cpp:(.text+0x7a4e): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
bdlma_sequentialallocator.t.cpp:(.text+0x7bf6): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
clang-12: error: linker command failed with exit code 1 (use -v to see invocation)
ninja: build stopped: cannot make progress due to previous errors.
[1/2] Building CXX object CMakeFiles/bdlma_sequentialpool.t.dir/groups/bdl/bdlma/bdlma_sequentialpool.t.cpp.o
In file included from $BDE/groups/bdl/bdlma/bdlma_sequentialpool.t.cpp:2:
In file included from $BDE/groups/bdl/bdlma/bdlma_sequentialpool.h:291:
In file included from $BDE/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from $CHEAPX/shim_buffermanager.hpp:22:
$CHEAPX/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
[2/2] Linking CXX executable bdlma_sequentialpool.t
FAILED: bdlma_sequentialpool.t 
: && /opt/apps/llvm/12.0.0/bin/clang++ -I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG  CMakeFiles/bdlma_sequentialpool.t.dir/groups/bdl/bdlma/bdlma_sequentialpool.t.cpp.o -o bdlma_sequentialpool.t  libbdlma.a  libbdlb.a  libbdlf.a  libbdlscm.a  libbsl.a  -lrt  -lstdc++  -lpthread  libinteldfp.a  libpcre2.a && :
CMakeFiles/bdlma_sequentialpool.t.dir/groups/bdl/bdlma/bdlma_sequentialpool.t.cpp.o: In function `main':
bdlma_sequentialpool.t.cpp:(.text+0x3946): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
bdlma_sequentialpool.t.cpp:(.text+0x3c31): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
bdlma_sequentialpool.t.cpp:(.text+0x4b0b): undefined reference to `BloombergLP::bdlma::ShimBufferManager::expand(void*, unsigned long)'
bdlma_sequentialpool.t.cpp:(.text+0xd78f): undefined reference to `BloombergLP::bdlma::ShimBufferManager::expand(void*, unsigned long)'
bdlma_sequentialpool.t.cpp:(.text+0xdb3f): undefined reference to `BloombergLP::bdlma::ShimBufferManager::expand(void*, unsigned long)'
bdlma_sequentialpool.t.cpp:(.text+0xe079): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
bdlma_sequentialpool.t.cpp:(.text+0xf4f6): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
bdlma_sequentialpool.t.cpp:(.text+0xf52d): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
bdlma_sequentialpool.t.cpp:(.text+0xf702): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
clang-12: error: linker command failed with exit code 1 (use -v to see invocation)
ninja: build stopped: cannot make progress due to previous errors.
[1/6] Linking CXX static library libbdlsb.a
[2/6] Linking CXX static library libbdlc.a
[3/6] Linking CXX static library libbdlcc.a
[4/6] Linking CXX static library libbdlt.a
[5/6] Building CXX object CMakeFiles/bdlcc_sharedobjectpool.t.dir/groups/bdl/bdlcc/bdlcc_sharedobjectpool.t.cpp.o
$BDE/groups/bdl/bdlcc/bdlcc_sharedobjectpool.t.cpp:641:58: warning: arithmetic on a null pointer treated as a cast from integer to pointer is a GNU extension [-Wnull-pointer-arithmetic]
                                  static_cast<char *>(0) + i);
                                  ~~~~~~~~~~~~~~~~~~~~~~ ^
1 warning generated.
[6/6] Linking CXX executable bdlcc_sharedobjectpool.t
[1/2] Building CXX object CMakeFiles/bdlma_concurrentmultipool.t.dir/groups/bdl/bdlma/bdlma_concurrentmultipool.t.cpp.o
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentmultipool.t.cpp:17:
In file included from $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h:198:
In file included from $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.h:308:
In file included from $BDE/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from $CHEAPX/shim_buffermanager.hpp:22:
$CHEAPX/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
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
3 warnings generated.
[2/2] Linking CXX executable bdlma_concurrentmultipool.t
[1/2] Building CXX object CMakeFiles/bdlma_concurrentpool.t.dir/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp.o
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
[2/2] Linking CXX executable bdlma_concurrentpool.t
[1/2] Building CXX object CMakeFiles/bdlma_concurrentpoolallocator.t.dir/groups/bdl/bdlma/bdlma_concurrentpoolallocator.t.cpp.o
[2/2] Linking CXX executable bdlma_concurrentpoolallocator.t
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
 1/16 Test #121: balst_stacktraceutil.t ................***Failed    0.08 sec
$BDE/_build/balst_stacktraceutil.t does not exist

 2/16 Test #364: bdlma_sequentialpool.t ................***Failed    0.06 sec
$BDE/_build/bdlma_sequentialpool.t does not exist

 3/16 Test #343: bdlma_buffermanager.t .................***Failed    0.07 sec
$BDE/_build/bdlma_buffermanager.t does not exist

 4/16 Test #363: bdlma_sequentialallocator.t ...........***Failed    0.07 sec
$BDE/_build/bdlma_sequentialallocator.t does not exist

 5/16 Test #357: bdlma_localsequentialallocator.t ......***Failed    0.08 sec
[21:55:35] TEST START
[21:55:35] CASE  1: FAILURE (rc 25)
TEST $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp CASE 1
i: 0
Error $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(637): expectedAlignment == (addr2 - addr1)    (failed)
i: 1
Error $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(637): expectedAlignment == (addr2 - addr1)    (failed)
i: 2
Error $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(637): expectedAlignment == (addr2 - addr1)    (failed)
i: 3
Error $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(637): expectedAlignment == (addr2 - addr1)    (failed)
i: 4
Error $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(637): expectedAlignment == (addr2 - addr1)    (failed)
i: 5
Error $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(637): expectedAlignment == (addr2 - addr1)    (failed)
i: 6
Error $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(637): expectedAlignment == (addr2 - addr1)    (failed)
i: 7
Error $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(637): expectedAlignment == (addr2 - addr1)    (failed)
i: 0
Error $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(652): 0 != objectAllocator.numBlocksInUse()    (failed)
i: 0
Error $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(661): expectedAlignment == (addr2 - addr1)    (failed)
i: 1
Error $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(652): 0 != objectAllocator.numBlocksInUse()    (failed)
i: 1
Error $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(661): expectedAlignment == (addr2 - addr1)    (failed)
i: 2
Error $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(652): 0 != objectAllocator.numBlocksInUse()    (failed)
i: 2
Error $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(661): expectedAlignment == (addr2 - addr1)    (failed)
i: 3
Error $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(652): 0 != objectAllocator.numBlocksInUse()    (failed)
i: 3
Error $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(661): expectedAlignment == (addr2 - addr1)    (failed)
i: 4
Error $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(652): 0 != objectAllocator.numBlocksInUse()    (failed)
i: 4
Error $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(661): expectedAlignment == (addr2 - addr1)    (failed)
i: 5
Error $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(652): 0 != objectAllocator.numBlocksInUse()    (failed)
i: 5
Error $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(661): expectedAlignment == (addr2 - addr1)    (failed)
i: 6
Error $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(652): 0 != objectAllocator.numBlocksInUse()    (failed)
i: 6
Error $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(661): expectedAlignment == (addr2 - addr1)    (failed)
i: 7
Error $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(652): 0 != objectAllocator.numBlocksInUse()    (failed)
i: 7
Error $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(661): expectedAlignment == (addr2 - addr1)    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(676): 0 != objectAllocator.numBlocksInUse()    (failed)
Error, non-zero test status = 25.

[21:55:35] CASE  2: SUCCESS
[21:55:35] CASE  3: SUCCESS
[21:55:35] CASE  4: FAILURE (rc 1)
TEST $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp CASE 4
Error $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(391): 1 < objectAllocator.numBlocksInUse()    (failed)
Error, non-zero test status = 1.

[21:55:35] CASE  5: FAILURE (rc 1)
TEST $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp CASE 5
Error $BDE/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(344): 0 != objectAllocator.numBlocksInUse()    (failed)
Error, non-zero test status = 1.

[21:55:35] CASE  6: SUCCESS

 6/16 Test #340: bdlma_bufferedsequentialallocator.t ...***Failed    0.09 sec
[21:55:35] TEST START
[21:55:35] CASE  1: FAILURE (rc 5)
TEST $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp CASE 1
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(919): &buffer[0] == addr1    (failed)
(void *)&buffer[k_BUFFER_SIZE - 1]: 0x64ab0f	addr1: 0x1b00f20
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(924): &buffer[k_BUFFER_SIZE - 1] >= addr1    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(930): &buffer[k_BUFFER_SIZE - 1] >= addr2    (failed)
(void *)&buffer[8]: 0x64aa18	addr2: 0x1b00f60
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(935): &buffer[8] == addr2    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(957): 0 != objectAllocator.numBlocksInUse()    (failed)
Error, non-zero test status = 5.

[21:55:35] CASE  2: FAILURE (rc 80)
TEST $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp CASE 2
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(657): addrA == addrV    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(664): addrB == addrW    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(671): addrC == addrX    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(678): addrD == addrY    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(657): addrA == addrV    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(664): addrB == addrW    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(671): addrC == addrX    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(678): addrD == addrY    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(657): addrA == addrV    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(664): addrB == addrW    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(671): addrC == addrX    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(678): addrD == addrY    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(657): addrA == addrV    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(664): addrB == addrW    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(671): addrC == addrX    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(678): addrD == addrY    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(657): addrA == addrV    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(664): addrB == addrW    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(671): addrC == addrX    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(678): addrD == addrY    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(657): addrA == addrV    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(664): addrB == addrW    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(671): addrC == addrX    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(678): addrD == addrY    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(657): addrA == addrV    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(664): addrB == addrW    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(671): addrC == addrX    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(678): addrD == addrY    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(657): addrA == addrV    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(664): addrB == addrW    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(671): addrC == addrX    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(678): addrD == addrY    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(657): addrA == addrV    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(664): addrB == addrW    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(671): addrC == addrX    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(678): addrD == addrY    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(657): addrA == addrV    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(664): addrB == addrW    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(671): addrC == addrX    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(678): addrD == addrY    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(722): addrA == addrV    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(729): addrB == addrW    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(736): addrC == addrX    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(743): addrD == addrY    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(722): addrA == addrV    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(729): addrB == addrW    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(736): addrC == addrX    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(743): addrD == addrY    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(722): addrA == addrV    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(729): addrB == addrW    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(736): addrC == addrX    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(743): addrD == addrY    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(722): addrA == addrV    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(729): addrB == addrW    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(736): addrC == addrX    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(743): addrD == addrY    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(722): addrA == addrV    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(729): addrB == addrW    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(736): addrC == addrX    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(743): addrD == addrY    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(722): addrA == addrV    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(729): addrB == addrW    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(736): addrC == addrX    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(743): addrD == addrY    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(722): addrA == addrV    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(729): addrB == addrW    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(736): addrC == addrX    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(743): addrD == addrY    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(722): addrA == addrV    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(729): addrB == addrW    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(736): addrC == addrX    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(743): addrD == addrY    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(722): addrA == addrV    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(729): addrB == addrW    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(736): addrC == addrX    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(743): addrD == addrY    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(722): addrA == addrV    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(729): addrB == addrW    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(736): addrC == addrX    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(743): addrD == addrY    (failed)
Error, non-zero test status = 80.

[21:55:35] CASE  3: SUCCESS
[21:55:35] CASE  4: FAILURE (rc 2)
TEST $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp CASE 4
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(504): 0 != objectAllocator.numBlocksInUse()    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(515): &buffer[0] <= addr    (failed)
Error, non-zero test status = 2.

[21:55:35] CASE  5: FAILURE (rc 1)
TEST $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp CASE 5
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(413): 0 != objectAllocator.numBlocksInUse()    (failed)
Error, non-zero test status = 1.

[21:55:35] CASE  6: SUCCESS

 7/16 Test #341: bdlma_bufferedsequentialpool.t ........***Failed    0.10 sec
[21:55:35] TEST START
[21:55:35] CASE  1: FAILURE (rc 6)
TEST $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp CASE 1
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(2034): &buffer[0] == addr1    (failed)
(void *)&buffer[u::k_BUFFER_SIZE - 1]: 0x6138ef	addr1: 0x1acef20
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(2039): &buffer[u::k_BUFFER_SIZE - 1] >= addr1    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(2045): &buffer[u::k_BUFFER_SIZE - 1] >= addr2    (failed)
(void *)&buffer[8]: 0x6137f8	addr2: 0x1acef60
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(2050): &buffer[8] == addr2    (failed)
objectAllocator.numBlocksInUse(): 0
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(2076): 3 == objectAllocator.numBlocksInUse()    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(2087): sizeof(Obj) == 7 * sizeof(void *)    (failed)
Error, non-zero test status = 6.

[21:55:35] CASE  2: SUCCESS
[21:55:35] CASE  3: FAILURE (rc 12)
TEST $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp CASE 3
(void *)&buffer[0]: 0x6137f0	addr: 0x21d5f20
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1610): &buffer[0] == addr    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1619): 0 != objectAllocator.numBytesInUse()    (failed)
(void *)&buffer[0]: 0x6137f0	addr: 0x21d6070
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1641): &buffer[0] == addr    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1651): 0 != defaultAllocator.numBytesInUse()    (failed)
addr2: 0x6137f8	addr: 0x21d5f20
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1681): addr2 == addr    (failed)
addr2: 0x613800	addr: 0x21d5f40
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1707): addr2 == addr    (failed)
addr2: 0x6137f4	addr: 0x21d6090
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1733): addr2 == addr    (failed)
addr2: 0x6137f8	addr: 0x21d6070
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1758): addr2 == addr    (failed)
u::k_BUFFER_SIZE * 2 + u::k_FOOTPRINT: 1080	defaultAllocator.numBytesInUse(): 0
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1774): u::k_BUFFER_SIZE * 2 + u::k_FOOTPRINT == defaultAllocator.numBytesInUse()    (failed)
u::blockSize(u::k_BUFFER_SIZE) + u::k_FOOTPRINT: 840	defaultAllocator.numBytesInUse(): 0
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1791): u::blockSize(u::k_BUFFER_SIZE) + u::k_FOOTPRINT == defaultAllocator.numBytesInUse()    (failed)
u::k_BUFFER_SIZE * 2 + u::k_FOOTPRINT: 1080	defaultAllocator.numBytesInUse(): 0
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1807): u::k_BUFFER_SIZE * 2 + u::k_FOOTPRINT == defaultAllocator.numBytesInUse()    (failed)
u::k_BUFFER_SIZE * 2 + u::k_FOOTPRINT: 1080	defaultAllocator.numBytesInUse(): 0
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1822): u::k_BUFFER_SIZE * 2 + u::k_FOOTPRINT == defaultAllocator.numBytesInUse()    (failed)
Error, non-zero test status = 12.

[21:55:35] CASE  4: FAILURE (rc 60)
TEST $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp CASE 4
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1052): cBuffer == buffer    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1060): cBuffer == buffer    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1068): cBuffer == buffer    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1081): cBuffer == buffer    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1089): cBuffer == buffer    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1097): cBuffer == buffer    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1117): newSize == objectAllocator.numBytesInUse()    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1125): newSize == objectAllocator.numBytesInUse()    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1133): newSize == objectAllocator.numBytesInUse()    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1151): newSize == objectAllocator.numBytesInUse()    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1159): newSize == objectAllocator.numBytesInUse()    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1167): newSize == objectAllocator.numBytesInUse()    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1185): cBuffer == buffer    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1189): cBuffer == buffer + 63    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1200): newSize == objectAllocator.numBytesInUse()    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1208): cBuffer == tBuffer + 1    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1223): cBuffer == buffer    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1228): newSize == objectAllocator.numBytesInUse()    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1238): cBuffer == tBuffer + 1 + bsls::AlignmentUtil::calculateAlignmentOffset( tBuffer + 1, u::k_MAX_ALIGN)    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1247): cBuffer == tBuffer + 1 + bsls::AlignmentUtil::calculateAlignmentOffset( tBuffer + 1, u::k_MAX_ALIGN)    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1262): cBuffer == buffer    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1266): cBuffer == buffer + 63    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1271): newSize == objectAllocator.numBytesInUse()    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1278): cBuffer == tBuffer + 1    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1297): cBuffer == buffer    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1303): cBuffer == buffer + offset    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1307): cBuffer == buffer + offset    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1313): cBuffer == buffer + offset    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1331): cBuffer == buffer    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1358): newSize == objectAllocator.numBytesInUse()    (failed)
nA: 0	oldNA: 0	j: 1
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1441): nA == oldNA + size    (failed)
nB: 0	oldNB: 0	j: 1
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1442): nB == oldNB + size    (failed)
nC: 0	oldNC: 0	j: 1
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1443): nC == oldNC + size    (failed)
nD: 0	oldND: 0	j: 1
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1444): nD == oldND + size    (failed)
nA: 0	oldNA: 0	size: 144
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1465): nA == oldNA + size    (failed)
nA: 0	oldNA: 0	j: 1
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1441): nA == oldNA + size    (failed)
nB: 0	oldNB: 0	j: 1
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1442): nB == oldNB + size    (failed)
nC: 0	oldNC: 0	j: 1
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1443): nC == oldNC + size    (failed)
nD: 0	oldND: 0	j: 1
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1444): nD == oldND + size    (failed)
nA: 0	oldNA: 0	j: 2
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1441): nA == oldNA + size    (failed)
nB: 0	oldNB: 0	j: 2
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1442): nB == oldNB + size    (failed)
nC: 0	oldNC: 0	j: 2
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1443): nC == oldNC + size    (failed)
nD: 0	oldND: 0	j: 2
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1444): nD == oldND + size    (failed)
nA: 0	oldNA: 0	size: 272
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1465): nA == oldNA + size    (failed)
nA: 0	oldNA: 0	j: 1
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1441): nA == oldNA + size    (failed)
nB: 0	oldNB: 0	j: 1
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1442): nB == oldNB + size    (failed)
nC: 0	oldNC: 0	j: 1
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1443): nC == oldNC + size    (failed)
nD: 0	oldND: 0	j: 1
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1444): nD == oldND + size    (failed)
nA: 0	oldNA: 0	j: 2
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1441): nA == oldNA + size    (failed)
nB: 0	oldNB: 0	j: 2
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1442): nB == oldNB + size    (failed)
nC: 0	oldNC: 0	j: 2
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1443): nC == oldNC + size    (failed)
nD: 0	oldND: 0	j: 2
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1444): nD == oldND + size    (failed)
nA: 0	oldNA: 0	j: 4
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1441): nA == oldNA + size    (failed)
nB: 0	oldNB: 0	j: 4
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1442): nB == oldNB + size    (failed)
nC: 0	oldNC: 0	j: 4
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1443): nC == oldNC + size    (failed)
nD: 0	oldND: 0	j: 4
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1444): nD == oldND + size    (failed)
nA: 0	oldNA: 0	size: 528
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1465): nA == oldNA + size    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1486): size == objectAllocator.numBytesInUse()    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1503): size == objectAllocator.numBytesInUse()    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1521): size == objectAllocator.numBytesInUse()    (failed)
Error, non-zero test status = 60.

[21:55:35] CASE  5: FAILURE (rc 2)
TEST $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp CASE 5
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(947): 1 < objectAllocator.numBlocksInUse()    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(958): &buffer[0] <= addr    (failed)
Error, non-zero test status = 2.

[21:55:35] CASE  6: SUCCESS
[21:55:35] CASE  7: FAILURE (rc 1)
TEST $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp CASE 7
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(805): 0 != objectAllocator.numBlocksInUse()    (failed)
Error, non-zero test status = 1.

[21:55:35] CASE  8: FAILURE (rc 1)
TEST $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp CASE 8
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(724): reinterpret_cast<char *>(d) < buffer + u::k_BUFFER_SIZE    (failed)
Error, non-zero test status = 1.

[21:55:35] CASE  9: FAILURE (rc 101)
TEST $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp CASE 9
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error, non-zero test status = 101.

[21:55:35] CASE 10: SUCCESS
[21:55:35] CASE 11: SUCCESS

 8/16 Test #845: bslstl_simplepool.t ...................   Passed    0.09 sec
 9/16 Test #858: bslstl_treenodepool.t .................   Passed    0.09 sec
10/16 Test #780: bslstl_bidirectionalnodepool.t ........   Passed    0.10 sec
11/16 Test  #73: ball_recordstringformatter.t ..........***Failed    0.12 sec
[21:55:35] TEST START
[21:55:35] CASE  1: SUCCESS
[21:55:35] CASE  2: SUCCESS
[21:55:35] CASE  3: SUCCESS
[21:55:35] CASE  4: SUCCESS
[21:55:35] CASE  5: SUCCESS
[21:55:35] CASE  7: SUCCESS
[21:55:35] CASE  8: SUCCESS
[21:55:35] CASE  6: SUCCESS
[21:55:35] CASE 10: SUCCESS
[21:55:35] CASE 11: FAILURE (rc 1)
TEST $BDE/groups/bal/ball/ball_recordstringformatter.t.cpp CASE 11
Error $BDE/groups/bal/ball/ball_recordstringformatter.t.cpp(1580): expectIncrease == dam.isMaxUp()    (failed)
Error, non-zero test status = 1.

[21:55:35] CASE 12: SUCCESS
[21:55:35] CASE  9: SUCCESS
[21:55:35] CASE 13: SUCCESS
[21:55:35] CASE 14: SUCCESS
[21:55:35] CASE 15: SUCCESS

12/16 Test #346: bdlma_concurrentmultipool.t ...........   Passed    0.12 sec
13/16 Test #349: bdlma_concurrentpoolallocator.t .......   Passed    0.36 sec
14/16 Test #337: bdlma_aligningallocator.t .............***Failed    1.22 sec
[21:55:35] TEST START
[21:55:35] CASE  1: FAILURE (rc 8)
TEST $BDE/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp CASE 1
Error $BDE/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp(606): alignBits & (align - 1)    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp(607): alignBits & (align / 2)    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp(606): alignBits & (align - 1)    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp(607): alignBits & (align / 2)    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp(606): alignBits & (align - 1)    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp(607): alignBits & (align / 2)    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp(606): alignBits & (align - 1)    (failed)
Error $BDE/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp(607): alignBits & (align / 2)    (failed)
Error, non-zero test status = 8.

[21:55:35] CASE  2: SUCCESS
[21:55:36] CASE  3: SUCCESS
[21:55:36] CASE  5: SUCCESS
[21:55:37] CASE  4: SUCCESS

15/16 Test #348: bdlma_concurrentpool.t ................   Passed    2.24 sec
16/16 Test #270: bdlcc_sharedobjectpool.t ..............   Passed    6.30 sec

44% tests passed, 9 tests failed out of 16

Total Test time (real) =   6.41 sec

The following tests FAILED:
	 73 - ball_recordstringformatter.t (Failed)
	121 - balst_stacktraceutil.t (Failed)
	337 - bdlma_aligningallocator.t (Failed)
	340 - bdlma_bufferedsequentialallocator.t (Failed)
	341 - bdlma_bufferedsequentialpool.t (Failed)
	343 - bdlma_buffermanager.t (Failed)
	357 - bdlma_localsequentialallocator.t (Failed)
	363 - bdlma_sequentialallocator.t (Failed)
	364 - bdlma_sequentialpool.t (Failed)
Errors while running CTest

```