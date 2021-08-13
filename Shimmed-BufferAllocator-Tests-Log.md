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
[3/3] Linking CXX executable balst_stacktraceutil.t
[1/4] Linking CXX static library libbdlma.a
[2/4] Linking CXX static library libbdlb.a
[3/4] Building CXX object CMakeFiles/bdlma_aligningallocator.t.dir/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp.o
[4/4] Linking CXX executable bdlma_aligningallocator.t
[1/2] Building CXX object CMakeFiles/bdlma_bufferedsequentialallocator.t.dir/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp.o
[2/2] Linking CXX executable bdlma_bufferedsequentialallocator.t
[1/2] Building CXX object CMakeFiles/bdlma_bufferedsequentialpool.t.dir/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp.o
[2/2] Linking CXX executable bdlma_bufferedsequentialpool.t
[1/2] Building CXX object CMakeFiles/bdlma_buffermanager.t.dir/groups/bdl/bdlma/bdlma_buffermanager.t.cpp.o
[2/2] Linking CXX executable bdlma_buffermanager.t
[1/2] Building CXX object CMakeFiles/bdlma_localsequentialallocator.t.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp.o
[2/2] Linking CXX executable bdlma_localsequentialallocator.t
[1/2] Building CXX object CMakeFiles/bdlma_sequentialallocator.t.dir/groups/bdl/bdlma/bdlma_sequentialallocator.t.cpp.o
[2/2] Linking CXX executable bdlma_sequentialallocator.t
[1/2] Building CXX object CMakeFiles/bdlma_sequentialpool.t.dir/groups/bdl/bdlma/bdlma_sequentialpool.t.cpp.o
[2/2] Linking CXX executable bdlma_sequentialpool.t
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
2 warnings generated.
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
 1/16 Test #340: bdlma_bufferedsequentialallocator.t ...   Passed    0.08 sec
 2/16 Test #357: bdlma_localsequentialallocator.t ......   Passed    0.08 sec
 3/16 Test #343: bdlma_buffermanager.t .................   Passed    0.09 sec
 4/16 Test #363: bdlma_sequentialallocator.t ...........   Passed    0.08 sec
 5/16 Test  #73: ball_recordstringformatter.t ..........   Passed    0.11 sec
 6/16 Test #346: bdlma_concurrentmultipool.t ...........   Passed    0.10 sec
 7/16 Test #845: bslstl_simplepool.t ...................   Passed    0.10 sec
 8/16 Test #858: bslstl_treenodepool.t .................   Passed    0.10 sec
 9/16 Test #780: bslstl_bidirectionalnodepool.t ........   Passed    0.10 sec
10/16 Test #349: bdlma_concurrentpoolallocator.t .......   Passed    0.40 sec
11/16 Test #341: bdlma_bufferedsequentialpool.t ........   Passed    0.69 sec
12/16 Test #364: bdlma_sequentialpool.t ................   Passed    1.15 sec
13/16 Test #337: bdlma_aligningallocator.t .............   Passed    1.27 sec
14/16 Test #348: bdlma_concurrentpool.t ................   Passed    2.53 sec
15/16 Test #270: bdlcc_sharedobjectpool.t ..............   Passed    6.29 sec
16/16 Test #121: balst_stacktraceutil.t ................   Passed    7.28 sec

100% tests passed, 0 tests failed out of 16

Total Test time (real) =   7.39 sec

```