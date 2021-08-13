```console
+ cmake_build.py build
[218/1330] Linking CXX static library libbslscm.a
$BDE/groups/bsl/bsls/bsls_outputredirector.cpp:305:49: warning: result of comparison 'unsigned long' > 18446744073709551615 is always false [-Wtautological-type-limit-compare]
    if (static_cast<unsigned long>(incremented) >
        ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ^
1 warning generated.
[349/1330] Linking CXX static library libbsla.a
$BDE/groups/bsl/bsls/bsls_timeinterval.cpp:50:57: warning: arithmetic between floating-point type 'double' and enumeration type 'BloombergLP::bsls::TimeInterval::(anonymous enum at $BDE/groups/bsl/bsls/bsls_timeinterval.h:258:5)' [-Wenum-float-conversion]
             (static_cast<double>(d_seconds) - seconds) * k_NANOSECS_PER_SEC;
             ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ^ ~~~~~~~~~~~~~~~~~~
$BDE/groups/bsl/bsls/bsls_timeinterval.cpp:69:59: warning: arithmetic between floating-point type 'double' and enumeration type 'BloombergLP::bsls::TimeInterval::(anonymous enum at $BDE/groups/bsl/bsls/bsls_timeinterval.h:258:5)' [-Wenum-float-conversion]
               (seconds - static_cast<double>(d_seconds)) * k_NANOSECS_PER_SEC;
               ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ^ ~~~~~~~~~~~~~~~~~~
2 warnings generated.
[362/1330] Linking CXX static library libbsls.a
[466/1330] Linking CXX static library libbslh.a
[467/1330] Linking CXX static library libbslmf.a
[523/1330] Linking CXX static library libbslma.a
[566/1330] Linking CXX static library libbsltf.a
[590/1330] Linking C static library libinteldfp.a
[616/1330] Linking CXX static library libbslalg.a
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.cpp:2:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtablebucketiterator.cpp:4:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable_test1.cpp:2:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable_test1.h:30:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bsl/bslstl/bslstl_boyermoorehorspoolsearcher.cpp:2:
In file included from $BDE/groups/bsl/bslstl/bslstl_boyermoorehorspoolsearcher.h:594:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmap.h:946:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable_test2.cpp:2:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable_test2.h:30:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtableiterator.cpp:4:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.cpp:2:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bsl/bslstl/bslstl_sharedptr.cpp:10:
In file included from $BDE/groups/bsl/bslstl/bslstl_map.h:479:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.cpp:2:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
$BDE/groups/bsl/bslx/bslx_testinstream.cpp:27:18: warning: unused variable 'k_SIZEOF_VERSION' [-Wunused-const-variable]
static const int k_SIZEOF_VERSION = Util::k_SIZEOF_INT8;   // size of version
                 ^
1 warning generated.
In file included from $BDE/groups/bsl/bslstl/bslstl_map.cpp:2:
In file included from $BDE/groups/bsl/bslstl/bslstl_map.h:479:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.cpp:2:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bsl/bslstl/bslstl_map_test1.cpp:2:
In file included from $BDE/groups/bsl/bslstl/bslstl_map_test1.h:31:
In file included from $BDE/groups/bsl/bslstl/bslstl_map.h:479:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bsl/bslstl/bslstl_map_test3.cpp:2:
In file included from $BDE/groups/bsl/bslstl/bslstl_map_test3.h:31:
In file included from $BDE/groups/bsl/bslstl/bslstl_map.h:479:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bsl/bslstl/bslstl_map_test2.cpp:2:
In file included from $BDE/groups/bsl/bslstl/bslstl_map_test2.h:31:
In file included from $BDE/groups/bsl/bslstl/bslstl_map.h:479:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bsl/bslstl/bslstl_multimap.cpp:2:
In file included from $BDE/groups/bsl/bslstl/bslstl_multimap.h:539:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bsl/bslstl/bslstl_multiset.cpp:2:
In file included from $BDE/groups/bsl/bslstl/bslstl_multiset.h:487:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bsl/bslstl/bslstl_multimap_test.cpp:2:
In file included from $BDE/groups/bsl/bslstl/bslstl_multimap_test.h:29:
In file included from $BDE/groups/bsl/bslstl/bslstl_multimap.h:539:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bsl/bslstl/bslstl_multiset_test.cpp:2:
In file included from $BDE/groups/bsl/bslstl/bslstl_multiset_test.h:29:
In file included from $BDE/groups/bsl/bslstl/bslstl_multiset.h:487:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bsl/bslstl/bslstl_set.cpp:2:
In file included from $BDE/groups/bsl/bslstl/bslstl_set.h:525:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bsl/bslstl/bslstl_set_test.cpp:2:
In file included from $BDE/groups/bsl/bslstl/bslstl_set_test.h:29:
In file included from $BDE/groups/bsl/bslstl/bslstl_set.h:525:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmultiset_test.cpp:2:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmultiset_test.h:29:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmultiset.h:644:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmultiset.cpp:2:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmultiset.h:644:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bsl/bslstl/bslstl_typeindex.cpp:9:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmap.h:946:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedset.cpp:2:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedset.h:576:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedset_test.cpp:2:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedset_test.h:29:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedset.h:576:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmap.cpp:2:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmap.h:946:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmultimap_test.cpp:2:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmultimap_test.h:29:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmultimap.h:583:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmap_test.cpp:2:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmap_test.h:29:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmap.h:946:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmultimap.cpp:2:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmultimap.h:583:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
[822/1330] Linking CXX static library libbslstp.a
[825/1330] Linking CXX static library libbdlscm.a
In file included from $BDE/groups/bsl/bslmt/bslmt_readerwriterlock.cpp:34:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_map.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_map.h:479:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
$BDE/groups/bsl/bslmt/bslmt_turnstile.cpp:38:61: warning: arithmetic between enumeration type 'BloombergLP::(anonymous namespace)::(anonymous enum at $BDE/groups/bsl/bslmt/bslmt_turnstile.cpp:17:1)' and floating-point type 'double' [-Wenum-float-conversion]
    d_interval  = static_cast<Int64>(k_MICROSECS_PER_SECOND / rate);
                                     ~~~~~~~~~~~~~~~~~~~~~~ ^ ~~~~
1 warning generated.
[860/1330] Linking CXX static library libbdlf.a
[866/1330] Linking CXX static library libbslim.a
[868/1330] Linking CXX static library libbslstl.a
[869/1330] Linking CXX static library libbsl.a
[871/1330] Linking C static library libpcre2.a
In file included from $BDE/groups/bdl/bdlb/bdlb_topologicalsortutil.cpp:2:
In file included from $BDE/groups/bdl/bdlb/bdlb_topologicalsortutil.h:426:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_unordered_map.h:51:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmap.h:946:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/balb/balb_filecleanerutil.cpp:20:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_map.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_map.h:479:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/balb/balb_controlmanager.cpp:10:
In file included from $BDE/groups/bal/balb/balb_controlmanager.h:88:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_map.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_map.h:479:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/baljsn/baljsn_datumutil.cpp:31:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_unordered_set.h:51:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmultiset.h:644:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/balb/balb_performancemonitor.cpp:10:
In file included from $BDE/groups/bal/balb/balb_performancemonitor.h:171:
In file included from $BDE/groups/bdl/bdlmt/bdlmt_timereventscheduler.h:317:
In file included from $BDE/groups/bdl/bdlcc/bdlcc_timequeue.h:624:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_map.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_map.h:479:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bdl/bdlcc/bdlcc_cache.cpp:3:
In file included from $BDE/groups/bdl/bdlcc/bdlcc_cache.h:314:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_map.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_map.h:479:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bdl/bdlcc/bdlcc_timequeue.cpp:10:
In file included from $BDE/groups/bdl/bdlcc/bdlcc_timequeue.h:624:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_map.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_map.h:479:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/balm/balm_metric.cpp:10:
In file included from $BDE/groups/bal/balm/balm_metric.h:181:
In file included from $BDE/groups/bal/balm/balm_collectorrepository.h:115:
In file included from $BDE/groups/bal/balm/balm_metricregistry.h:110:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_map.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_map.h:479:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/balm/balm_defaultmetricsmanager.cpp:16:
In file included from $BDE/groups/bal/balm/balm_metricsmanager.h:394:
In file included from $BDE/groups/bal/balm/balm_collectorrepository.h:115:
In file included from $BDE/groups/bal/balm/balm_metricregistry.h:110:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_map.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_map.h:479:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/balm/balm_integermetric.cpp:10:
In file included from $BDE/groups/bal/balm/balm_integermetric.h:187:
In file included from $BDE/groups/bal/balm/balm_collectorrepository.h:115:
In file included from $BDE/groups/bal/balm/balm_metricregistry.h:110:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_map.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_map.h:479:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/balm/balm_metrics.cpp:10:
In file included from $BDE/groups/bal/balm/balm_metrics.h:506:
In file included from $BDE/groups/bal/balm/balm_collectorrepository.h:115:
In file included from $BDE/groups/bal/balm/balm_metricregistry.h:110:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_map.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_map.h:479:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
In file included from $BDE/groups/bal/balm/balm_metrics.cpp:10:
In file included from $BDE/groups/bal/balm/balm_metrics.h:513:
$BDE/groups/bal/balm/balm_stopwatchscopedguard.h:420:57: warning: arithmetic between floating-point type 'double' and enumeration type 'BloombergLP::balm::StopwatchScopedGuard::Units' [-Wenum-float-conversion]
        d_collector_p->update(d_stopwatch.elapsedTime() * d_timeUnits);
                              ~~~~~~~~~~~~~~~~~~~~~~~~~ ^ ~~~~~~~~~~~
2 warnings generated.
In file included from $BDE/groups/bal/balxml/balxml_decoder.cpp:10:
In file included from $BDE/groups/bal/balxml/balxml_decoder.h:291:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_map.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_map.h:479:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/balm/balm_configurationutil.cpp:17:
In file included from $BDE/groups/bal/balm/balm_metricregistry.h:110:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_map.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_map.h:479:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
In file included from $BDE/groups/bal/balm/balm_configurationutil.cpp:18:
In file included from $BDE/groups/bal/balm/balm_metrics.h:513:
$BDE/groups/bal/balm/balm_stopwatchscopedguard.h:420:57: warning: arithmetic between floating-point type 'double' and enumeration type 'BloombergLP::balm::StopwatchScopedGuard::Units' [-Wenum-float-conversion]
        d_collector_p->update(d_stopwatch.elapsedTime() * d_timeUnits);
                              ~~~~~~~~~~~~~~~~~~~~~~~~~ ^ ~~~~~~~~~~~
2 warnings generated.
In file included from $BDE/groups/bal/balm/balm_stopwatchscopedguard.cpp:10:
In file included from $BDE/groups/bal/balm/balm_stopwatchscopedguard.h:160:
In file included from $BDE/groups/bal/balm/balm_collectorrepository.h:115:
In file included from $BDE/groups/bal/balm/balm_metricregistry.h:110:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_map.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_map.h:479:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
In file included from $BDE/groups/bal/balm/balm_stopwatchscopedguard.cpp:10:
$BDE/groups/bal/balm/balm_stopwatchscopedguard.h:420:57: warning: arithmetic between floating-point type 'double' and enumeration type 'BloombergLP::balm::StopwatchScopedGuard::Units' [-Wenum-float-conversion]
        d_collector_p->update(d_stopwatch.elapsedTime() * d_timeUnits);
                              ~~~~~~~~~~~~~~~~~~~~~~~~~ ^ ~~~~~~~~~~~
2 warnings generated.
In file included from $BDE/groups/bal/balm/balm_collectorrepository.cpp:10:
In file included from $BDE/groups/bal/balm/balm_collectorrepository.h:115:
In file included from $BDE/groups/bal/balm/balm_metricregistry.h:110:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_map.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_map.h:479:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/baltzo/baltzo_loader.cpp:4:
In file included from $BDE/groups/bal/baltzo/baltzo_zoneinfo.h:260:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_set.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_set.h:525:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/balm/balm_metricregistry.cpp:10:
In file included from $BDE/groups/bal/balm/balm_metricregistry.h:110:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_map.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_map.h:479:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/baltzo/baltzo_datafileloader.cpp:8:
In file included from $BDE/groups/bal/baltzo/baltzo_zoneinfo.h:260:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_set.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_set.h:525:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/baltzo/baltzo_defaultzoneinfocache.cpp:2:
In file included from $BDE/groups/bal/baltzo/baltzo_defaultzoneinfocache.h:209:
In file included from $BDE/groups/bal/baltzo/baltzo_zoneinfocache.h:150:
In file included from $BDE/groups/bal/baltzo/baltzo_zoneinfo.h:260:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_set.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_set.h:525:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/baltzo/baltzo_localtimeoffsetutil.cpp:2:
In file included from $BDE/groups/bal/baltzo/baltzo_localtimeoffsetutil.h:123:
In file included from $BDE/groups/bal/baltzo/baltzo_timezoneutil.h:422:
In file included from $BDE/groups/bal/baltzo/baltzo_defaultzoneinfocache.h:209:
In file included from $BDE/groups/bal/baltzo/baltzo_zoneinfocache.h:150:
In file included from $BDE/groups/bal/baltzo/baltzo_zoneinfo.h:260:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_set.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_set.h:525:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/baltzo/baltzo_timezoneutil.cpp:2:
In file included from $BDE/groups/bal/baltzo/baltzo_timezoneutil.h:422:
In file included from $BDE/groups/bal/baltzo/baltzo_defaultzoneinfocache.h:209:
In file included from $BDE/groups/bal/baltzo/baltzo_zoneinfocache.h:150:
In file included from $BDE/groups/bal/baltzo/baltzo_zoneinfo.h:260:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_set.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_set.h:525:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/baltzo/baltzo_timezoneutilimp.cpp:2:
In file included from $BDE/groups/bal/baltzo/baltzo_timezoneutilimp.h:140:
In file included from $BDE/groups/bal/baltzo/baltzo_zoneinfo.h:260:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_set.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_set.h:525:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/baltzo/baltzo_windowstimezoneutil.cpp:26:
In file included from $BDE/groups/bal/baltzo/baltzo_timezoneutil.h:422:
In file included from $BDE/groups/bal/baltzo/baltzo_defaultzoneinfocache.h:209:
In file included from $BDE/groups/bal/baltzo/baltzo_zoneinfocache.h:150:
In file included from $BDE/groups/bal/baltzo/baltzo_zoneinfo.h:260:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_set.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_set.h:525:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/balm/balm_publicationscheduler.cpp:10:
In file included from $BDE/groups/bal/balm/balm_publicationscheduler.h:139:
In file included from $BDE/groups/bal/balm/balm_metricsmanager.h:394:
In file included from $BDE/groups/bal/balm/balm_collectorrepository.h:115:
In file included from $BDE/groups/bal/balm/balm_metricregistry.h:110:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_map.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_map.h:479:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/baltzo/baltzo_zoneinfoutil.cpp:2:
In file included from $BDE/groups/bal/baltzo/baltzo_zoneinfoutil.h:352:
In file included from $BDE/groups/bal/baltzo/baltzo_zoneinfo.h:260:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_set.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_set.h:525:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/balst/balst_stacktracetestallocator.cpp:36:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_map.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_map.h:479:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/baltzo/baltzo_testloader.cpp:2:
In file included from $BDE/groups/bal/baltzo/baltzo_testloader.h:128:
In file included from $BDE/groups/bal/baltzo/baltzo_zoneinfo.h:260:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_set.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_set.h:525:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/baltzo/baltzo_zoneinfocache.cpp:2:
In file included from $BDE/groups/bal/baltzo/baltzo_zoneinfocache.h:150:
In file included from $BDE/groups/bal/baltzo/baltzo_zoneinfo.h:260:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_set.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_set.h:525:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/balm/balm_metricsmanager.cpp:10:
In file included from $BDE/groups/bal/balm/balm_metricsmanager.h:394:
In file included from $BDE/groups/bal/balm/balm_collectorrepository.h:115:
In file included from $BDE/groups/bal/balm/balm_metricregistry.h:110:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_map.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_map.h:479:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/baltzo/baltzo_zoneinfo.cpp:3:
In file included from $BDE/groups/bal/baltzo/baltzo_zoneinfo.h:260:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_set.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_set.h:525:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
In file included from $BDE/groups/bal/baltzo/baltzo_zoneinfo.cpp:3:
In file included from $BDE/groups/bal/baltzo/baltzo_zoneinfo.h:260:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_set.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_set.h:525:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
$CHEAPX/shim_simplepool.hpp:185:17: warning: unused variable 'lvalue' [-Wunused-variable]
    SimplePool& lvalue = original;
                ^
$BDE/groups/bsl/bslstl/bslstl_treenodepool.h:397:3: note: in instantiation of member function 'BloombergLP::bslstl::SimplePool<BloombergLP::bslstl::TreeNode<BloombergLP::baltzo::LocalTimeDescriptor>, bsl::allocator<BloombergLP::baltzo::LocalTimeDescriptor>>::SimplePool' requested here
: d_pool(MoveUtil::move(MoveUtil::access(original).d_pool))
  ^
$BDE/groups/bsl/bslstl/bslstl_set.h:1642:3: note: in instantiation of member function 'BloombergLP::bslstl::TreeNodePool<BloombergLP::baltzo::LocalTimeDescriptor, bsl::allocator<BloombergLP::baltzo::LocalTimeDescriptor>>::TreeNodePool' requested here
, d_pool(MoveUtil::move(MoveUtil::access(original).d_pool))
  ^
$BDE/groups/bsl/bslstl/bslstl_set.h:1769:3: note: in instantiation of member function 'bsl::set<BloombergLP::baltzo::LocalTimeDescriptor, BloombergLP::baltzo::Zoneinfo::DescriptorLess>::DataWrapper::DataWrapper' requested here
: d_compAndAlloc(MoveUtil::move(MoveUtil::access(original).d_compAndAlloc))
  ^
$BDE/groups/bal/baltzo/baltzo_zoneinfo.cpp:165:3: note: in instantiation of member function 'bsl::set<BloombergLP::baltzo::LocalTimeDescriptor, BloombergLP::baltzo::Zoneinfo::DescriptorLess>::set' requested here
, d_descriptors(bslmf::MovableRefUtil::move(
  ^
2 warnings generated.
In file included from $BDE/groups/bdl/bdlt/bdlt_calendarcache.cpp:2:
In file included from $BDE/groups/bdl/bdlt/bdlt_calendarcache.h:262:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_map.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_map.h:479:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/baltzo/baltzo_zoneinfobinaryreader.cpp:8:
In file included from $BDE/groups/bal/baltzo/baltzo_zoneinfo.h:260:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_set.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_set.h:525:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bdl/bdlt/bdlt_defaultcalendarcache.cpp:7:
In file included from $BDE/groups/bdl/bdlt/bdlt_calendarcache.h:262:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_map.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_map.h:479:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bdl/bdlt/bdlt_defaulttimetablecache.cpp:7:
In file included from $BDE/groups/bdl/bdlt/bdlt_timetablecache.h:248:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_map.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_map.h:479:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bdl/bdlmt/bdlmt_multiqueuethreadpool.cpp:3:
In file included from $BDE/groups/bdl/bdlmt/bdlmt_multiqueuethreadpool.h:356:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_map.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_map.h:479:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bdl/bdlt/bdlt_timetablecache.cpp:2:
In file included from $BDE/groups/bdl/bdlt/bdlt_timetablecache.h:248:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_map.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_map.h:479:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bdl/bdlmt/bdlmt_timereventscheduler.cpp:10:
In file included from $BDE/groups/bdl/bdlmt/bdlmt_timereventscheduler.h:317:
In file included from $BDE/groups/bdl/bdlcc/bdlcc_timequeue.h:624:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_map.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_map.h:479:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
[1280/1330] Linking CXX static library libbdl.a
[1281/1330] Linking CXX static library libbbl.a
[1283/1330] Linking CXX static library libs_baltst.a
In file included from $BDE/groups/bal/ball/ball_category.cpp:2:
In file included from $BDE/groups/bal/ball/ball_category.h:99:
In file included from $BDE/groups/bal/ball/ball_ruleset.h:95:
In file included from $BDE/groups/bal/ball/ball_rule.h:99:
In file included from $BDE/groups/bal/ball/ball_managedattributeset.h:69:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_unordered_set.h:51:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmultiset.h:644:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/ball/ball_attributecontext.cpp:2:
In file included from $BDE/groups/bal/ball/ball_attributecontext.h:300:
In file included from $BDE/groups/bal/ball/ball_ruleset.h:95:
In file included from $BDE/groups/bal/ball/ball_rule.h:99:
In file included from $BDE/groups/bal/ball/ball_managedattributeset.h:69:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_unordered_set.h:51:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmultiset.h:644:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/ball/ball_predicateset.cpp:2:
In file included from $BDE/groups/bal/ball/ball_predicateset.h:22:
In file included from $BDE/groups/bal/ball/ball_managedattributeset.h:69:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_unordered_set.h:51:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmultiset.h:644:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/ball/ball_defaultattributecontainer.cpp:2:
In file included from $BDE/groups/bal/ball/ball_defaultattributecontainer.h:116:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_unordered_set.h:51:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmultiset.h:644:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/ball/ball_administration.cpp:7:
In file included from $BDE/groups/bal/ball/ball_categorymanager.h:159:
In file included from $BDE/groups/bal/ball/ball_category.h:99:
In file included from $BDE/groups/bal/ball/ball_ruleset.h:95:
In file included from $BDE/groups/bal/ball/ball_rule.h:99:
In file included from $BDE/groups/bal/ball/ball_managedattributeset.h:69:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_unordered_set.h:51:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmultiset.h:644:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/ball/ball_broadcastobserver.cpp:2:
In file included from $BDE/groups/bal/ball/ball_broadcastobserver.h:154:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_unordered_map.h:51:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmap.h:946:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/ball/ball_rule.cpp:2:
In file included from $BDE/groups/bal/ball/ball_rule.h:99:
In file included from $BDE/groups/bal/ball/ball_managedattributeset.h:69:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_unordered_set.h:51:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmultiset.h:644:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/ball/ball_logthrottle.cpp:2:
In file included from $BDE/groups/bal/ball/ball_logthrottle.h:601:
In file included from $BDE/groups/bal/ball/ball_category.h:99:
In file included from $BDE/groups/bal/ball/ball_ruleset.h:95:
In file included from $BDE/groups/bal/ball/ball_rule.h:99:
In file included from $BDE/groups/bal/ball/ball_managedattributeset.h:69:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_unordered_set.h:51:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmultiset.h:644:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/ball/ball_categorymanager.cpp:2:
In file included from $BDE/groups/bal/ball/ball_categorymanager.h:159:
In file included from $BDE/groups/bal/ball/ball_category.h:99:
In file included from $BDE/groups/bal/ball/ball_ruleset.h:95:
In file included from $BDE/groups/bal/ball/ball_rule.h:99:
In file included from $BDE/groups/bal/ball/ball_managedattributeset.h:69:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_unordered_set.h:51:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmultiset.h:644:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/ball/ball_multiplexobserver.cpp:10:
In file included from $BDE/groups/bal/ball/ball_multiplexobserver.h:145:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_set.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_set.h:525:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/ball/ball_loggerfunctorpayloads.cpp:7:
In file included from $BDE/groups/bal/ball/ball_categorymanager.h:159:
In file included from $BDE/groups/bal/ball/ball_category.h:99:
In file included from $BDE/groups/bal/ball/ball_ruleset.h:95:
In file included from $BDE/groups/bal/ball/ball_rule.h:99:
In file included from $BDE/groups/bal/ball/ball_managedattributeset.h:69:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_unordered_set.h:51:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmultiset.h:644:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/ball/ball_scopedattributes.cpp:2:
In file included from $BDE/groups/bal/ball/ball_scopedattributes.h:88:
In file included from $BDE/groups/bal/ball/ball_attributecontext.h:300:
In file included from $BDE/groups/bal/ball/ball_ruleset.h:95:
In file included from $BDE/groups/bal/ball/ball_rule.h:99:
In file included from $BDE/groups/bal/ball/ball_managedattributeset.h:69:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_unordered_set.h:51:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmultiset.h:644:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/ball/ball_managedattributeset.cpp:2:
In file included from $BDE/groups/bal/ball/ball_managedattributeset.h:69:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_unordered_set.h:51:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmultiset.h:644:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/ball/ball_scopedattribute.cpp:2:
In file included from $BDE/groups/bal/ball/ball_scopedattribute.h:50:
In file included from $BDE/groups/bal/ball/ball_attributecontext.h:300:
In file included from $BDE/groups/bal/ball/ball_ruleset.h:95:
In file included from $BDE/groups/bal/ball/ball_rule.h:99:
In file included from $BDE/groups/bal/ball/ball_managedattributeset.h:69:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_unordered_set.h:51:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmultiset.h:644:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/ball/ball_log.cpp:10:
In file included from $BDE/groups/bal/ball/ball_log.h:928:
In file included from $BDE/groups/bal/ball/ball_category.h:99:
In file included from $BDE/groups/bal/ball/ball_ruleset.h:95:
In file included from $BDE/groups/bal/ball/ball_rule.h:99:
In file included from $BDE/groups/bal/ball/ball_managedattributeset.h:69:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_unordered_set.h:51:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmultiset.h:644:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/ball/ball_loggercategoryutil.cpp:15:
In file included from $BDE/groups/bal/ball/ball_categorymanager.h:159:
In file included from $BDE/groups/bal/ball/ball_category.h:99:
In file included from $BDE/groups/bal/ball/ball_ruleset.h:95:
In file included from $BDE/groups/bal/ball/ball_rule.h:99:
In file included from $BDE/groups/bal/ball/ball_managedattributeset.h:69:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_unordered_set.h:51:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmultiset.h:644:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/ball/ball_ruleset.cpp:10:
In file included from $BDE/groups/bal/ball/ball_ruleset.h:95:
In file included from $BDE/groups/bal/ball/ball_rule.h:99:
In file included from $BDE/groups/bal/ball/ball_managedattributeset.h:69:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_unordered_set.h:51:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmultiset.h:644:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/ball/ball_fileobserver.cpp:2:
In file included from $BDE/groups/bal/ball/ball_fileobserver.h:370:
In file included from $BDE/groups/bal/ball/ball_recordstringformatter.h:144:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_set.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_set.h:525:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/ball/ball_asyncfileobserver.cpp:2:
In file included from $BDE/groups/bal/ball/ball_asyncfileobserver.h:468:
In file included from $BDE/groups/bal/ball/ball_fileobserver.h:370:
In file included from $BDE/groups/bal/ball/ball_recordstringformatter.h:144:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_set.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_set.h:525:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/ball/ball_fileobserver2.cpp:13:
In file included from $BDE/groups/bal/ball/ball_log.h:928:
In file included from $BDE/groups/bal/ball/ball_category.h:99:
In file included from $BDE/groups/bal/ball/ball_ruleset.h:95:
In file included from $BDE/groups/bal/ball/ball_rule.h:99:
In file included from $BDE/groups/bal/ball/ball_managedattributeset.h:69:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_unordered_set.h:51:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmultiset.h:644:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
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
In file included from $BDE/groups/bal/ball/ball_recordjsonformatter.cpp:242:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_set.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_set.h:525:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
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
7 warnings generated.
In file included from $BDE/groups/bal/ball/ball_recordstringformatter.cpp:2:
In file included from $BDE/groups/bal/ball/ball_recordstringformatter.h:144:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_set.h:34:
In file included from $BDE/groups/bsl/bslstl/bslstl_set.h:525:
In file included from $BDE/groups/bsl/bslstl/bslstl_treenodepool.h:216:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/ball/ball_loggermanager.cpp:2:
In file included from $BDE/groups/bal/ball/ball_loggermanager.h:890:
In file included from $BDE/groups/bal/ball/ball_broadcastobserver.h:154:
In file included from $BDE/groups/bsl/bsl+bslhdrs/bsl_unordered_map.h:51:
In file included from $BDE/groups/bsl/bslstl/bslstl_unorderedmap.h:946:
In file included from $BDE/groups/bsl/bslstl/bslstl_hashtable.h:1503:
In file included from $BDE/groups/bsl/bslstl/bslstl_bidirectionalnodepool.h:184:
In file included from $BDE/groups/bsl/bslstl/bslstl_simplepool.h:10:
In file included from $CHEAPX/shim_simplepool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
[1330/1330] Linking CXX static library libbal.a
```